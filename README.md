# 南京师范大学硕士学位论文 LaTeX 模板

本项目是南京师范大学硕士学位论文 LaTeX 模板，由地科院GNSS课题组进行修改。

本科生、博士请勿直接使用，使用需要根据学校格式规范进行修改。

**声明** 本模板是我在撰写硕士论文时根据计算机学院[NLP LAB](https://www.overleaf.com/latex/templates/nan-jing-shi-fan-da-xue-yan-jiu-sheng-xue-wei-lun-wen-mo-ban/jfdftdvksrsr)提供的模板按照[学校论文格式要求](http://lib.njnu.edu.cn/fuwu/20160620/1670.html)修改得到。由于本人水平有限，在修改时仅对我发现的和学校格式要求不一致，且我有修改能力的地方进行了改动
。因此，该模板不可避免会与学校标准word文档间存在一定差异。如果介意，请直接使用学院的word模板，或者在此模板基础上进一步修改。谢谢大家！

## 如何使用

推荐两种方式进行编辑和编译：

* [本地编译](#本地编译)
* [Overleaf 在线编译](#overleaf-在线编译)

### 本地编译

本地编译需要安装 TeX 发行版软件, 具体可参见武汉大学论文模板中的 [本地安装使用指南](https://github.com/mtobeiyf/whu-thesis/wiki/%E6%9C%AC%E5%9C%B0%E5%AE%89%E8%A3%85%E4%B8%8E%E7%BC%96%E8%AF%91)

### Overleaf 在线编译

[Overleaf](https://www.overleaf.com/) 是一个简洁的在线 LaTeX 编辑器。无需安装，实时共享，版本控制。该模板支持了 Overleaf 的在线编辑，可以从上面的模板链接直接创建自己的项目。

使用该模板时，需要设置 **XeLaTeX** 为编译器（参考文献由 **Biber** 处理，Overleaf 会自动调用；本地可用 `latexmk -xelatex paper_main.tex`），具体步骤请查看 [Overleaf 在线编辑](https://github.com/mtobeiyf/whu-thesis/wiki/Overleaf-%E5%9C%A8%E7%BA%BF%E7%BC%96%E8%BE%91)

## 注意事项

* **在线编译** 本模板的修改和编写是在Overleaf平台上进行的，~~考虑到毕业论文的体量，免费版本的Overleaf似乎不能满足文档的编译要求(免费版本有编译时间限制)~~（**经过测试免费版本可以满足要求**）因此如果遇到了编译超时的问题，可以考虑[支持Overleaf](https://www.overleaf.com/user/subscription/plans)或者使用[本地编译](#本地编译)；
* **封面、原创性声明和使用授权书** 封面和两页声明已经用 LaTeX 实现（`\makecover`、`\makedeclaration`），在 `paper_main.tex` 开头填写信息即可。若学院要求使用 Word 版本或需要放入签字扫描件，可改用 `\includepdf{...}` 引入对应 PDF（`cover/doc` 中保留了学校的 Word 原件）。

## 文件结构

* `paper_main.tex`：主文件，填写封面信息、调整章节顺序；
* `nnuthesis.sty`：全部格式设置（页面、字体、标题、页眉页脚、图表、目录、参考文献、封面、声明），一般无需修改；
* `pages/`：摘要、各章、附录、成果、致谢；
* `ref/paper.bib`：参考文献库；`figs/`：图片（`figs/cover/` 为封面用校名、校徽）；
* `fonts/`：随项目打包的字体。必需 `simsun.ttc`、`simhei.ttf`；可选放入 `simkai.ttf`（楷体，兼作中文斜体）、`simfang.ttf`（仿宋）、`times*.ttf`（Times New Roman）、`arial*.ttf`（Arial），缺失时自动使用系统字体或替代字体。

## 常用命令

| 命令 | 作用 |
| --- | --- |
| `\degree{硕士}` / `\degreetype{academic}` | 学位与类别；专业学位用 `professional`，并填写 `\degreeprefix`、`\professionalfield` |
| `\supervisor{}` / `\cosupervisor{}` | 导师（含职称）；第二导师可选 |
| `\makecover` / `\makedeclaration` | 生成封面 / 独创性声明与使用授权声明 |
| `\nnuchapter[页眉]{标题}` | 不编号的“章”（摘要、致谢等），自动加入目录并设置页眉；带 `*` 不进目录 |
| `\keywordsCN{}` / `\keywordsEN{}` | 中英文关键词 |
| `\nnuappendix{A}` | 附录 A，图表编号为 图A1、表A1 |
| `\upcite{key}` / `\cite{key}` | 上标引用 / 正文非上标引用 [1] |
| `\paragraph{（1）标题}` | 四级标题：宋体小四号加粗、独占一行、首行缩进 2 字符，不自动编号 |
| `nnupapers` 环境 | 在读期间成果列表（1. 2. 编号），可分“第一作者 / 其他作者”两组 |

## 格式说明

依据学校《论文格式规范》（理工科学术学位使用）样张整理：

* **页面**：A4，上下 2.54 cm，左右 3.17 cm；页眉宋体五号居中加横线（各章为“第1章  绪论”），页码宋体五号居中；摘要、目录用罗马数字页码，正文起用阿拉伯数字；
* **正文**：宋体小四号（西文 Times New Roman），两端对齐，首行缩进 2 字符，固定行距 20 磅；
* **标题**：章——黑体小三号加粗居中，段前段后 1 行，每章另起一页；节（1.1）——黑体四号顶左，段前段后 0.5 行；条（1.1.1）——黑体小四号顶左，段前段后 0.5 行；标题中的西文、数字用 Arial；
* **摘要、Abstract、目录、附录、参考文献、成果、致谢**：标题黑体三号加粗居中，段前段后 1 行；
* **图表**：图题、表题宋体五号居中；图题在图下（段前 0.5 行、段后 1 行），表题在表上（段前 1 行、段后 0.5 行）；表格内容五号字，推荐三线表；
* **目录**：章顶格，节缩进 2 字符，条缩进 4 字符；默认附图目录、表目录（规范样张中没有，不需要可在主文件中删去）；
* **参考文献**：biblatex + Biber，GB/T 7714-2015 顺序编码制（`gb7714-2015`），条目宋体小四号、行距 20 磅、段前段后 0 行；期刊论文有 DOI 时不重复显示 URL；
* **封面与声明**：按样张还原字体、字号和位置。

说明：Word 中“1 行”按默认网格 15.6 磅处理。规范中个别项目未作规定（如四级标题），模板给出了合理的默认值。浮动体版面比例已放宽（`\topfraction` 0.9 等），图表较多时不易被推到章末。

## 历史改动

* 增加了图目录、表目录、附录；
* 对原文档进行了拆分，按章节划分为tex文件，可以在/pages下找到它们；
* 调整了参考文献、附录、成果页的顺序，和学校模板保持一致；
* 按学校格式规范重新整理全部格式，格式代码移入 `nnuthesis.sty`；新增 LaTeX 封面与声明页。

## 题外话

* 感谢计算机学院[NLP LAB](https://www.overleaf.com/latex/templates/nan-jing-shi-fan-da-xue-yan-jiu-sheng-xue-wei-lun-wen-mo-ban/jfdftdvksrsr)自然语言处理小组的无私奉献，为我们提供了论文的原始模板；
* 学校对理工科论文模板(特别是Latex模板)的支持十分有限(几乎没有)，希望这个模板可以帮助大家解决论文写作过程中烦人的调格式问题，也欢迎大家积极修改，使模板变得更合规范、易使用。
