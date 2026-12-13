# 南京师范大学研究生学位论文 LaTeX 模板（理工科）

按照学校《论文格式规范》（理工科学术学位使用）样张整理的 LaTeX 模板，适用于南京师范大学理工科硕士、博士学位论文，包括封面、独创性声明与使用授权声明、中英文摘要、目录、正文、附录、参考文献、在读期间成果和致谢。

> **声明** 本模板为非官方模板，在计算机学院 [NLP LAB 模板](https://www.overleaf.com/latex/templates/nan-jing-shi-fan-da-xue-yan-jiu-sheng-xue-wei-lun-wen-mo-ban/jfdftdvksrsr)的基础上，由地理科学学院 GNSS 课题组按[学校论文格式要求](http://lib.njnu.edu.cn/fuwu/20160620/1670.html)修改。格式已尽量与规范样张对齐，但仍可能与学院的 Word 模板存在细微差异，提交前请以学院最新要求为准。本科毕业论文请勿直接使用。

## 快速开始

1. 在 [Overleaf](https://www.overleaf.com/) 上传本项目（或克隆到本地），编译器选择 **XeLaTeX**；
2. 在 `paper_main.tex` 开头填写封面信息（题目、作者、导师、学院、学科、日期等）；
3. 在 `pages/` 中撰写摘要、各章、附录、成果和致谢，在 `ref/paper.bib` 中添加参考文献；
4. 编译。参考文献由 **Biber** 处理：Overleaf 会自动调用；本地推荐使用

   ```bash
   latexmk -xelatex paper_main.tex
   ```

本地编译需要安装 TeX Live 或 MacTeX（需包含 ctex、biblatex、biblatex-gb7714-2015 和 biber），安装方法可参考[武汉大学论文模板的本地安装指南](https://github.com/mtobeiyf/whu-thesis/wiki/%E6%9C%AC%E5%9C%B0%E5%AE%89%E8%A3%85%E4%B8%8E%E7%BC%96%E8%AF%91)。Overleaf 免费版即可完成编译；如遇编译超时，可改用本地编译。

## 文件结构

```text
paper_main.tex     主文件：封面信息、章节顺序
nnuthesis.sty      全部格式设置，一般无需修改
pages/             摘要、各章（Section*.tex）、附录、成果、致谢
ref/paper.bib      参考文献库
figs/              图片；figs/cover/ 为封面用校名、校徽
fonts/             随项目打包的字体
cover/             Word 版封面与声明原件（cover/doc/）及示例封面 PDF
```

章节不够时，复制一个 `pages/Section*.tex` 并在 `paper_main.tex` 中 `\input` 即可。

## 填写封面信息

```latex
\degree{博士}                 % 硕士 / 博士
\degreetype{academic}         % academic 学术学位；professional 专业学位
\title{论文题目\\第二行}       % 题目较长时用 \\ 换行
\author{姓名}
\supervisor{导师姓名\quad 教授}
\cosupervisor{第二导师\quad 教授}   % 可选
\school{××××学院}
\firstdiscipline{一级学科}    % 学术学位
\seconddiscipline{二级学科}   % 学术学位
\finishdate{2026年5月20日}
\defensedate{2026年5月28日}
```

专业学位改用 `\degreetype{professional}`，并填写 `\degreeprefix{电子信息}`（封面显示“电子信息硕士学位论文”）和 `\professionalfield{专业学位领域}`。

封面和声明页由 `\makecover`、`\makedeclaration` 生成。若学院要求使用 Word 版封面，或需要放入签字后的声明扫描件，可在 `paper_main.tex` 中改用 `\includepdf{...}` 引入对应 PDF。

## 常用命令

| 命令 | 作用 |
| --- | --- |
| `\section` / `\subsection` / `\subsubsection` | 章（第1章）/ 节（1.1）/ 条（1.1.1），每章自动另起一页 |
| `\paragraph{（1）标题}` | 四级标题：宋体小四号加粗、独占一行、首行缩进 2 字符，不自动编号 |
| `\nnuchapter[页眉]{标题}` | 不编号的“章”（摘要、致谢等），自动加入目录并设置页眉；带 `*` 不进目录 |
| `\keywordsCN{}` / `\keywordsEN{}` | 中英文关键词 |
| `\nnuappendix{A}` | 附录 A，图表编号为 图A1、表A1 |
| `\upcite{key}` / `\cite{key}` | 上标引用 / 正文中非上标引用 [1] |
| `nnupapers` 环境 | 在读期间成果列表（1. 2. 编号），可分“第一作者 / 其他作者”两组 |

## 格式说明

* **页面**：A4，上下 2.54 cm，左右 3.17 cm；页眉宋体五号居中加横线（各章为“第1章  绪论”），页码宋体五号居中；摘要、目录用罗马数字页码，正文起用阿拉伯数字；
* **正文**：宋体小四号（西文 Times New Roman），两端对齐，首行缩进 2 字符，固定行距 20 磅；
* **标题**：章——黑体小三号加粗居中，段前段后 1 行；节——黑体四号顶左，段前段后 0.5 行；条——黑体小四号顶左，段前段后 0.5 行；标题中的西文、数字用 Arial；
* **摘要、Abstract、目录、附录、参考文献、成果、致谢**：标题黑体三号加粗居中，段前段后 1 行；
* **图表**：图题、表题宋体五号居中；图题在图下（段前 0.5 行、段后 1 行），表题在表上（段前 1 行、段后 0.5 行）；表格内容五号字，推荐 booktabs 三线表；
* **目录**：章顶格，节缩进 2 字符，条缩进 4 字符；默认附图目录、表目录（规范样张中没有，不需要可在主文件中删去）；
* **参考文献**：GB/T 7714-2015 顺序编码制，条目宋体小四号、行距 20 磅、段前段后 0 行；期刊论文有 DOI 时不重复显示 URL；
* **声明页**：标题宋体二号加粗，正文宋体四号、行距 28 磅。

Word 中“1 行”按默认网格 15.6 磅处理；规范未作规定的项目（如四级标题）给出了合理的默认值。浮动体版面比例已放宽，图表较多时不易被推到章末。

## 常见问题

**字体**：`fonts/` 中必需 `simsun.ttc`（宋体）和 `simhei.ttf`（黑体）。可选放入 `simkai.ttf`（楷体，兼作中文斜体）、`simfang.ttf`（仿宋）、`times.ttf` 等（Times New Roman）、`arial.ttf` 等（Arial）。可选字体缺失时：Times New Roman、Arial 先使用系统字体，再分别退回 TeX Gyre Termes 和黑体；楷体、仿宋退回宋体。为保证 Overleaf 上与 Word 效果一致，建议把这些字体一并放入 `fonts/`。

**参考文献没有出现**：确认编译器为 XeLaTeX 且已运行 Biber（Overleaf 自动处理；本地用 `latexmk`）。删除旧的 `.bbl`、`.bcf` 等辅助文件后重新编译通常可以解决。

**图片位置**：推荐使用 `\begin{figure}[!htbp]`，交给 LaTeX 自动排版。

## 更新记录

* 按学校《论文格式规范》重新整理全部格式，格式代码移入 `nnuthesis.sty`；
* 新增 LaTeX 封面（支持学术 / 专业学位、硕士 / 博士、第二导师）与独创性声明、使用授权声明页；
* 参考文献改用 biblatex + Biber（GB/T 7714-2015）；字体移入 `fonts/` 并支持自动回退；
* 增加了图目录、表目录、附录；
* 按章节拆分为 `pages/` 下的 tex 文件；
* 调整了参考文献、附录、成果页的顺序，与学校模板保持一致。

## 致谢

* 感谢计算机学院 [NLP LAB](https://www.overleaf.com/latex/templates/nan-jing-shi-fan-da-xue-yan-jiu-sheng-xue-wei-lun-wen-mo-ban/jfdftdvksrsr) 自然语言处理小组提供的原始模板；
* 学校对理工科 LaTeX 论文模板的支持有限，希望这个模板能帮大家省去调格式的麻烦。发现问题或有改进，欢迎提 Issue 或 Pull Request。
