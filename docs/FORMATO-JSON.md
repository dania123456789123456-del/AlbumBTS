# Formato JSON · BTS PURPLE UNIVERSE

## Versionado y separación
Todos los archivos llevan `schemaVersion: 1` y `revision` (cadena). Una versión desconocida produce un error con Reintentar; añadir tipos de capa desconocidos no rompe las páginas. Los campos adicionales se conservan. Las migraciones futuras se añaden a `store.js` y `catalog.js`; la versión inicial es 1.
El progreso nunca se escribe en el catálogo. `stickerId` es permanente y no incluye posición de página. `copyId` identifica cada ejemplar. El inventario incluye todos los ejemplares; los pegados son reservados por el mapa `pasted` y no están disponibles para pegar otra vez. Al retirarlos se libera el ejemplar.

## album.json
Objeto raíz: `schemaVersion`, `revision`, `album`, `sections[]`, `members[]`, `pages[]`.
`album`: `title`, `subtitle`, `collectionName`, `edition` (textos), `pageAspect` (ancho/alto, defecto 0.75), `slotMark` (imagen opcional), `coverImage`, `welcomeMessage`, `completionMessage`, `homeUrl`, `minigamesUrl`, `musicUrl` (rutas relativas o HTTPS; enlaces vacíos ocultan botones).
`sections`: `sectionId` permanente, `title`, `subtitle`.
`members`: `memberId`, `stageName`, `fullName`, `image`, `biography`, `birthDate` (ISO), `activities[]`, `facts[]`, `projects[]`. Los textos vacíos no son información biográfica inventada. Para mostrarlos en una página, el editor crea capas de texto o imágenes.
`pages`: `pageId`, `sectionId`, `title`, `background` (`type`: color/image, `color`, `src` opcional), `requiresSectionId` opcional, `layers[]`.

### Contraportada editable
- `album.backCoverImage` (opcional): ruta relativa o URL https. Se muestra a hoja completa (`object-fit: cover`) con el marco dorado y las cuatro estrellas encima. Vacío o ausente: se conserva el diseño morado con marco y estrellas.
- `album.backCoverLayers` (opcional): lista de capas con el mismo formato que `layers` de una página (porcentajes, `r`, `opacity`, `z`), solo de tipo `image`, `text` y `audio`; los demás tipos se ignoran. Se dibujan sobre la imagen y debajo del marco. La contraportada no muestra ningún texto automático.
```json
"album":{"backCoverImage":"assets/portadas/contraportada.webp","backCoverLayers":[{"type":"image","src":"assets/decoraciones/firma.png","x":30,"y":70,"w":40,"h":12,"r":0,"opacity":1,"z":2},{"type":"text","text":"Con amor, ARMY","font":"Georgia","size":5,"color":"#fff","align":"center","x":10,"y":85,"w":80,"z":3}]}
```

### Lienzo
Coordenadas `x,y,w,h` en porcentaje de 0–100, no píxeles. `r` grados, `opacity` 0–1, `flipX` booleano, `z` orden ascendente. Ningún límite de capas. Sin capas se crea una distribución de respaldo con los primeros cromos de la categoría.
- `image`: `src,x,y,w,h,r,opacity,flipX,z`. Conserva transparencia y proporción dentro del marco.
- `slot`: `sticker,x,y,w,h,r,shape,radius,z,emptySrc`. `shape`: rect, round, circle, custom. La versión 1 representa custom con radio; no incluye una máscara SVG arbitraria.
- `puzzle`: `puzzleId,x,y,w,h,z`. Ajusta `w/h` a la proporción del puzzle para no deformar la foto.
- `text`: `text,font,size,color,align,x,y,w,r,z`. `size` es porcentaje del ancho de página; `font` es una familia CSS local/de respaldo; el editor puede convertir sus fuentes especiales a imágenes. `color` es color CSS válido.
- `audio`: `src,x,y,w,h,r,opacity,z,label,icon,shape,radius,loop,volume`. Crea un botón funcional de reproducción/pausa. `src` apunta al audio dentro del repositorio, por ejemplo `assets/audio/jin.mp3`; `icon` permite una imagen PNG/WebP con transparencia. `label` es opcional y aparece debajo. `loop` es booleano y `volume` va de 0 a 1. `shape:"rect"` usa `radius`; cualquier otro valor dibuja un botón circular. Debe existir `src`; una ruta vacía no dibuja el botón.

### Lista para tu editor: qué sí puedes hacer
- Crear, ordenar y renombrar páginas y secciones; elegir fondo de color o imagen y proporción general `pageAspect`.
- Poner capas de texto, imagen, casilla de cromo, puzzle o audio; cambiar sus coordenadas porcentuales, tamaño, rotación, opacidad y orden `z`.
- Cambiar textos, colores CSS, alineación y familias de fuente disponibles; usar imágenes PNG/WebP/JPG y conservar transparencias.
- Elegir qué cromo pertenece a cada casilla y qué puzzle pertenece a cada foto, usando los IDs del catálogo.
- Colocar uno o varios botones de audio en cualquier página, cada uno con su archivo, posición, tamaño, icono, etiqueta, repetición y volumen.
- Añadir tus canciones o voces en `assets/audio/` y subirlas al mismo repositorio. Formatos habituales: MP3, M4A/AAC, OGG y WAV; la compatibilidad final depende del navegador.
- Usar `coverImage` como imagen de portada y `musicUrl` como música de fondo opcional, controlada por el ajuste general de sonido.
- Cambiar `welcomeMessage`, `completionMessage`, títulos, subtítulos, datos de miembros y enlaces configurados.

### Comportamiento del audio
El primer toque reproduce y el siguiente pausa; al terminar, el botón vuelve a reproducir. Solo suena una capa de audio a la vez. La pista continúa al pasar de página hasta pausarla, iniciar otra o cerrar el álbum. «Cerrar álbum» vuelve a la portada y detiene el audio de página; no cierra la pestaña del navegador. Los navegadores exigen un toque del usuario: no uses reproducción automática. La música de fondo y el audio de página son controles independientes.

### Qué no hace esta versión del editor/visor
- No ejecuta HTML, JavaScript ni CSS arbitrario dentro de una capa; tampoco video, máscaras SVG `custom`, animaciones independientes por capa ni enlaces incrustados en texto.
- Las capas de `audio` se colocan en páginas interiores o en `backCoverLayers`, no en la portada. La portada muestra únicamente `coverImage` a hoja completa (recorte proporcional), marco dorado y cuatro estrellas de esquina; sin imagen usa morado simple. Los metadatos de título, subtítulo, colección y edición se conservan, pero no se dibujan encima.
- El detalle, Mi colección y la apertura de sobres usan un fondo degradado con luz, viñeta y destellos discretos, teñido según la rareza (normal lila, especial turquesa, raro azul, épico morado–rosa, legendario dorado); la apertura usa cielo estrellado con rayos que se intensifican con épico o legendario. Se pausa en pestañas ocultas y queda estático con movimiento reducido. No se configura por JSON.
- Los brillos de página siguen siendo decoración fija del visor. La portada no lleva barridos, reflejos ni inclinación; las luces ambientales están detrás del libro y se pueden desactivar en Configuración → Fondo animado (activado por defecto, también para respaldos anteriores). No se configuran por JSON.
- No hay edición visual dentro del álbum: el editor externo debe escribir los JSON y subir los archivos. El álbum solo los dibuja.
- No cambia reglas de inventario, copias, premios o sincronización al mover diseño. Los IDs de cromos y páginas deben permanecer estables.
- No garantiza audio sin internet: los archivos de audio no se precargan con el shell offline. Prueba formatos, peso y reproducción en tus dispositivos.
- Una fuente especial no se descarga por poner su nombre: usa fuentes instaladas/de respaldo o convierte el rotulado a imagen.

## cromos.json
`schemaVersion`, `revision`, `stickers[]`, `puzzles[]`.
Cromo: `stickerId`, `name`, `description`, `image`, `category`, `memberId`, `albumId`, `tourId`, `number`, `rarity` (normal, especial, raro, epico, legendario), `finish`, `available`.
Acabado es una etiqueta editable. El visor deduce los efectos de `finish` y `rarity`, sin campos adicionales:
- `holografico`: superficie arcoíris; `metalizado`: barrido plateado; `brillante`: reflejo diagonal suave.
- `limitada`, `aniversario`, `concierto`: borde dorado y destellos; `animado`: pulso de luz; `integrante`: borde morado con acento derivado de `memberId`.
- Rareza `normal`: sin efecto extra; `especial`: borde lavanda; `raro`: brillo plateado; `epico`: aura morado–rosa; `legendario`: aura dorada y partículas.
- Los efectos aparecen solo en cromos obtenidos en colección/detalle/apertura, y solo pegados en las casillas. Los no obtenidos mantienen rastro, número y rareza, usando el `emptySrc` de una casilla cuando exista.
- «Todos» incluye catálogo y cromos propios retirados del catálogo; «Me faltan» solo catálogo no obtenido. Los demás filtros muestran únicamente cromos propios correspondientes. «Pendientes» cuenta cromos del catálogo sin pegar; el porcentaje es de pegados.
- El detalle permite inclinación al dedo o mouse; el libro abierto y la portada no. No se puede escribir una animación arbitraria por JSON.
- Las animaciones decorativas se pausan fuera de pantalla y detrás de paneles, con un máximo de ocho superficies activas. Movimiento reducido mantiene efectos estáticos, navegación inmediata, sin vuelo, confeti ni inclinación.
- Una casilla obtenida y sin pegar conserva todo su rastro y número y muestra un contorno dorado/lila, sin etiqueta de texto; el toque pega directamente con la animación existente. No obtenidas y pegadas no llevan este contorno. Movimiento reducido lo mantiene estático.
- El fondo usa 36 luces pequeñas con movimiento de `transform` y `opacity`, sin desenfoque. Se pausa en pestañas ocultas, durante el giro y detrás de paneles; movimiento reducido deja cuatro estrellas fijas. La fluidez en teléfonos físicos requiere comprobación en esos dispositivos.
Pieza: también `puzzleId` y `pieceIndex` base cero.
Puzzle: `puzzleId`, `image`, `pieces` (4/6), `orientation` (horizontal/vertical), `aspect` (ancho/alto), `stickerIds[]` en orden por filas. Vertical: 2 columnas. Horizontal 6 piezas: 3 columnas; horizontal 4: 2. No espacios entre piezas pegadas. Sin foto se usa tarjeta de respaldo.

## sobres.json
`schemaVersion`, `revision`, `welcomePacks` mapa packId→cantidad, `types[]`: `packId`, `name`, `description`, `image`, `count:5`, `rewardWeight` para premios aleatorios, `probabilities` mapa rareza→peso. Se normalizan las probabilidades entre rarezas con cromos disponibles; las rarezas sin cromos no participan. Puede repetirse un diseño dentro del mismo sobre.

## tienda.json
`schemaVersion`, `revision`, `items[]`: `itemId`, `name`, `type` (pack/sticker), `price` entero no negativo, `stock` opcional (tope por colección local), `packId`, `quantity` para pack o `stickerId` para sticker. Sin pantalla de tienda. Stock global solo lo controla el servidor.

## recompensas.json
`schemaVersion`, `revision`, `rules[]`: `rewardId`, `gameId`, `minSeconds` opcional, `packId` (incluye random), `quantity`, `coins`, `dailyLimit`. En modo local el juego reclama un premio con clave de idempotencia; no hay protección contra un usuario que modifique su navegador. Al conectar Apps Script se exige aprobación del servidor. El tiempo se acumula por `reportPlayTime` y se reclama con `claimReward`.

## Cómo agregar una página, un cromo y una foto en piezas
1. Añade este cromo a `stickers`; nunca cambies su identificador al moverlo:
```json
{"stickerId":"BTS-JIN-900","name":"Mi recuerdo de Jin","description":"Texto propio","image":"assets/cromos/jin-900.webp","category":"integrantes","memberId":"jin","albumId":"","tourId":"","number":900,"rarity":"especial","finish":"holografico","available":true}
```
2. Añade la página a `pages`:
```json
{"pageId":"jin-nueva","sectionId":"integrantes","title":"Jin","background":{"type":"color","color":"#f7f0f9"},"layers":[{"type":"image","src":"assets/decoraciones/titulo-jin.png","x":8,"y":5,"w":60,"h":12,"r":-3,"opacity":1,"flipX":false,"z":2},{"type":"slot","sticker":"BTS-JIN-900","x":20,"y":30,"w":60,"h":55,"r":2,"shape":"round","radius":3,"z":10}]}
```
3. Una foto necesita sus cromos independientes. Usa cuatro entradas como:
```json
{"stickerId":"FOTO-NUEVA-1","name":"Foto · pieza 1","description":"","image":"","category":"momentos","memberId":"","number":901,"rarity":"normal","finish":"brillante","available":true,"puzzleId":"FOTO-NUEVA","pieceIndex":0}
```
Repite con IDs `FOTO-NUEVA-2` a `FOTO-NUEVA-4`, números 902–904 e índices 1–3. Añade a `puzzles`:
```json
{"puzzleId":"FOTO-NUEVA","image":"assets/fotos/recuerdo.webp","pieces":4,"orientation":"horizontal","aspect":1.5,"stickerIds":["FOTO-NUEVA-1","FOTO-NUEVA-2","FOTO-NUEVA-3","FOTO-NUEVA-4"]}
```
Y a las capas de una página 3:4:
```json
{"type":"puzzle","puzzleId":"FOTO-NUEVA","x":10,"y":35,"w":80,"h":40,"z":10}
```
4. Sube las imágenes dentro de `assets/`, incrementa `revision` y conserva las claves. Una ruta rota usa el respaldo sin borrar el inventario.

### Ejemplo de botón de audio editable
Coloca este objeto dentro de `layers` en la página del integrante y sube el archivo indicado:
```json
{"type":"audio","src":"assets/audio/jin.mp3","icon":"assets/decoraciones/play-jin.png","label":"Escuchar a Jin","x":64,"y":12,"w":20,"h":15,"r":0,"opacity":1,"z":30,"shape":"circle","loop":false,"volume":0.8}
```
En una página 3:4, un botón con `w:20,h:15` queda cuadrado. Ajusta `x,y` para que el botón y su etiqueta no salgan de la página. Si no quieres etiqueta ni icono personalizado, omite `label` e `icon`: se muestra el símbolo de reproducción.

## Progreso y API
JSON de respaldo: `schemaVersion`, `userId`, `version`, `updatedAt`, `lastSync`, `inventory[]` (copyId, stickerId, acquiredAt, source, snapshot), `pasted` mapa stickerId→copyId, `packs`, `coins`, `completedPages`, `completedPuzzles` (fechas), `achievements`, `history`, `preferences`, `idempotency`, `playTime`, `rewardClaims`, `purchases`, `pendingOperations`.
Importar valida tipos básicos, ejemplares únicos, propiedad de pegados y fecha; rechaza respaldos antiguos cuando ya existen ejemplares. Guarda un respaldo antes de cambiar de origen/dominio: IndexedDB es por origen. Sin Web Locks el respaldo localStorage no garantiza escrituras simultáneas entre pestañas.

```js
import { BTSAlbum } from '../js/bts-api.js';
await BTSAlbum.addPacks(1,'clasico',{source:'memoria',idempotencyKey:'partida-123-premio'});
await BTSAlbum.addCoins(25,{source:'memoria',idempotencyKey:'partida-123-monedas'});
const unsubscribe=BTSAlbum.on('change',async()=>console.log(await BTSAlbum.getAlbumProgress()));
```
Todas las operaciones son asíncronas excepto `on`. La misma API está en `window.BTSAlbum`. Métodos: getInventory, getAlbumProgress, getAvailableStickers, getStickerStatus, addSticker, addPacks, openPack, getWallet, addCoins, spendCoins, getShop, buy, claimReward, reportPlayTime, getUserProfile, getRoomData, createTrade, acceptTrade, rejectTrade, syncProgress. Complementarios: paste, remove, preferences, exportProgress, importProgress, roomAction, login.

## Diferencias explícitas respecto al documento
Se añade `stickerIds` al puzzle y `pieceIndex` a sus cromos para una asociación inequívoca. `size` de texto se define como porcentaje del ancho. `album` es un objeto de metadatos dentro de album.json. El inventario conserva los pegados, pero getAvailableStickers los excluye: no se destruyen ejemplares al pegar. `stock` local es por colección, no global. slotMark/emptySrc permiten reemplazar la estrella de respaldo. musicUrl permite música de fondo opcional con el mismo control de sonido; las capas audio reproducen archivos propios por página. El sonido de papel es sintético y no se incluye música ni voz. No hay backend real ni sincronización offline de operaciones confirmada.
