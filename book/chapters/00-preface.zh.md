# 前言

本书是植物蛋白组功能注释的学习笔记，与 gene-function-annotation 仓库配套使用。全书顺着注释流程推进，依次说明每一步要做什么、为什么要做、有哪些工具可选，以及拿到结果后如何判读。可运行的框架（F1、F2、F3、F5、F7）、加件与验收等级仍以仓库为准，具体规定见 [`README.zh.md`](../../README.zh.md)、[`docs/ROADMAP.md`](../../docs/ROADMAP.md) 和 [`docs/EVALUATION.md`](../../docs/EVALUATION.md)。本书不改变默认框架。

![Functional annotation route](../../docs/figures/guide/function_route_map_v2.png)

*图：本仓库的功能注释路线：F0 蛋白质控、框架 F1（DIAMOND 比对 Swiss-Prot、eggNOG-mapper、InterProScan）、合并成 `merged_function_table.tsv`、功能质控与发布。可选加件（F4、F6、F8、F9）在合并时并入；其他框架（F2、F3、F5）和多基因组入口 F7 也在合并处汇合。示意图，据 `docs/ROADMAP.md` 与 README 为本仓库绘制；可编辑 SVG：[`function_route_map_v2.svg`](../../docs/figures/guide/function_route_map_v2.svg)。*

## 怎么读

全书从基本概念起步。第 1 章交代推断功能的三条路径，介绍词表（GO、KEGG、MapMan）与证据代码，并解释注释错误为何会扩散。第 2 至 16 章对应主页目录的类型小节，一节一章。各章体例统一，先给出主页该节的说明，再逐一列出每个工具的论文、实验室、权威度与一句评价，最后汇集这一步的评测证据。

后四章回到整套流程本身。第 17 章讲可视化，第 18 章说明如何选择框架与加件，第 19 章汇总常见问题和质控要点，第 20 章用 `examples/plant_sim/01_vitis_s1_s7/` 中的葡萄教学例子把全流程完整走一遍。附录 A 为术语表，置于书末备查。

![Grapevine](../../figures/external/P_vitis_airen_vine.jpg)

*图：葡萄（Vitis vinifera ‘Airén’）植株，本书的教学实例物种。图片：[Airén vine.jpg](https://commons.wikimedia.org/wiki/File:Airén_vine.jpg)，BodegasAmbite，公有领域，来自 Wikimedia Commons。*

## 出处与标注

书中每项论断均有出处，依据带 DOI 的论文或本仓库中的文件。凡标为“作者摘要原句”的引文，仅反映工具作者在论文摘要中的自述，不能当作独立结果。独立结果来自 CAFA3（[doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)）和 Quest for Orthologs（[doi:10.1038/nmeth.3830](https://doi.org/10.1038/nmeth.3830)）这类社区评测。各工具的权威度与被引次数取自 OpenAlex（2026-11-25 取数）。被引多只说明用的人多，不等于最准确。如需更细致的仓库流程中文讲解，可查阅 [`docs/zh/`](../../docs/zh/README.md)。