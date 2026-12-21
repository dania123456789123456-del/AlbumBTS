# Emotes incluidos

Cada archivo `.glb` contiene el personaje completo con una sola animación. Los ocho incluidos son ejemplos originales generados con `scripts/create-models.mjs`; sustitúyelos por tus propios archivos conservando el nombre, o añade nuevos y decláralos en `emotes.json`.

## Campos de `emotes.json`

- `id`: identificador único (letras, números, `-` y `_`).
- `nombre`: texto que se muestra debajo del icono, por ejemplo `"DISCO"`.
- `archivo`: modelo animado, por ejemplo `"disco.glb"`. También se acepta `"/emotes/disco.glb"` o `"emotes/disco.glb"`; siempre se busca dentro de esta carpeta.
- `icono`: un emoji (`"🕺"`) o la ruta de una imagen o silueta PNG, SVG, WebP o JPG, por ejemplo `"/emotes/iconos/disco.png"` (archivo `emotes/iconos/disco.png`).
- `emoji` (opcional): emoji de respaldo cuando `icono` es una imagen. Se muestra si la imagen no existe o no carga; sin este campo el respaldo es ✨.

Ejemplo:

```json
{ "id": "disco", "nombre": "DISCO", "archivo": "/emotes/disco.glb", "icono": "/emotes/iconos/disco.png", "emoji": "🕺" }
```
