# CardioMonitor PH-12 v1.0 — Paquete PWA

Simulador educativo de cardiomonitor prehospitalario instalable como app (PWA), con modo offline.

## Contenido
- `index.html` — la aplicación completa (un solo archivo, sin dependencias)
- `manifest.webmanifest` — metadatos de instalación, iconos, capturas y atajos
- `sw.js` — service worker (caché offline, actualizaciones controladas)
- `offline.html` — página de respaldo si nunca se cargó la app
- `icons/` — iconos 192/512, maskable, apple-touch y favicon
- `screenshots/` — capturas para el diálogo de instalación
- `_headers` — cabeceras para Netlify / Cloudflare Pages

## Probar en local
```
cd cardiomonitor-pwa
python3 -m http.server 8080
```
Abre http://localhost:8080 en Chrome o Edge. `localhost` cuenta como origen seguro, así que el service worker y la instalación funcionan.

## Publicar (HTTPS obligatorio)
Sube la carpeta tal cual a cualquier alojamiento estático con HTTPS: GitHub Pages, Netlify, Cloudflare Pages, Vercel o Firebase Hosting.
Puede estar en la raíz del dominio o en una subcarpeta: todas las rutas son relativas.

## Instalar
- **Chrome / Edge (escritorio y Android):** botón "Instalar app" de la barra superior, o el icono de instalación de la barra de direcciones.
- **iPhone / iPad (Safari):** Compartir -> Añadir a pantalla de inicio. El botón "Instalar app" muestra los pasos.
- **Safari en macOS:** Archivo -> Añadir al Dock.

## Publicar una actualización
1. Edita `index.html`.
2. Cambia `VERSION` en `sw.js` (por ejemplo `1.0.1`).
3. Sube los archivos. Los usuarios verán el aviso "Hay una nueva versión disponible" y, al pulsar Actualizar, la app se recargará.

## Notas
- Funciona 100 % offline tras la primera visita. El historial de práctica y las preferencias se guardan en el dispositivo (localStorage).
- El reporte en PDF se genera en el navegador, sin enviar datos a ningún servidor.
- Los atajos (mantener pulsado el icono en Android) abren Casos, ECG de 12 derivaciones y Reto relámpago.
- Uso educativo: no sustituye la formación ni los protocolos clínicos.
