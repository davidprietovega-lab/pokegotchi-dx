# PokéGotchi DX (v1.7.0) — Paquete PWA listo para alojar

Este archivo ZIP contiene los archivos base listos para subir a un alojamiento estático HTTPS gratuito (como **GitHub Pages**, **Netlify** o **Vercel**) y abrirlo desde **Google Chrome en Android** para instalarlo como aplicación:

- `index.html`: Aplicación completa con Auto-Batalla / Manual, auto-recuperación, Combate Dúo, Auto-Captura, estadísticas (`PS`, `ATK`, `DEF`, `SPATK`, `SPDEF`, `SPD`), naturalezas, habilidades y detección de actualizaciones.
- `manifest.json`: Manifiesto PWA configurado para instalación en Android (`standalone`).
- `sw.js`: Service Worker con caché versionado y soporte para **ACTUALIZAR AHORA**.

## Pasos rápidos en Android
1. Sube `index.html`, `manifest.json` y `sw.js` a tu hosting HTTPS.
2. Abre la URL `https://...` en **Chrome para Android**.
3. Pulsa **📲 INSTALAR** o abre el menú **⋮ → Instalar aplicación**.
