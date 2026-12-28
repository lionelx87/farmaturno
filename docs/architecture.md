# Arquitectura - Farmaturno

## Decisiones tecnológicas

| Tecnología | Versión | Razón |
|---|---|---|
| Astro | 5.17 | App acotada, fetch diario cacheado, islands bien delimitados |
| React | 19 | Ecosistema más maduro para Google Maps (`@vis.gl/react-google-maps`) |
| Tailwind CSS | 4.2 | Utility-first, dark mode class-based nativo, integración Vite sin config file |
| TypeScript | strict | Default de Astro 5, mejor DX y seguridad de tipos |
| @astrojs/vercel | 9.x | Adaptador SSR para Vercel. Habilita rendering server-side en cada request con cache en memoria para el fetch diario |

### Modo de output: SSR

El proyecto usa `output: 'server'` (SSR) en lugar de `output: 'static'`.

**Por qué no static:** en modo estático los datos quedan congelados al momento del deploy. Para actualizarlos diariamente habría que configurar un redeploy automático externo.

**Por qué no ISR:** Vercel ISR invalida el cache por tiempo transcurrido (TTL en segundos), no por fecha de Argentina. Con un TTL de 86400s el cache podría expirar a las 23:50, sirviendo datos desactualizados durante casi todo el nuevo día.

**Por qué SSR:** en cada request el servidor evalúa la fecha actual en timezone de Argentina. Si coincide con el cache existente, lo usa. Si cambió (nuevo día), hace un nuevo fetch. Esto garantiza que los datos se renuevan exactamente al cambiar el día en Argentina, sin importar a qué hora llega el primer request.

---

## Estrategia de datos

### El endpoint externo

- Existe un único endpoint (no controlado por el equipo) que devuelve un array con todas las farmacias de turno.
- El rango de datos que devuelve abarca desde aproximadamente 3 años atrás hasta varias semanas adelante. El límite futuro depende de lo que haya publicado la fuente: el 28/12/2026 llegaba hasta el 31/01/2027.
- No es posible pedir un subconjunto de fechas: siempre devuelve el rango completo.

### Fetch diario con caché

El llamado al endpoint se realiza **una única vez por día**, desde el servidor de Astro. El resultado se cachea durante 24 horas (o hasta el siguiente día).

**Por qué es suficiente con un llamado diario:**
Los datos de turno no cambian dentro de un mismo día. Una vez obtenidos, son válidos para cualquier consulta que el usuario realice durante esa jornada. No tiene sentido repetir el fetch para cada visita o cada cambio de fecha en la UI.

**Consecuencia importante:** el servidor nunca llama al endpoint externo más de una vez por día, independientemente de cuántos usuarios accedan a la app.

**Falla del endpoint:** si el fetch falla, `index.astro` atrapa el error, responde **503** y renderiza una pantalla estática de "no disponible" sin montar el island. Sin datos la app no tiene utilidad, por lo que no se intenta un mapa vacío. El error registrado incluye status, endpoint, cabeceras de Cloudflare (`server`, `cf-ray`, `cf-mitigated`) y el comienzo de la respuesta.

**Bloqueo actual (desde octubre 2026):** Cloudflare, delante de barilochense.com, responde a los fetch de Vercel con un desafío para navegadores (403, `cf-mitigated: challenge`, "Just a moment..."), que un servidor no puede resolver. No afecta a todos los pedidos: el 28/12/2026 un preview obtuvo los datos mientras producción era rechazada, con el mismo código y región. Probablemente dependa de la IP de salida, aunque no está confirmado. La solución estable es que barilochense.com autorice el acceso.

### Filtrado client-side

Una vez que el servidor entrega los datos al cliente (ya filtrados del cache), **todo el filtrado por fecha ocurre en el navegador**, sin ningún llamado adicional al servidor ni al endpoint externo.

Cuando el usuario selecciona una fecha diferente en la interfaz:
1. No se realiza ningún fetch.
2. El cliente filtra el array ya disponible en memoria por la fecha seleccionada.
3. La UI se actualiza de forma instantánea.

Esto es posible porque el payload del endpoint ya contiene el rango de fechas completo que el usuario puede necesitar consultar.

---

## Interactividad (Islands)

La mayor parte de la página es estática. La interactividad queda delimitada a un único island React que concentra:

- Selector de fecha con filtrado local
- Visualización de resultados (nombre, dirección, teléfono)
- Mapa con pins de ubicación (`@vis.gl/react-google-maps`)
- Ruta desde farmacia seleccionada hasta ubicación del usuario (Google Directions API)
- Integración con ubicación actual del usuario (Geolocation API)

Este island recibe los datos completos como prop desde Astro y opera de forma autónoma a partir de ahí.

### Obtención del teléfono y coordenadas

El endpoint **no provee teléfono** en los datos actuales (solo en entradas históricas, que nunca se muestran). Por lo tanto:

- **Google Places API** es la única fuente de verdad para teléfono y coordenadas (`lat`/`lng`).
- La consulta a Places se realiza **por farmacia, la primera vez que aparece** en la UI.
- El `textQuery` incluye nombre **y dirección** de la farmacia para mayor precisión: `"${name} ${address} Bariloche"`.
- Las direcciones del endpoint se normalizan antes de usarlas: se inserta espacio entre letra y dígito pegados (ej. `"Hermann3995"` → `"Hermann 3995"`).
- El resultado se cachea en **`localStorage`** del navegador, sin expiración (el teléfono de una farmacia no cambia).
- Clave del caché: nombre de la farmacia (`PlacesCache = Record<string, PlacesData>`).
- Si Places no encuentra la farmacia, `phone` queda `null`.

---

## Diseño UI

### Layout general

Pantalla dividida en dos secciones:
- **Sidebar** (izquierda, desktop): panel fijo con toda la información y controles
- **Content area** (derecha, desktop): mapa ocupando todo el espacio disponible

### Sidebar — contenido (de arriba hacia abajo)

1. **Header**: ícono + nombre de la app, toggle dark/light
2. **Selector de fecha**: `‹ Lunes 2 de marzo ›` — flechas para avanzar/retroceder un día. Rango: 7 días atrás hasta el máximo disponible en los datos del endpoint. No se implementa calendario, las flechas son suficientes. Cuando la fecha seleccionada **es hoy**, la acompaña una etiqueta no interactiva «Hoy»; cuando no lo es, aparece la acción «Ir a hoy» (estilo botón) para volver — etiqueta y atajo son elementos distintos para evitar leer «Hoy» junto a una fecha que no es la actual. Toda derivación de fechas de calendario se calcula en hora local, sin representaciones UTC. La fecha se sincroniza con la URL (`?fecha=YYYY-MM-DD`, `history.replaceState`) para deep-linking.
3. **Fila «Usar mi ubicación»**: pide geolocalización sin necesidad de seleccionar farmacia; al concederse se reemplaza por el indicador «Ordenadas por cercanía»
4. **Lista de farmacias**: ítems con nombre, dirección, chip de distancia (con ubicación concedida) e ícono de teléfono. Cada ítem es un `<div>` con `<button>` de selección y `<a href="tel:">` como hermanos (sin controles anidados). Con ubicación, la lista se ordena por distancia ascendente. Durante el mix nocturno se agrupa bajo encabezados de sección («Toda la noche · hasta las 09:00» / «Solo hasta las 23:00») usando el campo `shift` derivado del índice del payload original.
5. **Card de detalle**: debajo de la lista, muestra la farmacia seleccionada con nombre, dirección, teléfono y acciones de navegación

### Ubicación y rutas (flujo desacoplado)

- `onRequestLocation()` obtiene la ubicación y calcula distancias (haversine, `lib/distance.ts`) sin trazar rutas.
- La ruta solo se activa con «Cómo llegar» (`routeActive` explícito); seleccionar farmacia con ubicación ya concedida no dibuja ruta.
- Al activarse la ruta, `RoutesController` pide a Google Directions **ambos modos** (WALKING y DRIVING) y guarda los resultados en el contexto; alternar modo no emite requests. El selector segmentado muestra la duración de cada modo y el botón «Cancelar recorrido · X» la distancia de la ruta activa.
- «Cancelar recorrido» limpia solo la ruta: `userLocation`, distancias y orden por cercanía persisten.
- El re-ruteo por desplazamiento (>50 m vía `watchPosition`) actualiza ambos modos. Con recorrido activo, los **chips de distancia se actualizan en vivo** cuando el usuario se aleja >25 m del último origen de cálculo (`distanceOrigin`), pero el **orden de la lista queda congelado** al iniciar el recorrido (ref con el orden vigente) para evitar saltos de UI en movimiento.
- La ruta DRIVING se dibuja con `strokeOpacity: 0.7` para que los nombres de calles del mapa base sigan legibles a través de la línea (en mapas vectoriales la polilínea se renderiza por encima de las etiquetas).

### Snap a la ruta

Durante un recorrido activo, cada posición GPS se proyecta sobre la polilínea de la ruta (`lib/route-geometry.ts`, proyección equirectangular por segmento). Si el desvío perpendicular es <30 m, el marcador de usuario se renderiza en el punto proyectado (`displayLocation`); si es mayor, en la posición cruda (desvío real — el re-ruteo de 50 m se encarga). Sin recorrido activo no hay proyección. Se descartó Google Roads API: la proyección local es determinística, gratuita y sin red.

### Modo Navegación

Opt-in con recorrido activo («Iniciar navegación» en la tarjeta; trazar la ruta no navega automáticamente):

- **Cámara**: `NavigationCamera` usa `map.moveCamera({center, heading, zoom 17.5, tilt 45})` imperativo por fix (mapa no controlado, evita jitter de props controladas). El centro se adelanta 60 m en la dirección de avance para que el usuario quede en el tercio inferior.
- **Renderizado vectorial forzado**: heading/tilt solo funcionan en mapas vectoriales, y el Map ID del proyecto está configurado como raster en la consola de Google Cloud (sin `renderingType` explícito manda la config cloud y la rotación se ignora silenciosamente). El `<Map>` fuerza `renderingType: VECTOR`, con fallback automático a raster en dispositivos sin soporte WebGL.
- **Heading**: `coords.heading` del GPS con `speed > 1 m/s`; fallback a bearing entre posiciones snapeadas sucesivas (>3 m); se retiene el último rumbo válido al detenerse (evita brújula errática en semáforos).
- **Gestos**: el mapa habilita rotación y tilt manuales (`headingInteractionEnabled` / `tiltInteractionEnabled`, gesto de dos dedos en mobile). Durante el follow, `dragstart` y los cambios manuales de heading/tilt (detectados comparando contra la última cámara comandada, con tolerancia de 1°) suspenden el seguimiento y muestran el chip «Recentrar», que lo reanuda.
- **UI**: se oculta el bottom sheet/tarjeta (mobile) y el sidebar (desktop); un banner superior muestra destino, ETA y distancia del modo activo con botón de salida.
- **Salidas**: botón del banner, cancelar recorrido, o llegada al destino. Al salir, la cámara restaura norte y tilt 0.

### Llegada al destino

Con recorrido activo, distancia al destino <25 m en 2 fixes consecutivos (disparo único por recorrido) activa la secuencia de arribo: cámara centra el destino (zoom 18, norte), el pin celebra con ondas expansivas + bounce (CSS, `motion-safe:`), y un banner «Llegaste a {farmacia}» cierra el recorrido tras 4 s o al tocarlo, reutilizando la lógica de cancelación (preserva `userLocation`, distancias y selección).

### Proveedor de geolocalización y simulador (dev)

La app nunca accede a `navigator.geolocation` directamente: consume un proveedor (`lib/geolocation.ts`) con interfaz `{ isSupported, getCurrentPosition, watchPosition, clearWatch }`.

- `browserGeolocation`: delegado 1:1 al navegador (producción).
- `simulatedGeolocation`: activo solo con `?sim` en la URL **y** build de desarrollo (`import.meta.env.DEV`). Al activarse un recorrido, el contexto le alimenta el `overview_path` de la ruta y el provider emite fixes a 1 Hz avanzando a 30 km/h (DRIVING) o 5 km/h (WALKING), con `heading`/`speed` sintéticos coherentes. Panel flotante (`SimulationPanel.tsx`): play/pausa, velocidad ×1/×4 y desvío lateral de 45 m (supera el umbral de snap para probar posición cruda y re-ruteo).

Esto permite probar recorrido, re-ruteo, snap, modo navegación y llegada sin salir a la calle.

### Mapa

- Pins de ubicación por cada farmacia de turno
- La geolocalización usa `enableHighAccuracy: true` para preferir GPS sobre posicionamiento por red

### Diseño responsive (mobile)

El Sidebar se convierte en un **bottom sheet** con tres posiciones de snap:
- **Mínima** (~148 px): handle + header + selector de fecha
- **Media** (~45 dvh, posición inicial): mapa y lista conviven
- **Completa** (~85 dvh)

El arrastre se hace solo desde el handle (pointer events, `touch-action: none`) con snap a la posición más cercana al soltar; un tap en el handle alterna media ↔ completa. Con `prefers-reduced-motion` no hay animación. Con farmacia seleccionada, el sheet pasa al modo card compacto (sin snap).

El mapa permanece visible e interactuable detrás del bottom sheet en todo momento.

### Tema

Soporte dark/light con toggle en el header del sidebar. Dark mode implementado con clase `dark` en `<html>` y `@custom-variant dark` de Tailwind 4.

El estado `isDark` vive en `PharmacyAppContext` y lo consumen `Sidebar` y `Map`. El mapa usa `colorScheme='DARK'|'LIGHT'` de `@vis.gl/react-google-maps` para sincronizar su apariencia con el tema. Se usa `reuseMaps` para evitar recrear la instancia del mapa al cambiar `colorScheme`.

El tema también se propaga al navegador: `color-scheme` en `<html>` y `<meta name="theme-color">` se actualizan tanto en el script inline de `Layout.astro` (carga inicial) como en el toggle.

### Variables de entorno requeridas

- `PHARMACIES_ENDPOINT` — URL del endpoint externo (server-side)
- `PUBLIC_GOOGLE_MAPS_API_KEY` — API key de Google Maps Platform (Maps JS API + Places API + Directions API)
- `PUBLIC_GOOGLE_MAP_ID` — Map ID creado en Google Maps Platform → Map styles

---

---

## Flujo resumido

```
Usuario accede a la app
        │
        ▼
Astro Server: ¿hay datos en caché del día?
   ├── Sí → entrega datos cacheados al client island
   └── No → fetch al endpoint externo → cachea → entrega al client island
                 └── Falla → 503 + pantalla "no disponible" (sin island)
                                │
                                ▼
                    Client Island (React 19)
                        - Filtra por fecha seleccionada (local)
                        - Renderiza farmacias con teléfono
                        - Muestra mapa con pins (Google Maps API)
                        - Usa Geolocation API para ubicación del usuario
```
