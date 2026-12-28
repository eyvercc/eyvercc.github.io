<p align="center">
  <img src="./.github/banner-zh.png" alt="Eyver Gomez" width="100%">
</p>

<p align="center">
  <b>Eyver Gomez 的个人作品集，一位注重设计的软件工程师。</b><br>
  <i>两栏索引：左侧是姓名和像素肖像，右侧是介绍、联系方式和作品。一个由 HTML、CSS 和 JavaScript 构成的静态页面。</i><br>
  <sub><a href="https://eyvercc.github.io/"><b>eyvercc.github.io</b></a></sub>
</p>

<p align="center"><sub><a href="README.md">English</a> · <a href="README-ES.md">Español</a> · 中文</sub></p>

<p align="center">
  <img src="./assets/screenshots/home.png" alt="Eyver Gomez" width="900">
</p>

## 简介

网站只有一个静态页面，无需构建，也不使用框架。每个项目在索引中展开，并有自己的简洁网址。

| 栏目 | 路径 |
| :-- | :-- |
| macOS 27 | [`/p/macos27`](https://eyvercc.github.io/p/macos27/) |
| Hush | [`/p/hush`](https://eyvercc.github.io/p/hush/) |
| Copal | [`/p/copal`](https://eyvercc.github.io/p/copal/) |
| 个人 | [`/about`](https://eyvercc.github.io/about/) |
| 档案 | [`/certificates`](https://eyvercc.github.io/certificates/) |
| 联系 | [`/contact`](https://eyvercc.github.io/contact/) |

## 作品

**[macOS 27](https://github.com/eyvercc/macos27).** 在终端输入一行命令，让 Arch、Ubuntu 和 Debian 上的 GNOME 拥有 macOS 27 Golden Gate 外观：主题、Liquid Glass、程序坞、笔记应用和本地 AI 照片编辑器，并备份原有设置以便恢复。

<p align="center">
  <img src="./assets/screenshots/work.png" alt="macOS 27" width="900">
</p>

**[Hush](https://github.com/eyvercc/hush).** 守得住你的秘密：住在你电脑里的 Chrome 密码管理器，没有账户、服务器和订阅。[网站](https://eyvercc.github.io/hush/)。

**[Copal](https://github.com/eyvercc/copal).** 留住原图：以最佳质量保存任意网页上的照片、GIF 和视频的 Chrome 扩展，可逐个保存，也可将整页打包为 ZIP。[网站](https://eyvercc.github.io/copal/)。

## 设计

单一字号的 Inter Medium，白底黑字，灰色用于次要文字，蓝色 `#1F1FFF` 用于链接和展开的条目。两栏等宽，间距 12 像素。

## 本地运行

```sh
git clone https://github.com/eyvercc/eyvercc.github.io.git
cd eyvercc.github.io
python -m http.server 5500
```

修改 `index.html` 后，请复制到 `404.html` 和各路径文件夹，使所有网址显示同一页面。GitHub Pages 发布 `main` 分支。

## 致谢

由 **eyvercc** 制作。影片音乐：KV 的 “Arena”，CC BY 4.0。影片照片：Rachel Michetti，CC0。

## 许可证

代码采用 [MIT 许可证](LICENSE)。文字、简历、图片和各项目的品牌不包括在内。
