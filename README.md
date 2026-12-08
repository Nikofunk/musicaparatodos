# Creator · Música para Todos

Editor web para crear videos verticales (9:16) y horizontales (16:9) para músicos: importa tablaturas Guitar Pro, partituras, acordes y video, y todo avanza sincronizado.

Sitio: https://creator.musicaparatodos.app

- `index.html`: la app completa en un solo archivo (versión v101). Funciona sin servidor; solo la función «Celular» (usar la cámara del celular por QR) se conecta a servidores públicos de enlace (0.peerjs.com y los brókeres MQTT broker.emqx.io / broker.hivemq.com) para presentar los dos equipos.
- `CNAME`: dominio propio para GitHub Pages.

Para publicar una versión nueva, reemplaza `index.html` por el nuevo `riff_studio_vNN.html` y sube el cambio.
