<h6>🚧 正在维护，未达到最终版本，请谨慎使用。Under construction.</h6>

此文件夹中包含了北京理工大学毕业设计（论文）的全部内容，有关模板的使用方法更为详细的介绍，请参考：[BIThesis Wiki - 本科生毕业论文：Graduation thesis](https://github.com/spencerwooo/BIThesis/wiki/Final-Graduation-Thesis)。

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