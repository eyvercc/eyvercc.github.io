<p align="center">
  <img src="./.github/banner-en.png" alt="Eyver Gomez" width="100%">
</p>

<p align="center">
  <b>Personal portfolio of Eyver Gomez, design-driven software engineer.</b><br>
  <i>A two-column index: the name and a pixel portrait on the left; the introduction, contact and work on the right. One static page in HTML, CSS and JavaScript.</i><br>
  <sub><a href="https://eyvercc.github.io/"><b>eyvercc.github.io</b></a></sub>
</p>

<p align="center"><sub>English · <a href="README-ES.md">Español</a> · <a href="README-ZH.md">中文</a></sub></p>

<p align="center">
  <img src="./assets/screenshots/home.png" alt="Eyver Gomez" width="900">
</p>

## What it is

The site is a single static page, with no build step or framework. Each project opens below its line in the index and has its own clean URL.

| Section | Route |
| :-- | :-- |
| macOS 27 | [`/p/macos27`](https://eyvercc.github.io/p/macos27/) |
| Hush | [`/p/hush`](https://eyvercc.github.io/p/hush/) |
| Copal | [`/p/copal`](https://eyvercc.github.io/p/copal/) |
| Profile | [`/about`](https://eyvercc.github.io/about/) |
| Archive | [`/certificates`](https://eyvercc.github.io/certificates/) |
| Contact | [`/contact`](https://eyvercc.github.io/contact/) |

## Work

**[macOS 27](https://github.com/eyvercc/macos27).** One line in the terminal gives GNOME on Arch, Ubuntu and Debian the look of macOS 27 Golden Gate: theme, Liquid Glass, dock, a notes app and a photo editor with local AI, with a copy of the old settings to go back.

<p align="center">
  <img src="./assets/screenshots/work.png" alt="macOS 27" width="900">
</p>

**[Hush](https://github.com/eyvercc/hush).** It can keep a secret: a password manager for Chrome that lives on the computer, with no account, server or subscription. [Website](https://eyvercc.github.io/hush/).

**[Copal](https://github.com/eyvercc/copal).** Keep the original: a Chrome extension that saves the photos, GIFs and videos on any page in their best quality, one by one or the whole page in a ZIP. [Website](https://eyvercc.github.io/copal/).

## Design

Inter Medium at one size, black on white, a grey for secondary text and one blue accent, `#1F1FFF`, for links and the open entry. Two equal columns with a 12 px gutter, like a folded sheet.

## Run it locally

```sh
git clone https://github.com/eyvercc/eyvercc.github.io.git
cd eyvercc.github.io
python -m http.server 5500
```

After editing `index.html`, copy it to `404.html` and to every route folder, so each clean URL serves the same page. GitHub Pages publishes `main`.

## Credits

Made by **eyvercc**. Music of the film: “Arena” by KV, CC BY 4.0. Photo in the film: Rachel Michetti, CC0.

## License

Code under the [MIT license](LICENSE). The texts, the CV, the pictures and each project's brand are not included.
