<h1>🍌 First things first</h1>

- [准备工作](#%e5%87%86%e5%a4%87%e5%b7%a5%e4%bd%9c)
- [下载合适的 LaTeX 发行版](#%e4%b8%8b%e8%bd%bd%e5%90%88%e9%80%82%e7%9a%84-latex-%e5%8f%91%e8%a1%8c%e7%89%88)
  - [Windows 和 Linux 系统](#windows-%e5%92%8c-linux-%e7%b3%bb%e7%bb%9f)
  - [macOS 系统](#macos-%e7%b3%bb%e7%bb%9f)
- [挑选合适的 LaTeX 编辑器](#%e6%8c%91%e9%80%89%e5%90%88%e9%80%82%e7%9a%84-latex-%e7%bc%96%e8%be%91%e5%99%a8)
- [熟悉简单的 LaTeX 语法](#%e7%86%9f%e6%82%89%e7%ae%80%e5%8d%95%e7%9a%84-latex-%e8%af%ad%e6%b3%95)

## 准备工作

首先，在使用模板之前，你需要在本机安装 LaTeX 环境。一个完整的 LaTeX 环境包括：

- 开源免费的 LaTeX 发行版（包含有必备的 LaTeX 编译器与有用的宏包），与……
- 一个得心应手的 LaTeX 编辑器

我们在 Windows、macOS 与 Linux 环境中均可以使用 LaTeX 进行文档撰写。按照操作系统的不同，我们分别进行介绍。

## 下载合适的 LaTeX 发行版

> ❗ 请注意，BIThesis 中参考文献为了和校方规定的模板格式（[信息与文献 参考文献著录规则 - GB/T 7714-2015](http://openstd.samr.gov.cn/bzgk/gb/newGbInfo?hcno=7FA63E9BBA56E60471AEDAEBDE44B14C)）保持一致，使用了仅支持 TeX Live 2019 版本的宏包，如果你曾经安装过 TeX Live 且目前正在使用的 TeX Live 版本不是 2019 版本，那么请及时更新为最新的 TeX Live 2019 版本。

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

###

## 挑选合适的 LaTeX 编辑器

## 熟悉简单的 LaTeX 语法
