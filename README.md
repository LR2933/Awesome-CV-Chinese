本仓库使用ai对Awesome CV进行了汉化，无其他任何改动
<h1 align="center">
  <a href="https://github.com/posquit0/Awesome-CV" title="AwesomeCV 文档">
    <img alt="AwesomeCV" src="https://github.com/posquit0/Awesome-CV/raw/master/icon.png" width="200px" height="200px" />
  </a>
  <br />
  Awesome CV
</h1>

<p align="center">
  为您的出色求职打造的 LaTeX 模板
</p>

<div align="center">
  <a href="https://www.paypal.me/posquit0">
    <img alt="捐赠" src="https://img.shields.io/badge/Donate-PayPal-blue.svg" />
  </a>
  <a href="https://github.com/posquit0/Awesome-CV/actions/workflows/main.yml">
    <img alt="GitHub Actions" src="https://github.com/posquit0/Awesome-CV/actions/workflows/main.yml/badge.svg" />
  </a>
  <a href="https://raw.githubusercontent.com/posquit0/Awesome-CV/master/examples/resume.pdf">
    <img alt="示例简历" src="https://img.shields.io/badge/resume-pdf-green.svg" />
  </a>
  <a href="https://raw.githubusercontent.com/posquit0/Awesome-CV/master/examples/cv.pdf">
    <img alt="示例 CV" src="https://img.shields.io/badge/cv-pdf-green.svg" />
  </a>
  <a href="https://raw.githubusercontent.com/posquit0/Awesome-CV/master/examples/coverletter.pdf">
    <img alt="示例求职信" src="https://img.shields.io/badge/coverletter-pdf-green.svg" />
  </a>
</div>

<br />

## 什么是 Awesome CV？

**Awesome CV** 是一个用于 **CV（个人简历）**、**Résumé（简历）** 或 **求职信（Cover Letter）** 的 LaTeX 模板，灵感来源于 [Fancy CV](https://www.sharelatex.com/templates/cv-or-resume/fancy-cv)。它易于自定义，尤其因为它采用了简洁、语义化的标记语言编写。


## 捐赠

请帮助这个项目继续发展！欢迎捐赠，所有捐款将用于本项目的进一步开发。

    PayPal: paypal.me/posquit0

*感谢您的支持！*

## 预览

#### 简历

您可以查看 [PDF](https://raw.githubusercontent.com/posquit0/Awesome-CV/master/examples/resume.pdf)

| 第 1 页 | 第 2 页 |
|:---:|:---:|
| [![简历](https://raw.githubusercontent.com/posquit0/Awesome-CV/master/examples/resume-0.png)](https://raw.githubusercontent.com/posquit0/Awesome-CV/master/examples/resume.pdf)  | [![简历](https://raw.githubusercontent.com/posquit0/Awesome-CV/master/examples/resume-1.png)](https://raw.githubusercontent.com/posquit0/Awesome-CV/master/examples/resume.pdf) |

#### 求职信

您可以查看 [PDF](https://raw.githubusercontent.com/posquit0/Awesome-CV/master/examples/coverletter.pdf)

| 无章节 | 有章节 |
|:---:|:---:|
| [![求职信（传统）](https://raw.githubusercontent.com/posquit0/Awesome-CV/master/examples/coverletter-0.png)](https://raw.githubusercontent.com/posquit0/Awesome-CV/master/examples/coverletter.pdf)  | [![求职信（Awesome）](https://raw.githubusercontent.com/posquit0/Awesome-CV/master/examples/coverletter-1.png)](https://raw.githubusercontent.com/posquit0/Awesome-CV/master/examples/coverletter.pdf) |


## 快速开始

* [**在 OverLeaf.com 上编辑简历**](https://www.overleaf.com/latex/templates/awesome-cv/tvmzpvdjfqxp)
* [**在 OverLeaf.com 上编辑求职信**](https://www.overleaf.com/latex/templates/awesome-cv-cover-letter/pfzzjspkthbk)

**_注意：以上服务不保证使用 Awesome CV 的最新源代码_**


## 如何使用

#### 环境要求

需要完整的 TeX 发行版。[适用于不同操作系统（Windows、Mac、\*nix）的各种发行版均可获取](http://tex.stackexchange.com/q/55437)，但推荐使用 TeX Live。
您可以[从上游安装 TeX](https://tex.stackexchange.com/q/1092)（推荐；最新版本），或者如果您确实想那样做，也可以使用 `sudo apt-get install texlive-full`。（它通常比上游落后几年。）

如果您不想在系统上安装依赖项，也可以通过 [Docker](https://docker.com) 来使用。

#### 使用方法

在命令行中运行：

```bash
xelatex {您的简历}.tex
```

或使用 Docker：

```bash
docker run --rm --user $(id -u):$(id -g) -i -w "/doc" -v "$PWD":/doc texlive/texlive:latest make
```

无论哪种方式，都应生成 ``{您的简历}.pdf``


## 致谢

[**LaTeX**](https://www.latex-project.org) 是一款出色的排版程序，如今被许多人广泛使用，尤其是学术界数学和计算机科学领域的人士。

[**FontAwesome6 LaTeX 包**](https://github.com/braniii/fontawesome) 是一个提供 [Font Awesome 6](https://fontawesome.com/v6/icons) 图标集访问的 LaTeX 包。

[**Roboto**](https://github.com/google/roboto) 是 Android 和 ChromeOS 的默认字体，也是 Google 视觉语言 Material Design 的推荐字体。

[**Source Sans Pro**](https://github.com/adobe-fonts/source-sans-pro) 是一套 OpenType 字体，专为用户界面（UI）环境设计。


## 联系方式

您可以自由使用我的 `.tex` 文件来创建您自己的简历。但未经我的许可，请勿将我的简历用于其他用途！

如有任何疑问，欢迎在 [`#posquit0` on Freenode](irc://irc.freenode.net/posquit0) 上联系我。点击[此处](https://kiwiirc.com/client/irc.freenode.net/posquit0)连接。

祝您好运！


## 维护者
- [posquit0](https://github.com/posquit0)
- [OJFord](https://github.com/OJFord)


## 另请参阅

* [Awesome Identity](https://github.com/posquit0/hugo-awesome-identity) - 一个用于自我介绍的 Hugo 单页主题。
