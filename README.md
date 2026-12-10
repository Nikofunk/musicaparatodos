# Creator · Música para Todos

Editor web para crear videos verticales (9:16) y horizontales (16:9) para músicos: importa tablaturas Guitar Pro, partituras, acordes y video, y todo avanza sincronizado.

Sitio: https://creator.musicaparatodos.app

- `index.html`: la app completa en un solo archivo (versión v106). Funciona sin servidor; solo la función «Celular» (usar la cámara del celular por QR) se conecta a servidores públicos de enlace (0.peerjs.com y los brókeres MQTT broker.emqx.io / broker.hivemq.com) para presentar los dos equipos.
- `CNAME`: dominio propio para GitHub Pages.

Para publicar una versión nueva, reemplaza `index.html` por el nuevo `riff_studio_vNN.html` y sube el cambio.
- `cam/index.html`: destino del QR. Con la app Android «Creator Cámara» instalada, Android abre la app; Android sin la app va a `cam/instalar.html` (pasos para instalarla) y el iPhone a la página del celular en modo «enviar videos de la galería».
- `cam/instalar.html`: cómo descargar e instalar la app (incluye «Instalar apps desconocidas») y botón «Abrir la app».
- `app/creator-camara.apk`: la app Android «Creator Cámara» 1.1 (cámara nativa; la persona pulsa Grabar en la app).
- `.well-known/assetlinks.json`: verifica que la app puede abrir los enlaces `/cam/` del sitio.
