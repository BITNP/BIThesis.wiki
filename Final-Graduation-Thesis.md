<h6>📝 本文档正在撰写。Under construction.</h6>

<h1>📒 本科生毕业设计：毕业论文</h1>

[![](https://img.shields.io/badge/maintainer-@SpencerWoo-F80000?logo=github)](https://github.com/spencerwooo)
[![GitHub release (latest by date)](https://img.shields.io/github/v/release/spencerwooo/BIThesis?color=008080&logo=latex)](https://github.com/spencerwooo/BIThesis/releases/latest)

<h6>本文档介绍了北京理工大学本科生毕业设计最终毕业论文模板的使用方法。</h6>

<h2>目录</h2>

- [项目结构](#%e9%a1%b9%e7%9b%ae%e7%bb%93%e6%9e%84)
- [使用与编译方式](#%e4%bd%bf%e7%94%a8%e4%b8%8e%e7%bc%96%e8%af%91%e6%96%b9%e5%bc%8f)
  - [使用 Overleaf 直接打开](#%e4%bd%bf%e7%94%a8-overleaf-%e7%9b%b4%e6%8e%a5%e6%89%93%e5%bc%80)
  - [在本地撰写](#%e5%9c%a8%e6%9c%ac%e5%9c%b0%e6%92%b0%e5%86%99)

<h6>注意：目前版本的毕业设计论文是按照北京理工大学计算机学院 2015 级毕业论文模板进行的设计与排版，如果 2016 级毕业论文模板有任何格式更新，我们会及时在这里更新。</h6>

## 项目结构

```
.
├── README.md
├── chapters
│   ├── 0_abstract.tex
│   └── 1_chapter1.tex
├── images
│   ├── bit_logo.png
│   └── header.png
├── main.pdf
├── main.tex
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

## 使用与编译方式

### 使用 Overleaf 直接打开

本模板已经发布在 Overleaf 上，你可以打开直接使用：

[![open in overleaf](https://img.shields.io/badge/open%20in-Overleaf-46a247?logo=overleaf&logoColor=white&style=for-the-badge)](https://www.overleaf.com/latex/templates/bei-jing-li-gong-da-xue-ben-ke-sheng-bi-ye-she-ji-lun-wen-mo-ban/mwhjgqsncxxg)

![](https://i.loli.net/2020/03/03/cXdPRAlI4BUErZ9.png)

Overleaf 缺少一些微软版权字体（比如宋体、黑体与华文细黑等），因此如果你希望格式完全准确，请使用本机进行编辑。

### 在本地撰写

```
-> xelatex
-> biber
-> xelatex
-> xelatex
```
