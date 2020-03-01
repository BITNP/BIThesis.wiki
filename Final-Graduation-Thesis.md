<h6>🚧 正在维护，未达到最终版本，请谨慎使用。Under construction.</h6>
<h1>📒 本科生毕业设计：毕业论文</h1>

[![](https://img.shields.io/badge/maintainer-@SpencerWoo-F80000?logo=github)](https://github.com/spencerwooo)
[![GitHub release (latest by date)](https://img.shields.io/github/v/release/spencerwooo/BIThesis?color=008080&logo=latex)](https://github.com/spencerwooo/BIThesis/releases/latest)

<h6>本文档介绍了北京理工大学本科生毕业设计最终毕业论文模板的使用方法。</h6>

<h2>目录</h2>

- [项目结构](#%e9%a1%b9%e7%9b%ae%e7%bb%93%e6%9e%84)
- [编译方式](#%e7%bc%96%e8%af%91%e6%96%b9%e5%bc%8f)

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

## 编译方式

```
-> xelatex
-> biber
-> xelatex
-> xelatex
```
