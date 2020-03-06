<h1>🍌 First things first</h1>

<h2>目录</h2>

- [准备工作](#%e5%87%86%e5%a4%87%e5%b7%a5%e4%bd%9c)
- [下载合适的 LaTeX 发行版](#%e4%b8%8b%e8%bd%bd%e5%90%88%e9%80%82%e7%9a%84-latex-%e5%8f%91%e8%a1%8c%e7%89%88)
  - [Windows 和 Linux 系统](#windows-%e5%92%8c-linux-%e7%b3%bb%e7%bb%9f)
  - [macOS 系统](#macos-%e7%b3%bb%e7%bb%9f)
  - [确认安装](#%e7%a1%ae%e8%ae%a4%e5%ae%89%e8%a3%85)
- [挑选合适的 LaTeX 编辑器](#%e6%8c%91%e9%80%89%e5%90%88%e9%80%82%e7%9a%84-latex-%e7%bc%96%e8%be%91%e5%99%a8)
  - [使用 VS Code 配合 LaTeX Workshop 插件编辑 LaTeX 文档](#%e4%bd%bf%e7%94%a8-vs-code-%e9%85%8d%e5%90%88-latex-workshop-%e6%8f%92%e4%bb%b6%e7%bc%96%e8%be%91-latex-%e6%96%87%e6%a1%a3)
  - [使用 TeXstudio 编辑 LaTeX 文档](#%e4%bd%bf%e7%94%a8-texstudio-%e7%bc%96%e8%be%91-latex-%e6%96%87%e6%a1%a3)
  - [徒手编译](#%e5%be%92%e6%89%8b%e7%bc%96%e8%af%91)

## 准备工作

首先，在使用模板之前，你需要在本机安装 LaTeX 环境。一个完整的 LaTeX 环境包括：

- 开源免费的 LaTeX 发行版（包含有必备的 LaTeX 编译器与有用的宏包），与……
- 一个得心应手的 LaTeX 编辑器

我们在 Windows、macOS 与 Linux 环境中均可以使用 LaTeX 进行文档撰写。按照操作系统的不同，我们分别进行介绍。

## 下载合适的 LaTeX 发行版

> <h4>❗ 请注意</h4>
>
> BIThesis 中参考文献为了和校方规定的模板格式（[信息与文献 参考文献著录规则 - GB/T 7714-2015](http://openstd.samr.gov.cn/bzgk/gb/newGbInfo?hcno=7FA63E9BBA56E60471AEDAEBDE44B14C)）保持一致，使用了仅支持 TeX Live 2019 版本的宏包，如果你曾经安装过 TeX Live 且目前正在使用的 TeX Live 版本不是 2019 版本，那么请及时更新为最新的 TeX Live 2019 版本。

### Windows 和 Linux 系统

对于 Windows 和 Linux 系统，我们可以直接下载使用 [TeX Live 发行版](https://www.tug.org/texlive/)。

- **在线安装**：官方的安装指南位于 - [Installing TeX Live over the Internet](https://www.tug.org/texlive/acquire-netinstall.html)。使用这一方法会下载 `install-tl-windows.exe`（Windows）或 `install-tl-unx.tar.gz`（Linux），之后运行相应的可执行程序，安装程序即可将整个 TeX Live 发行版下载安装到我们本机。（通常会安装 3GB 左右的程序。）
- **离线安装**：使用北京理工大学校园网的同学也可以直接使用我校官方 TeX Live 镜像进行安装。我校 TeX Live 镜像资源位于 [/CTAN/systems/texlive/Images](https://mirrors.bit.edu.cn/CTAN/systems/texlive/Images/)，其中我们选择下载 `texlive2019.iso` 即可。Windows 10 可直接挂载 ISO 镜像（双击即可），其余系统用合适的软件也可。之后在打开的文件夹中点击执行 `install-tl-windows`（Windows）或 `install-tl`（Linux）即可离线安装全部 TeX Live 组件。

  ![](https://i.loli.net/2020/03/01/HJIRlnDokAwrg1S.png)

- **使用包管理工具进行安装**：使用 Linux 系统的同学也可以选择使用合适的包管理工具进行 TeX Live 的安装。以 Ubuntu 为例子，只需要运行：

  ```bash
  sudo apt install texlive
  ```

  即可下载安装整个 TeX Live 发行版。

### macOS 系统

对于 macOS 系统，我们可以直接下载使用 [MacTeX 发行版](https://www.tug.org/mactex/)。MacTeX 发行版是以 `pkg` 文件进行发布安装的，我们进入 [MaxTeX 的下载页面](https://www.tug.org/mactex/mactex-download.html)，点击下载 `MacTeX.pkg` 即可下载完整的 MacTeX 安装包（大约 3.9GB）。之后双击运行即可安装。

另外，使用 Homebrew 包管理的同学，也可以通过 Homebrew Cask 直接安装 MacTeX：

```bash
# 加载 Homebrew Cask
brew tap caskroom/cask

# 利用 Cask 安装 MacTeX
brew cask install mactex
```

### 确认安装

为了保证我们 LaTeX 发行版的安装没有问题，我们需要验证一下 LaTeX 编译工具的安装情况。我们打开终端（Windows 打开 PowerShell、macOS 打开 Terminal、Linux 打开你所使用的终端模拟器），在其中输入下面的命令：

- 验证 `xelatex` LaTeX 编译器的安装情况：

  ```bash
  xelatex --version
  ```

  ![](https://i.loli.net/2020/03/01/8jcG4gU5YK7XuPW.png)

- 验证 `biber` 参考文献编译器的安装情况：

  ```bash
  biber --version
  ```

  ![](https://i.loli.net/2020/03/01/7GRZ5CKt8b1VsYw.png)

出现类似的输出，说明我们编译器安装应该是没有问题的。

## 挑选合适的 LaTeX 编辑器

理论上来说，任何一个「文本编辑器」均可以用来撰写 LaTeX 文档，但是一个得心应手的 LaTeX 编辑器一定会让我们撰写论文的效率大增。

### 使用 VS Code 配合 LaTeX Workshop 插件编辑 LaTeX 文档

VS Code 是微软开发的基于 Electron 跨平台技术的新晋代码编辑器，开源免费、拓展性强、功能强大，是当代开发者的首选。用 VS Code 配合 LaTeX Workshop 插件我们可以打造一个强大的 LaTeX 编辑器。

![](https://i.loli.net/2020/03/01/RVJicxWSwuDq8EY.png)

- 安装 VS Code 编辑器：[Visual Studio Code - Code editing. Redefined.](https://code.visualstudio.com/)
- 安装插件：
  - 安装 LaTeX Workshop 插件：[Visual Studio Code LaTeX Workshop Extension](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)
    - 提供基本的浏览、编辑、自动补全、自动格式化 LaTeX 文档的功能
    - 提供在 VS Code 内直接预览 LaTeX 文档编译得到的 PDF 的功能
    - 提供编译工具链、自定义编译方法等功能
    - 提供 SyncTeX 双向定位功能（LaTeX 源码 <-> PDF）
  - （可选）安装 LaTeX Utilities 插件：[Visual Studio Code LaTeX Utilities](https://marketplace.visualstudio.com/items?itemName=tecosaur.latex-utilities)
    - 提供实时 LaTeX 文档字数统计的功能
    - 提供与参考文献管理工具 Zotero 连接的功能

使用 VS Code 作为 LaTeX 编辑器时，我们需要特别配置编译工具 `tools` 与编译工具链 `recipes`。对于包含有目录、参考文献、图片与表格引用的 LaTeX 文档，我们往往需要使用多个编译工具串联编译，VS Code 就是在这里定义我们编译所使用的工具。

VS Code 的设置项目可以通过快捷键 `Ctrl + ,`（macOS `Command + ,`）打开 UI 设置界面，之后点击右上角 `Open Settings (JSON)` 按钮即可打开相应的 JSON 格式配置文件，我们在这里即可定义 LaTeX 编译工具。其中：

- 「编译工具」是在 `"latex-workshop.latex.tools": [ ... ]` 处进行定义，比如我们定义使用 `latexmk` 编译，即可在这里声明：

  ```json
  "latex-workshop.latex.tools": [
    {
      "name": "latexmk",
      "command": "latexmk",
      "args": [
        "-synctex=1",
        "-interaction=nonstopmode",
        "-file-line-error",
        "-pdf",
        "-outdir=%OUTDIR%",
        "-cd",
        "%DOC%"
      ],
      "env": {}
    }
  ]
  ```

- 「编译工具链」是在 `"latex-workshop.latex.recipes": [ ... ]` 处进行定义，比如我们为了正确生成目录，需要调用两次 `xelatex`，那么我们即可这样定义：

  ```json
  "latex-workshop.latex.recipes": [
    {
      "name": "xelatex * 2",
      "tools": [
          "xelatex",
          "xelatex"
      ]
    }
  ]
  ```

**有关编译命令与编译工具链的更多配置，请参考每一种模板的编译方法，具体问题、具体分析。**

### 使用 TeXstudio 编辑 LaTeX 文档

TeXstudio 是老牌 LaTeX 编辑器，使用跨平台技术 Qt 编写而成。虽然界面相对老旧，但是依旧可靠。我们可以去 [TeXstudio 的官网](https://www.texstudio.org/)下载安装各个系统版本的 TeXstudio。

![](https://i.loli.net/2020/03/01/sqX4DGJrphRyxaz.png)

默认情况下 TeXstudio 的编译工具链均已经配置完毕，基本开箱即用。我们只需要在 TeXstudio 的设置中定义编译所用的编译器即可。

### 徒手编译

当然，你完全可以不借助任何编辑器，直接使用「命令行」编译 LaTeX 文档。以我们模板中比较常见的四步走 `xelatex -> biber -> xelatex -> xelatex` 为例子，你可以用下面的命令编译主文档为 `main.tex` 的 LaTeX 项目：

```bash
# 第一步 xelatex
xelatex -no-pdf --interaction=nonstopmode main
# 第二步 biber
biber main
# 第三步 xelatex
xelatex -no-pdf --interaction=nonstopmode main
# 第四步 xelatex
xelatex --interaction=nonstopmode main
```

---

<h6>🤫 <strong>小声：</strong>另外，如果你是特别不差钱的 Mac 用户，希望用最好用最牛逼的 LaTeX 编辑器，你也可以去购买目前售价 $29.99 美元（约合人民币 209.69 元）的 <a href="https://www.texpad.com/">Texpad</a>。使用 macOS、iOS 原生技术栈开发，Texpad 可能是目前使用体验最顺滑的 LaTeX 编辑器，另外由于 Texpad 使用私有 LaTeX 发行版，使得 Texpad 支持实时预览成果 PDF 与双向同步滚动支持。有这方面需要（与金钱）的同学可以考虑入手。</h6>

---

准备就绪后，我们就可以开始使用 BIThesis 提供的模板进行 LaTeX 文档的撰写啦！请继续阅读：[Using one of the templates](https://github.com/spencerwooo/BIThesis/wiki/Using-one-of-the-templates)
