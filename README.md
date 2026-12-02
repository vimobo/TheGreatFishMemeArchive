# The great fish meme archive

Web con Firebase (Firestore + Authentication con Google).

- Ver los memes: cualquiera.
- Subir memes y guardar favoritos: hace falta iniciar sesión.
- Editar y borrar: solo tus memes (los que guardan tu id en el campo `uid`).
  Los memes antiguos no lo tienen; para recuperarlos, añade el campo `uid` en la consola de Firestore
  con tu **User UID** (aparece en Authentication → Users).

## 1. Configurar Firebase (proyecto `fishmemearchive`)

1. **Authentication → Sign-in method**: activa **Google**.
2. **Authentication → Settings → Authorized domains**: añade `TU_USUARIO.github.io`.
   Para probar en local, `localhost` tiene que estar en esa lista.
3. **Firestore Database → Rules**: pega el contenido de `firestore.rules` y publica.
   Ojo: sustituye a las reglas que tengas ahora.

## 2. Publicar en GitHub Pages

Esta carpeta tiene que ser la **raíz** del repositorio de GitHub (el workflow está en `.github/workflows/`).

1. Crea un repositorio en GitHub y sube el contenido de esta carpeta a la rama `main`.
2. **Settings → Secrets and variables → Actions → New repository secret**
   - Nombre: `FIREBASE_API_KEY`
   - Valor: la API key de tu proyecto de Firebase
3. **Settings → Pages → Source**: elige **GitHub Actions**.
4. **Actions → Desplegar en GitHub Pages → Run workflow**.

El enlace queda en `https://TU_USUARIO.github.io/NOMBRE_DEL_REPO/`.

## Probar en local

Copia `firebase-config.example.js` como `firebase-config.js`, pon tu API key y abre la carpeta
con un servidor local (por ejemplo la extensión Live Server de VS Code).
Abrir `index.html` con doble clic no funciona.

- Entra por `http://localhost:PUERTO`, no por `127.0.0.1` (Live Server abre esa por defecto):
  el login de Google solo funciona en los dominios autorizados.
- No pegues en `firebase-config.js` el código entero de la consola de Firebase. El archivo solo
  lleva `export const firebaseConfig = { ... };`

## Cargar los 1000 memes de ejemplo

Con el servidor local en marcha, abre `http://localhost:PUERTO/semilla/`, inicia sesión y pulsa
**Importar 1000 memes**. Quedan a tu nombre. Si lo repites, solo añade los que falten.

Esa página también añade a los memes tuyos que no los tengan dos campos que la web necesita para ordenar:
`creado` (fecha, para "mis memes", de más nuevo a más viejo) y `aleatorio` (un número al azar, para la
portada). **Un meme sin esos campos no aparece.** Vuelve a pulsar el botón si subiste memes antes de
estos cambios.

La portada sale en orden aleatorio: cada visita empieza por un punto distinto del orden y, al llegar al
final, da la vuelta, así que salen todos una sola vez. El orden entre memes vecinos es fijo; lo que cambia
en cada visita es por dónde se empieza.

## Lecturas de Firestore

La web carga los memes de 24 en 24 con scroll infinito: al bajar se piden los 24 siguientes, así que
cada visita gasta unas 25 lecturas más 24 por cada trozo que se baje, y no todas las de la colección.
El plan gratuito permite 50.000 al día. Si una carga falla, deja de pedir sola y aparece el botón
**Ver más** para reintentarlo.

- El filtro de favoritos pide solo los memes guardados, de 24 en 24.
- El filtro de "mis memes" pide primero los más nuevos y necesita un índice: la primera vez
  que lo uses, Firebase da un error en la consola del navegador (F12) con un enlace. Ábrelo y pulsa
  **Crear índice** (tarda un par de minutos). También se puede crear a mano en
  **Firestore → Índices → Compuestos**: colección `BookList`, campos `uid` (ascendente) y `creado` (descendente).

Las imágenes están enlazadas desde sus webs originales (alguna puede dejar de funcionar);
los autores y títulos son inventados. Esta página no se publica en GitHub Pages.

## Sobre la API key

El secret evita que la clave esté en el código del repositorio, pero **la web publicada sí la contiene**:
el navegador la necesita para conectar con Firebase y cualquiera puede verla. Es normal en Firebase.
Lo que protege los datos son las reglas de Firestore. Como extra, en Google Cloud Console
(**APIs y servicios → Credenciales**) puedes limitar la clave a tus dominios
(incluye `TU_USUARIO.github.io`, `fishmemearchive.firebaseapp.com` y `localhost`).

# TheGreatFishMemeArchive
