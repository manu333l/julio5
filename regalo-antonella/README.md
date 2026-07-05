# 💛 Regalo para Antonella

Página web de cumpleaños hecha a mano. Estructura simple para editar en VSCode y subir a GitHub.

```
regalo-antonella/
├── index.html      → contenido y estructura
├── css/style.css   → estilos y colores
├── js/script.js    → quiz, carta animada, música y easter egg
├── images/         → aquí van tus fotos reales
└── music/          → aquí va tu canción (cancion.mp3)
```

## 1. Personalízalo

Antes de mandárselo, edita estas partes (todas están marcadas con
comentarios `PERSONALIZA AQUÍ` en el código):

- **`index.html`**
  - Sección `#historia`: cambia las fechas `[fecha]` y los textos por sus recuerdos reales.
  - Sección `#galeria`: reemplaza los `<div class="photo-placeholder">` por
    `<img src="images/foto1.jpg" alt="..." />` una vez tengas tus fotos en `images/`.
  - Sección `#vales`: cambia el título y la letra chica de cada vale de amor por promesas reales tuyas.
  - Mensaje secreto: al final del archivo, cambia el texto dentro de `.secret-content`. Se activa haciendo **triple clic en la "A."** del menú de arriba.
  - Firma final: cambia `[Tu nombre]` por tu nombre, en el `<footer>`.
- **`js/script.js`**
  - Array `questions`: cambia las preguntas del reto si quieres algo más personal.
  - Array `cartaLineas`: aquí está el texto de la carta — personalízalo con tus propias palabras y recuerdos, y cambia la firma `— [Tu nombre] 💛`.

## 2. La canción de fondo

1. Crea una carpeta `music/` al lado de `index.html`.
2. Copia ahí tu archivo de audio y nómbralo exactamente `cancion.mp3`.
3. Listo — al hacer clic en "Abrir mi regalo 🎁" la canción empieza a sonar
   automáticamente. También hay un botón flotante (abajo a la derecha)
   para pausarla o reanudarla en cualquier momento.

> Nota: los navegadores bloquean el audio automático hasta que el usuario
> interactúa con la página — por eso el botón "Abrir mi regalo" cumple
> doble función: revela el contenido Y activa la música a la vez.

## 3. Verlo en tu navegador

Solo abre `index.html` haciendo doble clic, o en VSCode instala la
extensión **Live Server** y dale clic derecho → "Open with Live Server".

## 4. Subirlo a GitHub

Desde la terminal, dentro de la carpeta `regalo-antonella`:

```bash
git init
git add .
git commit -m "feat: regalo de cumpleaños para Antonella"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/regalo-antonella.git
git push -u origin main
```

(Crea antes el repositorio vacío en GitHub con el mismo nombre, sin
README ni .gitignore, para que el push no tenga conflictos).

## 5. Publicarlo como página web (opcional, gratis)

Si quieres que Antonella lo vea desde un link, activa **GitHub Pages**:

1. En tu repo de GitHub, ve a `Settings` → `Pages`.
2. En "Source", elige la rama `main` y la carpeta `/ (root)`.
3. Guarda. En un par de minutos tu página estará en:
   `https://TU-USUARIO.github.io/regalo-antonella/`

Comparte ese link con ella el domingo 🎉
