# SoundSculpt Studios — PWA para Vercel

App de canciones personalizadas en un solo `index.html` (React inline),
convertida a PWA instalable con la misma receta del Pac-Man.

## Limpieza hecha
- Fuera el `@import` de Google Fonts: la tipografía cae a `system-ui` y la app
  ya no carga nada externo para arrancar (funciona sin conexión).
- Fuera un script inyectado que forzaba `target=_blank` en enlaces externos
  (el botón de WhatsApp ya lo trae en el código de la app).
- El registro del Service Worker pasó del final del body (`./sw.js`) al
  `<head>` como `/sw.js` con scope `/`. El botón "Instalar app" se conserva.
- Manifest e iconos pasaron de rutas relativas (`manifest.json`, `icons/…`)
  a raíz: `/manifest.json`, `/icon-192.png`, `/icon-512.png`.

Se conserva a propósito (es contenido de la app, no scripts ajenos):
las 5 muestras MP3 en `files.catbox.moe` y el enlace `wa.me/5217228968645`.
Esos dos sí necesitan internet; la app en sí abre sin conexión.

## Archivos (todos en la raíz del proyecto)
- `index.html` — app + manifest y registro de `sw.js` en `<head>`
- `manifest.json` — `start_url: "/"`, `scope: "/"`, `display: "standalone"`, iconos `any` y `any maskable`
- `icon-192.png` / `icon-512.png` — barras de sonido sobre `#1E1B2E`, arte en la zona segura maskable
- `sw.js` — precachea `/`, `index.html`, manifest, iconos y `debug.html`
- `vercel.json` — `Content-Type` correcto, `Service-Worker-Allowed: /`, `sw.js` sin caché
- `debug.html` — abre `/debug.html` en Vercel y verifica manifest, iconos, SW y HTTPS

## Desplegar en Vercel
1. Sube el contenido de esta carpeta como un proyecto nuevo (o `vercel --prod`).
2. Abre la URL, luego `/debug.html`: todo debe salir PASS.
3. En Chrome/Android saldrá el botón "Instalar app" de la propia página, o
   menú ⋮ → "Instalar app". En iOS Safari: Compartir → "Añadir a pantalla de inicio".
4. Si cambias la app, sube la versión en `sw.js` (`CACHE = 'soundsculpt-v2'`)
   para que se actualice la caché.

Nota: el Service Worker solo funciona por HTTPS (Vercel ya lo da) o en `localhost`.
