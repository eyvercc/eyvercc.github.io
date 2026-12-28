<p align="center">
  <img src="./.github/banner-es.png" alt="Eyver Gomez" width="100%">
</p>

<p align="center">
  <b>Portafolio personal de Eyver Gomez, ingeniero de software centrado en el diseño.</b><br>
  <i>Un índice en dos columnas: a la izquierda el nombre y un retrato pixelado; a la derecha la presentación, el contacto y los trabajos. Una página estática en HTML, CSS y JavaScript.</i><br>
  <sub><a href="https://eyvercc.github.io/"><b>eyvercc.github.io</b></a></sub>
</p>

<p align="center"><sub><a href="README.md">English</a> · Español · <a href="README-ZH.md">中文</a></sub></p>

<p align="center">
  <img src="./assets/screenshots/home.png" alt="Eyver Gomez" width="900">
</p>

## Qué es

El sitio es una sola página estática, sin compilación ni framework. Cada proyecto se abre debajo de su línea del índice y tiene su propia URL limpia.

| Sección | Ruta |
| :-- | :-- |
| macOS 27 | [`/p/macos27`](https://eyvercc.github.io/p/macos27/) |
| Hush | [`/p/hush`](https://eyvercc.github.io/p/hush/) |
| Copal | [`/p/copal`](https://eyvercc.github.io/p/copal/) |
| Perfil | [`/about`](https://eyvercc.github.io/about/) |
| Archivo | [`/certificates`](https://eyvercc.github.io/certificates/) |
| Contacto | [`/contact`](https://eyvercc.github.io/contact/) |

## Trabajos

**[macOS 27](https://github.com/eyvercc/macos27).** Una línea en la terminal da a GNOME en Arch, Ubuntu y Debian el aspecto de macOS 27 Golden Gate: tema, Liquid Glass, dock, una aplicación de notas y un editor de fotos con IA local, con una copia de los ajustes anteriores para volver atrás.

<p align="center">
  <img src="./assets/screenshots/work.png" alt="macOS 27" width="900">
</p>

**[Hush](https://github.com/eyvercc/hush).** Sabe guardar un secreto: un gestor de contraseñas para Chrome que vive en el computador, sin cuenta, servidor ni suscripción. [Web](https://eyvercc.github.io/hush/es/).

**[Copal](https://github.com/eyvercc/copal).** Quédate con el original: una extensión de Chrome que guarda las fotos, los GIF y los vídeos de cualquier página en su mejor calidad, de uno en uno o la página entera en un ZIP. [Web](https://eyvercc.github.io/copal/).

## Diseño

Inter Medium en un solo tamaño, negro sobre blanco, un gris para el texto secundario y un acento azul, `#1F1FFF`, para los enlaces y la entrada abierta. Dos columnas iguales con 12 px de separación, como un pliego.

## Ejecutarlo en local

```sh
git clone https://github.com/eyvercc/eyvercc.github.io.git
cd eyvercc.github.io
python -m http.server 5500
```

Después de editar `index.html`, cópialo a `404.html` y a cada carpeta de ruta, para que todas las URL limpias sirvan la misma página. GitHub Pages publica `main`.

## Créditos

Hecho por **eyvercc**. Música del video: «Arena», de KV, CC BY 4.0. Foto del video: Rachel Michetti, CC0.

## Licencia

Código con [licencia MIT](LICENSE). Los textos, el CV, las imágenes y la marca de cada proyecto no están incluidos.
