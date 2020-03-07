<h1>📒 本科生毕业设计：毕业论文</h1>

[![](https://img.shields.io/badge/maintainer-@SpencerWoo-F80000?logo=github)](https://github.com/spencerwooo)
[![GitHub release (latest by date)](https://img.shields.io/github/v/release/spencerwooo/BIThesis?color=008080&logo=latex)](https://github.com/spencerwooo/BIThesis/releases/latest)

<h6>本文档介绍了北京理工大学本科生毕业设计「毕业论文」模板的使用方法。</h6>

<h2>目录</h2>

- [熟悉项目](#%e7%86%9f%e6%82%89%e9%a1%b9%e7%9b%ae)
- [使用与编译方式](#%e4%bd%bf%e7%94%a8%e4%b8%8e%e7%bc%96%e8%af%91%e6%96%b9%e5%bc%8f)
  - [使用 Overleaf 直接打开](#%e4%bd%bf%e7%94%a8-overleaf-%e7%9b%b4%e6%8e%a5%e6%89%93%e5%bc%80)
  - [在本地撰写](#%e5%9c%a8%e6%9c%ac%e5%9c%b0%e6%92%b0%e5%86%99)
    - [使用 xelatex 编译](#%e4%bd%bf%e7%94%a8-xelatex-%e7%bc%96%e8%af%91)
    - [使用 latexmk 编译](#%e4%bd%bf%e7%94%a8-latexmk-%e7%bc%96%e8%af%91)
- [你的内容从哪里开始？](#%e4%bd%a0%e7%9a%84%e5%86%85%e5%ae%b9%e4%bb%8e%e5%93%aa%e9%87%8c%e5%bc%80%e5%a7%8b)
  - [开始](#%e5%bc%80%e5%a7%8b)
  - [中英摘要](#%e4%b8%ad%e8%8b%b1%e6%91%98%e8%a6%81)
  - [正文](#%e6%ad%a3%e6%96%87)
  - [后续模块](#%e5%90%8e%e7%bb%ad%e6%a8%a1%e5%9d%97)
- [参考文献管理](#%e5%8f%82%e8%80%83%e6%96%87%e7%8c%ae%e7%ae%a1%e7%90%86)
- [图片素材](#%e5%9b%be%e7%89%87%e7%b4%a0%e6%9d%90)
- [表格插入](#%e8%a1%a8%e6%a0%bc%e6%8f%92%e5%85%a5)
- [公式插入](#%e5%85%ac%e5%bc%8f%e6%8f%92%e5%85%a5)
- [其他](#%e5%85%b6%e4%bb%96)
  - [代码高亮](#%e4%bb%a3%e7%a0%81%e9%ab%98%e4%ba%ae)
  - [算法模块](#%e7%ae%97%e6%b3%95%e6%a8%a1%e5%9d%97)

<h6>注意：目前版本的毕业设计论文是按照北京理工大学计算机学院 2015 级毕业论文模板进行的设计与排版，如果 2016 级毕业论文模板有任何格式更新，我们会及时在这里更新。</h6>

## 熟悉项目

```
.
├── README.md
├── main.tex
├── main.pdf
├── chapters
│   ├── 0_abstract.tex
│   └── 1_chapter1.tex
├── images
│   ├── bit_logo.png
│   └── header.png
└── misc
    ├── 0_cover.tex
    ├── 1_originality.tex
    ├── 2_toc.tex
    ├── 3_conclusion.tex
    ├── 4_reference.tex
    ├── 5_appendix.tex
    ├── 6_acknowledgements.tex
    └── ref.bib
```

本项目由一个主文件和与之并存的几个辅助文件夹中的文件构成：

- `main.tex`：毕业论文模板的主文件
- `./chapters` 文件夹：包含有整个毕业论文的「摘要」和正文的全部「章节」
  - `0_abstract.tex`：毕业论文的「摘要」（中文摘要与英文摘要）
  - `1_chapter1.tex`：毕业论文正文「第一章」（示例章节）
  - ……（你可以继续添加第二章 `2_chapter2.tex`、第三章 `3_chapter3.tex`……，并在主文件 `main.tex` 中引用（详见下文）
- `./misc` 文件夹：包含有毕业论文模板中的封面、后置章节与参考文献
  - `0_cover.tex`：毕业论文的「封面」，一般情况无需更改
  - `1_originality.tex`：毕业论文的「原创性声明」，一般情况无需更改（签字和日期后期手动添加）
  - `2_toc.tex`：毕业论文的「目录」，一般情况无需更改（由 LaTeX 自动生成）
  - `3_conclusion.tex`：毕业论文的「结论」，按照一般章节文件对待
  - `4_reference.tex`：毕业论文的「参考文献」，一般情况无需更改（由 LaTeX 根据你文档中的 `\cite{}` 自动生成）
  - `5_appendix.tex`：毕业论文的「附录」，按照一般章节文件对待
  - `6_acknowledgements.tex`：毕业论文的「致谢」，按照一般章节文件对待
  - `ref.bib`：参考文献 BibTeX 数据库

主文件与其余文件之间的引用关系大致如下图所示：

![](https://i.loli.net/2020/03/07/ZtUdOoDiHuQqTCv.png)

具体编译和使用，请见下文详细描述。

## 使用与编译方式

### 使用 Overleaf 直接打开

本模板已经发布在 Overleaf 上，你可以打开直接使用：

[![open in overleaf](https://img.shields.io/badge/open%20in-Overleaf-46a247?logo=overleaf&logoColor=white&style=for-the-badge)](https://www.overleaf.com/latex/templates/bei-jing-li-gong-da-xue-ben-ke-sheng-bi-ye-she-ji-lun-wen-mo-ban/mwhjgqsncxxg)

![](https://i.loli.net/2020/03/03/cXdPRAlI4BUErZ9.png)

Overleaf 版本的毕业论文模板中由于没有微软版权字体「华文细黑」，导致封面的毕业论文中文大标题无法用 Word 模板中规定的字体渲染，使得最终呈现样式与要求有些出入，如果希望保证 LaTeX 模板输出和学校模板一致，那么还是推荐在本地进行撰写和编译。

### 在本地撰写

本部分建立在你已经在本机安装成功 TexLive、MacTeX 等 LaTeX 发行版基础上，如果你还没有安装，请阅读 [如何开始：First things first](https://github.com/spencerwooo/BIThesis/wiki/First-things-first)。由于：

- BIThesis 文章主体部分是中文，使用了 `ctex` 宏包，因此需要使用 `xelatex` 进行全文编译
- 参考文献部分使用了 BibLaTeX，因此需要使用 `biber` 进行参考文献的编译

#### 使用 xelatex 编译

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

#### 使用 latexmk 编译

如果你使用 `latexmk`，也可以使用如下的编译方法：

- `latexmk` 的编译命令：

  ```json
  {
      "name": "latexmk",
      "command": "latexmk",
      "args": [
          "-synctex=1",
          "-interaction=nonstopmode",
          "-file-line-error",
          "-xelatex",
          "-outdir=%OUTDIR%",
          "-cd",
          "%DOC%"
      ],
      "env": {}
  },
  ```

那么，整个编译的 recipe 即为：

```json
{
    "name": "latexmk 🔃",
    "tools": [
        "latexmk"
    ]
},
```

## 你的内容从哪里开始？

熟悉项目之后，你应该发现，我们毕业设计论文共分为如下的几个模块：封面、原创性声明、中英文摘要、目录、正文（多个章节）、结论、参考文献、附录与致谢。我们的整个毕业设计论文 LaTeX 项目将每个模块单独提取出来，成为单独的 LaTeX 文件，使用 `main.tex` 主文件统一引用，方便各位进行分模块的修改。你需要重点关注的地方有如下几个。

### 开始

首先，你需要定义毕业设计论文的「中文标题」和「英文标题」，这两个「变量」将影响模板封面的渲染，以及后续摘要中出现的标题的渲染。

中英文标题的定义位于 `main.tex` 的 [第 65 至第 67 行](https://github.com/spencerwooo/BIThesis/blob/master/graduation-thesis/main.tex#L65-L67)：

- 你可以通过控制 `\thesisTitle` 这一变量来控制整个论文的「中文标题」
- 你可以通过控制 `\thesisTitleEN` 这一变量来控制整个项目的「英文标题」

接下来，你需要定义你的个人信息，这些信息将被渲染在毕业设计论文的封面。个人信息包括你所在学院，你的专业、学号、姓名和指导教师。

个人信息的定义位于 `main.tex` 的 [第 69 行至第 74 行](https://github.com/spencerwooo/BIThesis/blob/master/graduation-thesis/main.tex#L69-L74)：

- `\deptName`：你所在学院
- `\majorName`：你所就读的专业
- `\yourName`：你的姓名
- `\yourStudentID`：你的学号
- `\mentorName`：你的指导教师

### 中英摘要

接下来，你需要撰写论文的摘要。模板中英文摘要位于 `chapters/0_abstract.tex`：

- **中文摘要**位于 `0_abstract.tex` 的 [第 41 行至第 48 行](https://github.com/spencerwooo/BIThesis/blob/master/graduation-thesis/chapters/0_abstract.tex#L41-L48)。其中 [第 48 行](https://github.com/spencerwooo/BIThesis/blob/master/graduation-thesis/chapters/0_abstract.tex#L48) 定义**摘要的中文关键词**
- **英文摘要**位于 `0_abstract.tex` 的 [第 71 行至第 76 行](https://github.com/spencerwooo/BIThesis/blob/master/graduation-thesis/chapters/0_abstract.tex#L71-L76)。其中 [第 76 行](https://github.com/spencerwooo/BIThesis/blob/master/graduation-thesis/chapters/0_abstract.tex#L76) 定义**摘要的英文关键词**

### 正文

正文是一篇论文中最为重要的部分，是一篇论文的核心。正文部分可以分为多个章节，模板中仅创建了第一章节的示范性文件：`chapters/1_chapter1.tex`，你可以将它作为正文章节的「模板」，继续在 `./chapters` 目录下自行创建第二章节 `2_chapter2.tex`、第三章节 `3_chapter3.tex` 等等，并需要在 `main.tex` 的 [第 199 行](https://github.com/spencerwooo/BIThesis/blob/master/graduation-thesis/main.tex#L199-L203) 处添加对应章节文件的相对路径引用：

```tex
% 第一章
\input{chapters/1_chapter1.tex}
% 在这里添加第二章、第三章……TeX 文件的引用
\input{chapters/2_chapter2.tex}
\input{chapters/3_chapter3.tex}
```

之后，你可以分别在每个章节独立的 TeX 文件中撰写每一章节的内容。

### 后续模块

在正文之后，我们的论文还剩下：结论、参考文献、附录与致谢这四个模块。它们依次位于：

- Conclusion 结论：`misc/3_conclusion.tex`
- Reference 参考文献：`misc/4_reference.tex`
- Appendix 附录：`misc/5_appendix.tex`
- Acknowledgements 致谢：`misc/6_acknowledgements.tex`

其中，**你不需要手动编辑「参考文献」这一文件**，只需要撰写「结论」、「附录」和「致谢」即可。这三个模块的撰写逻辑与前面正文章节的撰写逻辑是一致的。

## 参考文献管理

为了保证你的毕业论文的参考文献格式标准，你需要将参考文献的 BibTeX 引用复制进入 `./misc/refs.bib`，并在正文中用 `\cite{xxx}` 的方法进行引用。

BibTeX 是一种表示、存储与引用参考文献的语法，谷歌学术中搜索文章直接复制得到。

![](https://i.loli.net/2020/03/07/D3c5HGhYS9EeXiq.png)

复制得到的参考文献 BibTeX 类似：

```
@inproceedings{szegedy2016rethinking,
  title={Rethinking the inception architecture for computer vision},
  author={Szegedy, Christian and Vanhoucke, Vincent and Ioffe, Sergey and Shlens, Jon and Wojna, Zbigniew},
  booktitle={Proceedings of the IEEE conference on computer vision and pattern recognition},
  pages={2818--2826},
  year={2016}
}
```

将上面的内容复制进入 `misc/ref.bib` 即可，之后你就可以直接在文章中使用这一参考文献的地方用类似下面的方法引用这一标签为 `szegedy2016rethinking` 的参考文献：

```tex
正文，正文正文 \cite{szegedy2016rethinking} 正文正文……
```

另外，你也可以考虑使用 Zotero 等专业文献管理工具批量生成。参考：[文献管理神器 Zotero 学习路径指南](https://sspai.com/post/56724)。

![](https://i.loli.net/2020/03/07/8QsFZjPqfgD9UC7.png)

## 图片素材

整个模板的图片素材都整理在图片文件夹中：`./images`。你可以将论文中使用到的图片统一放在这一目录下进行管理，在论文中使用「相对路径」进行引用。你可以用类似下面的语法引用图片：

```tex
\begin{figure}[htbp]
  \vspace{13pt} % 调整图片与上文的垂直距离
  \centering
  \includegraphics[]{images/bit_logo.png}
  \caption{标题序号}\label{标题序号} % label 用来在文中索引
\end{figure}
```

可以看到：

- 我们首先将图片放置在了一个 `\begin{figure} ... \end{figure}` 的环境中，其中 `[htbp]` 是用于定位图片。
- 之后，在环境中，我们首先使用 `\centering` 保证图片水平居中
- 之后用 `\includegraphics[图片大小]{图片路径}` 的格式引用了图片本身
- 最后我们定义了图片的说明文字 `\caption{图片说明}` 和图片的标签编号 `\label{图片编号}`，前者显示在图片下方起到说明注释的作用，后者让我们可以用 `\ref{图片编号}` 的语法来在正文中引用图片

请注意，为了保证图片引用的格式和 Word 模板完全一致，我们手动设置了 `\vspace{13pt}` 的垂直空白，**你引用新图片时，也需要添加这一垂直空白。**

在第一章节 `chapters/1_chapter1.tex` 中的 [第 38 行至第 43 行](https://github.com/spencerwooo/BIThesis/blob/master/graduation-thesis/chapters/1_chapter1.tex#L38-L43) 是一个示范。

## 表格插入

表格一直是 LaTeX 排版系统非常强大又非常不好实现的一个模块，如果你希望方便的插入表格，可以统一使用 [LaTeX Tables Generator](https://www.tablesgenerator.com/) 进行生成，再粘贴进入模板之中。

在第一章节 `chapters/1_chapter1.tex` 中的 [第 47 行至第 60 行](https://github.com/spencerwooo/BIThesis/blob/master/graduation-thesis/chapters/1_chapter1.tex#L47-L60) 是一个示范。

## 公式插入

LaTeX 的行内数学符号和公式等，使用 `\( ... \)` 的语法进行定义。比如类似如下的正文：

```tex
The well known Pythagorean theorem \(x^2 + y^2 = z^2\) was
proved to be invalid for other exponents.
Meaning the next equation has no integer solutions:

\[ x^n + y^n = z^n \]
```

即可非常简单的渲染如下的公式效果：

![](https://i.loli.net/2020/03/07/2gWX3MvdIqnaGoT.png)

另外，行内数学环境也可以用 `$ ... $` 的语法进行定义：

```tex
In physics, the mass-energy equivalence is stated
by the equation $E=mc^2$, discovered in 1905 by Albert Einstein.
```

![](https://i.loli.net/2020/03/07/g5YwPqSEcVUMGZm.png)

复杂的独立模块数学公式可以用如下的语法进行定义：

```tex
\begin{equation}
    LRI=1\ ∕\ \sqrt{1+{\left(\frac{{\mu }_{R}}{{\mu }_{s}}\right)}^{2}{\left(\frac{{\delta }_{R}}{{\delta }_{s}}\right)}^{2}}
\end{equation}
```

![](https://i.loli.net/2020/03/07/vkPeVtWIjFiNGLY.png)

为了保证与 Word 模板中的数学公式要求一致，我们的 LaTeX 模板中的公式默认会进行相应的编号（比如上面的例子）。在第一章节 `chapters/1_chapter1.tex` 中的 [第 67 行至第 69 行](https://github.com/spencerwooo/BIThesis/blob/master/graduation-thesis/chapters/1_chapter1.tex#L67-L69) 是一个示范。

## 其他

以下模块的使用可能需要你手动在 `main.tex` 的开头用 `\usepackage{ ... }` 的方法引入其他 LaTeX 宏包。

### 代码高亮

你可以使用 `minted` 宏包来进行代码块的渲染。比如：

- 在文档开题引入宏包：

  ```tex
  \usepackage{minted}
  ```

- 渲染代码块：

  ```tex
  \begin{minted}{python}
  import numpy as np

  def incmatrix(genl1,genl2):
      m = len(genl1)
      n = len(genl2)
      M = None #to become the incidence matrix
      VT = np.zeros((n*m,1), int)  #dummy variable

      #compute the bitwise xor matrix
      M1 = bitxormatrix(genl1)
      M2 = np.triu(bitxormatrix(genl2),1)
  \end{minted}
  ```

你就会得到类似下面的渲染效果：

![](https://i.loli.net/2020/03/07/Eu6VQtPbqXDoWO9.png)

有关 `minted` 的更多使用方法，请阅读：[Code Highlighting with minted](https://www.overleaf.com/learn/latex/Code_Highlighting_with_minted)。

如果你在使用 `minted` 的过程中遇到了任何问题，请阅读：[疑难杂症 Troubleshooting](https://github.com/spencerwooo/BIThesis/wiki/Troubleshooting)。

### 算法模块

你可以使用 `algorithm2e` 宏包来渲染一个「伪代码算法」模块。比如：

- 在文档开头引入宏包：

  ```tex
  \usepackage[ruled,vlined]{algorithm2e}
  ```

- 渲染伪代码模块：

  ```tex
  \begin{algorithm}[H]
  \SetAlgoLined
  \KwResult{Write here the result }
   initialization\;
   \While{While condition}{
    instructions\;
    \eIf{condition}{
     instructions1\;
     instructions2\;
     }{
     instructions3\;
    }
   }
   \caption{How to write algorithms}
  \end{algorithm}
  ```

这样，你就会得到类似如下的渲染效果：

![](https://i.loli.net/2020/03/07/8mbkRjQ1SViAXCK.png)

有关更多伪代码算法模块的使用，请阅读：[Algorithms](https://www.overleaf.com/learn/latex/algorithms)。

如果你对「毕业论文」模板有任何疑问，请在本项目的 issue 区域进行提问。
