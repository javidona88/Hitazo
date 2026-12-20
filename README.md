# Hitazo

Juego musical tipo Hitster para jugar con familia y amigos desde un solo móvil. Suena una canción en Spotify durante 30 segundos y cada jugador la coloca en su línea del tiempo por años.

- Web: https://hitazo.javidona.dev
- Todo el juego está en `public/index.html` (canciones, lógica y conexión con Spotify).
- `public/manifest.webmanifest`, `public/sw.js` e iconos: para instalarlo como app (PWA).
- Se despliega como Worker de Cloudflare con archivos estáticos (`wrangler.jsonc`). Cada push a `main` lo publica.
