<h6>📝 本文档正在撰写。Under construction.</h6>

<h1>📒 本科生毕业设计：毕业论文</h1>

[![](https://img.shields.io/badge/maintainer-@SpencerWoo-F80000?logo=github)](https://github.com/spencerwooo)
[![GitHub release (latest by date)](https://img.shields.io/github/v/release/spencerwooo/BIThesis?color=008080&logo=latex)](https://github.com/spencerwooo/BIThesis/releases/latest)

<h6>本文档介绍了北京理工大学本科生毕业设计最终毕业论文模板的使用方法。</h6>

<h2>目录</h2>

- [项目结构](#%e9%a1%b9%e7%9b%ae%e7%bb%93%e6%9e%84)
- [编译方式](#%e7%bc%96%e8%af%91%e6%96%b9%e5%bc%8f)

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

## 编译方式

```
-> xelatex
-> biber
-> xelatex
-> xelatex
```
