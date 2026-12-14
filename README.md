# Desafío de los 100

Juego de preguntas sobre los textos del curso: hasta 100 preguntas al azar de un banco de 413 (a elección: todos los textos, uno solo o varios), 3 vidas, comodines 50/50 y ranking con los 10 mejores puntajes.

## Archivos

- `index.html`: el juego (HTML, CSS y JavaScript, sin instalación).
- `preguntas.js`: el banco de preguntas. Para agregar una, copiá un bloque `{ "t", "q", "o", "a" }` (`a` es la posición de la correcta, de 0 a 3).
- `firebase-config.js`: la configuración de tu proyecto de Firebase (ranking compartido).
- `firestore.rules`: reglas de seguridad para Firestore.

## 1. Crear el ranking en Firebase (5 minutos)

1. Entrá a https://console.firebase.google.com y creá un proyecto (podés desactivar Google Analytics).
2. En el menú **Compilación > Firestore Database**, tocá **Crear base de datos**. Elegí una ubicación y empezá en **modo de producción**.
3. En la pestaña **Reglas** de Firestore, pegá el contenido de `firestore.rules` y tocá **Publicar**.
4. En **Configuración del proyecto (engranaje) > Tus apps**, tocá el ícono web `</>`, registrá la app (sin Firebase Hosting) y copiá el objeto `firebaseConfig`.
5. Pegá esos valores en `firebase-config.js`, reemplazando los `PEGAR_...`.

Mientras `firebase-config.js` tenga los `PEGAR_...`, el juego funciona igual y guarda el ranking solo en el navegador de cada jugador.

## 2. Publicar en GitHub Pages

1. Creá un repositorio en GitHub y subí todos estos archivos a la raíz (`index.html`, `preguntas.js`, `firebase-config.js`, `firestore.rules`, `.nojekyll`, `README.md`).
2. En el repositorio, andá a **Settings > Pages**. En **Build and deployment**, elegí **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guardá.
3. A los pocos minutos el juego queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## 3. Probarlo en tu computadora

Abrí una terminal en esta carpeta y ejecutá `python3 -m http.server 8000`; después entrá a http://localhost:8000.

## Notas sobre el ranking

- Cualquiera que abra el juego puede guardar un puntaje. Las reglas solo aceptan nombres de hasta 20 letras y puntajes entre 0 y 11000, y no permiten editar ni borrar desde la web. Los puntajes se borran desde la consola de Firebase.
- Firebase pide un índice solo si ordenás por más de un campo; acá se ordena por `score`, así que no hace falta crear ninguno.
- El plan gratuito de Firebase (Spark) alcanza de sobra para un curso.


## Si ya tenías la versión anterior publicada

Reemplazá `index.html`, `preguntas.js` y `firestore.rules`. En Firebase, andá a Firestore Database > Reglas, pegá el contenido nuevo de `firestore.rules` y tocá Publicar: sin ese paso el ranking no va a guardar los puntajes, porque ahora cada puntaje incluye los textos elegidos y la cantidad de preguntas.
