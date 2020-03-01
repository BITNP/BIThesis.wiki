<h6>本目录中包含有北京理工大学本科生实验报告模板。</h6>

**说明：这个实验报告模板是一个通用的报告模板，不适用所有实验报告要求。实验课程未提供实验报告时可以使用该报告。当前本实验报告模板只包含一个封面，欢迎大家 PR 制作更多的封面。**

## 熟悉项目

```
lab-report/
├── README.md
├── assets
│   ├── logo_bit.png
│   └── p1.jpg
├── main.pdf
├── main.tex
└── misc
    └── cover_v1.tex
```

- `assets` 文件夹：一些图片资源存放文件夹
- `main.pdf`：编译项目生成的 pdf 文件
- `main.tex`：tex 源文件，本实验报告模板的主体文件，所有需要添加的内容都在该文件里进行修改即可
- `misc` 文件夹：杂项，目前包含一个 `cover_v1.tex`，即封面内容，此处的源文件无需修改

## 使用与编译方式

本部分建立在你已经在本机安装成功 TexLive、MacTeX 等 LaTeX 发行版，在终端（Windows PowerShell、macOS 或 Linux Terminal）中能够执行 `xelatex` 等必备命令的基础上。由于 BIThesis 文章主体部分是中文，使用了 `ctex` 宏包，因此需要使用 `xelatex` 进行全文编译。本实验报告模板不包含参考文献，因此不包含 BibLaTeX，也即不需要 `biber` 命令。

### 编译工具链

整个项目的编译工具链的顺序为：

```
-> xelatex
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

那么，整个编译的 recipe 即为：

```json
{
    "name": "xelatex * 3",
    "tools": [
        "xelatex",
        "xelatex",
        "xelatex"
    ]
}
```
