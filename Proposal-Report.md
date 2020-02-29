Under construction.

# Proposal Report 开题报告

<h6>本目录中包含有北京理工大学本科生毕业设计（论文）的开题报告模板。</h6>

## 熟悉项目

```
.
├── README.md
├── main.pdf
├── main.tex
├── merge-sort-recursion-tree.png
└── misc
    ├── cover.tex
    ├── refs.bib
    └── reviewTableBlank.pdf
```

本项目由四个主要文件编译而成，请大家重点关注如下几个文件与目录：

- `main.tex`：开题报告的开始文件（主文件），你的报告内容应该从此文件开始撰写。`main.tex` 中有详细的注释，介绍了每一部分内容都有什么作用，请仔细阅读后进行相应的修改
- `./misc` 文件夹：开题报告中所需要的杂项
  - `cover.tex`：开题报告封面，按照教务处提供的封面设计，如无特殊需要请不要修改
  - `reviewTableBlank.pdf`：开题报告 PDF 格式的「评审表」，由于考虑到评审表后期由评委老师填写，因此本部分如无需要也无需改动
  - `refs.bib`：开题报告的参考文献 BibTeX 数据库，你应该向其中加入开题报告中所需要的所有参考文献的 BibTeX 格式，并在正文中用 `\cite{}` 的格式进行引用。其中 BibTeX 格式的引用内容可以在谷歌学术中搜索文章直接复制得到，也可以考虑使用 Zotero 等文献管理工具批量生成
- `main.pdf`：开题报告编译得到的 PDF 文件

另外，文章中需要添加图片时，可以将图片直接放在根目录（比如此处的 `merge-sort-recursion-tree.png`），或者统一将图片安置在一个文件夹下，在正文里按照**相对路径**进行引用。

## 使用与编译方式

本部分建立在你已经在本机安装成功 TexLive、MacTeX 等 LaTeX 发行版，在终端（Windows PowerShell、macOS 或 Linux Terminal）中能够执行 `xelatex` 与 `biber` 等必备命令的基础上。由于 BIThesis 文章主体部分是中文，使用了 `ctex` 宏包，因此需要使用 `xelatex` 进行全文编译。由于参考文献部分使用了 BibLaTeX，因此需要使用 `biber` 进行参考文献的编译。

### 编译工具链

整个项目的编译工具链的顺序为：

```
-> xelatex
-> biber
-> xelatex
-> xelatex
```

其中，按照 VS Code 的 LaTeX Workshop 设置格式：

- `xelatex` 的编译命令为：

```json
{
    "name": "xelatex",
    "command": "xelatex",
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
```

- `biber` 的编译命令为：

```json
{
    "name": "biber",
    "command": "biber",
    "args": [
        "%DOCFILE%"
    ],
    "env": {}
}
```

那么，整个编译的 recipe 即为：

```json
{
    "name": "xelatex -> biber -> xelatex * 2",
    "tools": [
        "xelatex",
        "biber",
        "xelatex",
        "xelatex"
    ]
}
```

