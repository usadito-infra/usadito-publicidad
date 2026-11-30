# usadito-publicidad

Respaldo de la publicidad de charby-player, servida por GitHub Pages.
La fuente principal es `https://usadito.com.ar/publicidad/charby-player/anuncios.json`.

`anuncios.json` está firmado (`anuncios.json.sig`, RSA-3072 PKCS#1 v1.5 + SHA-256) y cada imagen tiene su
SHA-256 dentro de lo firmado. El programa descarta cualquier archivo que no verifique, así que modificar
este repo no alcanza para cambiar la publicidad. No editar a mano: lo genera y sube `armar.mjs` + `subir.sh`.
