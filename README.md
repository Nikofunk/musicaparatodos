# creator.musicaparatodos.app (dirección anterior)

Riser se mudó a https://riser.musicaparatodos.app (repositorio privado `riser`, publicado en Cloudflare).

Esta dirección solo redirige, conservando ruta, parámetros y `#cam=…` de los QR viejos (`/c/CÓDIGO`, `/cam/`).
Se quedan aquí, sin redirigir, `.well-known/assetlinks.json` y `app/creator-camara.apk`, para que la app Android ya instalada siga verificando y abriendo los enlaces de creator.

Para deshacer: `git revert` del commit «Redirigir creator a riser».
