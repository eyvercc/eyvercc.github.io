<div align="center">
  <img src="marca/logo/retrato.png" alt="Eyver Gomez" width="96">
  <h1>Eyver Gomez</h1>
  <p><strong>Personal portfolio of Eyver Gomez, design-driven software engineer.</strong></p>
  <p>A two-column index: the name and a pixel portrait on the left; the introduction, contact and work on the right. One static page in HTML, CSS and JavaScript.</p>

  <p>
    <img src="https://img.shields.io/badge/platform-Web-333?style=flat-square" alt="Platforms">
    <a href="LICENSE"><img src="https://img.shields.io/github/license/eyvercc/eyvercc.github.io?style=flat-square&color=333" alt="License: MIT"></a>
  </p>

  <p>
    <a href="https://eyver.top/">Website</a> ·
    <a href="#work">Work</a> ·
    <a href="https://eyver.top/certificates/">Certificates</a> ·
    <a href="https://eyver.top/contact/">Contact</a> ·
    <a href="#building-from-source">Building from source</a>
  </p>

  <p><sub>English · <a href="README-ES.md">Español</a> · <a href="README-ZH.md">中文</a></sub></p>
</div>

<p align="center">
  <img src=".github/banner-en.png" alt="Eyver Gomez" width="100%">
</p>

## What it is

The site is a single static page, with no build step or framework. Each project opens below its line in the index and has its own clean URL.

| Section | Route |
| :-- | :-- |
| Bisel | [`/p/bisel`](https://eyver.top/p/bisel/) |
| Hush | [`/p/hush`](https://eyver.top/p/hush/) |
| Copal | [`/p/copal`](https://eyver.top/p/copal/) |
| Jay | [`/p/jay`](https://eyver.top/p/jay/) |
| Avow | [`/p/avow`](https://eyver.top/p/avow/) |
| Monad | [`/p/monad`](https://eyver.top/p/monad/) |
| Profile | [`/about`](https://eyver.top/about/) |
| Archive | [`/certificates`](https://eyver.top/certificates/) |
| Contact | [`/contact`](https://eyver.top/contact/) |

## Table of contents

- [What it is](#what-it-is)
- [Work](#work)
- [Screenshots](#screenshots)
- [Design](#design)
- [Building from source](#building-from-source)
- [Notes](#notes)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)
- [Star History](#star-history)

## Work

- **[Bisel](https://github.com/eyvercc/bisel).** One line in the terminal gives GNOME on Arch, Ubuntu and Debian the look of macOS 27 Golden Gate: theme, Liquid Glass, dock, a notes app and a photo editor with local AI, with a copy of the old settings to go back.
- **[Hush](https://github.com/eyvercc/hush).** It can keep a secret: a password manager for Chrome that lives on the computer, with no account, server or subscription. [Website](https://eyver.top/hush/).
- **[Copal](https://github.com/eyvercc/copal).** Keep the original: a Chrome extension that saves the photos, GIFs and videos on any page in their best quality, one by one or the whole page in a ZIP. [Website](https://eyver.top/copal/).
- **[Jay](https://github.com/eyvercc/jay).** Every link under one wing: a Chrome extension that copies the links of all your tabs, opens many at once and saves extensions as ZIP or CRX. [Website](https://eyver.top/jay/).
- **[Avow](https://github.com/eyvercc/avow).** Say it as your own: a voice studio that works like a chat, clones your voice inside the browser and redoes only the line you change. [Website](https://avowpro.web.app/).
- **[Monad](https://monad.lat/).** Get your Sundays back: an app for strength and nutrition coaches to write each athlete's week, publish it and see every set come back with its effort and its video. The code is private.

## Screenshots

<p align="center">
  <img src="assets/screenshots/home.png" alt="The index, with the pixel portrait on the left" width="100%">
</p>

<p align="center">
  <img src="assets/screenshots/work.png" alt="The Bisel entry, open" width="100%">
</p>

## Design

Inter Medium at one size, black on white, a grey for secondary text and one blue accent, `#1F1FFF`, for links and the open entry. Two equal columns with a 12 px gutter, like a folded sheet.

## Building from source

Any static server works:

```sh
git clone https://github.com/eyvercc/eyvercc.github.io.git
cd eyvercc.github.io
python -m http.server 5500
```

## Notes

- There is no build step: `index.html` is the source and the result.
- After editing `index.html`, copy it to `404.html` and to every route folder, so each clean URL serves the same page.
- GitHub Pages publishes `main`.

## Contributing

Found a mistake or a broken link? [Open an issue](https://github.com/eyvercc/eyvercc.github.io/issues). How to do it is in [Contributing](CONTRIBUTING.md). To report a vulnerability, follow the [security policy](SECURITY.md): in private, never in an issue.

## License

Code under the [MIT license](LICENSE). The texts, the CV, the pictures and each project's brand are not included.

## Acknowledgements

- Music of the film: “Arena” by KV, CC BY 4.0.
- Music of the Copal film: [“Magnitude”](https://freemusicarchive.org/music/beat-mekanik/single/magnitude-1/) by Beat Mekanik, CC BY 4.0, edited and mixed.
- Music of the Monad film: [“Life is Good”](https://freemusicarchive.org/music/beat-mekanik/single/life-is-good/) by Beat Mekanik, CC BY 4.0, edited and mixed.
- Photo in the film: Rachel Michetti, CC0.

## Star History

<a href="https://www.star-history.com/?repos=eyvercc%2Feyvercc.github.io&type=date&legend=bottom-right">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=eyvercc/eyvercc.github.io&type=date&theme=dark&legend=bottom-right" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=eyvercc/eyvercc.github.io&type=date&legend=bottom-right" />
   <img alt="Star History" src="https://api.star-history.com/chart?repos=eyvercc/eyvercc.github.io&type=date&legend=bottom-right" />
 </picture>
</a>
