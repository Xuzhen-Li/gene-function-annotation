# 《植物基因功能注释学习笔记：以葡萄为例》

# 前言

本书是植物蛋白组功能注释的学习笔记，与 gene-function-annotation 仓库配套使用。全书顺着注释流程推进，依次说明每一步要做什么、为什么要做、有哪些工具可选，以及拿到结果后如何判读。可运行的框架（F1、F2、F3、F5、F7）、加件与验收等级仍以仓库为准，具体规定见 [`README.zh.md`](../README.zh.md)、[`docs/ROADMAP.md`](../docs/ROADMAP.md) 和 [`docs/EVALUATION.md`](../docs/EVALUATION.md)。本书不改变默认框架。

![Functional annotation route](../docs/figures/guide/function_route_map_v2.png)

*图：本仓库的功能注释路线：F0 蛋白质控、框架 F1（DIAMOND 比对 Swiss-Prot、eggNOG-mapper、InterProScan）、合并成 `merged_function_table.tsv`、功能质控与发布。可选加件（F4、F6、F8、F9）在合并时并入；其他框架（F2、F3、F5）和多基因组入口 F7 也在合并处汇合。示意图，据 `docs/ROADMAP.md` 与 README 为本仓库绘制；可编辑 SVG：[`function_route_map_v2.svg`](../docs/figures/guide/function_route_map_v2.svg)。*

## 怎么读

全书从基本概念起步。第 1 章交代推断功能的三条路径，介绍词表（GO、KEGG、MapMan）与证据代码，并解释注释错误为何会扩散。第 2 至 16 章对应主页目录的类型小节，一节一章。各章体例统一，先给出主页该节的说明，再逐一列出每个工具的论文、实验室、权威度与一句评价，最后汇集这一步的评测证据。

后四章回到整套流程本身。第 17 章讲可视化，第 18 章说明如何选择框架与加件，第 19 章汇总常见问题和质控要点，第 20 章用 `examples/plant_sim/01_vitis_s1_s7/` 中的葡萄教学例子把全流程完整走一遍。附录 A 为术语表，置于书末备查。

![Grapevine](../figures/external/P_vitis_airen_vine.jpg)

*图：葡萄（Vitis vinifera ‘Airén’）植株，本书的教学实例物种。图片：[Airén vine.jpg](https://commons.wikimedia.org/wiki/File:Airén_vine.jpg)，BodegasAmbite，公有领域，来自 Wikimedia Commons。*

## 出处与标注

书中每项论断均有出处，依据带 DOI 的论文或本仓库中的文件。凡标为“作者摘要原句”的引文，仅反映工具作者在论文摘要中的自述，不能当作独立结果。独立结果来自 CAFA3（[doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)）和 Quest for Orthologs（[doi:10.1038/nmeth.3830](https://doi.org/10.1038/nmeth.3830)）这类社区评测。各工具的权威度与被引次数取自 OpenAlex（2026-11-25 取数）。被引多只说明用的人多，不等于最准确。如需更细致的仓库流程中文讲解，可查阅 [`docs/zh/`](../docs/zh/README.md)。


# 第 1 章 概念与原理

## 1.1 功能注释产出什么

结构注释确定了基因的坐标与外显子边界，却不说明蛋白在细胞内承担什么工作。功能注释负责补齐这一环。它为结构发布版的每条蛋白赋予可读名称、Gene Ontology（GO）条目、KEGG 直系同源和通路以及蛋白结构域与家族归属，在植物基因组项目中还可以按需加入 MapMan 类别、NLR 或转录因子家族等分类结果（参见主页“概述”）。

这套流程的输入是每个基因对应一条代表序列的 `proteins.faa`，最终产物则是整合后的 `merged_function_table.tsv`（参见主页“蛋白之外还需要的数据”）。至于找基因和修改 GFF，都在 gene-structure-annotation 中完成。功能注释不改动基因结构。

![Frederick Sanger](../figures/external/P_sanger_nlm.jpg)

*图：弗雷德里克·桑格（Frederick Sanger），蛋白质和 DNA 测序方法的开创者。图片：[Frederick Sanger2.jpg](https://commons.wikimedia.org/wiki/File:Frederick_Sanger2.jpg)，Unknown author, U.S. National Library of Medicine，公有领域，来自 Wikimedia Commons。*

![Christiane Nüsslein-Volhard](../figures/external/P_nussleinvolhard_2018.jpg)

*图：克里斯蒂安娜·纽斯林-沃尔哈德（Christiane Nüsslein-Volhard），她在模式生物中的遗传筛选影响了基因研究的方式。图片：[Presidential Lecture Series2- Dr. Christiane Nüsslein-Volhard (44327292594).jpg](https://commons.wikimedia.org/wiki/File:Presidential_Lecture_Series2-_Dr._Christiane_Nüsslein-Volhard_(44327292594).jpg)，OIST，CC BY 2.0，来自 Wikimedia Commons。*

## 1.2 推断功能的三条路

逐一靠实验鉴定全基因组蛋白并不现实。计算功能注释长期依托三条经典路径，分别从全局序列相似性、局部保守特征和直系同源关系切入。最直接的做法，是借助高速比对器把待测蛋白组比对到 Swiss-Prot 等人工校对数据库。在工具性能上，DIAMOND v2 作者称可在数小时内完成生命之树规模的搜索，灵敏度与 BLASTP 相当（[doi:10.1038/s41592-021-01101-x](https://doi.org/10.1038/s41592-021-01101-x)）。参考库的质量同样制约这条路径的上限，UniProtKB 依据文献人工校对持续补充功能信息，并正在把序列限定为高质量、非冗余的参考蛋白组（[doi:10.1093/nar/gkae1010](https://doi.org/10.1093/nar/gkae1010)）。

许多蛋白在漫长演化中全长序列已经高度分歧，局部催化位点或结构域却依然保守。第二条路因此转向特征签名与结构域。InterPro 整合多个成员数据库的签名，将序列归入对应家族，预测结构域和位点，并映射到 GO（[doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)）；在大规模分析中，研究者通过 InterProScan 在本地对大量序列运行这些签名（[doi:10.1093/bioinformatics/btu031](https://doi.org/10.1093/bioinformatics/btu031)）。第三条路借助直系同源关系转移注释，用来减少旁系同源扩张引发的功能偏离。eggNOG-mapper 通过预先计算的直系同源关系完成注释传递（[doi:10.1093/molbev/msab293](https://doi.org/10.1093/molbev/msab293)），其配套的 eggNOG 6.0 数据库覆盖了 12,535 个参考物种（[doi:10.1093/nar/gkac1022](https://doi.org/10.1093/nar/gkac1022)）。

近年来的新方法突破了纯序列比对的局限。蛋白语言模型与三维结构检索陆续加入注释体系，在传统序列相似性衰减时仍能提供推断线索。FANTASIA 应用于约 1,000 个动物蛋白组时，为同源方法未能注释的蛋白中最多 50% 预测了功能（[doi:10.1038/s42003-025-08651-2](https://doi.org/10.1038/s42003-025-08651-2)）。在三维结构方向上，AlphaFold DB 已收录超过 2.14 亿个预测结构（[doi:10.1093/nar/gkad1011](https://doi.org/10.1093/nar/gkad1011)），而 Foldseek 搜索结构的速度比旧的结构比对工具快四到五个数量级，使全蛋白组尺度的三维检索具备实用效率（[doi:10.1038/s41587-023-01773-0](https://doi.org/10.1038/s41587-023-01773-0)）。

![Three F1 evidence lines merged into one row](../docs/figures/guide/function_evidence_merge_v2.png)

*图：一条蛋白的三条 F1 证据如何合成 `merged_function_table.tsv` 中的一行：每个 GO 词条都保留给出它的来源，机器预测一律标 IEA。数值取自 `testdata/function_aggregate/expected/merged_function_table.tsv` 中的模拟测试行 FAKE_g0001，不是真实基因；示意图，为本仓库绘制。*

![DNA to protein or ncRNA](../figures/external/SCH_GSA_08_dna_to_protein_or_ncrna.png)

*图：DNA 转录为 mRNA 再翻译成蛋白，或转录为非编码 RNA；两条路径都产生有功能的产物。图片：[DNA to protein or ncRNA.svg](https://commons.wikimedia.org/wiki/File:DNA_to_protein_or_ncRNA.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

## 1.3 词表与证据

自由文本式的名称描述难以跨物种检索，也无法直接参与统计检验，因此功能注释普遍采用受控词表。GO 是描述基因功能的标准资源，体系本身定期更新（[doi:10.1093/nar/gkaf1292](https://doi.org/10.1093/nar/gkaf1292)），其功能预测按分子功能、生物过程和细胞组分三个方面分别评测（[doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)）。词条之外，证据来源同样必须可查。Evidence and Conclusion Ontology 专门记录每条注释背后的证据类型，便于追溯依据（[doi:10.1093/nar/gkab1025](https://doi.org/10.1093/nar/gkab1025)）。据此，本仓库对机器预测的 GO 和 EC 一律保持 IEA（电子注释推断）代码（参见主页“通用注意事项”）。

![Gene Ontology DAG hierarchies and true-path propagation](../figures/external/GFA_01_S05_go_dag_three_ontologies_true_path.png)

*图：基因本体（GO）三个独立本体（分子功能 MF、生物学过程 BP、细胞组分 CC）的有向无环图（DAG）层级结构示意。子术语可通过 is_a 或 part_of 关系连接到多个父节点，并按真路径规则（true-path rule）将叶节点注释自动向上传递至全部祖先节点。示意图，为本仓库绘制。*

代谢通路与植物分类各有专用框架。在 KEGG 体系里，每个 KEGG Ortholog（KO）都是通用基因标识，通路图则是由 KO 节点构成的网络（[doi:10.1093/nar/gkae909](https://doi.org/10.1093/nar/gkae909)）。在自动分配环节，KofamKOALA 结合 profile HMM 和预先计算的自适应阈值，为输入序列判定对应的 KO（[doi:10.1093/bioinformatics/btz859](https://doi.org/10.1093/bioinformatics/btz859)）。面向植物研究场景，MapMan4 提供了专门的蛋白分类框架，并配套 Mercator 工具实现自动注释（[doi:10.1016/j.molp.2019.01.003](https://doi.org/10.1016/j.molp.2019.01.003)）。

![InterPro coverage of UniProtKB](../figures/external/interpro2025_fig1_uniprotkb_coverage.jpg)

*图：InterPro 对 UniProtKB 序列的覆盖随时间的变化，以及氨基酸残基按覆盖类型的构成。引自 Blum et al. 2025，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)，CC BY 4.0，未作修改。*

## 1.4 错误为什么要紧

一旦公共数据库中的某条序列获得错误描述，后续依赖同源转移的项目就会把这项偏差不断复制下去。一项针对 37 个酶家族的评估发现，GenBank NR、TrEMBL 和 KEGG 的错误注释率平均为 5% 至 63%，而人工校对的 Swiss-Prot 接近 0%，多数错误来自对分子功能的过度预测（[doi:10.1371/journal.pcbi.1000605](https://doi.org/10.1371/journal.pcbi.1000605)）。盲测结果同样说明预测仍有明显局限。CAFA3 评测发现，分子功能和生物过程的预测只略有进步，细胞组分没有进步（[doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)）；在词表层级上，很具体的 GO 条目比宽泛条目更难预测（[doi:10.1101/gr.280816.125](https://doi.org/10.1101/gr.280816.125)）。因此，本仓库将预测标签始终标为预测，并在 METHODS 中记录所用数据库版本。

## 1.5 先结构后功能

功能标签会直接继承基因模型的所有错误，上游蛋白组一旦残缺或失真，后续比较分析也会随之偏离。已有研究表明，对同一批基因组采用不同的注释来源，推导出的直系同源结果会明显不同（[doi:10.1093/bioinformatics/btaf365](https://doi.org/10.1093/bioinformatics/btaf365)）。仓库因此把质控关口设在最前面。流程启动前先做 F0 蛋白 BUSCO 检查，蛋白组质量偏低就直接退回结构注释环节修正，不在功能注释阶段就地修补（参见 `examples/plant_sim/01_vitis_s1_s7/plan.md` 与主页“所需数据”）。

## 1.6 跨基因组的直系同源

在多物种比较中，准确划分直系同源基因是跨基因组整合功能的前提。算法很难兼得高精确率与高召回率。Quest for Orthologs 服务曾用 20 个基准评测了 15 种直系同源推断方法，直观呈现了不同策略在这两项指标间的取舍（[doi:10.1038/nmeth.3830](https://doi.org/10.1038/nmeth.3830)）。随着推断框架的演进，工具精度仍在提升，OrthoFinder 3 称其直系同源组准确度比上一版相对提高了 7%（[doi:10.1101/2025.07.15.664860](https://doi.org/10.1101/2025.07.15.664860)）。面对多基因组面板时，逐一注释全部基因既耗时又冗余，因此本仓库在 F7 框架下只注释直系同源组的代表序列，免去对每个基因重复注释的开销（参见主页“通用注意事项”）。

![Orthologs, paralogs and analogs](../figures/external/SCH_GFA_02_ortholog_paralog_analog.png)

*图：直系同源、旁系同源和异源同源，由基因复制和物种形成事件区分。图片：[Ortholog paralog analog examples.svg](https://commons.wikimedia.org/wiki/File:Ortholog_paralog_analog_examples.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

## 1.7 定位与拓扑

蛋白的空间定位同样决定其生理功能。序列前端的分选信号与跨膜结构，为预测蛋白在细胞内的去向和膜整合方式提供了直接线索。针对 N 端分选信号，SignalP 6.0 能识别全部五类信号肽（[doi:10.1038/s41587-021-01156-3](https://doi.org/10.1038/s41587-021-01156-3)），TargetP 2.0 识别通往分泌途径、线粒体和叶绿体的 N 端信号，便于判断植物细胞器蛋白的归属（[doi:10.26508/lsa.201900429](https://doi.org/10.26508/lsa.201900429)）。在整体定位与膜拓扑层面，DeepLoc 2.1 预测亚细胞定位和膜蛋白类型（[doi:10.1093/nar/gkae237](https://doi.org/10.1093/nar/gkae237)），DeepTMHMM 则预测 α 螺旋和 β 桶跨膜蛋白的拓扑（[doi:10.1101/2022.04.08.487609](https://doi.org/10.1101/2022.04.08.487609)）。

## 1.8 富集分析

整理完注释表后，富集检验是最常见的下游统计手段，用来判断目标基因列表是否比背景更常带有某些功能标签。实际应用中有两处常见隐患。在 RNA-seq 数据上，标准方法存在固有偏差，因为长转录本和高表达转录本更容易被检出，从而推高这些基因进入差异列表的概率（[doi:10.1186/gb-2010-11-2-r14](https://doi.org/10.1186/gb-2010-11-2-r14)）。检验产出较长的 GO 列表后，由于层级条目冗余度高，往往还需要按语义相似性做归纳整理（[doi:10.1371/journal.pone.0021800](https://doi.org/10.1371/journal.pone.0021800)）。背景应统一使用完整的发布基因集（参见主页“所需数据”）。


# 第 2 章 同源搜索

同源搜索是基因功能注释的起点。在注释流程框架的 F1 步骤中，研究者通过序列相似性比对为预测蛋白寻找进化同源体，从而初步推断其分子功能。本章对应仓库中的[主页第 1 节](../README.zh.md#section-1)，涵盖该节的方法说明、评测要点，以及列出原始论文、所属实验室、权威度与评价的完整工具表，文内链接均指回仓库。启动 F1 检索之前，运行环境须预先配置本地 DIAMOND 或 BLAST 参考数据库。参考库通常选用人工审校质量较高的 Swiss-Prot，或经书面说明、质量相当的同等级库。无论选用何种参考集，数据库版本号都必须完整记入 METHODS 部分，以保证注释结果可复现；不同应用场景对应的数据配置可参见[按场景列出的数据需求](../README.zh.md#data-needs)。

按算法原理与应用场景划分，同源搜索工具可分为快速两两搜索、谱搜索和语言模型远缘同源三类。快速两两搜索直接比较单条查询序列与数据库中的目标序列，代表工具包括 DIAMOND (v2)、MMseqs2 与 BLAST+。这一层级的工具彼此可替代。在 F1 常规流程中，默认选用 DIAMOND (v2)，其高灵敏度模式（如 `--ultra-sensitive`）在大幅提速的同时可达到与 BLASTP 相近的检出灵敏度，能在数小时内完成生命之树尺度的蛋白比对。需要处理序列聚类或超大蛋白数据集时，通常改用支持 CPU 与 GPU 计算的 MMseqs2；基于同一套代码实现的 MMseqs2-GPU（doi:10.1038/s41592-025-02819-8）还能加快 ColabFold 的多序列比对构建。仅需开展小规模参考核对时，直接调用 NCBI 命令行工具集 BLAST+（含 `blastp` 与 `makeblastdb`）即可完成对照验证。

![DIAMOND speed and sensitivity](../docs/figures/guide/published/diamond_2021_fig1.png)

*图：DIAMOND、MMseqs2 等各搜索模式相对 BLASTP 的加速倍数与比对灵敏度（a），以及每条查询的错误数与蛋白家族覆盖度的关系（b）。原图未修改，引自 Buchfink B、Reuter K、Drost H-G（2021），Sensitive protein alignments at tree-of-life scale using DIAMOND，Nature Methods 18:366-368，Fig. 1，doi:10.1038/s41592-021-01101-x，PMC8026399，许可 CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)。*

![Homology search and ortholog assignment beyond E-value alone](../figures/external/GFA_02_S07_homology_search_ortholog_coverage_rbh.png)

*图：同源搜索与直系同源判定的关键指标对比。真正的全长直系同源应同时具备高序列覆盖度与双向最佳匹配（RBH）；若仅看 E 值或局部高相似度，容易把仅共享单个保守结构域（如激酶结构域）的多结构域旁系同源误判为直系同源。示意图，为本仓库绘制。*

单纯依赖两两序列比对存在灵敏度上限。当两个同源蛋白分化时间较长、整体序列一致性持续走低时，单条序列之间的局部打分容易淹没在随机背景噪声中。若先将同一蛋白家族的已知成员构建为多序列比对，不同位点的进化约束差异便会清晰显现：维持蛋白折叠或功能界面的位点高度保守，其余区域则允许较多氨基酸替换与插入缺失。将这种位点特异性保守模式写成统计模型，便构成谱搜索识别远缘同源关系的方法基础。

![Multiple sequence alignment](../figures/external/SCH_GFA_03_multiple_sequence_alignment_histone.png)

*图：哺乳动物组蛋白的多序列比对，标出了保守残基。图片：[Histone Alignment.png](https://commons.wikimedia.org/wiki/File:Histone_Alignment.png)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

谱搜索与快速两两搜索在注释流程中构成互补关系，常用工具为 HMMER 3 与 HH-suite3。HMMER 3 以 profile HMM 刻画蛋白家族的位点替换与空位分布，提供 `hmmscan`、`hmmsearch` 和 `jackhmmer` 等程序，专门承担 Pfam 式的序列对谱检索；相较于前代 HMMER2，HMMER 3 在灵敏度大幅提升的同时将运算速度加快了 100 至 1000 倍。对于常规序列对谱检索仍难以定位同源关系的疑难蛋白，则需要进一步动用 HH-suite3。该工具集通过 `HHblits` 与 `HHsearch` 执行 HMM-HMM 谱对谱比对，同时利用查询侧与目标侧的进化谱信息，能够检出序列高度分化的远缘同源体。迭代式谱搜索的计算开销依然较高。当数据库规模持续扩大时，传统 BLAST 与迭代检索工具 JackHMMER 的耗时随之急剧攀升，这也推动了 MMseqs2-GPU 等 GPU 加速方案的发展，使其在运行时间上明显快于 BLAST、JackHMMER 与常规 CPU 模式。

![MMseqs2-GPU runtimes](../figures/external/mmseqs2gpu2025_fig2_runtimes.jpg)

*图：MMseqs2-GPU 同源搜索与 BLAST、JackHMMER 及 CPU 模式的运行时间比较。引自 Kallenborn et al. 2025，《Nature Methods》，图 2，[doi:10.1038/s41592-025-02819-8](https://doi.org/10.1038/s41592-025-02819-8)，CC BY 4.0，未作修改。*

即便完成 DIAMOND 两两检索与 HMMER 谱搜索，新测序基因组中仍会残留一部分缺乏命中的未知蛋白。针对这部分高度分化的序列，基于蛋白语言模型的远缘同源工具提供了第三类检索方法，代表软件包括 PLMSearch、pLM-BLAST 与 Dense Homolog Retriever (DHR)。三款工具彼此可替代。PLMSearch 通过比对蛋白语言模型生成的嵌入表示识别远缘同源蛋白，能检出在低序列一致性条件下被 BLAST 和 DIAMOND 遗漏的命中，并在秒级时间内完成数百万对查询与目标蛋白的检索，速度接近 MMseqs2，灵敏度提高三倍以上且可与主流结构比对方法相比。pLM-BLAST 对逐残基语言模型嵌入执行局部比对，既能检出远缘同源关系，又能定位匹配区域；基准测试表明，无论在高于 50% 的高一致性区间，还是低于 30% 的高度分化区间，其准确度均与 HHsearch 相当，运行速度明显更快。Dense Homolog Retriever (DHR) 将蛋白语言模型与稠密检索技术结合，兼顾速度与灵敏度，同时可为结构预测构建多序列比对。在使用策略上，这类方法仅用于经 DIAMOND 和 HMMER 检索后仍无命中的蛋白，所得结果须作为独立证据类别单独报告，不得与传统比对结果混同。

现代同源搜索工具虽在工程上持续提速，其底层思想仍源自经典算法传统。启发式局部比对让全库蛋白检索摆脱了严格动态规划的算力束缚，这一路径离不开 BLAST 作者之一、曾任 NCBI 主任的戴维·利普曼（David Lipman），以及序列比对与基因组组装算法研究者吉恩·迈尔斯（Gene Myers）的早期工作。多序列比对则由德斯·希金斯（Des Higgins）开发的 Clustal 程序普及开来，直接推动了保守位点识别与谱搜索模型的发展。以下肖像记录了三位奠基者。

![David Lipman](../figures/external/P_lipman_2013.jpg)

*图：戴维·利普曼（David Lipman），BLAST 的作者之一，曾任 NCBI 主任。图片：[Paul Ginsparg and David Lipman (cropped).jpg](https://commons.wikimedia.org/wiki/File:Paul_Ginsparg_and_David_Lipman_(cropped).jpg)，Brian Glanz / Open Science Federation，CC BY 2.0，来自 Wikimedia Commons。*

![Des Higgins](../figures/external/P_deshiggins_ismb2015.jpg)

*图：德斯·希金斯（Des Higgins），Clustal 多序列比对程序的作者。图片：[Des Higgins ISMB 2015.jpg](https://commons.wikimedia.org/wiki/File:Des_Higgins_ISMB_2015.jpg)，ismb，CC BY 2.0，来自 Wikimedia Commons。*

![Gene Myers](../figures/external/P_genemyers_ismb2014.jpg)

*图：吉恩·迈尔斯（Gene Myers），序列比对和基因组组装算法的研究者。图片：[Gene Myers ISMB 2014.jpg](https://commons.wikimedia.org/wiki/File:Gene_Myers_ISMB_2014.jpg)，ismb，CC BY 2.0，来自 Wikimedia Commons。*

下表汇总了本章涉及的八款同源搜索工具，逐项列出其流程角色、用途与适用时机、原始论文、通讯作者与所属机构、权威度档位及被引次数，以及文献与代码仓库的评价依据。表内各条目的单句简介均译自英文目录，英文原句见英文版 README。实际选型可直接按需查表。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [BLAST+](https://blast.ncbi.nlm.nih.gov/) | 备选 | NCBI BLAST 命令行工具集（含 blastp、makeblastdb）。 | [BMC Bioinformatics 2009](https://doi.org/10.1186/1471-2105-10-421) | Thomas Madden (National Institutes of Health) | 标准 · 25016 次 | 无摘要或仓库说明可引；见原文 |
| [DIAMOND (v2)](https://github.com/bbuchfink/diamond) | 默认（F1） | 高速蛋白序列比对工具，支持类 BLAST 的高灵敏度模式（`--ultra-sensitive`）。 | [Nature Methods 2021](https://doi.org/10.1038/s41592-021-01101-x) | Hajk‐Georg Drost (Max Planck Institute for Developmental Biology) | 标准 · 5873 次 | 作者摘要原句：“Here, we introduce an improved version of DIAMOND that greatly exceeds previous search performances and harnesses supercomputing to perform tree-of-life scale protein alignments in hours, while matching the sensitivity of the gold standard BLASTP.”；GitHub 最后提交 2026-11 |
| [MMseqs2](https://github.com/soedinglab/MMseqs2) | 备选 | 快速、高灵敏度的蛋白序列搜索与聚类工具。GPU 加速版（MMseqs2-GPU，doi:10.1038/s41592-025-02819-8）基于同一套代码，并能加速 ColabFold 的多序列比对。 | [Nature Biotechnology 2017](https://doi.org/10.1038/nbt.3988) | Johannes Söding (Max Planck Institute for Biophysical Chemistry) | 标准 · 5716 次 | GitHub 最后提交 2026-11 |
| [HMMER 3](https://github.com/EddyRivasLab/hmmer) | 备选 | 基于 profile HMM 的同源搜索工具（含 hmmscan、hmmsearch、jackhmmer）。 | [PLoS Computational Biology 2011](https://doi.org/10.1371/journal.pcbi.1002195) | Sean R. Eddy (Howard Hughes Medical Institute) | 标准 · 7895 次 | 作者摘要原句：“HMMER3 is substantially more sensitive and 100- to 1000-fold faster than HMMER2.”；GitHub 最后提交 2026-10 |
| [HH-suite3](https://github.com/soedinglab/hh-suite) | 备选 | 用于远缘同源检测的 HMM-HMM 比对工具（含 HHblits、HHsearch）。 | [BMC Bioinformatics 2019](https://doi.org/10.1186/s12859-019-3019-7) | Johannes Söding (Max Planck Institute for Biophysical Chemistry) | 标准 · 1253 次 | GitHub 最后提交 2026-10 |
| [PLMSearch](https://github.com/maovshao/PLMSearch) | 备选 | 通过比对蛋白语言模型嵌入检测远缘同源蛋白；能检出低序列一致性下被 BLAST 和 DIAMOND 遗漏的命中。 | [Nature Communications 2024](https://doi.org/10.1038/s41467-024-46808-5) | Jianyi Yang (Shandong University) +1 | 成熟 · 125 次 | 作者摘要原句：“Extensive experimental results show that PLMSearch can search millions of query-target protein pairs in seconds like MMseqs2 while increasing the sensitivity by more than threefold, and is comparable to state-of-the-art structure search methods.”；GitHub 最后提交 2025-09 |
| [pLM-BLAST](https://github.com/labstructbioinf/pLM-BLAST) | 备选 | 对逐残基语言模型嵌入执行局部比对，用于检测远缘同源关系并定位匹配区域。 | [Bioinformatics 2023](https://doi.org/10.1093/bioinformatics/btad579) | Stanisław Dunin-Horkawicz (Max Planck Institute for Biology) | 较新 · 96 次 | 作者摘要原句：“Our benchmarks reveal that pLM-BLAST maintains a level of accuracy on par with HHsearch for both highly similar sequences (with >50% identity) and markedly divergent sequences (with <30% identity), while being significantly faster.”；GitHub 最后提交 2026-10 |
| [Dense Homolog Retriever (DHR)](https://github.com/ml4bio/Dense-Homolog-Retrieval) | 备选 | 基于稠密检索的远缘同源搜索工具，兼顾速度与灵敏度；同时可为结构预测构建多序列比对。 | [Nature Biotechnology 2024](https://doi.org/10.1038/s41587-024-02353-6) | Siqi Sun (Fudan University) +2 | 较新 · 58 次 | 作者摘要原句：“Here, we offer an ultrafast, highly sensitive method, dense homolog retriever (DHR), for detecting homologs on the basis of a protein language model and dense retrieval techniques.”；GitHub 最后提交 2026-06 |


# 第 3 章 参考序列与本体数据库

蛋白功能注释离不开外部参考资源。序列搜索与基因命名步骤所需的参考序列及本体数据库，直接决定了下游注释的精度与可重复性。启动流程前，研究人员必须准备好 UniProt、GO、eggNOG 以及 InterPro 成员库等数据库文件本体，同时锁定对应的版本号。这些信息无法仅凭待测蛋白序列推算出来，具体配置可对照[按场景列出的数据需求](../README.zh.md#data-needs)。全章内容对应仓库[主页第 2 节](../README.zh.md#section-2)，正文按功能分组说明各类互补资源的分工与评测要点，文末列出包含原始论文、实验室、权威度和评价的完整工具表，文中相对链接均指回仓库。

第一类资源是彼此互补的序列检索库，涵盖 UniProt 2025、UniRef、TAIR、Ensembl Plants 与 Carbon Annotation Database (CADB)。选库时须权衡精度与覆盖度。在 F1 阶段，流程通常使用 DIAMOND 将待测序列比对至 Swiss-Prot，以获取高可信度的同源线索；若需更广的覆盖范围，则转向按序列相似性聚类的 UniRef（UniRef100/90/50），该库通过增加序列长度重叠阈值提升了非冗余度与簇内同质性。人工审校的基因名称主要取自 TAIR 与 Swiss-Prot，前者维护着人工审定的拟南芥基因功能与命名体系，是植物基因命名的常用参照。Swiss-Prot 与 TrEMBL 均归属 UniProt 体系，UniProt 2025 正持续调整生产流程，将 UniProtKB 中的序列限定于高质量、非冗余的参考蛋白组；撰写 METHODS 部分时，建议直接引用最新的《Nucleic Acids Research》年度更新论文。对于植物谱系比较与广谱真核检索，Ensembl Plants 提供植物基因组、基因树与投射注释，Carbon Annotation Database (CADB) 则收录了 Carbon-A 预测的约 48k 个 GenBank 真核组装的蛋白编码位点与蛋白序列，可供跨物种同源搜索时补充调用。

第二类资源由相互补充的特征与家族数据库构成，包括 Pfam (2025)、InterPro 2025 与 eggNOG 6。全长比对常会遗漏远缘同源物。在保守结构域扫描中，Pfam 与 InterPro 共同支撑 InterProScan 的运行。Pfam (2025) 是常用的蛋白家族 HMM 库，现已并入 InterPro 体系，其 2025 年论文介绍了 AI 辅助的蛋白家族构建方法。作为综合特征数据库，InterPro 2025（101.0 版）汇总了各成员库的特征模型，并新增 AI 辅助整理的 Pfam 家族与基于三维结构的视图。下方两幅图分别展示了 InterPro 对 UniProtKB 序列与残基覆盖度的长期增长趋势，以及 AI 自动生成并经人工审核后的 InterPro 条目形态。

![InterPro coverage of UniProtKB](../figures/external/interpro2025_fig1_uniprotkb_coverage.jpg)

*图：InterPro 对 UniProtKB 序列的覆盖随时间的变化，以及氨基酸残基按覆盖类型的构成。引自 Blum et al. 2025，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)，CC BY 4.0，未作修改。*

![InterPro AI-generated entry](../figures/external/interpro2025_fig2_ai_entry_example.jpg)

*图：由 AI 注释自动生成、后经人工审核的 InterPro 条目页面。引自 Blum et al. 2025，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)，CC BY 4.0，未作修改。*

在特征与家族体系中，eggNOG 6 负责直系同源分组与功能迁移，直接支撑 eggNOG-mapper 的运行。该库按分类层级组织直系同源组。版本 6.0 将覆盖范围扩大至 12 535 个参考物种，同时扩充了功能注释内容并新增了多项分析功能。借助层级化的直系同源关系，注释流程能够更细致地区分直系同源与旁系同源，减少跨支系误注释。下图给出了 eggNOG v6 与 v7 中功能同源组的 F-score 分布，可用于评估版本演进中的功能同源组准确性。

![eggNOG functional group F-scores](../figures/external/eggnogv7_fig2_functional_og_fscores.jpg)

*图：eggNOG v6 与 v7 中功能同源组的 F-score 分布。引自 Hernández-Plaza et al. 2026，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkaf1249](https://doi.org/10.1093/nar/gkaf1249)，CC BY 4.0，未作修改。*

第三类互补资源由本体、反应与网络数据库组成，包含 Gene Ontology knowledgebase (2026)、Rhea 与 STRING (2025)。功能解释还需要本体与网络背景。Gene Ontology knowledgebase (2026) 会定期更新和改进，其 2026 年《Nucleic Acids Research》发布论文还附有一篇更正声明（doi 10.1093/nar/gkag678），因此在流程部署与富集分析中必须锁定 GO 版本，避免词条变更造成统计口径偏移。涉及精确生化反应时，应采用经专家审校的 Rhea 数据库，它服务于 UniProt 的酶功能注释，负责将 EC 编号关联至具体化学反应。若分析需要互作网络背景，则可调用覆盖数千个基因组（含葡萄属）的 STRING (2025)，该库支持基于网络的功能推断与富集分析，新版还改进了聚类网络注释并提供可下载的网络嵌入，便于后续开展机器学习建模与跨物种蛋白信息迁移。

公共参考库需要长期稳定的团队维护。从序列检索框架到蛋白家族模型与互作网络平台，本章收录的标准数据库大多依托国际研究机构持续更新。以下三位学者分别在各自方向上推动了这类公共资源的建设：亚历克斯·贝特曼（Alex Bateman）在 EMBL-EBI 负责 Pfam 和 Rfam，戴维·利普曼（David Lipman）是 BLAST 的作者之一并曾任 NCBI 主任，皮尔·博克（Peer Bork）则是 eggNOG 和 STRING 的主要开发者。

![Alex Bateman](../figures/external/P_alexbateman_ismb2013.jpg)

*图：亚历克斯·贝特曼（Alex Bateman），EMBL-EBI 的 Pfam 和 Rfam 负责人。图片：[Alex Bateman ISMBECCB 2013.jpg](https://commons.wikimedia.org/wiki/File:Alex_Bateman_ISMBECCB_2013.jpg)，ismb，CC BY 2.0，来自 Wikimedia Commons。*

![David Lipman](../figures/external/P_lipman_2013.jpg)

*图：戴维·利普曼（David Lipman），BLAST 的作者之一，曾任 NCBI 主任。图片：[Paul Ginsparg and David Lipman (cropped).jpg](https://commons.wikimedia.org/wiki/File:Paul_Ginsparg_and_David_Lipman_(cropped).jpg)，Brian Glanz / Open Science Federation，CC BY 2.0，来自 Wikimedia Commons。*

![Peer Bork](../figures/external/P_peerbork_commons_2013.jpg)

*图：皮尔·博克（Peer Bork），eggNOG 和 STRING 的主要开发者。图片：[Peer Bork.jpg](https://commons.wikimedia.org/wiki/File:Peer_Bork.jpg)，Konrad Foerstner，CC BY 3.0，来自 Wikimedia Commons。*

下表整理了本章 11 项参考序列与本体资源的完整信息，逐一列出资源链接、角色定位、适用场景、原始论文、通讯作者实验室、权威度与被引次数以及出处评价。选型时应结合资源成熟度与更新频率。其中，UniProt 2025、UniRef、TAIR、Pfam (2025)、InterPro 2025 与 STRING (2025) 列入标准档位；eggNOG 6、Gene Ontology knowledgebase (2026) 与 Rhea 列入成熟档位；Carbon Annotation Database (CADB) 属于较新的预印本资源；Ensembl Plants 在表中未列单篇代表论文。撰写论文方法部分时，除了核对本地部署的数据库版本号外，还应留意 UniProt 2025、Pfam (2025) 等持续迭代资源的最新年度更新论文与早期文献（如 Pfam 2021）之间的对应关系，表中注明无摘要或仓库说明可引的条目则需直接核查原文。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [UniRef](https://www.uniprot.org/help/uniref) | 资源 | 按序列相似性聚类的 UniProt 数据集（UniRef100/90/50）。 | [Bioinformatics 2014](https://doi.org/10.1093/bioinformatics/btu739) | Hongzhan Huang (European Bioinformatics Institute) | 标准 · 2209 次 | 作者摘要原句：“Non-redundancy and intra-cluster homogeneity in UniRef were recently improved by adding a sequence length overlap threshold.” |
| [Pfam (2025)](https://www.ebi.ac.uk/interpro/entry/pfam/) | 资源 | 蛋白家族 HMM 库，现已并入 InterPro；2025 年论文介绍了 AI 辅助的家族构建。早期论文：Pfam 2021（doi:10.1093/nar/gkaa913）。 | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae997) | Typhaine Paysan‐Lafosse (European Bioinformatics Institute) | 标准 · 537 次 | 无摘要或仓库说明可引；见原文 |
| [TAIR](https://www.arabidopsis.org/) | 资源 | 拟南芥信息资源库（TAIR）：人工审定的拟南芥基因功能与命名数据库。 | [genesis 2015](https://doi.org/10.1002/dvg.22877) | Tanya Berardini (Phoenix Bioinformatics) | 标准 · 1358 次 | 无摘要或仓库说明可引；见原文 |
| [eggNOG 6](http://eggnog6.embl.de/) | 资源 | 支撑 eggNOG-mapper 的层级直系同源数据库。 | [Nucleic Acids Research 2022](https://doi.org/10.1093/nar/gkac1022) | Peer Bork (Yonsei University) +2 | 成熟 · 383 次 | 论文摘要：“Here, we present a major update of the database and website (version 6.0), which increases the number of covered organisms to 12 535 reference species, expands functional annotations, and implements new functionality.” |
| [UniProt 2025](https://www.uniprot.org) | 资源 | Swiss-Prot/TrEMBL 参考数据库；撰写 METHODS 时请引用最新的 NAR 年度更新论文。 | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae1010) | Jian Zhang | 标准 · 3617 次 | 论文摘要：“In this publication, we describe ongoing changes to our production pipeline to limit the sequences available in UniProtKB to high-quality, non-redundant reference proteomes.” |
| [Carbon Annotation Database (CADB)](https://huggingface.co/blog/HuggingFaceBio/carbon-annotator-genbank-genome-annotation) | 资源 | 使用 Carbon-A 预测的约 48k 个 GenBank 真核组装的蛋白编码位点与蛋白序列库。 | [bioRxiv (Cold Spring Harbor Laboratory) 2026](https://doi.org/10.64898/2026.10.20.760448) | Qiuyi Li (Beijing Academy of Artificial Intelligence) | 较新 · 0 次 | 作者摘要原句：“Across 42 benchmark genomes, Carbon-A achieves the highest overall nucleotide-, exon-, and gene-level F1 scores among the evaluated models.” |
| [Gene Ontology knowledgebase (2026)](https://geneontology.org) | 资源 | 当前 GO 知识库发布论文（发表于 2026 年 NAR；附有一篇更正声明，doi 10.1093/nar/gkag678）。 | [Nucleic Acids Research 2025](https://doi.org/10.1093/nar/gkaf1292) | Monte Westerfield | 成熟 · 461 次 | 作者摘要原句：“The GO knowledgebase is regularly updated and improved.” |
| [Ensembl Plants](https://plants.ensembl.org) | 资源 | 收录植物基因组、基因树与投射注释的综合数据库。 | 无文章 | — | 无论文 | 无摘要或仓库说明可引；见原文 |
| [InterPro 2025](https://www.ebi.ac.uk/interpro/) | 资源 | 支撑 InterProScan 的综合特征数据库；2025 版新增了 AI 辅助整理的 Pfam 家族与基于三维结构的视图。 | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae1082) | Matthias Blum (European Bioinformatics Institute) | 标准 · 1464 次 | 论文摘要：“In this publication, we report on the status of InterPro (version 101.0), detailing new developments in the database, associated web interface and software.” |
| [Rhea](https://www.rhea-db.org/) | 资源 | 经专家审校的生化反应数据库，供 UniProt 开展酶功能注释；将 EC 编号关联至具体化学反应。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab1016) | Parit Bansal (SIB Swiss Institute of Bioinformatics) +2 | 成熟 · 319 次 | 论文摘要：“In this paper, we describe a number of key developments in Rhea since our last report in the database issue of Nucleic Acids Research in 2019.” |
| [STRING (2025)](https://string-db.org/) | 资源 | 覆盖数千个基因组（含葡萄属）的蛋白关联网络库；支持基于网络的功能推断与富集分析。 | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae1113) | Peer Bork (Max Delbrück Center) +2 | 标准 · 1138 次 | 作者摘要原句：“The resource now also offers improved annotations of clustered networks and provides users with downloadable network embeddings, which facilitate the use of STRING networks in machine learning and allow cross-species transfer of protein information.” |


# 第 4 章 结构域与家族注释

蛋白质常以结构域为基本模块。即便全长序列在漫长演化中发生显著分歧或重组，承担催化与结合功能的结构域往往仍保留可辨识的保守特征。在框架 F1 的结构域步骤中，蛋白结构域与家族注释以 InterProScan 及配套数据为执行主体，借此将局部序列特征转化为标准化的家族归属与功能条目。本章对应仓库[主页第 3 节](../README.zh.md#section-3)，系统展开该节的方法原理、工具分工与评测要点，文末附有包含原始论文、实验室、权威度与评价出处的完整工具表。以人类 PIK3CA 蛋白为例，InterPro 将多个成员库的注释结果叠加在同一条序列坐标上，使各功能区的边界与重叠关系一目了然。

![InterPro PIK3CA domains](../docs/figures/catalog/04_interpro_pik3ca_domains.jpg)

*InterPro 对 PIK3CA 蛋白的结构域注释展示（图 4）。 Blum、Andreeva、Florentino 等 2025，《Nucleic Acids Research》图 4，doi:10.1093/nar/gkae1082，PMC11701551，CC BY。*

在本地部署结构域注释步骤前，须准备好正常可用的 InterProScan 程序及配套数据库，不同流程下的存储与数据前置条件见[按场景列出的数据需求](../README.zh.md#data-needs)。全蛋白组逐条扫描数万个模型相当耗时。正因如此，该步骤虽属默认框架 F1，但 F-L1 并不要求当天跑完 IPS。版本迭代同样关系到流程稳定性：InterProScan 6 于 2025 至 2026 年基于 Nextflow 发布，文献引用仍沿用 InterProScan 5，而本仓库 F1 脚本针对 v5 编写，切换至 v6 前需要先测试输出列。Blum 等（2025）在人类蛋白组上的运行耗时评测，直观呈现了这一步在全蛋白组尺度下的时间成本。

![InterProScan human runtime](../docs/figures/catalog/05_interproscan_human_runtime.jpg)

*InterProScan 在人类蛋白组上的运行耗时表现（图 6）。 Blum、Andreeva、Florentino 等 2025，《Nucleic Acids Research》图 6，doi:10.1093/nar/gkae1082，PMC11701551，CC BY。*

位点保守性在蛋白家族内极不均匀。常规双序列比对在整条序列上使用统一的替换矩阵与空位罚分，往往会在远源同源检索中丢失信号。profile 隐马尔可夫模型（profile HMM）将结构域抽象为匹配、插入和删除三种状态的概率网络，逐位点刻画氨基酸出现频率与空位代价。在催化中心等高度保守的位置，模型施加严格的插入与删除惩罚；在长度可变的表面环区，空位转移概率则明显放宽。依靠这种位置特异的概率结构，结构域检索得以跨越低序列一致性的障碍。

![Profile hidden Markov model](../figures/external/SCH_GFA_04_profile_hmm.png)

*图：profile 隐马尔可夫模型的状态：匹配、插入和删除。图片：[Profile Hidden Markov Model.png](https://commons.wikimedia.org/wiki/File:Profile_Hidden_Markov_Model.png)，Accelrys，CC BY 4.0，来自 Wikimedia Commons。*

profile 隐马尔可夫模型的参数取自手工校对的多序列比对。研究者收集同一家族的典型同源序列并对齐保守残基，据此统计每个位置上的氨基酸频次以及插入、删除的分布规律。哺乳动物组蛋白的多序列比对清楚呈现了这种位点分化：承担核小体组装与表观修饰功能的位点在物种间高度一致，而相邻非保守区域则允许替换发生。种子比对质量直接决定模型边界。这也解释了不同数据库面对同一蛋白时，为何会给出略有差异的结构域坐标。

![Multiple sequence alignment](../figures/external/SCH_GFA_03_multiple_sequence_alignment_histone.png)

*图：哺乳动物组蛋白的多序列比对，标出了保守残基。图片：[Histone Alignment.png](https://commons.wikimedia.org/wiki/File:Histone_Alignment.png)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

单一特征库难以覆盖全部结构域边界。在 HMM 特征这一互补分组中，InterProScan 6、SMART (2021 update) 与 CDD / CD-Search (2023) 承担着彼此补充的角色。流程 F1 默认调用 InterProScan，一次扫描即可汇总 Pfam、PANTHER、SMART、CDD 与 Gene3D 等多个 InterPro 成员库，并通过 InterPro2GO 完成向基因本体条目的映射。当研究聚焦于信号转导通路、胞外模块或精细结构域排布时，单独核对 SMART (2021 update) 的信号域与胞外结构域注释，或借助 CDD / CD-Search (2023) 查询 NCBI 保守结构域模型及 SPARCLE 结构域架构，往往能补足默认汇总视图的细节。成员库在种子比对和边界截断规则上的差异会直接影响变异解读：在人类 PIK3CA 蛋白上，N345K 变异落在 Pfam 定义的 C2 结构域之外，却位于代表性的 CDD C2 结构域之内。跨库对照可有效避免边界漏判。

![Variant on domain tracks](../figures/external/interpro2025_fig5_variant_domain_tracks.jpg)

*图：人类 PIK3CA 结构域轨道上的 N345K 变异：它在 Pfam C2 结构域之外，但在代表性的 CDD C2 结构域之内。引自 Blum et al. 2025，《Nucleic Acids Research》，图 5，[doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)，CC BY 4.0，未作修改。*

结构域组成相同，功能却可能分化。经历基因复制后，大型超家族内的旁系同源蛋白常保留一致的结构域架构，底物特异性或生理角色却已发生改变。面对这类场景，家族树定位分组按顺序组合了 PANTHER 与 TreeGrafter。PANTHER 维护着附带进化树推断 GO 注释的系统发育蛋白家族与亚家族数据库，InterProScan 也会在扫描结果中直接报告 PANTHER 命中。作为备选精修步骤，TreeGrafter 将查询蛋白嫁接至 PANTHER 家族进化树，并从最近的已注释祖先节点转移 GO 条目，由此实现基于系统发育关系的精细 GO 注释，其亚家族归属精度优于单纯的亚家族 HMM 打分。

即便综合多套 HMM 特征库与进化树定位，快速演化的谱系或低同源性蛋白仍会出现无显著命中的空白。深度学习能够补足这类盲区。相关模型跳过显式多序列比对，直接从原始氨基酸序列中提取隐含的家族与功能特征。在 InterPro 体系内，基于深度学习的 Pfam-N 提升了传统 Pfam 在多个物种和模式生物中的注释覆盖度。作为独立备选工具，ProteInfer 同样采用深度卷积神经网络，直接从未比对的氨基酸序列预测 Pfam 家族、酶学委员会编号（EC）与 GO 标签，适合在主流程结束后快速核查无 HMM 命中的蛋白。

![Pfam and Pfam-N coverage](../figures/external/interpro2025_fig7_pfam_pfamn_coverage.jpg)

*图：Pfam 与 Pfam-N 在多个物种和模式生物中的注释覆盖度。引自 Blum et al. 2025，《Nucleic Acids Research》，图 7，[doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)，CC BY 4.0，未作修改。*

蛋白结构域资源的演进贯穿三条脉络。在序列模型层面，EMBL-EBI 的亚历克斯·贝特曼（Alex Bateman）长期主持 Pfam 与 Rfam，确立了以 profile HMM 描述保守家族的行业框架。在三维折叠层面，珍妮特·桑顿（Janet Thornton）推动了蛋白质结构分析与 CATH 分类体系的发展，使序列结构域能够与空间拓扑分类相互印证。在信号模块与互作网络层面，皮尔·博克（Peer Bork）既领衔 SMART 资源维护，也是 eggNOG 与 STRING 的主要开发者，将局部结构域注释延伸至直系同源群与蛋白互作网络。

![Alex Bateman](../figures/external/P_alexbateman_ismb2013.jpg)

*图：亚历克斯·贝特曼（Alex Bateman），EMBL-EBI 的 Pfam 和 Rfam 负责人。图片：[Alex Bateman ISMBECCB 2013.jpg](https://commons.wikimedia.org/wiki/File:Alex_Bateman_ISMBECCB_2013.jpg)，ismb，CC BY 2.0，来自 Wikimedia Commons。*

![Janet Thornton](../figures/external/P_janetthornton_plos.jpg)

*图：珍妮特·桑顿（Janet Thornton），蛋白质结构、CATH 分类和生物信息学资源的研究者。图片：[Plos thornton.jpg](https://commons.wikimedia.org/wiki/File:Plos_thornton.jpg)，PLoS，CC BY 3.0，来自 Wikimedia Commons。*

![Peer Bork](../figures/external/P_peerbork_commons_2013.jpg)

*图：皮尔·博克（Peer Bork），eggNOG 和 STRING 的主要开发者。图片：[Peer Bork.jpg](https://commons.wikimedia.org/wiki/File:Peer_Bork.jpg)，Konrad Foerstner，CC BY 3.0，来自 Wikimedia Commons。*

下表汇总了本章涉及的六项工具与数据库。表格依次列出各工具在框架 F1 中的角色定位、适用场景、原始论文、通讯作者实验室、权威度档位与被引规模，以及摘要或代码仓库的核验出处，供实际搭建和调整结构域注释流程时对照查阅。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [InterProScan 6](https://github.com/ebi-pf-team/interproscan6) | 默认（F1） | 调用 InterPro 各成员库（Pfam、PANTHER、SMART、CDD、Gene3D 等）并完成 InterPro2GO 映射。当前版本为 6（2025–2026 年基于 Nextflow 发布），引用论文仍沿用 InterProScan 5。本仓库 F1 的运行脚本针对 v5 编写 [待确认：切换前先测试 v6 的输出列]。 | [Bioinformatics 2014](https://doi.org/10.1093/bioinformatics/btu031) | Alex Mitchell (European Bioinformatics Institute) +1 | 标准 · 10656 次 | 论文摘要：“Here, we describe a new Java-based architecture for the widely used protein function prediction software package InterProScan.”；GitHub 最后提交 2026-11 |
| [SMART (2021 update)](https://smart.embl.de) | 资源 | 信号转导与胞外结构域资源库（InterPro 成员数据库）。 | [Nucleic Acids Research 2020](https://doi.org/10.1093/nar/gkaa937) | Peer Bork (Max Delbrück Center) | 标准 · 2441 次 | 无摘要或仓库说明可引；见原文 |
| [CDD / CD-Search (2023)](https://www.ncbi.nlm.nih.gov/Structure/cdd/cdd.shtml) | 资源 | NCBI 保守结构域模型与 SPARCLE 结构域架构数据库。 | [Nucleic Acids Research 2022](https://doi.org/10.1093/nar/gkac1096) | Aron Marchler‐Bauer (National Institutes of Health) | 标准 · 1479 次 | 无摘要或仓库说明可引；见原文 |
| [PANTHER](https://www.pantherdb.org/) | 资源 | 附带进化树推断 GO 注释的系统发育蛋白家族与亚家族数据库；InterProScan 可直接报告 PANTHER 命中。 | [Protein Science 2021](https://doi.org/10.1002/pro.4218) | Paul D. Thomas (University of Southern California) | 标准 · 2293 次 | 论文摘要：“Here, we describe in detail the current contents of PANTHER, how those contents are generated, and how they can be used in a variety of applications.” |
| [TreeGrafter](https://github.com/pantherdb/TreeGrafter) | 备选 | 将查询蛋白嫁接至 PANTHER 家族进化树，并从最近的已注释祖先节点转移 GO 条目。 | [Bioinformatics 2018](https://doi.org/10.1093/bioinformatics/bty625) | Paul D. Thomas (University of Southern California) | 小众 · 81 次 | 作者摘要原句：“We show that TreeGrafter outperforms subfamily HMM scoring for correctly assigning subfamily membership, and that it produces highly specific annotations of GO terms based on annotated reference phylogenetic trees.”；GitHub 最后提交 2026-04 |
| [ProteInfer](https://github.com/google-research/proteinfer) | 备选 | 直接从氨基酸序列预测 Pfam、EC 和 GO 标签的深度神经网络；适合快速核查无 HMM 命中的蛋白。 | [eLife 2023](https://doi.org/10.7554/eLife.80942) | Theo Sanderson (The Francis Crick Institute) | 成熟 · 216 次 | 论文摘要：“Here we introduce ProteInfer, which instead employs deep convolutional neural networks to directly predict a variety of protein functions - Enzyme Commission (EC) numbers and Gene Ontology (GO) terms - directly from an unaligned amino acid sequence.”；GitHub 最后提交 2026-03 |


# 第 5 章 基于直系同源的名称、GO 与 KEGG

结构预测完成后，接下来是功能注释。通过直系同源关系或序列相似性，研究者可以为编码基因批量分配名称、基因本体（GO）条目与 KEGG 通路信息。本章对应仓库中的[主页第 4 节](../README.zh.md#section-4)，整理了这一环节的方法脉络与完整工具表，涵盖标准流程中的 F1 直系同源步骤、快速框架 F2、EnTAP 框架 F3、F4 可读名称步骤以及 F5 转录组注释路线。

运行直系同源注释前，需先备妥本地数据库。核心输入为 eggNOG-mapper 数据库；若流程需要生成可读名称，再补充可选的 AHRD / PANNZER 输入，不同分析路线的具体前置文件详见[按场景列出的数据需求](../README.zh.md#data-needs)。在结果解读上必须明确证据边界：机器自动分配的 GO 条目在本体规范中仍归类为电子注释证据（IEA），其可信度不同于经过实验证实的功能标注。

现有工具按功能角色可分为三组。直系同源转移与定位组内的软件彼此互补：eggNOG-mapper v2 是 F1 流程中 GO、KEGG 和 EC 注释的默认来源，同时输出基因名称与 COG 分类；OMAmer 采用免比对策略，用于快速定位蛋白所属家族并区分亚家族，也是 OMArk 底层调用的引擎；FANTASIA 依据嵌入相似度在全蛋白组范围转移 GO 条目，只用于没有同源命中的蛋白。可读名称组内的工具互为可替代方案，包括 AHRD、PANNZER2 与 Sma3s v2。F4 默认使用 AHRD 根据 BLAST 结果生成可读功能描述，PANNZER2 在提供自由文本描述的同时输出带评分的 GO 预测，Sma3s v2 则通过比对 UniProt 为蛋白组或转录组分配 GO、关键词与代谢通路。

第三组一体化套件包含 EnTAP、Trinotate、Blast2GO、FA-nf、GOMAP 与 TRAPID 2.0，彼此同样互为可替代方案。这些套件直接替代 F1，不作为附加步骤。其中 EnTAP 对应 F3 框架，面向非模式真核生物的从头组装转录组整合了序列过滤、相似性搜索、污染标记、eggNOG 与 InterPro 分析；Trinotate 对应 F5 路线，将从头组装转录组预测肽段的 BLAST、Pfam、SignalP 和 GO 结果汇总至 SQLite 数据库。面向植物数据时，GOMAP 融合序列相似性、结构域与混合方法生成植物 GO 集，TRAPID 2.0 则基于 PLAZA 参考库提供网页端分类学与功能分析。FA-nf 通过 Nextflow 串联 BLAST、InterProScan、KEGG 与信号肽预测，Blast2GO 则是经典的基于 BLAST 的 GO 注释与可视化工具，现已并入商业软件 OmicsBox。

大规模注释任务首先受限于运行效率。当待注释蛋白达到数万乃至数十万条规模时，常规全库两两比对容易造成算力瓶颈。eggNOG-mapper v2 依托预计算的直系同源分配体系，并针对海量基因组与宏基因组数据集完成了工程优化，大幅压缩了运行耗时，在速度上明显领先于多种传统注释工具，这也是 F1 将其设为默认引擎的实际考量。

![eggNOG-mapper v2 runtime](../docs/figures/catalog/01_eggnogmapper_v2_runtime.jpg)

*eggNOG-mapper v2 与其他功能注释工具的运行耗时对比（图 2）。 Cantalapiedra 等 2021，《Molecular Biology and Evolution》图 2，doi:10.1093/molbev/msab293，PMC8662613，CC BY。*

速度之外，注释粒度也直接影响下游分析。InterProScan 主要依据保守结构域和家族特征标签赋予功能，所得 GO 条目常停留在较宽泛的通用层级；eggNOG-mapper 则把查询序列锚定至预计算的直系同源群，仅从直系同源成员中筛选并转移注释，从而过滤掉远缘旁系同源带来的噪声。两类策略在实际研究中常配合使用。下面两幅图依次展示了 eggNOG-mapper 与 InterProScan 的注释结果对比，以及单个基因实例上的 GO 逐级分配过程。

![eggNOG-mapper versus InterProScan](../docs/figures/catalog/02_eggnogmapper_vs_interproscan.jpg)

*eggNOG-mapper 与 InterProScan 的注释结果对比（图 3）。 Huerta-Cepas 等 2017，《Molecular Biology and Evolution》图 3，doi:10.1093/molbev/msx148，PMC5850834，CC BY。*

![eggNOG-mapper GO example](../docs/figures/catalog/03_eggnogmapper_rhogap1_go.jpg)

*eggNOG-mapper 在具体实例上的 GO 分配过程（图 4）。 Huerta-Cepas 等 2017，《Molecular Biology and Evolution》图 4，doi:10.1093/molbev/msx148，PMC5850834，CC BY。*

该策略的依据来自基因的进化规律。物种形成事件将共同祖先的基因拆分到不同物种中，产生直系同源基因，它们通常保留保守的生化功能。基因复制事件则在同一谱系内制造旁系同源副本，冗余拷贝脱离原始选择约束后，更容易发生亚功能化或新功能化。异源同源基因起源各自独立，仅因趋同进化执行相近功能。将直系同源从旁系同源和异源同源中准确剥离出来，自动功能转移才能减少误标。

![Orthologs, paralogs and analogs](../figures/external/SCH_GFA_02_ortholog_paralog_analog.png)

*图：直系同源、旁系同源和异源同源，由基因复制和物种形成事件区分。图片：[Ortholog paralog analog examples.svg](https://commons.wikimedia.org/wiki/File:Ortholog_paralog_analog_examples.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

直系同源库的质量决定了注释上限。随着测序物种覆盖度不断扩大，同源群的聚类边界与功能一致性需要随版本更新持续重估。eggNOG 在从 v6 迭代至 v7 的过程中，通过统计功能同源组的 F-score 分布检验群内注释的精确度与召回率，为跨类群功能转移的稳定性提供了定量参照。

![eggNOG functional group F-scores](../figures/external/eggnogv7_fig2_functional_og_fscores.jpg)

*图：eggNOG v6 与 v7 中功能同源组的 F-score 分布。引自 Hernández-Plaza et al. 2026，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkaf1249](https://doi.org/10.1093/nar/gkaf1249)，CC BY 4.0，未作修改。*

这一方法体系承接了两条发展脉络。尤金·库宁（Eugene Koonin）建立的直系同源基因簇（COG）率先将跨物种直系同源聚类制度化，为微生物与真核生物的基因功能归类确立了基础框架。随后，皮尔·博克（Peer Bork）团队开发了 eggNOG 与 STRING，把预计算直系同源体系拓展到更精细的进化层级与蛋白互作网络，推动自动功能注释成为常规基因组学流程。

![Eugene Koonin](../figures/external/P_koonin_2013.jpg)

*图：尤金·库宁（Eugene Koonin），直系同源基因簇（COG）的建立者。图片：[Eugene Koonin.jpg](https://commons.wikimedia.org/wiki/File:Eugene_Koonin.jpg)，Konrad Foerstner，CC BY 3.0，来自 Wikimedia Commons。*

![Peer Bork](../figures/external/P_peerbork_commons_2013.jpg)

*图：皮尔·博克（Peer Bork），eggNOG 和 STRING 的主要开发者。图片：[Peer Bork.jpg](https://commons.wikimedia.org/wiki/File:Peer_Bork.jpg)，Konrad Foerstner，CC BY 3.0，来自 Wikimedia Commons。*

下表汇总了本章涉及的 12 款核心工具。表中依次列出各软件在框架中的定位、适用场景、原始论文、通讯作者所属实验室、权威度档位与被引次数，以及摘自原始文献摘要或代码仓库的评价与维护记录，便于结合物种特征与计算资源完成选型。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [eggNOG-mapper v2](https://github.com/eggnogdb/eggnog-mapper) | 默认（F1） | 基于直系同源的功能注释工具：分配基因名称、GO、KEGG、EC 与 COG。 | [Molecular Biology and Evolution 2021](https://doi.org/10.1093/molbev/msab293) | Peer Bork (Yonsei University) +1 | 标准 · 6146 次 | 论文摘要：“Here, we describe a major upgrade to eggNOG-mapper, a tool for functional annotation based on precomputed orthology assignments, now optimized for vast (meta)genomic data sets.”；GitHub 最后提交 2026-08 |
| [PANNZER2](http://ekhidna2.biocenter.helsinki.fi/sanspanz/) | 备选 | 快速的网页端及本地端 GO 与自由文本功能描述预测工具。 | [Nucleic Acids Research 2018](https://doi.org/10.1093/nar/gky350) | Petri Törönen (University of Helsinki) +1 | 标准 · 595 次 | 论文摘要：“Here, we introduce PANNZER2 (Protein ANNotation with Z-scoRE), a fast functional annotation web server that provides both Gene Ontology (GO) annotations and free text description predictions.” |
| [Blast2GO](https://www.biobam.com/omicsbox/) | 备选 | 基于 BLAST 的 GO 注释与可视化工具（现已并入商业软件 OmicsBox）。 | [Bioinformatics 2005](https://doi.org/10.1093/bioinformatics/bti610) | Ana Conesa (Alfred-Wegener-Institut Helmholtz-Zentrum für Polar- und Meeresforschung) | 标准 · 12842 次 | 论文摘要：“We present here Blast2GO (B2G), a research tool designed with the main purpose of enabling Gene Ontology (GO) based data mining on sequence data for which no GO annotation is yet available.” |
| [EnTAP](https://github.com/harta55/EnTAP) | 备选 | 非模式真核生物注释流程：整合序列过滤、相似性搜索、污染标记、eggNOG 与 InterPro。 | [Molecular Ecology Resources 2019](https://doi.org/10.1111/1755-0998.13106) | Jill Wegrzyn (University of Connecticut) | 成熟 · 250 次 | 作者摘要原句：“EnTAP (Eukaryotic Non-Model Transcriptome Annotation Pipeline) was designed to improve the accuracy, speed, and flexibility of functional gene annotation for de novo assembled transcriptomes in non-model eukaryotes.”；GitHub 已归档（最后提交 2025-01） |
| [FA-nf](https://github.com/guigolab/FA-nf) | 备选 | 面向非模式生物蛋白的 Nextflow 功能注释流程（串联 BLAST、InterProScan、KEGG 与信号肽预测）。 | [Genes 2021](https://doi.org/10.3390/genes12101645) | Antonio Hermoso (Barcelona Institute of Science and Technology) | 小众 · 7 次 | 作者摘要原句：“It is also useful for proofreading and improving gene structural annotation.”；GitHub 最后提交 2022-02 |
| [Sma3s v2](https://github.com/UPOBioinfo/sma3s) | 备选 | 比对 UniProt 为蛋白组或转录组分配 GO、关键词与代谢通路的功能注释工具。 | [PROTEOMICS 2017](https://doi.org/10.1002/pmic.201700071) | Antonio J. Pérez‐Pulido (Consejo Superior de Investigaciones Científicas) | 成熟 · 107 次 | 作者摘要原句：“Sma3s is an accurate computational tool for annotating proteins in an unattended way.”；GitHub 最后提交 2026-09 |
| [AHRD](https://github.com/groupschoof/AHRD) | 默认（F4） | 根据 BLAST 比对结果自动分配可读基因功能描述（Human Readable Descriptions）的工具。 | 无文章 | — | 无论文 | 仓库简介：“High throughput protein function annotation with Human Readable Description (HRDs) and Gene Ontology (GO) Terms.”；GitHub 最后提交 2023-08 |
| [GOMAP](https://github.com/Dill-PICL/GOMAP) | 备选 | 面向植物的 GO 元注释工具（GOMAP）：整合序列相似性、结构域与混合方法预测结果以生成植物 GO 集。 | [Plant Methods 2021](https://doi.org/10.1186/s13007-021-00754-1) | Kokulapalan Wimalanathan (Iowa State University) +1 | 小众 · 56 次 | 作者摘要原句：“Assessment shows that GOMAP expands and improves the number of genes annotated and annotations assigned per gene as well as the quality (based on [Formula: see text]) of GO assignments in maize.”；GitHub 最后提交 2023-05 |
| [TRAPID 2.0](https://bioinformatics.psb.ugent.be/trapid_02/) | 备选 | 基于 PLAZA 参考库对从头组装的植物转录组做分类学与功能分析的网页工具。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab565) | Klaas Vandepoele (Ghent University) | 小众 · 79 次 | 论文摘要：“To alleviate some of these challenges, we developed TRAPID 2.0, a web application for the fast and efficient processing of assembled transcriptome data.” |
| [OMAmer](https://github.com/DessimozLab/omamer) | 备选 | 将蛋白免比对归入 OMA 层级直系同源群；运行速度快且能区分亚家族（OMArk 底层亦调用该工具）。 | [Bioinformatics 2021](https://doi.org/10.1093/bioinformatics/btab219) | Marc Robinson‐Rechavi (SIB Swiss Institute of Bioinformatics) +1 | 小众 · 25 次 | 作者摘要原句：“Whilst able to reject non-homologous family-level assignments, we show that OMAmer provides better and quicker subfamily-level assignments than approaches relying on the closest sequence, whether inferred exactly by Smith-Waterman or by the fast heuristic …”；GitHub 最后提交 2026-11 |
| [FANTASIA](https://github.com/CBBIO/FANTASIA) | 备选 | 基于嵌入相似度在全蛋白组范围转移 GO 条目；专用于缺乏同源注释的"暗"蛋白。 | [Communications Biology 2025](https://doi.org/10.1038/s42003-025-08651-2) | Gemma I. Martínez‐Redondo (Institut de Biologia Evolutiva) +2 | 较新 · 38 次 | 作者摘要原句：“FANTASIA holds particular promise for functional discovery in non-model taxa, offering advantages over homology-based tools in sensitivity and generalizability.”；GitHub 最后提交 2026-09 |
| [Trinotate](https://github.com/Trinotate/Trinotate) | F5 路线 | 面向从头组装转录组预测肽段的注释套件（将 BLAST、Pfam、SignalP 和 GO 结果汇总至 SQLite）；对应 F5 路线。此处列出的是作者指定引用的文献。 | [Cell Reports 2017](https://doi.org/10.1016/j.celrep.2016.12.063) | Brian J. Haas (Broad Institute) +1 | 标准 · 1176 次 | GitHub 最后提交 2026-11 |


# 第 6 章 机器学习 GO 预测

基于机器学习的基因本体（GO）预测属于框架 F1 之后的可选附加步骤，对应仓库[主页第 5 节](../README.zh.md#section-5)的说明、完整工具表及评测要点。这类方法不能替代 F1。当主流程 F1 在部分蛋白上未能给出注释时，机器学习模型可用来补充候选条目。大多数工具只需输入蛋白序列，配合工具自带的模型即可运行；不同分析场景的具体输入条件参见[按场景列出的数据需求](../README.zh.md#data-needs)。

按输入特征与建模思路划分，本章工具分为序列与语言模型预测器、利用结构的预测器两大可替代类别。序列与语言模型类包含 DeepGO-SE、GoPredSim、SPROF-GO、TALE、NetGO 3.0、ProtGO、AltereGO 与 DeepGOPlus。较早的 DeepGOPlus 结合 CNN 与 DIAMOND 序列比对，目前主要用于复现旧表；GoPredSim、DeepGO-SE、SPROF-GO 与 TALE 则借助蛋白语言模型嵌入或 Transformer 联合表示，分别通过向量相似性迁移、GO 公理近似语义蕴涵、同源标签扩散及序列标签联合排序来推断功能。在此基础上，NetGO 3.0、ProtGO 与 AltereGO 进一步引入在线多源语言模型服务、多模态特征整合以及多预测器打分融合。填补 F1 注释空白时，优先选用 DeepGO-SE 或 GoPredSim。预测所得 GO 须单独存为一列证据。

利用结构的预测器以 DeepFRI 与 DPFunc 为代表，同样属于可替代方案。蛋白三维折叠往往比一级序列更保守。对于序列分化较大的蛋白家族，仅靠序列比对难以检出远缘信号，结合空间结构特征往往更有优势。这类工具依赖第 13 节生成的预测三维结构，其中 DeepFRI 采用图卷积网络联合建模三维结构与序列，其规模化流程 metagenomic-DeepFRI 已扩展至大规模蛋白集，DPFunc 则以结构域信息引导三维结构特征学习。下文三组基准图分别呈现了代表性方法的指标对比、GO 有向无环图上的逐条目预测差异以及社区盲测格局。

![Machine learning pipeline for Gene Ontology prediction](../figures/external/GFA_06_S03_ml_go_prediction_pipeline.png)

*图：基于机器学习与深度学习的 GO 功能预测流程。输入蛋白序列经蛋白语言模型嵌入（PLM）、三维结构与结构域以及互作共表达网络提取多模态特征后，由多标签分类器输出原始概率，再经 GO DAG 真路径一致性校正满足 P(parent) >= P(child) 得到最终预测。示意图，为本仓库绘制。*

![NetGO 3.0 benchmark](../figures/external/netgo3_2023_fig1_benchmark_fmax_smin.jpg)

*图：NetGO 3.0 与基线方法在三个 GO 分支上的 Fmax 和 Smin。引自 Wang et al. 2023，《Genomics》，Proteomics & Bioinformatics，图 1，[doi:10.1016/j.gpb.2023.04.001](https://doi.org/10.1016/j.gpb.2023.04.001)，CC BY 4.0，未作修改。*

除整体数据集上的 Fmax 与 Smin 汇总表现外，单个蛋白的注释质量还取决于模型在 GO 有向无环图（DAG）各层级上的命中情况。层级越深，预测难度越高。不同方法在较宽泛的上层条目上容易接近，在特异分支上则常出现明显的漏报或误报差异。

![GO directed acyclic graph](../figures/external/netgo3_2023_fig4_go_dag_example.jpg)

*图：一个蛋白的生物过程 GO 有向无环图，标出各方法是否正确预测了每个条目。引自 Wang et al. 2023，《Genomics》，Proteomics & Bioinformatics，图 4，[doi:10.1016/j.gpb.2023.04.001](https://doi.org/10.1016/j.gpb.2023.04.001)，CC BY 4.0，未作修改。*

单一论文的内部评测易受数据划分影响。相比之下，CAFA 社区盲测更能反映算法在未知蛋白上的真实泛化水平。下图展示了 CAFA3 中三个 GO 本体表现最佳的方法相对于 Naive 与 BLAST 基线的 Fmax 及精确率与召回率曲线。

![CAFA3 Fmax across GO ontologies](../figures/external/GFA_06_S05_cafa3_2019_fig3_fmax_top_methods.jpg)

*图：CAFA3 社区评测：三个 GO 本体（分子功能、生物过程和细胞组分）中表现最好的方法的 Fmax（附 bootstrap 95% 置信区间）及相应的精确率-召回率曲线，并以 Naive 和 BLAST 基线作对照。引自 Zhou et al. 2019，《Genome Biology》，图 3，[doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)，CC BY 4.0，未作修改。*

下表汇总了本章全部工具与评测文献。各行依次列出工具角色、适用场景、原始论文、通讯作者与所属机构、权威度分层及评测出处，便于实际分析时按需检索与比对。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [DeepGOPlus](https://github.com/bio-ontology-research-group/deepgoplus) | 备选 | 结合 CNN 与 DIAMOND 从序列预测 GO 的工具。 | [Bioinformatics 2019](https://doi.org/10.1093/bioinformatics/btz595) | Robert Hoehndorf (King Abdullah University of Science and Technology) | 标准 · 562 次 | 作者摘要原句：“DeepGOPlus can annotate around 40 protein sequences per second on common hardware, thereby making fast and accurate function predictions available for a wide range of proteins.”；GitHub 最后提交 2026-10 |
| NetGO 3.0 | 备选 | 基于蛋白语言模型的 GO 预测在线服务（CAFA 评测名列前茅）。 | [Genomics Proteomics & Bioinformatics 2023](https://doi.org/10.1016/j.gpb.2023.04.001) | Shanfeng Zhu (Fudan University) | 成熟 · 108 次 | 作者摘要原句：“As one of the state-of-the-art automated function prediction (AFP) methods, NetGO 2.0 integrates multi-source information to improve the performance.” |
| [DeepFRI](https://github.com/flatironinstitute/DeepFRI) | 备选 | 结合三维结构与蛋白序列预测功能的图卷积网络工具。规模化流程 metagenomic-DeepFRI（2026 预印本，doi:10.64898/2026.04.27.720983）将该算法扩展至大规模蛋白集。 | [Nature Communications 2021](https://doi.org/10.1038/s41467-021-23303-9) | Vladimir Gligorijević (Flatiron Institute) +1 | 标准 · 1186 次 | 作者摘要原句：“It outperforms current leading methods and sequence-based Convolutional Neural Networks and scales to the size of current sequence repositories.”；GitHub 最后提交 2023-03 |
| [GoPredSim](https://github.com/Rostlab/goPredSim) | 备选 | 基于序列嵌入向量（SeqVec/ProtT5）相似性转移 GO 标签的工具。 | [Scientific Reports 2021](https://doi.org/10.1038/s41598-020-80786-0) | Maria Littmann (Technical University of Munich) | 成熟 · 216 次 | GitHub 最后提交 2024-12 |
| [DeepGO-SE](https://github.com/bio-ontology-research-group/deepgo2) | 备选 | 基于 ESM2 嵌入向量与 GO 公理、通过近似语义蕴涵预测 GO 的工具。 | [Nature Machine Intelligence 2024](https://doi.org/10.1038/s42256-024-00795-w) | Maxat Kulmanov (King Abdullah University of Science and Technology) +1 | 成熟 · 173 次 | 作者摘要原句：“We show, using several benchmarks, that the approach effectively exploits background knowledge in the GO and improves protein function prediction compared to state-of-the-art methods.”；GitHub 最后提交 2026-10 |
| [ProtGO](https://github.com/sunyatawang/ProtGO) | 备选 | 多模态 GO 预测工具（整合蛋白语言模型、文本、分类学信息与 GO 图结构）。 | [Bioinformatics 2025](https://doi.org/10.1093/bioinformatics/btaf390) | Jie Tang (Tsinghua University) +1 | 较新 · 15 次 | 作者摘要原句：“Extensive experiments demonstrate that ProtGO significantly advances the abilities of state-of-the-art PLMs to predict protein functions: approximately 8% to 27% increase in the maximum F1 measure (Fmax) compared to base models.”；GitHub 最后提交 2024-07 |
| AltereGO | 备选 | 在打分层面融合 ESM2、ProtT5、Ankh 与 ProstT5-3Di 预测器以预测 GO 分子功能的工具（2026 预印本）。 | [bioRxiv (Cold Spring Harbor Laboratory) 2026](https://doi.org/10.64898/2026.10.23.761425) | J. Andrew Amburn (University of Tennessee at Knoxville) | 较新 · 0 次 | 作者摘要原句：“In matched comparisons with eight released prediction methods, AltereGO achieved significantly improved ranking capabilities AUPRC in every comparison and significantly better F max and S min in six.” |
| [DPFunc](https://github.com/CSUBioGroup/DPFunc) | 备选 | 结合结构域与三维结构信息的深度学习 GO 预测工具。 | [Nature Communications 2025](https://doi.org/10.1038/s41467-024-54816-8) | Min Li (Central South University) | 较新 · 81 次 | 作者摘要原句：“In this study, we propose a deep learning-based solution, named DPFunc, for accurate protein function prediction with domain-guided structure information.”；GitHub 最后提交 2026-03 |
| [SPROF-GO](https://github.com/biomed-AI/SPROF-GO) | 备选 | 结合蛋白语言模型特征与基于同源的标签扩散算法预测 GO 条目。 | [Briefings in Bioinformatics 2023](https://doi.org/10.1093/bib/bbad117) | Huiying Zhao (Sun Yat-sen University) +1 | 成熟 · 107 次 | 作者摘要原句：“Due to the explosive growth of proteins in sequence databases and the diversity of their functions, it remains challenging to fast and accurately predict protein functions from sequences alone.”；GitHub 最后提交 2024-07 |
| [TALE](https://github.com/Shen-Lab/TALE) | 备选 | 用 Transformer 把序列和 GO 标签联合嵌入，因此能为很少被注释的条目排序。 | [Bioinformatics 2021](https://doi.org/10.1093/bioinformatics/btab198) | Yang Shen (Texas A&M University) | 成熟 · 178 次 | 作者摘要原句：“Combining TALE and a sequence similarity-based method, TALE+ outperformed competing methods when only sequence input is available.”；GitHub 最后提交 2024-12 |
| [CAFA3 assessment](https://biofunctionprediction.org/cafa/) | 参考 | 蛋白功能预测方法的社区评测。 | [Genome biology 2019](https://doi.org/10.1186/s13059-019-1835-8) | Iddo Friedberg (Iowa State University) | 标准 · 561 次 | 作者摘要原句：“We conclude that while predictions of the molecular function and biological process annotations have slightly improved over time, those of the cellular component have not.” |

从社区评测的长期结果来看，机器学习功能预测仍存在明确的能力边界。CAFA3 的系统评估表明，分子功能与生物过程注释的预测水平较早期略有提升，细胞组分注释未见提升，表现最好的方法仍有很大改进空间（doi:10.1186/s13059-019-1835-8）。机器学习得到的 GO 只能当候选。在下游分析中，应将其与框架 F1 产出的注释分列管理，以便按证据等级随时筛选与复核。


# 第 7 章 通路、KO 与 EC

单基因注释难以直接反映代谢网络全貌。本章讨论代谢通路、KO（KEGG Orthology）与 EC 编号注释，对应仓库[主页第 6 节](../README.zh.md#section-6)的说明与评测要点，重点覆盖 F1+ Kofam、框架 F6 MapMan 及相关附加项。文中链接均指回仓库，文末完整工具表汇总了各工具的原始论文、实验室、权威度与评价出处。

![Hierarchical mapping from orthologous genes to KO, EC and metabolic reaction](../figures/external/GFA_07_S03_ortholog_ko_ec_reaction_mapping.png)

*图：跨物种直系同源基因、KEGG 直系同源编号（KO）、酶学委员会（EC）四级编号与代谢通路反应节点之间的层级映射示意。不同物种的乙醇脱氢酶基因归入同一 KO（K00001），对应四级 EC 编号（EC 1.1.1.1）并锚定到具体生化反应步骤。示意图，为本仓库绘制。*

启动注释前需先备齐参考数据。运行 Kofam / KO 注释时，需要预先准备 HMM 模型库及对应的打分阈值。部署 MapMan（F6）则依赖 Mercator4 结果，网页版与本地版的取舍见 `docs/MERCATOR_WHEN.md`。KEGG 的再分发规定目前标为 `[待确认]`，此处不作预设。各分析场景对应的完整输入清单见[按场景列出的数据需求](../README.zh.md#data-needs)。

面向 KO 分配的工具属于可替代方案，主要差别在于检索策略与运行环境。KofamKOALA / KofamScan 采用自适应阈值 profile HMM 分配 KO 编号，兼顾速度与精度；其中 KofamScan 支持本地运行，可作为 F1+ 阶段的可选步骤接入常规流程。BlastKOALA / GhostKOALA 与 KAAS 则属于网页端替代方案，前者基于序列相似性分配 KO 编号，后者通过双向最佳命中策略分配 KO 编号并重建通路图。不同工具在产出与耗时上各有取舍。

![DeepKOALA comparison](../figures/external/deepkoala2026_fig4_performance_efficiency.webp)

*图：DeepKOALA 与 KofamScan、GhostKOALA、BlastKOALA 在注释数量和运行时间上的比较。引自 Yu et al. 2026，《Briefings in Bioinformatics》，图 4，[doi:10.1093/bib/bbag445](https://doi.org/10.1093/bib/bbag445)，CC BY 4.0，未作修改。*

通用 KO 体系难以涵盖植物特有代谢。植物通路框架与酶参考资源之间呈互补关系，通常需结合使用。针对植物功能分类，框架 F6 采用 MapMan4 / Mercator4 体系，由 Mercator4 为基因分配植物专用 BIN 编号。若需对照人工审定的植物参考网络，Plant Reactome (2024) 以水稻（*Oryza sativa*）为基准，并基于基因直系同源关系将通路投射至其余 129 个物种，涵盖单细胞光合自养生物、非维管植物与高等植物。当项目需要自建葡萄通路数据库时，可沿用 Plant Metabolic Network / E2P2 与 Pathway Tools 的串联方案，先通过 E2P2 预测酶功能，再由 Pathway Tools 构建物种专属的通路/基因组数据库，PlantCyc 本身即按此流程建成。

![Plant MapMan and Mercator4 bin hierarchy versus KO and EC catalogs](../figures/external/GFA_07_S05_mapman_mercator4_bins_vs_ko_ec.png)

*图：植物专属 MapMan / Mercator4 功能 bin 树状分类体系与通用 KO / EC 体系的对照。MapMan 为光合作用、植物激素信号和细胞壁组装等植物生理模块提供细粒度层级划分，实际分析中常与跨界通用的 KO / EC 体系互补使用。示意图，为本仓库绘制。*

在植物专用体系之外，跨物种参考数据库为通路映射与酶学核验提供底层依据。KEGG (2025 NAR) 是当前执行 KO 与代谢通路映射时的标准引用文献，其体系由金久实建立并持续维护。MetaCyc 汇总了跨物种的人工审定代谢通路与酶信息，便于在不同类群之间比对反应路径。BRENDA 则聚焦酶功能与 EC 编号的综合整理，核对预测所得的 EC 结果时通常以 BRENDA 为酶参考。三类数据库侧重不同，互为补充。

![Minoru Kanehisa](../figures/external/P_minorukanehisa_pcbi2013.jpg)

*图：金久实（Minoru Kanehisa），KEGG 数据库的建立者。图片来源：Minoru Kanehisa。引自 Fogg 与 Kovats 2013，《PLoS Computational Biology》，Image 3，[doi:10.1371/journal.pcbi.1003199](https://doi.org/10.1371/journal.pcbi.1003199)，CC BY 4.0。*

部分酶蛋白无法获得 KO 编号。针对这类序列，独立 EC 预测工具提供了可替代的注释方案，涵盖 DeepEC、DeepECtransformer、CLEAN、EZpred 与 ProteEC-CLA。实际分析中，没有 KO 的酶先用 CLEAN 预测，所得结果再对照 BRENDA 核对；该方法基于对比学习分配 EC 编号，在准确性、可靠性与灵敏度上均优于常规 BLASTp。DeepEC 与 DeepECtransformer 同样面向蛋白质序列的高通量 EC 预测，分别依托深度学习框架与 Transformer 神经网络架构。新近发布的工具着力改善低同源蛋白的预测效果。发表于 *Advanced Science* 2026 的 EZpred 利用无标签同源序列，在测试酶与训练集蛋白序列一致性低于 30% 时，其 F1 值较现有主流 EC 预测模型至少提高 34%。ProteEC-CLA 则在 ESM2 基础上结合对比学习与代理注意力机制（agent attention），用于增强序列特征提取并提高无标签数据利用率。

拿到 KO 集合后，还需评估通路完整度。完整度评估与基因簇检测工具之间呈互补关系，涵盖 KEGG Mapper、kegg-pathways-completeness 与 plantiSMASH 2.0。KEGG Mapper 将 KO 列表映射至 KEGG 代谢通路、BRITE 层级与功能模块，kegg-pathways-completeness 则依据 KO 的有无定量估算各 KEGG 功能模块的完整度。植物生物合成基因簇（BGC）识别由 plantiSMASH 2.0 承担。该工具支持部分酶家族底物预测与启动子 TF 结合位点分析，内置覆盖 430 个基因组约 30k 个 BGC 的数据库，其典型分析输出包括基因簇概览、共表达热图和 hive plot。

![plantiSMASH outputs](../figures/external/plantismash2017_fig2_outputs.jpg)

*图：plantiSMASH 对植物生物合成基因簇的输出，包括基因簇概览、共表达热图和 hive plot。引自 Kautsar et al. 2017，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkx305](https://doi.org/10.1093/nar/gkx305)，CC BY 4.0，未作修改。*

下表汇总了本章全部工具与参考资源。表中依次列出各条目的角色定位、适用场景、原始论文、通讯作者实验室、权威度档位与被引次数，以及摘自原论文摘要或仓库简介的评价出处，便于按实际数据条件选型。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [MapMan4 / Mercator4](https://www.plabipd.de/mercator_main.html) | 备选 | 由 Mercator4 分配的植物专用功能分类体系（MapMan4）。 | [Molecular Plant 2019](https://doi.org/10.1016/j.molp.2019.01.003) | Marie Bolger (Forschungszentrum Jülich) | 标准 · 585 次 | 论文摘要：“Here we present a redesigned and significantly enhanced MapMan4 framework, together with a revised version of the associated online Mercator annotation tool.” |
| [KofamKOALA / KofamScan](https://www.genome.jp/tools/kofamkoala/) | 备选 | 利用自适应阈值 profile HMM 分配 KEGG Orthology（KO）的工具。 | [Bioinformatics 2019](https://doi.org/10.1093/bioinformatics/btz859) | Hiroyuki Ogata (Kyoto University) | 标准 · 2358 次 | 作者摘要原句：“KofamKOALA is faster than existing KO assignment tools with its accuracy being comparable to the best performing tools.” |
| [BlastKOALA / GhostKOALA](https://www.kegg.jp/blastkoala/) | 备选 | 基于序列相似性分配 KO 编号的 KEGG 在线服务。 | [Journal of Molecular Biology 2015](https://doi.org/10.1016/j.jmb.2015.11.006) | Minoru I. Kanehisa (Kyoto University) | 标准 · 4552 次 | 无摘要或仓库说明可引；见原文 |
| [KEGG Mapper](https://www.kegg.jp/kegg/mapper/) | 备选 | 将 KO 列表映射至 KEGG 代谢通路、BRITE 层级与功能模块的工具。 | [Protein Science 2019](https://doi.org/10.1002/pro.3711) | Minoru I. Kanehisa (Kyoto University Institute for Chemical Research) | 标准 · 1339 次 | 论文摘要：“Here we report a new version of KEGG Mapper, a suite of KEGG mapping tools available at the KEGG website (https://www.kegg.jp/ or https://www.genome.jp/kegg/), together with the KOALA family tools for automatic assignment of KO (KEGG Orthology) identifiers …” |
| [kegg-pathways-completeness](https://github.com/EBI-Metagenomics/kegg-pathways-completeness-tool) | 备选 | 根据 KO 列表计算 KEGG 功能模块完整度的工具。 | 无文章 | — | 无论文 | 仓库简介：“This tool estimates the completeness of KEGG pathway modules from the presence or absence of KEGG orthologues (KOs)”；GitHub 最后提交 2026-10 |
| [MetaCyc](https://metacyc.org/) | 资源 | 跨物种的人工审定代谢通路与酶数据库。 | [Nucleic Acids Research 2019](https://doi.org/10.1093/nar/gkz862) | Ron Caspi (SRI International) +1 | 标准 · 1617 次 | 无摘要或仓库说明可引；见原文 |
| [BRENDA](https://www.brenda-enzymes.org/) | 资源 | 综合性的酶功能与 EC 编号数据库。 | [Nucleic Acids Research 2020](https://doi.org/10.1093/nar/gkaa1025) | Dietmar Schomburg (Technische Universität Braunschweig) | 标准 · 899 次 | 无摘要或仓库说明可引；见原文 |
| DeepEC | 备选 | 基于深度学习预测 EC 编号的工具。 | [Proceedings of the National Academy of Sciences 2019](https://doi.org/10.1073/pnas.1821905116) | Sang Yup Lee (Korea Advanced Institute of Science and Technology) | 成熟 · 346 次 | 作者摘要原句：“Here, we report DeepEC, a deep learning-based computational framework that predicts EC numbers for protein sequences with high precision and in a high-throughput manner.” |
| [KEGG (2025 NAR)](https://www.kegg.jp) | 资源 | 用于 KO 与代谢通路映射的当前 KEGG 引用文献（2025 NAR）。 | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae909) | Minoru I. Kanehisa (Kyoto University) | 标准 · 3418 次 | 无摘要或仓库说明可引；见原文 |
| [Plant Reactome (2024)](https://plantreactome.gramene.org) | 资源 | 人工审定的植物代谢通路数据库（以水稻为参考并投射至其他植物）。 | [Nucleic Acids Research 2023](https://doi.org/10.1093/nar/gkad1052) | Pankaj Jaiswal (Oregon State University) +1 | 较新 · 16 次 | 作者摘要原句：“It provides curated reference pathways from rice (Oryza sativa) and gene-orthology-based pathway projections to 129 additional species, spanning single-cell photoautotrophs, non-vascular plants, and higher plants, thus encompassing a wide-ranging taxonomic …” |
| [Plant Metabolic Network / E2P2](https://plantcyc.org) | 备选 | 利用 E2P2 酶预测工具构建的 PlantCyc 及各物种代谢通路数据库。 | 无文章 | — | 无论文 | 无摘要或仓库说明可引；见原文 |
| [CLEAN](https://github.com/tttianhao/CLEAN) | 备选 | 基于对比学习预测 EC 编号的工具。 | [Science 2023](https://doi.org/10.1126/science.adf2465) | Tianhao Yu (University of Illinois Urbana-Champaign) +2 | 标准 · 566 次 | 作者摘要原句：“We present a machine learning algorithm named CLEAN (contrastive learning-enabled enzyme annotation) to assign EC numbers to enzymes with better accuracy, reliability, and sensitivity compared with the state-of-the-art tool BLASTp.”；GitHub 最后提交 2025-04 |
| EZpred | 备选 | 利用无标签同源序列预测 EC 编号的工具（发表于 Advanced Science 2026）。 | [Advanced Science 2026](https://doi.org/10.1002/advs.78703) | Quancheng Liu (University of Michigan) +1 | 较新 · 1 次 | 作者摘要原句：“For test enzymes with < 30% sequence identity to any training proteins, the F1‐score of EZpred EC number prediction is at least 34% higher than state‐of‐the‐art EC number prediction models.” |
| ProteEC-CLA | 备选 | 在 ESM2 基础上结合对比学习与代理注意力机制（agent attention）预测 EC 编号的工具。 | [Proteins Structure Function and Bioinformatics 2025](https://doi.org/10.1002/prot.26822) | Yue Zhao (Beijing Forestry University) | 较新 · 3 次 | 作者摘要原句：“ProteEC-CLA utilizes contrastive learning to construct positive and negative sample pairs, which not only enhances sequence feature extraction but also improves the utilization of unlabeled data.” |
| [plantiSMASH 2.0](https://github.com/plantismash/plantismash) | 备选 | 植物生物合成基因簇（BGC）检测工具，支持部分酶家族底物预测与启动子 TF 结合位点分析；内置覆盖 430 个基因组约 30k 个 BGC 的数据库。 | [Journal of Molecular Biology 2026](https://doi.org/10.1016/j.jmb.2026.169798) | Elena Del Pup (Wageningen University & Research) +3 | 较新 · 21 次 | 作者摘要原句：“Together, these improvements make plantiSMASH 2.0 a powerful and comprehensive platform for the detection and characterization of plant biosynthetic pathways, supporting and accelerating research in plant specialized metabolism and plant natural product …”；GitHub 最后提交 2026-02 |
| [KAAS](https://www.genome.jp/kegg/kaas/) | 备选 | KEGG 在线注释服务，通过双向最佳命中分配 KO 编号并重建通路图。 | [Nucleic Acids Research 2007](https://doi.org/10.1093/nar/gkm321) | Minoru I. Kanehisa (Kyoto University Institute for Chemical Research) | 标准 · 4594 次 | 论文摘要：“Here, we have developed a web-based server called KAAS (KEGG Automatic Annotation Server: http://www.genome.jp/kegg/kaas/) i.e. an implementation of a rapid method to automatically assign K numbers to genes in the genome, enabling reconstruction of KEGG …” |
| [Pathway Tools](https://bioinformatics.ai.sri.com/ptools/) | 备选 | 构建物种专属的通路/基因组数据库；在 PMN 流程中，先由 E2P2 预测酶，再用 Pathway Tools 建库（PlantCyc 即如此构建）。 | [Briefings in Bioinformatics 2019](https://doi.org/10.1093/bib/bbz104) | Peter E Midford (SRI International) | 成熟 · 260 次 | 作者摘要原句：“It can now support metabolic-model execution through the Web, it provides a more accurate gap filler for metabolic models; it supports development of models for organism communities distributed across a spatial grid; and model results may be visualized …” |
| [DeepECtransformer](https://github.com/kaistsystemsbiology/DeepProZyme) | 备选 | 基于 Transformer 从序列预测 EC 号。 | [Nature Communications 2023](https://doi.org/10.1038/s41467-023-43216-z) | Sang Yup Lee (Korea Advanced Institute of Science and Technology) | 成熟 · 144 次 | 论文摘要：“Here we present a deep learning model, DeepECtransformer, which utilizes transformer layers as a neural network architecture to predict EC numbers.”；GitHub 最后提交 2023-10 |


# 第 8 章 多基因组直系同源

多基因组比较研究常以跨物种的直系同源基因群划分为起点，本章对应[主页第 7 节](../README.zh.md#section-7)所涵盖的工具体系与基准评测脉络。启动分析前，研究者需准备好数据集中各个基因组的蛋白 FASTA 文件，具体输入规范可对照[按场景列出的数据需求](../README.zh.md#data-needs)。在框架 F7 的流程里，功能注释只针对每个直系同源群的代表序列执行，跳过对全部基因逐一注释的冗余步骤。这一设计大幅压低了计算开销。以默认流程为例，OrthoFinder 3 能够从多物种蛋白组直接输出直系同源群、基因树、物种树以及基因复制事件等一整套比较基因组学结果。

![OrthoFinder Chordata](../docs/figures/catalog/06_orthofinder_chordata_summary.jpg)

*OrthoFinder 在脊索动物数据集上的分析结果概览（图 3）。 Emms 与 Kelly 2019，《Genome Biology》图 3，doi:10.1186/s13059-019-1832-y，PMC6857279，CC BY。*

要读懂这类输出，先要分清三类容易混淆的基因关系。直系同源基因源于物种形成事件，分布于谱系分叉后的不同物种中，通常更倾向于保留祖先功能；旁系同源基因源于同一谱系内的基因复制，复制拷贝随后可能走向新功能化、亚功能化或丢失，常在跨物种比对中干扰对应关系的判断。异源同源基因缺乏共同祖先序列，仅因趋同演化而具备相似功能或结构特征。序列相似性本身不足以定论。只有把基因复制与物种形成节点放回进化树中定位，才能准确界定同源性质。

![Orthologs, paralogs and analogs](../figures/external/SCH_GFA_02_ortholog_paralog_analog.png)

*图：直系同源、旁系同源和异源同源，由基因复制和物种形成事件区分。图片：[Ortholog paralog analog examples.svg](https://commons.wikimedia.org/wiki/File:Ortholog_paralog_analog_examples.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

在实际分析中，直系同源群推断工具彼此可以替代，不同方法在算法路线与准确度上各有侧重。早期研究广泛采用基于马尔可夫聚类的图算法工具 OrthoMCL，该工具至今仍有大量文献引用，但新项目已普遍转向基于系统发育框架的 OrthoFinder 系列。框架 F7 默认采用 OrthoFinder 3，它在 v3.x 版本中改用 FAMSA 执行多序列比对，在保持高准确度的同时显著改善了可扩展性。同属可替代方案的工具还包括将系统发育树与网络标签传播相结合的 Broccoli、面向大规模数据的图算法工具 Proteinortho6、结合机器学习与语言模型的 SonicParanoid2，以及基于 OMAmer 归置实现线性扩展的 FastOMA；若希望在自有基因组与转录组上运行 OMA 算法并并入 OMA 公共基因组，也可以选用 OMA standalone。不同算法在分组边界上差异明显。在 OrthoBench 等评测基准上，系统发育推断与图聚类路线往往在精确度与召回率之间呈现不同取舍。

![OrthoBench comparison](../figures/external/orthofinder2026_fig2_orthobench.webp)

*图：各 orthogroup 推断工具在 OrthoBench 七项指标上的表现及综合排名。引自 Emms et al. 2026，《Nature Methods》，图 2，[doi:10.1038/s41592-026-03126-6](https://doi.org/10.1038/s41592-026-03126-6)，CC BY 4.0，未作修改。*

准确度之外，计算规模往往直接决定工具能否落地运行。传统的全对全序列比对计算量随输入蛋白组数量呈平方级增长，一旦物种面板扩展至数百乃至上千个基因组，运行时间与峰值内存都会迅速逼近计算节点的承受上限。物种增多后计算瓶颈很快显现。当物种面板体量非常大时，F7 建议选用 FastOMA 或 SonicParanoid2：前者凭借 OMAmer 归置实现线性扩展，一天内即可处理数千个真核基因组；后者借助机器学习与语言模型缓解全对全比对耗时与复杂结构域蛋白带来的难题，兼顾速度与精度。

![Orthology tool runtime and memory](../figures/external/orthofinder2026_fig4_runtime_memory.webp)

*图：输入蛋白组从 2 个增加到 1,024 个时，各直系同源推断工具的运行时间和峰值内存。引自 Emms et al. 2026，《Nature Methods》，图 4，[doi:10.1038/s41592-026-03126-6](https://doi.org/10.1038/s41592-026-03126-6)，CC BY 4.0，未作修改。*

仅凭蛋白序列相似性或单基因树推断直系同源，在经历多轮全基因组复制的植物类群中仍会留下歧义。染色体片段加倍后的差异性基因丢失与串联扩增，常使多个旁系拷贝在序列距离上极为接近。此时需要引入共线性信息辅助判别。将同源聚类与染色体上的基因排列顺序结合后，研究者可以识别保留祖先基因组位置的同线性直系同源基因，也能直接统计参考基因模型在近缘基因组中缺失同线性对应拷贝的比例。GENESPACE 在八个禾本科基因组间的比较结果，直观体现了序列聚类与同线性约束相结合的解析能力。

![GENESPACE synteny map](../figures/external/genespace2022_fig3_grass_riparian_synteny.jpg)

*图：GENESPACE 在八个禾本科基因组间的同线性图，并给出玉米基因模型在各基因组中缺少同线性直系同源基因的比例。引自 Lovell et al. 2022，《eLife》，图 3，[doi:10.7554/eLife.78526](https://doi.org/10.7554/eLife.78526)，CC BY 4.0，未作修改。*

完成本地从头聚类后，通常还需借助互补的公共参考目录交叉核对直系同源群。面向植物比较基因组学的 PLAZA 5.0 整合了基因家族、直系同源关系以及 GO 与 InterPro 功能注释投射；OrthoDB v12 提供附带功能描述的层级直系同源数据库；OMA browser 2024 持续维护高质量的直系同源知识库；PhylomeDB V5 收录全基因组基因树目录及基于进化树的直系同源预测，适合用来核查图聚类算法划定的分组边界；若需要在网页端跨多个基因组聚类对比并查看韦恩图、系统发育视图、共线性及家族扩张收缩结果，则可借助 OrthoVenn3。交叉核对有助于尽早发现过聚或拆分偏差。这种将同源基因按演化层级归类编目的思路，源头可追溯至尤金·库宁（Eugene Koonin）建立的直系同源基因簇（COG）体系，它为跨基因组功能注释确立了最早的分类框架。

![Eugene Koonin](../figures/external/P_koonin_2013.jpg)

*图：尤金·库宁（Eugene Koonin），直系同源基因簇（COG）的建立者。图片：[Eugene Koonin.jpg](https://commons.wikimedia.org/wiki/File:Eugene_Koonin.jpg)，Konrad Foerstner，CC BY 3.0，来自 Wikimedia Commons。*

无论采用图聚类还是系统发育树路线，直系同源推断都依赖可靠的序列比对基础。多序列比对直接制约着基因树拓扑结构的稳健程度，也决定了远缘物种间同源信号的检出灵敏度。比对质量决定了上游信号的上限。德斯·希金斯（Des Higgins）编写的 Clustal 多序列比对程序普及了渐进比对算法，使大规模蛋白序列的演化比较得以进入常规分析流程。

![Des Higgins](../figures/external/P_deshiggins_ismb2015.jpg)

*图：德斯·希金斯（Des Higgins），Clustal 多序列比对程序的作者。图片：[Des Higgins ISMB 2015.jpg](https://commons.wikimedia.org/wiki/File:Des_Higgins_ISMB_2015.jpg)，ismb，CC BY 2.0，来自 Wikimedia Commons。*

随着推断算法日益分化，直系同源领域逐渐形成了统一基准评测与公共知识库并重的格局。自然界基因的真实演化史通常难以直接观测，不同下游任务对精确度与召回率的侧重又各不相同，单靠局部经验很难客观评判算法优劣。社区基准由此成为衡量方法的标尺。克里斯托夫·德西莫兹（Christophe Dessimoz）长期从事直系同源推断算法与 OMA 数据库的研发，并深度参与 Quest for Orthologs 社区建设，推动了跨方法的系统化评测。

![Christophe Dessimoz](../figures/external/P_christophedessimoz_ismbeccb2019.jpg)

*图：克里斯托夫·德西莫兹（Christophe Dessimoz），从事直系同源推断和 OMA 直系同源数据库的研究，并参与 Quest for Orthologs 社区。图片：[Christophe Dessimoz ISMBECCB19-108 (48722254541).jpg](https://commons.wikimedia.org/wiki/File:Christophe_Dessimoz_ISMBECCB19-108_(48722254541).jpg)，ismb，CC BY 2.0，来自 Wikimedia Commons。*

获得可靠的直系同源群后，分析便按顺序推进到基因家族演化阶段。研究者通常先用 OrthoFinder 3、SonicParanoid2、Broccoli、Proteinortho6 或 FastOMA 确定各物种的直系同源群组成，再把家族计数矩阵与物种树输入下游模型，估计不同谱系上的基因家族扩张与收缩。这一流程前后衔接紧密。目前使用最广泛的软件是 CAFE 5，它改进了多线程支持，利用伽马分布速率类别显式建模不同家族间的演化速率变异，并直接通过命令行参数控制分析，省去额外的辅助脚本。若研究转向在系统树上以简约法或似然法重构基因家族的获得、丢失与大小变化，或者希望按分支估计出生、死亡与创新速率，则可以分别采用 Count 与 BadiRate。下表汇总了本章涉及的 16 项直系同源推断工具、参考数据库、家族演化软件与评测服务，并完整保留了各工具的角色定位、原始论文、通讯作者与机构、权威度及评价出处。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [Broccoli](https://github.com/rderelle/Broccoli) | 备选 | 结合系统发育树与网络标签传播推断直系同源关系的工具。 | [Molecular Biology and Evolution 2020](https://doi.org/10.1093/molbev/msaa159) | Romain Derelle (University of Birmingham) | 成熟 · 113 次 | 作者摘要原句：“In this article, we introduce Broccoli, a user-friendly pipeline designed to infer, with high precision, orthologous groups, and pairs of proteins using a phylogeny-based approach.”；GitHub 最后提交 2026-10 |
| [Proteinortho6](https://gitlab.com/paulklemm_PHD/proteinortho) | 备选 | 面向大规模数据的图算法（共）直系同源检测工具。 | [Frontiers in Bioinformatics 2023](https://doi.org/10.3389/fbinf.2023.1322477) | Marcus Lechner (Philipps University of Marburg) | 较新 · 46 次 | 作者摘要原句：“In this contribution, we evaluate and implement major algorithmic improvements that significantly enhance the speed of the analysis without reducing precision.” |
| [CAFE 5](https://github.com/hahnlab/CAFE5) | 备选 | 在演化速率变异模型下分析基因家族扩张与收缩的工具。 | [Bioinformatics 2020](https://doi.org/10.1093/bioinformatics/btaa1022) | Dan Vanderpool (Indiana University Bloomington) | 标准 · 949 次 | 作者摘要原句：“These include improved support for multithreading, the explicit modeling of rate variation among families using gamma-distributed rate categories, and command-line arguments that preclude the use of accessory scripts.”；GitHub 最后提交 2026-10 |
| [PLAZA 5.0](https://bioinformatics.psb.ugent.be/plaza/) | 资源 | 植物比较基因组学平台：涵盖基因家族、直系同源与 GO/InterPro 注释投射。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab1024) | Klaas Vandepoele (Ghent University) | 成熟 · 281 次 | 作者摘要原句：“This latest release also comes with a set of new and updated features: a new BED import functionality for the workbench, improved interactive visualizations for functional enrichments and genome-wide mapping of gene sets, and a fully redesigned and extended …” |
| [OrthoFinder 3](https://github.com/OrthoFinder/OrthoFinder) | 默认（F7） | 可扩展的系统发育直系同源推断工具（v3.x 版本采用 FAMSA 比对）。 | [Nature Methods 2026](https://doi.org/10.1101/2025.07.15.664860) | Steven L. Kelly (University of Oxford) | 成熟 · 122 次 | 作者摘要原句：“This extends OrthoFinder's high-accuracy comparative genomic framework to provide substantially enhanced scalability and accuracy.”；GitHub 最后提交 2026-11 |
| [FastOMA](https://github.com/DessimozLab/FastOMA) | 备选 | 呈线性扩展的快速直系同源推断工具（基于 OMAmer 归置）。 | [Nature Methods 2025](https://doi.org/10.1038/s41592-024-02552-8) | Christophe Dessimoz (SIB Swiss Institute of Bioinformatics) | 较新 · 37 次 | 作者摘要原句：“Here, addressing this, 'FastOMA' provides linear scalability for orthology inference, enabling the processing of thousands of eukaryotic genomes within a day.”；GitHub 最后提交 2026-11 |
| [SonicParanoid2](https://gitlab.com/salvo981/sonicparanoid2) | 备选 | 结合机器学习与语言模型的快速直系同源推断工具。 | [Genome biology 2024](https://doi.org/10.1186/s13059-024-03298-4) | Wataru Iwasaki (Institute for Quantitative Biosciences, The University of Tokyo) | 较新 · 56 次 | 作者摘要原句：“SonicParanoid is one of the fastest tools for orthology inference; however, its scalability and accuracy have been hampered by time-consuming all-versus-all alignments and the existence of proteins with complex domain architectures.” |
| [OrthoDB v12](https://www.orthodb.org) | 资源 | 附带功能描述的层级直系同源数据库（见 OrthoDB 与 BUSCO 联合更新论文）。 | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae987) | Evgeny M. Zdobnov (University of Geneva) +1 | 标准 · 592 次 | 无摘要或仓库说明可引；见原文 |
| [OMA browser 2024](https://omabrowser.org) | 资源 | OMA 直系同源数据库 2024 更新版。 | [Nucleic Acids Research 2023](https://doi.org/10.1093/nar/gkad1020) | Natasha Glover (SIB Swiss Institute of Bioinformatics) | 成熟 · 112 次 | 论文摘要：“In this update paper, we present the latest developments in the OMA browser knowledgebase, which aims to provide high-quality orthology inferences and facilitate the study of gene families, genomes and their evolution.” |
| [OrthoVenn3](https://orthovenn3.bioinfotoolkits.net/) | 备选 | 在线比较基因组平台，支持跨多个基因组聚类并对比直系同源群，提供韦恩图与系统发育视图。 | [Nucleic Acids Research 2023](https://doi.org/10.1093/nar/gkad313) | Ling Xu (China Agricultural University) +1 | 标准 · 582 次 | 作者摘要原句：“Furthermore, OrthoVenn3 now provides gene family contraction and expansion analysis to support researchers better understanding the evolutionary history of gene families, as well as collinearity analysis to detect conserved and variable genomic structures.” |
| PhylomeDB V5 | 资源 | 全基因组基因树目录及基于进化树的直系同源预测库；可用于核对基于图聚类的直系同源群。[待确认: 2026-11-14 访问 phylomedb.org 返回 503] | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab966) | Toni Gabaldón (Institució Catalana de Recerca i Estudis Avançats) | 小众 · 99 次 | 论文摘要：“Here, we describe the latest evolution of PhylomeDB (version 5).” |
| [OrthoMCL](https://orthomcl.org/) | 备选 | 经典图聚类直系同源分组；仍被引用，新项目多改用 OrthoFinder。 | [Genome Research 2003](https://doi.org/10.1101/gr.1224503) | David S. Roos (University of Pennsylvania) | 标准 · 6548 次 | 作者摘要原句：“OrthoMCL provides a scalable method for constructing orthologous groups across multiple eukaryotic taxa, using a Markov Cluster algorithm to group (putative) orthologs and paralogs.” |
| [Quest for Orthologs benchmark](https://orthology.benchmarkservice.org/) | 参考 | 直系同源推断方法的标准基准评测服务。 | [Nature Methods 2016](https://doi.org/10.1038/nmeth.3830) | Christophe Dessimoz (SIB Swiss Institute of Bioinformatics) | 成熟 · 259 次 | 作者摘要原句：“Achieving high accuracy in orthology inference is essential for many comparative, evolutionary and functional genomic analyses, yet the true evolutionary history of genes is generally unknown and orthologs are used for very different applications across …” |
| [OMA standalone](https://omabrowser.org/standalone/) | 备选 | 在自有基因组和转录组上运行 OMA 直系同源算法，可并入 OMA 公共基因组。 | [Genome Research 2019](https://doi.org/10.1101/gr.243212.118) | Christophe Dessimoz (SIB Swiss Institute of Bioinformatics) | 成熟 · 187 次 | 论文摘要：“Here, we describe the OMA pipeline available as a standalone program for Linux and Mac.” |
| [Count](https://www.iro.umontreal.ca/~csuros/gene_content/count.html) | 备选 | 在系统树上用简约法或似然法分析基因家族获得/丢失与大小演化。 | [Bioinformatics 2010](https://doi.org/10.1093/bioinformatics/btq315) | Miklós Csűös (Université de Montréal) | 标准 · 506 次 | 无摘要或仓库说明可引；见原文 |
| [BadiRate](https://github.com/fgvieira/badirate) | 备选 | 按分支估计基因家族出生、死亡与创新速率的似然方法。 | [Bioinformatics 2011](https://doi.org/10.1093/bioinformatics/btr623) | Julio Rozas (Institut de Recerca de la Biodiversitat de la Universitat de Barcelona) | 成熟 · 133 次 | 作者摘要原句：“We have assessed the accuracy of BadiRate by computer simulations, and have also illustrated its functionality by analyzing a representative empirical dataset.”；GitHub 最后提交 2020-08 |

面对众多算法与数据库，选型时不应脱离具体分析目标盲目追求单项指标。Quest for Orthologs 基准服务在 20 个不同基准上系统比较了主流直系同源推断方法，各工具在精度与召回之间存在各自不同的取舍（doi:10.1038/nmeth.3830）。没有哪套算法能在全部场景中同时占优。若下游任务侧重高可信的单拷贝直系同源基因建树，应优先参考强调精度的基准表现；若目标是跨基因组功能投射或基因家族全局清点，则需结合召回率与物种面板规模综合权衡，按与自身用途最接近的基准挑选方法。


# 第 9 章 定位与拓扑

蛋白的定位决定其功能边界。在全基因组功能注释中，信号肽识别、跨膜拓扑结构预测与亚细胞定位判定通常作为 F1+ 阶段的附加分析项，对应仓库[主页第 8 节](../README.zh.md#section-8)整理的工具说明、原始论文、实验室信息、权威度档位、文献评价与评测要点。新合成的多肽链往往携带 N 端靶向肽或疏水跨膜区段，借此进入内质网和高尔基体构成的分泌途径，或定位于质体、线粒体与细胞核等区室。结合这些定位与拓扑证据，才能把序列相似性注释落到具体的细胞区室和膜作用场景中。

这类预测对输入数据的要求很低。运行 SignalP、TargetP 等工具时，通常只需准备蛋白序列，完整清单可对照[按场景列出的数据需求](../README.zh.md#data-needs)。结果管理上应坚持单表整合：所有定位与拓扑输出都作为 F1+ 附加列直接并入功能注释总表，不要另建第二张主表，以免后续按分泌特征或膜区段筛选基因时出现编号错位。

![Secretory pathway organelles](../figures/external/SCH_GFA_06_secretory_pathway_organelles.png)

*图：分泌途径涉及的细胞器，许多亚细胞定位预测的背景。图片：[Organelles of the Secretory Pathway.png](https://commons.wikimedia.org/wiki/File:Organelles_of_the_Secretory_Pathway.png)，Holly Fischer, University of Michigan，CC BY 3.0，来自 Wikimedia Commons。*

围绕分泌途径与膜系统归属，常用预测工具可分为信号肽与拓扑、细胞器定位以及植物分泌组三组。信号肽与跨膜拓扑必须互补判定。N 端信号肽的疏水核心与首个跨膜螺旋在理化特征上颇为接近，单靠一类算法容易把分泌蛋白误判为单次跨膜蛋白。因此默认用 SignalP 6.0 识别信号肽，再搭配一个跨膜拓扑工具区分真实的膜区段和内外朝向。SignalP 6.0 借助蛋白语言模型检测全部五类信号肽及其切割位点，并可直接应用于宏基因组数据。

![Signal peptide types](../figures/external/GFA_09_S04_signalp6_five_signal_peptide_types_fig1.jpg)

*图：SignalP 6.0 区分的五类信号肽的区域结构。引自 Teufel et al. 2022，《Nature Biotechnology》，图 1，[doi:10.1038/s41587-021-01156-3](https://doi.org/10.1038/s41587-021-01156-3)，CC BY 4.0，未作修改。*

在跨膜拓扑预测环节，默认方案是 DeepTMHMM 或 TMbed。两款默认拓扑工具各有侧重。DeepTMHMM 基于深度学习蛋白语言模型，能够高精度识别并预测 α-螺旋和 β-桶两类膜蛋白的拓扑结构与胞内、胞外朝向。TMbed 基于 ProtT5 嵌入同时预测跨膜螺旋、β-桶和信号肽，在全蛋白组规模下运行很快，单台消费级台式机数小时内即可完成，其性能持平或优于依赖多序列比对（MSA）演化信息的传统方法。备选方案中，Phobius 同样支持联合预测跨膜拓扑结构与信号肽；基于 HMM 的 TMHMM 2.0 则仅用于复现历史文献中的旧表，常规新分析不必再用。

![Transmembrane topology](../figures/external/GFA_09_S04_transmembrane_topology_tmem141.png)

*图：TMEM141 预测的跨膜拓扑，标出胞内和胞外朝向。图片：[TMEM141 Transmembrane Diagram.png](https://commons.wikimedia.org/wiki/File:TMEM141_Transmembrane_Diagram.png)，Doodlendoodle21，CC0，来自 Wikimedia Commons。*

从算法脉络看，信号肽与跨膜拓扑预测已由早期隐马尔可夫模型和常规深度神经网络转向蛋白语言模型。这一演进直接抬高了预测上限。借助大规模序列预训练表征，SignalP 6.0、DeepTMHMM 和 TMbed 无需构建耗时的多序列比对，即可捕捉更丰富的进化与结构上下文。在 SignalP 6.0 与 5.0 的基准对比中，新架构在信号肽检测与切割位点预测上的提升清晰可见，因此成为当前优先采用的默认工具。

![SignalP 6.0 performance](../figures/external/signalp6_fig2_performance.jpg)

*图：SignalP 6.0 与 5.0 在信号肽检测和切割位点预测上的比较。引自 Teufel et al. 2022，《Nature Biotechnology》，图 2，[doi:10.1038/s41587-021-01156-3](https://doi.org/10.1038/s41587-021-01156-3)，CC BY 4.0，未作修改。*

第二组工具面向细胞器与全细胞亚细胞定位，包括 TargetP 2.0、LOCALIZER、DeepLoc 2.1 与 WoLF PSORT，彼此属于可替代方案。具体选型取决于目标区室。若需要覆盖多个亚细胞区室并判定膜蛋白类型，选用基于蛋白语言模型的 DeepLoc 2.1，其中规模更大的 ProtT5 模型较 ESM-1B 模型略有优势。在植物与病原互作分析中，LOCALIZER 专门预测植物蛋白和病原效应蛋白在叶绿体、线粒体及细胞核中的定位，在 652 个植物蛋白测试集上的叶绿体与线粒体靶向准确率高于对比方法；内置植物模型的 WoLF PSORT 可作为经典备选，拟南芥等植物体系的结果还可对照整合实验与预测数据的 SUBA3 数据库进行核对。当研究聚焦于质体与线粒体靶向时，优先采用 TargetP 2.0，它通过识别 N 端靶向肽区分分泌信号肽以及线粒体、叶绿体和其他质体、类囊体腔转运肽，其多类靶向信号识别的 ROC 表现见下图。

![TargetP 2.0 ROC curves](../figures/external/targetp2_fig3_roc.jpg)

*图：TargetP 2.0 与其他方法识别信号肽以及线粒体、叶绿体和类囊体腔转运肽的 ROC 曲线。引自 Almagro Armenteros et al. 2019，《Life Science Alliance》，图 3，[doi:10.26508/lsa.201900429](https://doi.org/10.26508/lsa.201900429)，CC BY 4.0，未作修改。*

第三组工具服务于植物分泌组鉴定，由 SignalP 6.0 与 ApoplastP 按顺序串联构成。仅有信号肽预测还不够。植物蛋白经 SignalP 检出分泌信号肽后，仍可能滞留在内质网或高尔基体等胞内区室，需要继续用 ApoplastP 区分其是否真正定位于细胞外的质外体。ApoplastP 同样适用于病原效应蛋白分析，在效应蛋白质外体定位预测中达到 75% 的灵敏度与 5% 的假阳性率，将富含半胱氨酸分类器的准确率提升超过 13%。下表汇总了本章涉及的全部定位与拓扑预测工具，完整列出各自的角色定位、适用场景、原始论文、通讯作者实验室、权威度与文献评价。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [SignalP 6.0](https://services.healthtech.dtu.dk/services/SignalP-6.0/) | 默认（信号肽） | 基于蛋白语言模型预测全部五类信号肽的工具。 | [Nature Biotechnology 2022](https://doi.org/10.1038/s41587-021-01156-3) | Henrik Nielsen (Technical University of Denmark) | 标准 · 3441 次 | 论文摘要：“We introduce SignalP 6.0, a machine learning model that detects all five SP types and is applicable to metagenomic data.” |
| [TMHMM 2.0](https://services.healthtech.dtu.dk/services/TMHMM-2.0/) | 备选 | 基于 HMM 预测跨膜螺旋的工具。 | [Journal of Molecular Biology 2001](https://doi.org/10.1006/jmbi.2000.4315) | Anders Krogh (Technical University of Denmark) | 标准 · 14533 次 | 无摘要或仓库说明可引；见原文 |
| [Phobius](https://phobius.sbc.su.se/) | 备选 | 联合预测跨膜拓扑结构与信号肽的工具。 | [Journal of Molecular Biology 2004](https://doi.org/10.1016/j.jmb.2004.03.016) | Erik L. L. Sonnhammer (Karolinska Institutet) | 标准 · 2783 次 | 无摘要或仓库说明可引；见原文 |
| [WoLF PSORT](https://wolfpsort.hgc.jp/) | 备选 | 内置植物模型的亚细胞定位预测工具。 | [Nucleic Acids Research 2007](https://doi.org/10.1093/nar/gkm259) | Kenta Nakai (Korea Center for Disease Control and Prevention) | 标准 · 4718 次 | 无摘要或仓库说明可引；见原文 |
| [LOCALIZER](https://localizer.csiro.au/) | 备选 | 预测植物蛋白与病原效应蛋白在叶绿体、线粒体及细胞核定位的工具。 | [Scientific Reports 2017](https://doi.org/10.1038/srep44598) | Jana Sperschneider (Commonwealth Scientific and Industrial Research Organisation) | 标准 · 521 次 | 作者摘要原句：“LOCALIZER shows greater prediction accuracy for chloroplast and mitochondrial targeting compared to other methods for 652 plant proteins.” |
| [DeepLoc 2.1](https://services.healthtech.dtu.dk/services/DeepLoc-2.1/) | 备选 | 基于蛋白语言模型预测亚细胞定位与膜蛋白类型的工具。 | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae237) | Henrik Nielsen (Technical University of Denmark) | 成熟 · 290 次 | 作者摘要原句：“Notably, DeepLoc 2.1 outperforms existing models, with the larger ProtT5 model exhibiting a marginal advantage over the ESM-1B model.” |
| [TargetP 2.0](https://services.healthtech.dtu.dk/services/TargetP-2.0/) | 备选 | 预测 N 端靶向肽（信号肽、线粒体、叶绿体与类囊体转运肽）的工具。 | [Life Science Alliance 2019](https://doi.org/10.26508/lsa.201900429) | Arne Elofsson (Stockholm University) +1 | 标准 · 1263 次 | 论文摘要：“Here, we demonstrate this by presenting TargetP 2.0, a novel state-of-the-art method to identify N-terminal sorting signals, which direct proteins to the secretory pathway, mitochondria, and chloroplasts or other plastids.” |
| [DeepTMHMM](https://dtu.biolib.com/DeepTMHMM) | 默认拓扑（DeepTMHMM 或 TMbed） | 跨膜拓扑结构预测工具（预印本）。 | [bioRxiv (Cold Spring Harbor Laboratory) 2022](https://doi.org/10.1101/2022.04.08.487609) | Ole Winther (University of Copenhagen) | 标准 · 1984 次 | 作者摘要原句：“We introduce DeepTMHMM, a deep learning protein language model-based algorithm that can detect and predict the topology of both alpha helical and beta barrels proteins with unprecedented accuracy.” |
| [TMbed](https://github.com/BernhoferM/TMbed) | 默认拓扑（DeepTMHMM 或 TMbed） | 基于 ProtT5 嵌入预测跨膜螺旋、β-桶和信号肽；在全蛋白组规模下运行很快。 | [BMC Bioinformatics 2022](https://doi.org/10.1186/s12859-022-04873-x) | Michael Bernhofer (Technical University of Munich) | 成熟 · 122 次 | 作者摘要原句：“TMbed completes predictions for entire proteomes within hours on a single consumer-grade desktop machine at performance levels similar or better than methods, which are using evolutionary information from multiple sequence alignments (MSAs) of protein …”；GitHub 最后提交 2026-02 |
| [ApoplastP](https://apoplastp.csiro.au/) | 备选 | 预测植物蛋白或效应蛋白是否定位于质外体；构建分泌组时可与 SignalP 互补。 | [New Phytologist 2017](https://doi.org/10.1111/nph.14946) | Jana Sperschneider (Commonwealth Scientific and Industrial Research Organisation) | 成熟 · 225 次 | 作者摘要原句：“ApoplastP predicts apoplastic localization in effectors with a sensitivity of 75% and a false positive rate of 5%, improving the accuracy of cysteine-rich classifiers by > 13%.” |
| [SUBA3](https://suba.live/) | 备选 | 整合实验与预测的拟南芥亚细胞定位数据库；用于核对植物定位预测。 | [Nucleic Acids Research 2012](https://doi.org/10.1093/nar/gks1151) | A. Harvey Millar (The University of Western Australia) | 成熟 · 318 次 | 无摘要或仓库说明可引；见原文 |


# 第 10 章 植物基因家族

通用同源比对流程虽能覆盖多数保守蛋白的功能注释，但难以精确解析高度扩增且结构域组合严苛的植物特有基因家族。本章对应仓库[主页第 9 节](../README.zh.md#section-9)的植物特定基因家族分类体系，围绕抗病受体分析框架 F8（NLR）与转录调控分析框架 F9（TF 与激酶）展开方法梳理，并汇集相关工具的原始文献、研发机构、权威度与评价要点。两套框架的输入前提各不相同。在框架 F8 中，NLR 分类需以 InterProScan 的结构域注释结果作为输入，并可附上可选的 HRP 窗口列表；若课题不涉及抗病或 NLR 分析，直接跳过 F8 即可。框架 F9 针对转录因子与蛋白激酶的分类则要求采用 iTAK，或选用附带书面说明的同等级替代工具，各分析场景的具体输入清单可查阅[按场景列出的数据需求](../README.zh.md#data-needs)。

转录因子与蛋白激酶的注释涵盖家族归类与顺式调控解析两个互补环节。在全蛋白组尺度上，家族识别与分类主要选用 iTAK 或 TAPscan v4，前者同时覆盖植物转录因子与蛋白激酶体系，后者依据家族规则检测转录相关蛋白，并配套链型植物（streptophyte）范围的物种数据库。成员归属确定后，结合基序与调控网络分析依托 PlantTFDB / PlantRegMap、PlantPAN (latest) 与 JASPAR 2026。PlantTFDB / PlantRegMap 收录植物转录因子家族、结合基序及调控网络，PlantPAN (latest) 面向启动子区结合位点检索与实验条件聚类，JASPAR 2026 则提供开放且经审校的结合谱，可用于核查 PlantTFDB 与 PlantPAN 预测结果背后的基序依据。植物转录因子家族的规模差异悬殊。这种长尾分布直接影响分类模型的数据集构建与序列 k-mer 编码，而 JASPAR CORE 跨类群结合谱自 2004 年至 2026 年的持续积累，也使启动子基序扫描的覆盖范围不断扩大。

![Plant transcription factor family distribution](../figures/external/GFA_10_S05_megaplanttf2026_fig1_tf_family_distribution.jpg)

*图：PlantTFDB v4.0 中植物转录因子家族的分布（线性尺度和对数尺度），以及用于转录因子家族分类的二分类数据集构建和蛋白序列 k-mer 频率编码。引自 Akotenou et al. 2026，《Bioinformatics》，图 1，[doi:10.1093/bioinformatics/btaf678](https://doi.org/10.1093/bioinformatics/btaf678)，CC BY 4.0，未作修改。*

![JASPAR CORE growth](../figures/external/jaspar2026_fig1_core_growth.jpg)

*图：JASPAR CORE 转录因子结合谱从 2004 年到 2026 年版本的增长，按类群分色。引自 Ovek Baydar et al. 2026，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkaf1209](https://doi.org/10.1093/nar/gkaf1209)，CC BY 4.0，未作修改。*

![Plant transcription factor architecture and TF versus TR distinction](../figures/external/GFA_10_S04_plant_tf_architecture_tf_vs_tr.png)

*图：植物转录因子（TF）典型模块化结构、作用机制及与转录调控因子（TR）的区分。TF 通过序列特异性 DNA 结合域（DBD）结合启动子顺式作用元件并招募转录机器；不含 DBD 的 TR 通过蛋白互作或染色质重塑发挥调控作用，注释时需结合多结构域规则避免混淆。示意图，为本仓库绘制。*

植物核苷酸结合富亮氨酸重复序列受体（NLR）介导胞内免疫识别，按 LRR、NB-ARC、CC 与 TIR 等结构域的组合可划分为多个亚组。蛋白组层面的识别工具互为替代。在 NLRtracker + RefPlantNLR、Resistify、NLRexpress 与 RGAugury 之中，框架 F8 建议将 NLRtracker 与 Resistify 对比使用：NLRtracker 依托经实验验证的参考集 RefPlantNLR，读取 InterProScan 输出的结构域结果并提取分类；Resistify 则直接从蛋白序列出发，借助 NLRexpress 基于机器学习预测的 CC、TIR、NB-ARC 与 LRR 基序完成快速分型，二者对照可减少边界序列的误判。若课题涉及 NBS、RLK 与 RLP 等广义抗病基因类似物，可选用 RGAugury；在运行 NLR-Annotator 或 NLRtracker 之前，也可先用基于 MEME 基序的 NLR-Parser 做快速初筛。抗病基因注释的参考数据库以 PRGdb 4.0 为主，该库配套提供自动预测流程 DRAGO3。

仅靠蛋白组注释容易低估真实拷贝数。由于植物 NLR 基因常在染色体上呈串联簇排列，序列同源性高且结构多变，常规基因注释往往会漏掉其中不少成员。基因组序列上的位点定位由此与蛋白侧识别形成互补，具体流程在 NLR-Annotator 与 NLRSeek 中二选一即可。单独使用 NLR-Annotator 时，程序不依赖已有基因模型或转录本支持，直接在基因组上定位结构层的 NLR 位点；NLRSeek 则在整合 NLR-Annotator 的基础上衔接定点重注释与 NLRtracker，能够找回蛋白组中遗漏的 NLR 并直接完成归类。

![Plant NLR domain structures](../figures/external/GFA_10_S03_nlr_subgroups_domain_structures_plants2023_fig1.jpg)

*图：植物 NLR 按结构域组成划分的亚组，显示 LRR、NB-ARC、CC 和 TIR 结构域。引自 Hao et al. 2023，《Plants》，图 1，[doi:10.3390/plants12152794](https://doi.org/10.3390/plants12152794)，CC BY 4.0，未作修改。*

除转录调控因子与抗病受体外，碳水化合物活性酶、蛋白酶及膜转运蛋白也分别有对应的专有分类体系，所用工具按功能彼此互补。碳水化合物活性酶（CAZyme）以 CAZy 作为家族分类标准，实际注释主要借助 dbCAN3 分配 CAZy 家族并基于亚家族 HMM 数据库推断底物；若希望脱离 HMM 框架做独立参照，可选用基于保守肽段模式的 CUPP。肽酶与蛋白酶抑制剂家族的整理依托 MEROPS 及其经审校的底物信息，适合生成规范的蛋白酶家族列表。膜转运蛋白的归类以 TCDB (2021) 为主，用于为膜转运蛋白（如浆果中的糖和离子转运蛋白）分配 TC 家族；面向已测序基因组的自动化转运蛋白注释可辅以带 TransAAP 流程的 TransportDB 2.0，查看拟南芥膜蛋白的共识拓扑与亚细胞定位预测则可参考 ARAMEMNON。次生代谢酶基因常在染色体上成簇分布。在分析这类生物合成基因簇时，可结合 plantiSMASH 等工具联合展示基因簇概览、共表达热图与 hive plot，将单家族酶的分类延伸至完整代谢通路。

![plantiSMASH outputs](../figures/external/plantismash2017_fig2_outputs.jpg)

*图：plantiSMASH 对植物生物合成基因簇的输出，包括基因簇概览、共表达热图和 hive plot。引自 Kautsar et al. 2017，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkx305](https://doi.org/10.1093/nar/gkx305)，CC BY 4.0，未作修改。*

下表汇总了本章收录的 20 项工具与参考资源，逐一列出其在流程中的角色、适用场景、原始论文、研发实验室、权威度档位与出处评价。选型时应结合维护状态与目标类群权衡。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [iTAK](https://github.com/kentnf/iTAK) | 备选 | 植物转录因子与蛋白激酶识别及分类工具。 | [Molecular Plant 2016](https://doi.org/10.1016/j.molp.2016.09.014) | Zhangjun Fei (Robert W. Holley Center for Agriculture & Health) | 标准 · 1466 次 | GitHub 最后提交 2026-04 |
| [TAPscan v4](https://tapscan.plantcode.cup.uni-freiburg.de/) | 备选 | 基于家族规则检测转录相关蛋白的工具，配套链型植物（streptophyte）范围的数据库。 | [The Plant Journal 2024](https://doi.org/10.1111/tpj.17184) | Stefan Andreas Rensing (University of Freiburg) | 较新 · 20 次 | 论文摘要：“Here, we present TAPscan v4, including an updated web interface (https://tapscan.plantcode.cup.uni-freiburg.de/), which enables an in-depth representation of the distribution of 138 TAP families across 678 species from diverse groups of organisms, with a …” |
| [PRGdb 4.0](http://prgdb.org/) | 备选 | 附带 DRAGO 注释流程的植物抗病基因数据库。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab1087) | Walter Sanseverino +1 | 小众 · 97 次 | 作者摘要原句：“DRAGO3, the tool for automatic annotation and prediction of plant resistance genes behind PRGdb, has been improved in both accuracy and sensitivity, leading to more reliable predictions.” |
| [RGAugury](https://bitbucket.org/yaanlpc/rgaugury) | 备选 | 识别抗病基因类似物（NBS、RLK、RLP）的分析流程。 | [BMC Genomics 2016](https://doi.org/10.1186/s12864-016-3197-x) | Frank M. You (Agriculture and Agri-Food Canada) | 成熟 · 280 次 | 无摘要或仓库说明可引；见原文 |
| [Resistify](https://github.com/SwiftSeal/resistify) | 备选 | 利用 NLRexpress 基序从蛋白序列中快速识别并分类 NLR 的工具。 | [Bioinformatics and Biology Insights 2025](https://doi.org/10.1177/11779322241308944) | Moray Smith (James Hutton Institute) | 较新 · 26 次 | 作者摘要原句：“Accurately identifying NLRs from these genomes is a prerequisite for improving our understanding of NLRs and identifying novel sources of disease resistance.”；GitHub 最后提交 2026-07 |
| [NLRtracker + RefPlantNLR](https://github.com/slt666666/NLRtracker) | 备选 | 利用 RefPlantNLR 特征从蛋白组或转录本中提取并分类 NLR 的工具与参考集。 | [PLoS Biology 2021](https://doi.org/10.1371/journal.pbio.3001124) | Sophien Kamoun (University of East Anglia) | 成熟 · 223 次 | 论文摘要：“Here, we describe a comprehensive reference dataset of experimentally validated plant nucleotide-binding leucine-rich repeat (NLR) immune receptors.”；GitHub 最后提交 2024-03 |
| [NLR-Annotator](https://github.com/steuernb/NLR-Annotator) | 备选 | 不依赖已有基因注释、直接在基因组序列上定位 NLR 位点的工具。 | [PLANT PHYSIOLOGY 2020](https://doi.org/10.1104/pp.19.01273) | Brande B. H. Wulff (John Innes Centre) | 成熟 · 273 次 | 论文摘要：“Here, we developed NLR-Annotator, a software tool for in silico NLR identification independent of transcript support.”；GitHub 最后提交 2023-07 |
| [NLRexpress](https://github.com/eliza-m/NLRexpress) | 备选 | 基于机器学习预测 CC/TIR/NB-ARC/LRR 基序的工具。 | [Frontiers in Plant Science 2022](https://doi.org/10.3389/fpls.2022.975888) | Andrei‐José Petrescu (Institute of Biochemistry) | 小众 · 26 次 | GitHub 最后提交 2022-08 |
| [NLRSeek](https://github.com/Wang-Mengda/NLRSeek) | 备选 | 结合 NLR-Annotator 位点、靶向重注释与 NLRtracker 以找回蛋白组中遗漏 NLR 的流程。 | [aBIOTECH 2025](https://doi.org/10.1016/j.abiote.2025.100001) | Jinding Liu (Nanjing Agricultural University) +1 | 较新 · 0 次 | 论文摘要：“To address this problem, we developed NLRSeek ( https://github.com/Wang-Mengda/NLRSeek ), a genome reannotation–based pipeline for NLR identification.”；GitHub 最后提交 2026-02 |
| [PlantTFDB / PlantRegMap](http://planttfdb.gao-lab.org) | 资源 | 植物转录因子家族、结合基序与调控网络数据库。 | [Nucleic Acids Research 2019](https://doi.org/10.1093/nar/gkz1020) | Jinpu Jin (Peking University) +1 | 标准 · 1310 次 | 无摘要或仓库说明可引；见原文 |
| [PlantPAN (latest)](https://plantpan.itps.ncku.edu.tw) | 资源 | 植物启动子与转录因子结合位点分析平台。 | [Nucleic Acids Research 2023](https://doi.org/10.1093/nar/gkad945) | Wen-Chi Chang (Academia Sinica) | 成熟 · 183 次 | 作者摘要原句：“These improvements included easy-to-read experimental condition clusters, searchable gene-centered interfaces for the identification of promoter regions' binding preferences by considering experimental condition clusters and peak visualization for all …” |
| [dbCAN3](https://github.com/linnabrown/run_dbcan) | 备选 | 碳水化合物活性酶（CAZyme）及其底物注释工具。 | [Nucleic Acids Research 2023](https://doi.org/10.1093/nar/gkad328) | Yanbin Yin (University of Nebraska–Lincoln) | 标准 · 1282 次 | 作者摘要原句：“We have updated the meta server to dbCAN3 with the following new functions and components: (i) dbCAN-sub as a profile Hidden Markov Model database (HMMdb) for substrate prediction at the CAZyme subfamily level; (ii) searching against experimentally …”；GitHub 最后提交 2025-04 |
| [CAZy](http://www.cazy.org/) | 资源 | 碳水化合物活性酶家族的参考分类体系，也是 dbCAN3 注释所依据的分类标准。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab1045) | Nicolas Terrapon (Centre National de la Recherche Scientifique) | 标准 · 2795 次 | 论文摘要：“Here we briefly summarize the increase in novel families and the annotations conducted during the last 8 years.” |
| [MEROPS](https://www.ebi.ac.uk/merops/) | 资源 | 肽酶与蛋白酶抑制剂家族数据库，附带经审校的底物信息；用于整理蛋白酶基因家族表。 | [Nucleic Acids Research 2017](https://doi.org/10.1093/nar/gkx1134) | Neil David Rawlings (European Bioinformatics Institute) | 标准 · 1961 次 | 作者摘要原句：“Cross-references have been established between MEROPS and the PANTHER database at both the family and protein-species level, which will help to improve curation and coverage between the resources.” |
| [TCDB (2021)](https://www.tcdb.org/) | 资源 | 转运蛋白分类数据库；为膜转运蛋白（如浆果中的糖和离子转运蛋白）分配 TC 家族。 | [Nucleic Acids Research 2020](https://doi.org/10.1093/nar/gkaa1004) | Milton H. Saier (University of California San Diego) +1 | 标准 · 511 次 | 无摘要或仓库说明可引；见原文 |
| [JASPAR 2026](https://jaspar.elixir.no/) | 资源 | 开放的经审校转录因子结合谱数据库（含植物转录因子）；可用于查看 PlantTFDB/PlantPAN 预测结果背后的基序。 | [Nucleic Acids Research 2025](https://doi.org/10.1093/nar/gkaf1209) | Boris Lenhard (Hammersmith Hospital) +5 | 成熟 · 216 次 | 无摘要或仓库说明可引；见原文 |
| [NLR-Parser](https://github.com/steuernb/NLR-Parser) | 备选 | 基于 MEME 基序的植物 NLR 基因筛查；NLR-Annotator 或 NLRtracker 之前的快速初筛。 | [Bioinformatics 2015](https://doi.org/10.1093/bioinformatics/btv005) | Burkhard Steuernagel (John Innes Centre) +1 | 成熟 · 130 次 | GitHub 最后提交 2018-12 |
| [CUPP](https://cupp.info/) | 备选 | 基于保守肽段模式的 CAZyme 家族与功能注释；dbCAN HMM 的替代。 | [Biotechnology for Biofuels 2019](https://doi.org/10.1186/s13068-019-1436-5) | Kristian Barrett (Technical University of Denmark) | 小众 · 78 次 | 作者摘要原句：“The CUPP runtime, F-score, sensitivity, and precisions of family and subfamily annotations match or represent an improvement compared to state-of-the-art tools.” |
| [TransportDB 2.0](http://www.membranetransport.org/transportDB2/index.html) | 备选 | 已测序基因组的转运蛋白注释，附 TransAAP 注释流程。 | [Nucleic Acids Research 2016](https://doi.org/10.1093/nar/gkw1068) | Liam D. H. Elbourne (Macquarie University) | 成熟 · 358 次 | 作者摘要原句：“This pipeline is now fully automated enabling it to better keep pace with the accelerating rate of genome sequencing.” |
| ARAMEMNON | 备选 | 拟南芥膜蛋白数据库，提供共识拓扑与定位预测。 | [PLANT PHYSIOLOGY 2003](https://doi.org/10.1104/pp.011577) | Reinhard Kunze (University of Cologne) | 标准 · 751 次 | 无摘要或仓库说明可引；见原文 |


# 第 11 章 非编码 RNA 功能资源

植物基因组的功能注释不能止步于蛋白编码基因。DNA 转录后存在两条并行通路，一条经由 mRNA 翻译为蛋白质，另一条则直接生成具备调控或结构功能的非编码 RNA（ncRNA）。单靠蛋白表无法推导这类位点的功能。开展非编码 RNA 功能注释时，分析通常必须依托转录组数据或已知的 ncRNA 位点；至于基因结构预测与转座子库构建，则分别归属结构注释库与 TE-Lib，具体输入条件可对照[按场景列出的数据需求](../README.zh.md#data-needs)。本章对应仓库[主页第 10 节](../README.zh.md#section-10)的内容，除将各类资源的适用范围、组合逻辑与评测要点融入正文讲解外，也在章末完整保留涵盖原始论文、通讯实验室、权威度档位与出处评价的工具总表，相关链接均指回仓库。

![DNA to protein or ncRNA](../figures/external/SCH_GSA_08_dna_to_protein_or_ncrna.png)

*图：DNA 转录为 mRNA 再翻译成蛋白，或转录为非编码 RNA；两条路径都产生有功能的产物。图片：[DNA to protein or ncRNA.svg](https://commons.wikimedia.org/wiki/File:DNA_to_protein_or_ncRNA.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

跨物种通用型非编码 RNA 家族数据库（如 Rfam 15）收录了跨细胞生物各大类群的保守序列家族，但在植物基因组注释中仍需配合植物专用资源使用。原因在于植物小 RNA 的生成机制、靶标配对规则以及长链非编码 RNA 的谱系特异性，都与通用结构家族模型存在明显差异。通用目录难以替代植物专用库。从实际分析流程看，本章整理的 11 项功能注释资源按职责分为三组：互补使用的 miRNA 参考库、按先后顺序衔接的小 RNA 靶标预测与验证资源，以及用于比对检索的 lncRNA 与 circRNA 目录库。

![Rfam taxonomic distribution](../figures/external/rfam15_fig1_taxonomic_distribution.jpg)

*图：Rfam 15 序列库中细胞生物的分类分布。引自 Ontiveros-Palacios et al. 2025，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkae1023](https://doi.org/10.1093/nar/gkae1023)，CC BY 4.0，未作修改。*

识别小 RNA 位点后的首要任务是规范命名与家族归类，这一环节需要互补使用 miRBase、PmiREN 2.0 与 sRNAanno。miRBase 是长期通行的 microRNA 参考序列与命名基准，其更新版本进一步补充了 microRNA 基因注释质量以及产物细胞功能信息。针对植物类群，PmiREN 2.0 在原有基础上新增了来自 91 个植物物种的 19 363 条 miRNA 记录，使数据规模翻倍，更适合作为植物 miRNA 百科加以对照。实际为植物物种命名 miRNA 时，通常将 miRBase 与 PmiREN 2.0 配合检索，以提高家族归属的准确性。若分析对象扩展至次级小干扰 RNA，尤其是 phasiRNA 位点注释，则应选用 sRNAanno，该库在包括葡萄在内的多个植物物种中以统一标准注释了 miRNA、phasiRNA 与 hc-siRNA。三类参考库各有侧重。整理物种级注释结果时，常需将整体统计与单个位点的详细报告结合呈现，例如 iwa-miRNA 对汇总页和 ath-MIR156b 单基因报告页的组织方式，便于逐项核查注释质量与位点细节。

![iwa-miRNA report pages](../figures/external/iwamirna2022_fig3_summary_report.jpg)

*图：iwa-miRNA 的汇总页和 ath-MIR156b 的报告页。引自 Zhang et al. 2022，《Genomics》，Proteomics & Bioinformatics，图 3，[doi:10.1016/j.gpb.2021.02.010](https://doi.org/10.1016/j.gpb.2021.02.010)，CC BY 4.0，未作修改。*

完成小 RNA 命名后，推断其生物学功能还需明确下游靶标。microRNA 经由前体加工成熟后，通过序列互补识别并调控靶 mRNA，这一作用机制构成了计算预测的依据，也是靶标分析必须按顺序推进的原因。流程的第一步是利用序列互补与评分模型预测候选靶标，可在 psRNATarget (2017 release) 与 psRobot 两项备选工具之间择一使用。psRNATarget (2017 release) 作为广泛采用的在线预测服务，通过改进评分体系在不显著增加总预测输出的前提下提高了 miRNA 与 mRNA 互作的召回率；psRobot 则在靶基因预测之外兼顾植物小 RNA 荟萃分析。仅靠序列预测仍存在假阳性风险。流程的第二步需要进入 TarDB 核验实验证据，该库汇总了跨物种保守靶标以及具备降解组与 PARE（Parallel Analysis of RNA Ends）测序支持的植物 miRNA 靶标和 miRNA 触发的 phasiRNA，可直接用于检验 psRNATarget 等工具给出的候选结果。

![microRNA biogenesis](../figures/external/SCH_GFA_01_mirna_biogenesis.png)

*图：microRNA 的生成过程及其作用于靶 mRNA 的方式。图片：[MiRNA.svg](https://commons.wikimedia.org/wiki/File:MiRNA.svg)，Kelvinsong，CC BY 3.0，来自 Wikimedia Commons。*

与作用机制相对清晰的小 RNA 相比，长链非编码 RNA（lncRNA）和环状 RNA（circRNA）的序列保守性普遍较低，常需先依据其与蛋白编码基因的相对位置划分为基因间、内含子、正义、反义或双向等类别，再对照已有目录开展比对。针对这一需求，PLncDB V2.0、GreeNC 2.0、CANTATAdb 3.0、PlantCircRNA 与 ncPlantDB 五个数据库构成了互补检索体系。在 lncRNA 领域，PLncDB V2.0 定位为植物 lncRNA 百科数据库，GreeNC 2.0 在更新 16 个物种并新增 78 个物种后累计注释了超过 495 000 条 lncRNA，CANTATAdb 3.0 则提供了更新版本的植物 lncRNA 收录。环状 RNA 方向则可检索 PlantCircRNA。综合性的 ncPlantDB 覆盖 43 个植物物种，整合了 353 140 条 ncRNA、3799 个潜在 ncRNA 编码小肽（ncPEP）以及 4 647 071 条互作记录，涵盖细胞类型层面的互作信息。这些目录库本身不直接赋予功能注释。它们仅用于背景查询与存在性核对，具体生物学功能仍须结合表达谱或实验验证另行推断。

![Types of long non-coding RNA](../figures/external/SCH_GSA_07_lncrna_types.jpg)

*图：长链非编码 RNA 按位置分类：基因间、内含子、正义、反义和双向。图片：[Types of long-noncoding.jpg](https://commons.wikimedia.org/wiki/File:Types_of_long-noncoding.jpg)，Juliane C. R. Fernandes et al., 2019，CC BY 4.0，来自 Wikimedia Commons。*

下表汇总了上述 11 项工具与数据库的角色定位、适用场景、原始文献、通讯实验室、权威度档位及出处摘录。阅读权威度档位时，需要结合发表年份综合判断。miRBase、psRNATarget (2017 release) 与 psRobot 沿用时间较长，属于标准档位的基础工具；PmiREN 2.0、sRNAanno 与 PLncDB V2.0 已形成成熟应用；TarDB 与 GreeNC 2.0 虽属小众档位，却分别在降解组验证与植物 lncRNA 编目上覆盖特定需求；2024 年发布的 ncPlantDB、CANTATAdb 3.0 与 PlantCircRNA 目前引用量较低而列为较新档位，但往往包含更近期的物种基因组与注释更新。选型时须兼顾引用积淀与数据更新。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [miRBase](https://www.mirbase.org/) | 资源 | microRNA 参考序列与命名数据库。 | [Nucleic Acids Research 2018](https://doi.org/10.1093/nar/gky1141) | Sam Griffiths‐Jones (University of Manchester) | 标准 · 5364 次 | 作者摘要原句：“We describe improvements to the database and website to provide more information about the quality of microRNA gene annotations, and the cellular functions of their products.” |
| [psRobot](http://omicslab.genetics.ac.cn/psRobot/) | 备选 | 植物小 RNA 荟萃分析与靶基因预测工具。 | [Nucleic Acids Research 2012](https://doi.org/10.1093/nar/gks554) | Meng Wang (Chinese Academy of Sciences) +1 | 标准 · 660 次 | 无摘要或仓库说明可引；见原文 |
| [ncPlantDB](https://bis.zju.edu.cn/ncPlantDB) | 资源 | 涵盖 43 个物种的植物 ncRNA 数据库，包含潜在 ncRNA 编码小肽与细胞类型互作信息。 | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae1017) | Ming Chen (Zhejiang University) | 较新 · 16 次 | 论文摘要：“To address this gap, we present ncPlantDB (https://bis.zju.edu.cn/ncPlantDB), a comprehensive database integrating ncRNA and ncPEP data across 43 plant species. ncPlantDB encompasses 353 140 ncRNAs, 3799 ncPEPs and 4 647 071 interactions, sourced from …” |
| [PLncDB V2.0](https://www.tobaccodb.org/plncdb/) | 资源 | 植物 lncRNA 百科数据库。 | [Nucleic Acids Research 2020](https://doi.org/10.1093/nar/gkaa910) | Peijian Cao (China Tobacco) | 成熟 · 188 次 | 无摘要或仓库说明可引；见原文 |
| [GreeNC 2.0](http://greenc.sequentiabiotech.com) | 资源 | 植物 lncRNA 目录数据库。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab1014) | Riccardo Aiese Cigliano | 小众 · 82 次 | 论文摘要：“Here we present our most recent update where 16 species have been updated, while 78 species have been added, resulting in the annotation of more than 495 000 lncRNAs.” |
| [CANTATAdb 3.0](http://cantata.amu.edu.pl) | 资源 | 更新版植物 lncRNA 数据库。 | [Plant and Cell Physiology 2024](https://doi.org/10.1093/pcp/pcae081) | Michał Wojciech Szcześniak (Adam Mickiewicz University in Poznań) | 较新 · 20 次 | 无摘要或仓库说明可引；见原文 |
| [PlantCircRNA](https://plant.deepbiology.cn/PlantCircRNA/) | 资源 | 植物环状 RNA（circRNA）数据库。 | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae709) | Xiaoyong Sun (Shandong Agricultural University) | 较新 · 15 次 | 论文摘要：“We developed PlantCircRNA (https://plant.deepbiology.cn/PlantCircRNA/) to fill this gap.” |
| [psRNATarget (2017 release)](https://www.zhaolab.org/psRNATarget/) | 备选 | 植物小 RNA 靶基因预测在线服务。 | [Nucleic Acids Research 2018](https://doi.org/10.1093/nar/gky316) | Patrick Xuechun Zhao (Noble Research Institute) | 标准 · 1644 次 | 作者摘要原句：“This update enhances its analytical performance by developing a new scoring schema that is capable of discovering miRNA-mRNA interactions at higher 'recall rates' without significantly increasing total prediction output.” |
| [PmiREN 2.0](https://pmiren.com) | 资源 | 植物 miRNA 百科数据库。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab811) | Lei Li (Peking University) +1 | 成熟 · 129 次 | 论文摘要：“Here we report the update of PmiREN2.0 (https://pmiren.com/) with an addition of 19 363 miRNA entries from 91 plants, doubling the amount of data in the original version.” |
| [sRNAanno](http://www.plantsrnas.org/) | 资源 | 跨多个植物物种（含葡萄）统一注释的小 RNA 位点资源库（涵盖 miRNA、phasiRNA 和 hc-siRNA）。 | [Horticulture Research 2021](https://doi.org/10.1038/s41438-021-00480-8) | Rui Xia (South China Agricultural University) | 成熟 · 159 次 | 无摘要或仓库说明可引；见原文 |
| [TarDB](http://www.biosequencing.cn/TarDB/) | 资源 | 具降解组数据支持的植物 miRNA 靶标及 miRNA 触发的 phasiRNA 数据库；可用于核验 psRNATarget 的预测结果。 | [BMC Genomics 2021](https://doi.org/10.1186/s12864-021-07680-5) | Xuan Ma (Tianjin Normal University) | 小众 · 69 次 | 论文摘要：“Here, we report TarDB, an online database that collects three categories of relatively high-confidence plant miRNA targets: (i) cross-species conserved miRNA targets; (ii) degradome/PARE (Parallel Analysis of RNA Ends) sequencing supported miRNA targets; …” |


# 第 12 章 表达支持的功能

序列同源性与结构域检索可以推测基因的潜在生化活性，却难以回答它在生物体内究竟何时、何处发挥作用。引入基因表达或共表达数据，能够为这类功能假说补充时空与调控语境。不过，表达数据不能作为实验级 GO 证据。转录本检出与表达相关只提供间接佐证，无法直接证明催化功能或分子互作。若要借助表达谱评估基因功能，前期需准备 RNA-seq 数据，且样本最好来自同一基因型，以减少跨基因型变异带来的定量偏差。各分析流程的输入门槛，可查阅仓库中的[按场景列出的数据需求](../README.zh.md#data-needs)。本章对应仓库[主页第 11 节](../README.zh.md#section-11)，整合了该节的说明、涵盖论文、实验室、权威度与评价的完整工具表以及评测要点。

实际分析通常先从公共资源入手。表达图谱类资源之间呈互补关系，适合用来查询葡萄基因的时空表达模式。Grapevine Expression Atlas 基于欧亚葡萄（V. vinifera Corvina）多器官与发育时期的 54 份转录组样本，直接给出葡萄特异的时空表达谱；Expression Atlas (2024) 由 EMBL-EBI 维护，汇总了包含植物实验在内的 bulk 与单细胞基线及差异表达数据集；scPlantDB 则面向植物单细胞图谱，专门收录细胞类型与标记基因信息。在无需自行建网的场景下，共表达门户类资源同样彼此互补。借助 ATTED-II v11 与 CoNekT，研究者可以直接按共表达邻域快速完成关联推断功能核查，前者侧重植物基因共表达检索与跨物种比较，后者提供交互式的共表达网络在线分析与可视化。

当公共图谱缺少目标基因型或特定处理条件的数据时，研究者需要基于自测表达矩阵自行建网。这类网络构建工具彼此可以替代。按数据形态与推断目标区分，常规 bulk 转录组数据适合用 WGCNA 构建加权基因共表达模块，以共表达关联推断基因功能；单细胞与空间转录组数据则应改用与 Seurat 直接兼容的 hdWGCNA。若要推断有向的转录因子-靶基因调控关系，可选用基于树集成算法的 GENIE3，并配合 iTAK/PlantTFDB 的转录因子列表使用；当数据规模扩大时，GRNBoost2 / Arboreto 提供了可扩展的 GENIE3 式基因调控网络推断实现。

![Gene co-expression networks and guilt-by-association inference](../figures/external/GFA_12_S02_coexpression_network_guilt_by_association.png)

*图：基因共表达网络与关联推断（guilt by association）机制示意。多组织与多胁迫 RNA-seq 表达矩阵构建出共表达模块，未知基因若与已知花青素合成酶基因紧密聚集，可提出可检验的功能假说，但共表达仅反映相关性而非因果关系，仍需实验验证。示意图，为本仓库绘制。*

判读表达图谱时，研究者首先要区分组织特异表达与广泛持家表达。下面两幅图展示了典型的图谱呈现方式。第一幅图取自 Expression Atlas 的 GTEx v8 数据集，展示了 40 个人体组织中特异性最强的标志基因热图，说明多组织图谱如何刻画器官特异基因的分布格局。第二幅图以野生草莓（Fragaria vesca）为例，将植物中的组织特异基因与持家基因置于多组织和多发育阶段热图中对照呈现，并辅以按基因类别和主要组织统计的组织特异性指数（Tau），便于定量衡量候选基因的表达专一程度。

![Expression Atlas heatmap](../figures/external/expressionatlas2026_fig1_gtex_heatmap.jpg)

*图：Expression Atlas 中 GTEx v8 在 40 个人体组织中特异性最强的标志基因热图。引自 Madrigal et al. 2026，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkaf1238](https://doi.org/10.1093/nar/gkaf1238)，CC BY 4.0，未作修改。*

![Wild strawberry expression atlas](../figures/external/GFA_12_S03_strawberry_atlas2026_fig2_expression_heatmap.jpg)

*图：野生草莓（Fragaria vesca）表达图谱：组织特异基因和持家基因在不同组织和发育阶段的表达热图，以及按基因类别和主要组织统计的组织特异性指数（Tau）。引自 Odagiri et al. 2026，《PeerJ》，图 2，[doi:10.7717/peerj.20740](https://doi.org/10.7717/peerj.20740)，CC BY 4.0，未作修改。*

下表汇总了本章的 9 项资源与工具。表内列明各工具的角色定位、适用场景、原始论文、通讯作者及所属机构，并给出权威度档位、被引次数与评价出处，便于搭建表达佐证流程时查阅对照。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| Grapevine Expression Atlas | 资源 | 欧亚葡萄（V. vinifera Corvina）多器官与发育时期表达图谱。 | [The Plant Cell 2012](https://doi.org/10.1105/tpc.112.100230) | Mario Pezzotti (University of Verona) | 成熟 · 461 次 | 论文摘要：“We developed a genome-wide transcriptomic atlas of grapevine (Vitis vinifera) based on 54 samples representing green and woody tissues and organs at different developmental stages as well as specialized tissues such as pollen and senescent leaves.” |
| [ATTED-II v11](https://atted.jp/) | 资源 | 植物基因共表达数据库。 | [Plant and Cell Physiology 2022](https://doi.org/10.1093/pcp/pcac041) | Takeshi Obayashi (Tohoku University) | 成熟 · 141 次 | 作者摘要原句：“We believe that with these improvements, ATTED-II is more valuable and powerful for supporting interspecies comparative studies and integrated analyses using heterogeneous data.” |
| [scPlantDB](https://biobigdata.nju.edu.cn/scplantdb/) | 资源 | 植物单细胞图谱数据库：收录细胞类型与标记基因。 | [Nucleic Acids Research 2023](https://doi.org/10.1093/nar/gkad706) | Dijun Chen (State Key Laboratory of Pharmaceutical Biotechnology) | 较新 · 99 次 | 论文摘要：“In this study, we present a systematic approach to construct a plant single-cell database, scPlantDB, which is publicly available at https://biobigdata.nju.edu.cn/scplantdb.” |
| [hdWGCNA](https://github.com/smorabit/hdWGCNA) | 备选 | 面向单细胞与空间转录组数据的共表达网络分析工具。 | [Cell Reports Methods 2023](https://doi.org/10.1016/j.crmeth.2023.100498) | Vivek Swarup (University of California, Irvine) | 标准 · 1047 次 | 作者摘要原句：“We showcase hdWGCNA using data from autism spectrum disorder and Alzheimer's disease brain samples, identifying disease-relevant co-expression network modules. hdWGCNA is directly compatible with Seurat, a widely used R package for single-cell and spatial …”；GitHub 最后提交 2026-06 |
| [CoNekT](https://conekt.sbs.ntu.edu.sg) | 备选 | 面向植物的共表达网络分析工具包与平台。 | [Nucleic Acids Research 2018](https://doi.org/10.1101/255075) | Sebastian Proost (Max Planck Institute of Molecular Plant Physiology) +1 | 成熟 · 128 次 | 论文摘要：“Here, we present CoNekT (Co-expression Network Toolkit), an open source web server, that contains user-friendly tools and interactive visualizations for comparative analyses of gene expression data and co-expression networks.” |
| [WGCNA](https://cran.r-project.org/package=WGCNA) | 备选 | 基于 bulk RNA-seq 构建加权基因共表达模块；与单细胞工具 hdWGCNA 对应，用于通过共表达关联推断基因功能。 | [BMC Bioinformatics 2008](https://doi.org/10.1186/1471-2105-9-559) | Steve Horvath (University of California, Los Angeles) | 标准 · 31417 次 | 无摘要或仓库说明可引；见原文 |
| [GENIE3](https://github.com/aertslab/GENIE3) | 备选 | 利用树集成算法从表达矩阵推断转录因子与靶基因的调控关系；可搭配 iTAK/PlantTFDB 的转录因子列表使用。 | [PLoS ONE 2010](https://doi.org/10.1371/journal.pone.0012776) | Vân Anh Huynh‐Thu (University of Liège) | 标准 · 2449 次 | 作者摘要原句：“It doesn't make any assumption about the nature of gene regulation, can deal with combinatorial and non-linear interactions, produces directed GRNs, and is fast and scalable.”；GitHub 最后提交 2022-04 |
| [Expression Atlas (2024)](https://www.ebi.ac.uk/gxa/) | 资源 | EMBL-EBI 旗下的基线与差异表达数据库，涵盖 bulk 和单细胞数据集（含植物实验）。 | [Nucleic Acids Research 2023](https://doi.org/10.1093/nar/gkad1021) | Irene Papatheodorou (European Bioinformatics Institute) | 较新 · 60 次 | 无摘要或仓库说明可引；见原文 |
| [GRNBoost2 / Arboreto](https://github.com/aertslab/arboreto) | 备选 | 可扩展的 GENIE3 式基因调控网络推断。 | [Bioinformatics 2018](https://doi.org/10.1093/bioinformatics/bty916) | Stein Aerts (VIB-KU Leuven Center for Brain & Disease Research) | 标准 · 745 次 | 作者摘要原句：“Arboreto includes both GRNBoost2 and an improved implementation of GENIE3, as a user-friendly open source Python package.”；GitHub 最后提交 2024-04 |


# 第 13 章 社区目录与命名

完成基因结构预测与功能注释后，命名一致性成为结果复用的第一道门槛。不同文献对同一基因常给出互不兼容的别名，跨版本参考基因组的编号也会发生漂移。跨研究整合数据很容易因此受阻。本章对应仓库中的[主页第 12 节](../README.zh.md#section-12)，围绕经整理的社区目录与命名参考源展开说明，并在文末附上包含原始论文、实验室、权威度与评价出处的完整工具表。调用这类外部目录时，分析人员须能够访问指定的社区目录，并准确记录所用版本号或访问日期，具体输入要求可对照[按场景列出的数据需求](../README.zh.md#data-needs)逐项核验。

在葡萄命名这一场景下，常用参考源按顺序包括 The grapevine gene nomenclature system、Grapedia Grapevine Reference Gene Catalogue 与 PN40024 reference annotation (PN_T2T / v5)。操作顺序不能颠倒。分析时应先将基因 ID 映射至当前 PN_T2T 版本，再按命名规范从 Grapedia 目录提取基因符号。参考组装 PN40024 虽历经九代自交，基因组内仍保留九处与氧化还原过程和蛋白磷酸化相关的杂合位点热点。从 12X.v2 上的 VCost.v3 与早期 v4 演进至 PN_T2T（v5）后，参考基因 ID 已发生多轮变更，因此发布前须将基因名称与 ID 映射至当前版本。对于已测序物种，国际社区需要协调一致的命名规范才能充分复用既有成果，Grimplet 等（2014）构建的命名规则体系为此提供了明确的判定流程。

![Grapevine gene naming decision tree](../figures/external/GFA_13_S01_grapevine_gene_naming_decision_tree_bmcgenomics2014_fig3.jpg)

*图：葡萄基因命名和重命名规则的决策树。引自 Grimplet et al. 2014，《BMC Genomics》，图 3，[doi:10.1186/1471-2164-15-1077](https://doi.org/10.1186/1471-2164-15-1077)，CC BY 4.0，未作修改。*

物种专属目录往往优先覆盖研究基础较充分的基因，面对大量缺乏人工审校的蛋白序列，分析流程仍需依托跨物种蛋白数据库补充命名信息。人工审校难以追上测序数据的增速。在 UniProtKB 条目页面中，功能描述、GO 注释、关键词和特征查看器整合在同一视图内，便于核对蛋白功能背景与序列特征。针对尚未审定的条目，UniProt 采用 Google 蛋白命名模型 ProtNLM (UniProt names) 提供推荐名称，并附带自动注释证据标签。读取这类名称时保留证据标签，能够把模型推断结果与人工审校条目清晰区分开来。

![UniProtKB entry page](../figures/external/GFA_13_S02_uniprot_entry_page_nar2025_fig1.jpg)

*图：UniProtKB 条目页面，包含功能描述、GO 注释、关键词和特征查看器。引自 The UniProt Consortium 2025，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkae1010](https://doi.org/10.1093/nar/gkae1010)，CC BY 4.0，未作修改。*

在葡萄研究体系中，将命名规则落实到具体基因座的实际依托是经人工审校的基因参考目录。该资源最早以 Grape Gene Reference Catalogue 为名发表（Navarro-Payá 等，2022），目前由 Grapedia Grapevine Reference Gene Catalogue 持续维护，收录欧亚葡萄（V. vinifera）的基因 ID 与符号对照表，同时附带功能描述、支持文献及置信度。目录随参考基因组同步更新。截至 2025 年 11 月发布的 v3.1 版，该目录已对齐至 T2T v5.1 注释。如下图所示，这一目录把已发表研究、转录组数据和基因组注释衔接在同一框架内，使不同课题组产出的结果能够使用统一的基因符号进行比对。

![Grape Gene Reference Catalogue](../figures/external/GFA_13_S02_grape_gene_reference_catalogue_context_fps2021_fig2.jpg)

*图：葡萄基因参考目录与已发表研究、转录组数据和基因组注释之间的关系。引自 Navarro-Payá et al. 2022，《Frontiers in Plant Science》，图 2，[doi:10.3389/fpls.2021.803977](https://doi.org/10.3389/fpls.2021.803977)，CC BY 4.0，未作修改。*

下表汇总了本章涉及的四项社区目录与命名思路，按角色、用途、原始论文、通讯作者实验室、权威度档位及出处评价逐项列明。选型时可按任务边界区分对待。若研究对象为葡萄，应以 PN40024 reference annotation (PN_T2T / v5) 为坐标基准，结合 The grapevine gene nomenclature system 与 Grapedia Grapevine Reference Gene Catalogue 完成符号标准化；若面对尚未人工审定的跨物种蛋白条目，则可采用 UniProt 中附带自动注释证据标签的 ProtNLM 推荐名称，并在方法部分写明所有参考目录的版本号或访问日期。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| The grapevine gene nomenclature system | 思路 | 葡萄基因命名规则建议。 | [BMC Genomics 2014](https://doi.org/10.1186/1471-2164-15-1077) | Jérôme Grimplet (Consejo Superior de Investigaciones Científicas) | 成熟 · 124 次 | 作者摘要原句：“To better exploit the results obtained by the international community, we think that a coordinated nomenclature for gene naming in species with sequenced genomes is essential.” |
| [Grapedia Grapevine Reference Gene Catalogue](https://grapedia.org/genes/) | 资源 | 经人工审校的欧亚葡萄（V. vinifera）基因 ID 与符号对照目录，附带功能描述、文献及置信度；v3.1 版（2025 年 11 月）已对齐至 T2T v5.1 注释。最早以 Grape Gene Reference Catalogue 为名发表（doi:10.3389/fpls.2021.803977）。 | 无文章 | — | 无论文 | 无摘要或仓库说明可引；见原文 |
| [ProtNLM (UniProt names)](https://www.uniprot.org/help/ProtNLM) | 思路 | UniProt 采用 Google 蛋白命名模型为未审定条目提供推荐名称，并附带自动注释证据标签。 | 无文章 | — | 无论文 | 无摘要或仓库说明可引；见原文 |
| [PN40024 reference annotation (PN_T2T / v5)](https://grapedia.org/) | 资源 | PN_T2T（v5）参考基因 ID，并含早期 v4（doi:10.1093/g3journal/jkad067）及 12X.v2 上的 VCost.v3（doi:10.1016/j.gdata.2017.09.002）；发布前须将基因名称与 ID 映射至当前版本。 | [Horticulture Research 2023](https://doi.org/10.1093/hr/uhad061) | Camille Rustenholz (Institut National de Recherche pour l'Agriculture, l'Alimentation et l'Environnement) +3 | 成熟 · 294 次 | 作者摘要原句：“Even though PN40024 derives from nine generations of selfing, we still found nine genomic hotspots of heterozygous sites associated with biological processes, such as the oxidation-reduction process and protein phosphorylation.” |


# 第 14 章 蛋白三维结构

本章对应仓库[主页第 13 节](../README.zh.md#section-13)，系统介绍蛋白三维结构预测、结构检索与结构域划分的方法，并在文末汇总含论文、实验室、权威度与评价出处的完整工具表及评测要点。在基因组功能注释中，英文术语 structure 专指蛋白质折叠形成的三维空间构象，有别于外显子与内含子排布构成的基因模型。开展相关分析以蛋白序列为起点。若要进一步检索远缘同源物，部分工具还需搭配 AlphaFold / PDB 类结构库，各类任务的输入清单可参阅[按场景列出的数据需求](../README.zh.md#data-needs)。

长期以来，蛋白功能注释主要依赖一级序列比对，但进化时间拉长后，氨基酸序列往往迅速分化。三维折叠构象的演化速率远低于序列。许多序列相似度极低的远缘同源蛋白，仍维持高度保守的空间骨架。近年兴起的结构字母表编码思路打破了三维比对的计算瓶颈，以 Foldseek 为代表的方法将局部空间几何关系离散为 3Di 字符，从而借助序列检索算法实现数亿级结构库的快速扫描。

![Foldseek workflow](../docs/figures/guide/published/foldseek_2024_fig1.png)

*图：Foldseek：查询和目标结构先转成 3Di 序列，以同一对角线上的两个 k-mer 命中预筛，再做无空位和有空位比对（a）；每个残基的 3Di 状态由该残基及其空间最近邻残基的特征学习得到（b）。原图未修改，引自 van Kempen M、Kim SS、Tumescheit C、Mirdita M、Lee J、Gilchrist CLM、Söding J、Steinegger M（2024），Fast and accurate protein structure search with Foldseek，Nature Biotechnology 42:243-246，Fig. 1，doi:10.1038/s41587-023-01773-0，PMC10869269，许可 CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)。*

理解蛋白质从一级序列到四级复合物的层级组织，有助于合理规划功能注释的算法组合。一级氨基酸序列决定局部二级结构元件，二级结构进一步折叠为具有独立稳定性的三级结构域，多条肽链或非蛋白分子组装则形成四级复合物。不同层次对应不同的计算任务。按照工具之间的协作方式，本章涉及的软件和数据库大致可分为可替代的结构预测模块、按先后顺序串联的检索确认流程，以及相互补充的目标库、结构域资源、语言模型嵌入与功能位点工具。

![Levels of protein structure](../figures/external/SCH_GFA_05_protein_structure_levels.png)

*图：蛋白质结构的四个层次：一级、二级、三级和四级。图片：[Protein structure (full).png](https://commons.wikimedia.org/wiki/File:Protein_structure_(full).png)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

获取目标物种的蛋白三维模型，首先要区分单体批量预测与多分子复合物建模两类场景。在整组蛋白单体预测方面，ColabFold、ESMFold / ESM-2 与 AlphaFold2 互为可替代方案。AlphaFold2 在 CASP14 评测中将单链从头预测精度推近实验解析水平，其代码与模型权重均保持开放，适合作为高精度基准。全蛋白组预测更看重吞吐效率。面对整个蛋白组的大规模序列时，运行原版多序列比对流程耗时偏高，实际工作中常改用 ColabFold 或 ESMFold。ColabFold 采用 MMseqs2 快速生成多序列比对，将检索提速 40 至 60 倍，可在单张显卡服务器上实现接近每日千个结构的预测通量；ESMFold 则基于 ESM-2 蛋白语言模型直接从单序列预测结构，跳过多序列比对，便于处理缺乏同源序列的蛋白。若目标蛋白已有高相似度实验模板，基于模板的同源建模服务 SWISS-MODEL 也可直接用于构建模型。

![AlphaFold on CASP14](../figures/external/alphafold2021_fig1_casp14.jpg)

*图：AlphaFold 在 CASP14 上的精度、预测结构与实验结构的对比，以及模型架构。引自 Jumper et al. 2021，《Nature》，图 1，[doi:10.1038/s41586-021-03819-2](https://doi.org/10.1038/s41586-021-03819-2)，CC BY 4.0，未作修改。*

拿到预测结构或待查模型后，结构检索与逐对确认通常按先后顺序串联执行。第一步是在大型结构数据库中快速筛出候选远缘同源物，默认工具为 Foldseek，常以 AFDB 作为搜索目标库。Foldseek 将局部三维邻域几何映射为 3Di 字母表，在分别达到 DALI 86%、TM-align 88% 与 CE 133% 灵敏度的同时，将计算耗时缩短了四到五个数量级。除 Foldseek 之外，同阶段的替代选项还包括基于嵌入向量做远缘同源检测与 TM-score 预测的 TM-Vec 2s、支持检索 AlphaFold DB 与 TED 结构域的 AlphaFind v2，以及长期用于评估折叠相似度的在线比对服务 DALI。粗筛命中仍需精确复核。第二步应借助严格的三维结构比对工具逐对验证结构一致性：单体蛋白的配对确认使用基于 TM-score 的 TM-align，若比对对象涉及多链复合物或核酸分子，则采用通用于蛋白与核酸结构的 US-align。

![Foldseek sensitivity and speed](../figures/external/foldseek2024_fig2_sensitivity_speed.png)

*图：Foldseek 与结构和序列比对工具在灵敏度、精确率-召回率、运行时间和比对质量上的比较。引自 van Kempen et al. 2024，《Nature Biotechnology》，图 2，[doi:10.1038/s41587-023-01773-0](https://doi.org/10.1038/s41587-023-01773-0)，CC BY 4.0，未作修改。*

当研究问题超出单条肽链，需要解析蛋白与蛋白、核酸、配体或离子之间的相互作用界面时，就需转入复合物预测模块。AlphaFold 3、RoseTTAFold All-Atom 与 Boltz-1 在这一环节互为可替代方案，在实践上只用于多组分复合物建模，不必消耗在常规全蛋白组单体建库上。由约翰·江珀等人主导发展的 AlphaFold 体系从单体折叠推进到联合生物分子复合物预测，大幅提升了蛋白与配体及核酸互作的建模精度。不过许可条款限制了部署范围。AlphaFold 3 的模型权重仅限非商业用途，且需向官方申请获取。若项目涉及商业场景或需要完全开放的本地部署环境，开源的 RoseTTAFold All-Atom 以及采用 MIT 许可、准确度接近 AlphaFold 3 且不受其权重条款限制的 Boltz-1 是直接可用的替代选择。

![John Jumper](../figures/external/GFA_14_S06_john_jumper_national_academies_2024.jpg)

*图：约翰·江珀（John Jumper，Google DeepMind），AlphaFold 研发的领导者。图片：[John M Jumper Google DeepMind (14 Sep 2024) - img 03.jpg](https://commons.wikimedia.org/wiki/File:John_M_Jumper_Google_DeepMind_(14_Sep_2024)_-_img_03.jpg)，National Academies - Earth and Life Studies，CC BY 3.0，来自 Wikimedia Commons。*

在功能注释中，多结构域蛋白往往兼具多种催化或调控活性，仅做全长结构比对容易掩盖单个功能模块的同源信号。基于三维结构切分结构域，能够将进化上独立折叠的功能单元清晰拆解出来。该环节的三项工具与资源彼此互补，分别是 Merizo、TED (The Encyclopedia of Domains) 与 CATH (2021)。对课题组自建或新预测的结构模型，可使用深度学习工具 Merizo 以自底向上的方式将残基聚类并切分为独立结构域。边界切分之后还需分类归属。作为结构分类学的经典资源，CATH (2021) 以层级体系收录并归类蛋白三维结构域，而 TED (The Encyclopedia of Domains) 则针对 AlphaFold DB 完成了大规模基于三维结构的结构域切分，二者共同提供参考结构域定义。

![Janet Thornton](../figures/external/P_janetthornton_plos.jpg)

*图：珍妮特·桑顿（Janet Thornton），蛋白质结构、CATH 分类和生物信息学资源的研究者。图片：[Plos thornton.jpg](https://commons.wikimedia.org/wiki/File:Plos_thornton.jpg)，PLoS，CC BY 3.0，来自 Wikimedia Commons。*

开展大规模结构检索时，还需明确区分检索软件与结构检索目标库。AlphaFold Protein Structure Database (2024) 与 AFDB clusters (Foldseek) 属于彼此互补的参考目标库，二者提供待检索的结构底库，本身属于数据资源，有别于执行比对的算法工具。实际检索宜先初筛再看细节。面对覆盖 UniProt 的海量预测模型，先在按三维结构聚类去冗余后的 AFDB clusters (Foldseek) 中做快速初筛，既能降低检索开销，也可揭示缺乏注释的暗蛋白家族与已知家族共享的折叠构象。锁定目标簇与代表蛋白后，再回到完整的 AlphaFold Protein Structure Database (2024) 查阅具体条目的三维构象，并结合 pLDDT 置信度着色与 Predicted Aligned Error 视图评估局部模型的可靠程度。

![AlphaFold DB structure in Mol*](../figures/external/GFA_14_S07_alphafolddb2024_fig6_molstar_plddt_coloring.jpg)

*图：在 Mol* 查看器中显示的 AlphaFold DB 结构条目，结构按 pLDDT 置信度着色，并标出一段 51.24 Å 的测量距离。引自 Varadi et al. 2024，《Nucleic Acids Research》，图 6，[doi:10.1093/nar/gkad1011](https://doi.org/10.1093/nar/gkad1011)，CC BY 4.0，未作修改。*

除了显式的三维原子坐标，预训练蛋白语言模型生成的数值嵌入也能直接携带序列与结构特征。ProtTrans (ProtT5)、ESM3 与 ProstT5 在这一维度上相互补充，为第 1、5、8 节中的语言模型工具提供特征输入。三款模型各有侧重。ProtTrans (ProtT5) 提取的残基级和蛋白级嵌入，直接充当本目录中 goPredSim、TMbed 与 ProstT5 等多款工具的底层特征。ProstT5 能将氨基酸序列直接翻译为 3Di 符号，使 Foldseek 无需预先预测三维结构即可运行检索，将推导 3Di 表示的速度提升三个数量级。ESM3 则融合了序列、结构与功能三种模态，提供开源轻量模型用于特征嵌入提取与蛋白设计。

完成结构预测、折叠检索与结构域切分后，若需进一步从三维构象推断活性口袋与功能位点，可引入彼此互补的 PARSE 与 WASP。二者仅用于后续深入分析。PARSE 借助局部三维结构嵌入向量预测酶的催化功能，在保持较高整体预测性能的同时将注释精确落到具体功能残基上；WASP 则通过 Foldseek 比对 AlphaFold DB，批量输出涵盖 GO、Pfam、PANTHER、CATH、Rhea 与 EC 编号的全蛋白组注释。下表完整汇总了本章收录的 23 项工具与数据库资源，列出各自角色、适用场景、原始论文、通讯作者机构、权威度档位与公开评价出处，便于按计算条件与分析阶段对照选取。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [AlphaFold2](https://github.com/google-deepmind/alphafold) | 备选 | 蛋白三维结构预测工具。 | [Nature 2021](https://doi.org/10.1038/s41586-021-03819-2) | John Jumper (Google DeepMind (United Kingdom)) +1 | 标准 · 51454 次 | GitHub 最后提交 2026-04 |
| [ColabFold](https://github.com/sokrypton/ColabFold) | 备选 | 采用 MMseqs2 生成多序列比对的快速 AlphaFold2 流程。 | [Nature Methods 2022](https://doi.org/10.1038/s41592-022-01488-1) | Milot Mirdita (Max Planck Institute for Multidisciplinary Sciences) +2 | 标准 · 9964 次 | 作者摘要原句：“ColabFold's 40-60-fold faster search and optimized model utilization enables prediction of close to 1,000 structures per day on a server with one graphics processing unit.”；GitHub 最后提交 2026-11 |
| [ESMFold / ESM-2](https://github.com/facebookresearch/esm) | 备选 | 基于蛋白语言模型的单序列三维结构预测工具。 | [Science 2023](https://doi.org/10.1126/science.ade2574) | Alexander W. Rives (New York University) | 标准 · 7612 次 | GitHub 已归档（最后提交 2024-02） |
| [AlphaFold 3](https://github.com/google-deepmind/alphafold3) | 备选 | 联合预测蛋白与核酸、配体及离子复合物三维结构的工具。 模型权重只按申请提供，且仅限非商业用途；批量预测单体时，开放的 AlphaFold2（另列一条）仍是可用选择。 | [Nature 2024](https://doi.org/10.1038/s41586-024-07487-w) | Max Jaderberg +2 | 标准 · 19677 次 | 作者摘要原句：“The new AlphaFold model demonstrates substantially improved accuracy over many previous specialized tools: far greater accuracy for protein–ligand interactions compared with state-of-the-art docking tools, much higher accuracy for protein–nucleic acid …”；GitHub 最后提交 2026-11 |
| [TED (The Encyclopedia of Domains)](https://ted.cathdb.info/) | 资源 | 对 AlphaFold DB 做基于三维结构的结构域切分数据库（TED）。 | [Science 2024](https://doi.org/10.1126/science.adq4946) | Christine Anne Orengo (Institute of Structural and Molecular Biology) +1 | 成熟 · 181 次 | 无摘要或仓库说明可引；见原文 |
| [CATH (2021)](https://www.cathdb.info/) | 资源 | 蛋白三维结构域层级分类数据库。 | [Nucleic Acids Research 2020](https://doi.org/10.1093/nar/gkaa1079) | Ian Sillitoe (Institute of Structural and Molecular Biology) | 标准 · 578 次 | 作者摘要原句：“Finally, we have improved links to and from CATH including SCOP, InterPro, Aquaria and 2DProt.” |
| [TM-align](https://zhanggroup.org/TM-align/) | 备选 | 基于 TM-score 的蛋白三维结构比对工具。 | [Nucleic Acids Research 2005](https://doi.org/10.1093/nar/gki524) | Yang Zhang (University at Buffalo, State University of New York) | 标准 · 4278 次 | 作者摘要原句：“On average, the resulting structure alignments have higher accuracy and coverage than those provided by these most often-used methods.” |
| [US-align](https://github.com/pylelab/USalign) | 备选 | 通用于蛋白与核酸的三维结构比对工具。 | [Nature Methods 2022](https://doi.org/10.1038/s41592-022-01585-1) | Yang Zhang (University of Michigan) | 标准 · 595 次 | 作者摘要原句：“Detailed analyses showed that the main advantage of US-align lies in the extensive optimization of the unified objective function powered by efficient heuristic search iterations, which substantially improve the accuracy and speed of the structural alignment …”；GitHub 最后提交 2026-10 |
| [DALI](http://ekhidna2.biocenter.helsinki.fi/dali/) | 备选 | 比对 PDB 或 AlphaFold DB 的三维结构比较在线服务。 | [Protein Science 2019](https://doi.org/10.1002/pro.3749) | Liisa Holm (University of Helsinki) | 标准 · 737 次 | 作者摘要原句：“Meta-analysis of independent reference-based evaluations of alignment accuracy and fold discrimination shows DALI at top rank in six out of 12 studies.” |
| [Foldseek](https://github.com/steineggerlab/foldseek) | 默认（结构搜索） | 基于 3Di 字母表的蛋白三维结构搜索工具，可检出序列搜索遗漏的远缘同源蛋白。 | [Nature Biotechnology 2023](https://doi.org/10.1038/s41587-023-01773-0) | Johannes Söding (Max Planck Institute for Multidisciplinary Sciences) +1 | 标准 · 3169 次 | 作者摘要原句：“Foldseek decreases computation times by four to five orders of magnitude with 86%, 88% and 133% of the sensitivities of Dali, TM-align and CE, respectively.”；GitHub 最后提交 2026-11 |
| [ProstT5](https://github.com/mheinzinger/ProstT5) | 备选 | 将氨基酸序列直接翻译为 3Di 符号的蛋白语言模型，使 Foldseek 无需预先预测三维结构即可运行。 | [NAR Genomics and Bioinformatics 2024](https://doi.org/10.1093/nargab/lqae150) | Michael Heinzinger (Technical University of Munich) | 成熟 · 454 次 | 作者摘要原句：“As a proof-of-concept for our novel approach, dubbed Protein ‘structure-sequence’ T5 (ProstT5), we showed improved performance for subsequent, structure-related prediction tasks, leading to three orders of magnitude speedup for deriving 3Di.”；GitHub 最后提交 2026-03 |
| TM-Vec 2s | 备选 | 基于嵌入向量做远缘同源检测与 TM-score 预测的工具（2026 预印本）。 | [bioRxiv (Cold Spring Harbor Laboratory) 2026](https://doi.org/10.64898/2026.02.05.704073) | Qiyun Zhu (Arizona State University) | 较新 · 2 次 | 作者摘要原句：“Benchmarks on the CATH and SCOPe domains for large-scale database queries showed that TM-Vec 2s is 185× faster than the original TM-Vec, while achieving higher TM-score prediction accuracy.” |
| [AlphaFold Protein Structure Database (2024)](https://alphafold.ebi.ac.uk) | 资源 | 覆盖 UniProt 的预测蛋白三维结构数据库；常作为 Foldseek 的搜索目标库。 | [Nucleic Acids Research 2023](https://doi.org/10.1093/nar/gkad1011) | Demis Hassabis (Google DeepMind (United Kingdom)) +1 | 标准 · 2431 次 | 作者摘要原句：“We also discuss the improvements and services added since its initial release, including enhancements to the Predicted Aligned Error viewer, customisation options for the 3D viewer, and improvements in the search engine of AlphaFold DB.” |
| [AlphaFind v2](https://alphafind.fi.muni.cz) | 备选 | 在 AlphaFold DB 与 TED 结构域上做三维结构相似性搜索的工具。 | [Nucleic Acids Research 2026](https://doi.org/10.1093/nar/gkag372) | Matej Antol (Masaryk University) | 较新 · 2 次 | 论文摘要：“In this paper, we present AlphaFind v2, an application for finding structurally similar proteins in the AlphaFold Database (https://alphafold.ebi.ac.uk/) of predicted structures.” |
| [WASP](https://github.com/gioodm/wasp-proteins-annotation) | 备选 | 通过 Foldseek 比对 AlphaFold DB 完成全蛋白组注释（涵盖 GO、Pfam、PANTHER、CATH、Rhea、EC）的工具。 | 无文章 | — | 无论文 | 仓库简介：“Python command-line software for whole-proteomes annotation based on structural homology.”；GitHub 最后提交 2026-10 |
| PARSE | 备选 | 利用局部三维结构嵌入向量注释蛋白功能位点的工具。 | [Proceedings of the National Academy of Sciences 2025](https://doi.org/10.1073/pnas.2513219122) | Russ Biagio Altman (Stanford Medicine) | 较新 · 27 次 | 作者摘要原句：“For the task of predicting the catalytic function of enzymes, PARSE achieves comparable or superior global performance to state-of-the-art machine learning methods (F1 score [Formula: see text] 85%) while simultaneously annotating the specific residues …” |
| [Merizo](https://github.com/psipred/Merizo) | 备选 | 对预测的蛋白三维结构做结构域切分的工具。 | [Nature Communications 2023](https://doi.org/10.1038/s41467-023-43934-4) | David T. Jones (University College London) | 较新 · 63 次 | 论文摘要：“Here, we describe a deep learning method for domain segmentation called Merizo, which learns to cluster residues into domains in a bottom-up manner.”；GitHub 最后提交 2025-05 |
| [RoseTTAFold All-Atom](https://github.com/baker-laboratory/RoseTTAFold-All-Atom) | 备选 | 联合预测蛋白与配体、核酸及修饰的三维结构；是复合物建模的开源替代方案。 | [Science 2024](https://doi.org/10.1126/science.adl2528) | Rohith Krishna (University of Washington) +6 | 标准 · 1298 次 | 论文摘要：“We describe RoseTTAFold All-Atom (RFAA), which combines a residue-based representation of amino acids and DNA bases with an atomic representation of all other groups to model assemblies that contain proteins, nucleic acids, small molecules, metals, and …”；GitHub 最后提交 2026-05 |
| [Boltz-1](https://github.com/jwohlwend/boltz) | 备选 | 开源生物分子复合物结构预测工具（MIT 许可），准确度接近 AlphaFold 3，且不受 AF3 权重条款限制。 [preprint] | [bioRxiv (Cold Spring Harbor Laboratory) 2024](https://doi.org/10.1101/2024.11.19.624167) | Jeremy Wohlwend (MIT Computer Science and Artificial Intelligence Laboratory) | 标准 · 795 次 | 作者摘要原句：“In this paper, we introduce Boltz-1, an open-source deep learning model incorporating innovations in model architecture, speed optimization, and data processing achieving Alphafold3-level accuracy in predicting the 3D structures of biomolecular complexes.”；GitHub 最后提交 2026-05 |
| [ESM3](https://github.com/evolutionaryscale/esm) | 备选 | 融合序列、结构与功能的多模态蛋白语言模型；提供开源轻量模型用于特征嵌入提取与蛋白设计。 | [Science 2025](https://doi.org/10.1126/science.ads0018) | Alexander W. Rives | 标准 · 1442 次 | 作者摘要原句：“ESM3 can follow complex prompts combining its modalities and is highly responsive to alignment to improve its fidelity.”；GitHub 最后提交 2026-11 |
| [ProtTrans (ProtT5)](https://github.com/agemagician/ProtTrans) | 备选 | 预训练蛋白语言模型；其生成的 ProtT5 嵌入是本目录中 goPredSim、TMbed、ProstT5 等多款工具的输入特征。 | [IEEE Transactions on Pattern Analysis and Machine Intelligence 2021](https://doi.org/10.1109/TPAMI.2021.3095381) | Burkhard Rost (Technical University of Munich) | 标准 · 3008 次 | 作者摘要原句：“We validated the advantage of using the embeddings as exclusive input for several subsequent tasks: (1) a per-residue (per-token) prediction of protein secondary structure (3-state accuracy Q3=81%-87%); (2) per-protein (pooling) predictions of protein …”；GitHub 最后提交 2025-05 |
| [AFDB clusters (Foldseek)](https://cluster.foldseek.com/) | 资源 | 基于三维结构的 AlphaFold 数据库聚类资源；可揭示哪些缺乏注释的"暗"蛋白家族与已知家族共享折叠构象。 | [Nature 2023](https://doi.org/10.1038/s41586-023-06510-w) | Pedro Beltrão (SIB Swiss Institute of Bioinformatics) +1 | 成熟 · 421 次 | 论文摘要：“Here, we developed a structural-alignment-based clustering algorithm—Foldseek cluster—that can cluster hundreds of millions of structures.” |
| [SWISS-MODEL](https://swissmodel.expasy.org/) | 备选 | 基于模板的同源建模服务。 | [Nucleic Acids Research 2018](https://doi.org/10.1093/nar/gky427) | Torsten F. Schwede (SIB Swiss Institute of Bioinformatics) | 标准 · 14323 次 | 论文摘要：“Here, we present an update to the SWISS-MODEL server, which pioneered the field of automated modelling 25 years ago and been continuously further developed.” |


# 第 15 章 下游富集

下游富集不产出新的功能标签。这一步骤位于功能注释总表合并完成之后，直接读取已生成的注释总表进行 GO/KEGG 富集分析。运行前须准备两项输入：已完成的功能注释表，以及界定清晰的背景基因集，背景集通常取当次发布的全部基因。各场景下的具体输入条件可查阅仓库中的[按场景列出的数据需求](../README.zh.md#data-needs)。本章对应仓库[主页第 14 节](../README.zh.md#section-14)，整理了该节说明、评测要点，以及含论文、实验室、权威度和评价的完整工具表，文中相关链接均指回仓库。

过表示分析是下游富集最常用的方法，该组内的候选工具彼此可替代，涵盖 topGO、GOATOOLS、clusterProfiler 4.0、GOseq、g:Profiler (2023)、ShinyGO、DAVID (2025 update) 与 agriGO v2.0。以葡萄背景集分析时，运行 topGO 或 clusterProfiler 即可。topGO 在统计检验中兼顾 GO 图拓扑结构；clusterProfiler 4.0 作为 R 语言富集分析包，支持直接读取 `merged_function_table.tsv` 构建自定义 TERM2GENE 映射。当数据存在基因长度检出偏倚时，应选用 GOseq 校正 RNA-seq 带来的长度偏好性。偏好 Python 环境时，GOATOOLS 支持有向无环图（DAG）向上传播、GO slim 提取与富集分析。若倾向网页端服务，g:Profiler (2023) 整合了基因 ID 转换、驱动条目过滤与图可视化，ShinyGO 收录了 Ensembl/STRING 植物物种注释，agriGO v2.0 面向农业物种，DAVID (2025 update) 则新增了用于跨物种分析的 DAVID Ortholog。不同工具的检出比例存在差异。Klopfenstein et al. (2018) 对比了 GOATOOLS、DAVID 与 GOstats 在五个基因簇上检出显著 GO 条目相关基因的比例，如下图所示。

![Enrichment tool comparison](../figures/external/goatools2018_fig4_enrichment_tool_comparison.jpg)

*图：GOATOOLS、DAVID 和 GOstats 在五个基因簇上找到显著 GO 条目相关基因的比例。引自 Klopfenstein et al. 2018，《Scientific Reports》，图 4，[doi:10.1038/s41598-018-28948-z](https://doi.org/10.1038/s41598-018-28948-z)，CC BY 4.0，未作修改。*

许多下游信号无法简单截断为离散名单。当差异表达呈现连续梯度、信号为不设阈值的排序列表时，GSEA 与 clusterProfiler 4.0 可互相替代，在 R 环境中直接调用 clusterProfiler 的 GSEA 模式即可。除了本地 R 与 Python 工具外，几款综合平台把多种富集流程整合到了同一入口。KOBAS-i 同时提供网页与命令行接口，支持多物种 GO/KEGG 富集并绘制探索性图；WebGestalt 2024 在网页端涵盖 ORA、GSEA 与网络分析并支持出图，采用 Rust 后端后，基因集富集分析耗时从 270.64 s 降至 12.41 s（缩短 95%），网络拓扑分析耗时从 159.59 s 降至 17.31 s（缩短 89%）。如果需要将富集的 GO 术语和通路进一步归类为关联图谱，还可借助 Cytoscape 插件 ClueGO 将其分组成网络。

![Over-representation analysis versus GSEA](../figures/external/GFA_15_S04_ora_vs_gsea_enrichment.png)

*图：下游功能富集分析中过表达分析（ORA）与基因集富集分析（GSEA）的原理对比。ORA 依赖硬阈值筛选差异基因后做超几何或 Fisher 精确检验，对阈值选择敏感；GSEA 基于全部表达基因的连续排序计算滑动富集得分（ES），能够捕捉整条通路的协同微弱变化。示意图，为本仓库绘制。*

正式报告前须先去掉冗余条目。富集分析的原始结果往往包含大量含义重叠的 GO 条目，直接呈现不利于提炼主要生物学结论。在条目精简环节，Revigo 与 simplifyEnrichment 可互相替代。Revigo 按语义相似度将冗长的富集 GO 条目列表归并为精简分组，并借助多维尺度变换、图结构与矩形树图辅助解读；simplifyEnrichment 同样按语义相似度对富集 GO 条目聚类，并为每个聚类生成词云摘要。这类聚类所依据的语义相似度由底层工具 GOSemSim 计算，做自定义比较时直接调用该工具即可计算 GO 条目间及基因间的语义相似度。下图引自 Supek et al. (2011)，展示了去冗余后的 GO 代表条目在 REVIGO 散点图中的语义排布。

![REVIGO scatterplot](../figures/external/revigo2011_fig2_scatterplot.jpg)

*图：REVIGO 散点图：去冗余后的 GO 代表条目按语义相似度排布。引自 Supek et al. 2011，《PLoS ONE》，图 2，[doi:10.1371/journal.pone.0021800](https://doi.org/10.1371/journal.pone.0021800)，CC BY 4.0，未作修改。*

GO 体系采用有向无环图结构。单个蛋白的生物过程注释沿层级分布在多个节点上，前文讨论的拓扑检验与条目精简均源于这种层级关联。上游注释在各个节点上的预测结果会随注释总表传递至下游富集步骤，下方 Wang et al. (2023) 的示例标出了各方法对单个蛋白生物过程有向无环图节点的预测情况。结合背景基因集、输入形态与运行环境，可在图后的完整工具表中对比各候选软件的适用场景、原始论文、通讯作者实验室与维护评价。

![GO directed acyclic graph](../figures/external/netgo3_2023_fig4_go_dag_example.jpg)

*图：一个蛋白的生物过程 GO 有向无环图，标出各方法是否正确预测了每个条目。引自 Wang et al. 2023，《Genomics》，Proteomics & Bioinformatics，图 4，[doi:10.1016/j.gpb.2023.04.001](https://doi.org/10.1016/j.gpb.2023.04.001)，CC BY 4.0，未作修改。*

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [topGO](https://bioconductor.org/packages/topGO/) | 备选 | 兼顾 GO 图拓扑结构的 GO 富集分析工具。 | [NCI BioConductor 2017](https://doi.org/10.18129/B9.bioc.topGO) | Adrian Alexa, Jorg Rahnenfuhrer | 成熟 · 445 次 | 无摘要或仓库说明可引；见原文 |
| [GOATOOLS](https://github.com/tanghaibao/goatools) | 备选 | Python GO 分析库：支持有向无环图（DAG）向上传播、GO slim 提取与富集分析。 | [Scientific Reports 2018](https://doi.org/10.1038/s41598-018-28948-z) | Haibao Tang (Fujian Agriculture and Forestry University) | 标准 · 1572 次 | GitHub 最后提交 2026-11 |
| [GOseq](https://bioconductor.org/packages/goseq/) | 备选 | 校正 RNA-seq 基因长度偏好性的 GO 富集分析工具。 | [Genome biology 2010](https://doi.org/10.1186/gb-2010-11-2-r14) | Alicia Oshlack (Walter and Eliza Hall Institute of Medical Research) | 标准 · 8066 次 | 论文摘要：“We present GOseq, an application for performing Gene Ontology (GO) analysis on RNA-seq data.” |
| [ShinyGO](http://bioinformatics.sdstate.edu/go/) | 备选 | 收录 Ensembl/STRING 植物物种的在线富集分析工具。 | [Bioinformatics 2019](https://doi.org/10.1093/bioinformatics/btz931) | Xijin Ge (South Dakota State University) | 标准 · 6004 次 | 论文摘要：“To complement existing tools, we developed ShinyGO based on a large annotation database derived from Ensembl and STRING-db for 59 plant, 256 animal, 115 archeal and 1678 bacterial species.” |
| [DAVID (2025 update)](https://davidbioinformatics.nih.gov) | 备选 | 在线富集分析服务；2025 更新版新增用于跨物种分析的 DAVID Ortholog。 | [Nucleic Acids Research 2026](https://doi.org/10.1093/nar/gkag470) | Weizhong Chang (Frederick National Laboratory for Cancer Research) | 较新 · 39 次 | 作者摘要原句：“Since its initial release in 2003, DAVID developments have been published in 12 papers and cited >80 000 times.” |
| [g:Profiler (2023)](https://biit.cs.ut.ee/gprofiler) | 备选 | 功能富集分析与基因 ID 转换工具。 | [Nucleic Acids Research 2023](https://doi.org/10.1093/nar/gkad347) | Hedi Peterson (University of Tartu) | 标准 · 1981 次 | 论文摘要：“In this update article, we introduce a novel filtering method highlighting Gene Ontology driver terms, accompanied by new graph visualizations providing a broader context for significant Gene Ontology terms.” |
| [agriGO v2.0](http://systemsbiology.cau.edu.cn/agriGOv2/) | 备选 | 面向农业物种的 GO 富集分析平台。 | [Nucleic Acids Research 2017](https://doi.org/10.1093/nar/gkx382) | Tian Tian (State Key Laboratory of Plant Physiology and Biochemistry) +4 | 标准 · 2700 次 | 论文摘要：“Here, we present our updated agriGO that has a largely expanded number of supporting species (394) and datatypes (865).” |
| [clusterProfiler 4.0](https://github.com/YuLab-SMU/clusterProfiler) | 备选 | R 语言富集分析包，支持直接读取 `merged_function_table.tsv` 构建自定义 TERM2GENE。 | [The Innovation 2021](https://doi.org/10.1016/j.xinn.2021.100141) | Xiaochen Bo (Beijing Radiation Center) +1 | 标准 · 17017 次 | 论文摘要：“To meet these requirements, we present here an updated version of our popular Bioconductor package, clusterProfiler 4.0.”；GitHub 最后提交 2026-11 |
| [Revigo](http://revigo.irb.hr/) | 备选 | 按语义相似度将冗长的富集 GO 条目列表归并为精简的分组。 | [PLoS ONE 2011](https://doi.org/10.1371/journal.pone.0021800) | Fran Supek (Universitat Pompeu Fabra) | 标准 · 7068 次 | 作者摘要原句：“Furthermore, REVIGO visualizes this non-redundant GO term set in multiple ways to assist in interpretation: multidimensional scaling and graph-based visualizations accurately render the subdivisions and the semantic relationships in the data, while treemaps …” |
| [simplifyEnrichment](https://github.com/jokergoo/simplifyEnrichment) | 备选 | 按语义相似度对富集 GO 条目进行聚类，并为每个聚类生成词云摘要。 | [Genomics Proteomics & Bioinformatics 2022](https://doi.org/10.1016/j.gpb.2022.04.008) | Zuguang Gu (National Center for Tumor Diseases) +1 | 成熟 · 348 次 | GitHub 最后提交 2026-01 |
| [GOSemSim](https://github.com/YuLab-SMU/GOSemSim) | 备选 | 计算 GO 条目间及基因间的语义相似度；是冗余条目精简步骤的底层工具。 | [Bioinformatics 2010](https://doi.org/10.1093/bioinformatics/btq064) | Xiaochen Bo (Anhui Medical University) +1 | 标准 · 1599 次 | GitHub 最后提交 2026-11 |
| GSEA | 备选 | 对不设阈值的排序基因列表开展基因集富集分析；适用于差异表达呈连续梯度而非一份基因列表的场景。 | [Proceedings of the National Academy of Sciences 2005](https://doi.org/10.1073/pnas.0506580102) | Jill P. Mesirov (Broad Institute) | 标准 · 59736 次 | 论文摘要：“Here, we describe a powerful analytical method called Gene Set Enrichment Analysis (GSEA) for interpreting gene expression data.” |
| [KOBAS-i](https://github.com/xmao/kobas) | 备选 | 网页和命令行的 GO/KEGG 富集，带探索性图；支持多物种。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab447) | Yi Chen Zhao (Chinese Academy of Sciences) +1 | 标准 · 2208 次 | 论文摘要：“Here we presented version 3.0 of KOBAS, which is named KOBAS-i (short for KOBAS intelligent version).”；GitHub 最后提交 2026-05 |
| [WebGestalt 2024](https://www.webgestalt.org/) | 备选 | 网页基因集分析（ORA、GSEA、网络）并出图。 | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae456) | Bing Zhang (Baylor College of Medicine) | 成熟 · 499 次 | 作者摘要原句：“Notably, the adoption of a Rust backend reduced gene set enrichment analysis time by 95% from 270.64 to 12.41 s and network topology-based analysis by 89% from 159.59 to 17.31 s in our evaluation.” |
| [ClueGO](https://apps.cytoscape.org/apps/cluego) | 备选 | Cytoscape 插件，把富集的 GO 术语和通路分组成网络。 | [Bioinformatics 2009](https://doi.org/10.1093/bioinformatics/btp101) | Jérôme Galon (Inserm) | 标准 · 6926 次 | 作者摘要原句：“We have developed ClueGO, an easy to use Cytoscape plug-in that strongly improves biological interpretation of large lists of genes.” |


# 第 16 章 想法、格式与合并规则

本章整理功能注释流程中相关的思路、文件格式与总表合并规则，对应仓库内[主页第 15 节](../README.zh.md#section-15)的文字说明、评测要点，以及附带论文、实验室、权威度与评价的完整工具表。不同思路依赖的输入数据各有差异，实际准备时可查阅[按场景列出的数据需求](../README.zh.md#data-needs)。完成实测前，框架 F1 保持不变。无论上游采用何种证据组合，最终合并产物仍为 `merged_function_table.tsv`，每条合并记录均须保留给出 GO 词条的来源，并将机器预测统一标为 IEA。

![Three F1 evidence lines merged into one row](../docs/figures/guide/function_evidence_merge_v2.png)

*图：一条蛋白的三条 F1 证据如何合成 `merged_function_table.tsv` 中的一行：每个 GO 词条都保留给出它的来源，机器预测一律标 IEA。数值取自 `testdata/function_aggregate/expected/merged_function_table.tsv` 中的模拟测试行 FAKE_g0001，不是真实基因；示意图，为本仓库绘制。*

功能注释若要支持溯源与复用，必须同时规范证据编码与文件格式。Evidence & Conclusion Ontology (ECO, 2022)、GO Annotation File (GAF 2.2) format 与 GO-CAM 在这一环节彼此互补。每条 GO 注释均须附带 ECO 证据代码，用以标明背后的证据类型并映射至 GO 证据体系。对外发布常规注释时，采用制表符分隔的 GAF 2.2 格式记录基因与 GO 的关联及证据代码。扁平表格难以表达因果关系。若涉及经人工审校的通路，尤其是经人工整理的葡萄通路，目标格式应转向 GO-CAM，将平铺的 GO 注释连接为结构化的因果活性模型。

坚持保留证据代码，是因为自动转移功能标签容易引入误标。针对错误成因与特异性控制，本章收录了三项互补的参考资料。Misannotation in enzyme superfamilies 量化了酶超家族中转移分子功能标签的错误率，阐明了转移标签出错的机理，并论证了保留证据代码与优先采用人工审校资源的必要性。CAFA lessons (idea) 汇集了 CAFA 社区评测的持续观察，指出对背景知识有限的蛋白做 GO 预测依然困难，机器学习给出的 GO 仅可作为电子注释证据（IEA）发布。条目特异性层级同样需要权衡。GO specificity balance (Genome Res 2026) 探讨了如何在序列语言模型预测中平衡 GO 条目特异度，为注释流程把握 GO 条目的特异性层级提供了依据。

除传统同源转移与序列模型外，近年还出现了用大语言模型代理辅助功能注释的新尝试，具体包括 GeneAgent、LLM-assisted Reactome annotation 与 Agentic AI for gene function across genomes 三种可替代方案。这些工作都试图通过外部核验或结构化约束降低模型幻觉：GeneAgent 结合领域数据库做基因集分析并支持自我核验，LLM-assisted Reactome annotation 利用 LLM/RAG 生成代谢通路注释草稿供审定员复核，Agentic AI for gene function across genomes 则由 GO 审定团队采用受控模式（schema）与校验器搭建跨基因组基因功能智能体工作流。这类方法目前仅处于方案阶段。实际使用时必须保留人工审核。下表汇集了上述九项条目的文献、实验室、权威度与评价详情，便于对照查阅。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [Evidence & Conclusion Ontology (ECO, 2022)](https://evidenceontology.org/) | 思路 | 描述注释背后证据类型的标准本体（可映射至 GO 证据代码）。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab1025) | Michelle Gwinn Giglio (University of Maryland, Baltimore) | 小众 · 62 次 | 论文摘要：“Here we report on recent updates to the ECO ontology itself as well as associated resources that are available through this project.” |
| [GO Annotation File (GAF 2.2) format](https://geneontology.org/docs/go-annotation-file-gaf-format-2.2/) | 思路 | 记录基因与 GO 关联及证据代码的标准制表符分隔格式（GAF 2.2）。 | 无文章 | — | 无论文 | 无摘要或仓库说明可引；见原文 |
| GO specificity balance (Genome Res 2026) | 思路 | 探讨如何在序列语言模型预测中平衡 GO 条目特异度的论文（Genome Res 2026）。 | [Genome Research 2026](https://doi.org/10.1101/gr.280816.125) | Bin Liu (Beijing Institute of Technology) | 较新 · 1 次 | 作者摘要原句：“Our model consistently outperforms state-of-the-art methods by 5%-15% across all specificity levels and on both a benchmark data set and an independent test set, demonstrating robust generalization.” |
| [CAFA lessons (idea)](https://biofunctionprediction.org/cafa/) | 思路 | 社区评测（CAFA）持续表明，对背景知识有限的蛋白做 GO 预测依然困难；机器学习给出的 GO 仅可作为电子注释证据（IEA）发布。 | 无文章 | — | 无论文 | 无摘要或仓库说明可引；见原文 |
| GeneAgent | 思路 | 结合领域数据库做基因集分析并支持自我核验的大语言模型智能体（LLM agent）。 | [Nature Methods 2025](https://doi.org/10.1038/s41592-025-02748-6) | Zhiyong Lu (National Institutes of Health) | 成熟 · 160 次 | 作者摘要原句：“Here we present GeneAgent, an LLM-based AI agent for gene-set analysis that reduces hallucinations by autonomously interacting with biological databases to verify its own output.” |
| LLM-assisted Reactome annotation | 思路 | 利用 LLM/RAG 生成代谢通路注释草稿供审定员复核的方法（预印本）。 | [bioRxiv (Cold Spring Harbor Laboratory) 2025](https://doi.org/10.64898/2025.12.20.695723) | Guanming Wu (Oregon Health & Science University) | 较新 · 4 次 | 论文摘要：“We developed an LLM workflow that can assist curators in adding new genes to existing pathways and refining the functional annotations of existing ones.” |
| Agentic AI for gene function across genomes | 思路 | GO 审定团队采用受控模式（schema）与校验器构建的跨基因组基因功能智能体工作流（Zenodo 记录）。 | [Zenodo (CERN European Organization for Nuclear Research) 2026](https://doi.org/10.5281/zenodo.18904049) | Chris Mungall (Lawrence Berkeley National Laboratory) | 较新 · 0 次 | 无摘要或仓库说明可引；见原文 |
| Misannotation in enzyme superfamilies | 思路 | 量化了酶超家族中转移分子功能标签的错误率；论证了保留证据代码并优先采用人工审校资源的必要性。 | [PLoS Computational Biology 2009](https://doi.org/10.1371/journal.pcbi.1000605) | Patricia Clement Babbitt (QB3) | 标准 · 842 次 | 无摘要或仓库说明可引；见原文 |
| [GO-CAM](https://geneontology.org/docs/gocam-overview/) | 思路 | 将 GO 注释连接为结构化的因果活性模型；对于经人工整理的葡萄通路，是超越扁平 GAF 表格的目标格式。 | [Nature Genetics 2019](https://doi.org/10.1038/s41588-019-0500-1) | Paul D. Thomas (University of Southern California) | 成熟 · 148 次 | 无摘要或仓库说明可引；见原文 |


# 第 17 章 可视化工具

基因组功能注释产出的多为大型制表符结果表、基因模型与本体条目清单，仅靠文本检视难以把握结构域排布、富集聚类和代谢流向的整体格局。图形化展示能直接暴露注释异常。本章对应仓库[主页“可视化工具”一节](../README.zh.md#visualization)，用于汇总查看基因模型和绘制注释图件的工具，并完整收录各工具的原始论文、通讯作者实验室、权威度与被引记录以及来源可查的评价要点，相关链接均指回仓库。

选型时需留意角色标注与跨节收录规则。表中标为“通用工具”的软件面向更广泛的生物信息学作图或结构检视场景，并不专属于功能注释流程。部分已在前文第 6 节或第 14 节按分析类型收录的条目在本章再次列出，以便在同一视图下横向比较不同作图方案；此类复用条目均已注明原属小节，在全书工具统计中不重复计数。

<a id="viz-1"></a>
## 结构域与基序图

在单基因核验与基因家族比较中，一维线性示意图适合直接展示蛋白结构域的排布顺序、重复拷贝数与保守基序坐标。交互式绘图与脚本化出图各有侧重。IBS 2.0 同时支持蛋白与核酸序列的组织结构绘制，适合针对少量候选基因精细调整比例尺、配色与注释标注；当分析运行在 R 环境且目标蛋白已收录于 UniProt 时，drawProteins 可直接读取 UniProt 特征数据绘制结构域架构图，更容易融入批量化、可复现的 Bioconductor 流程。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [IBS 2.0](https://ibs.renlab.org/) | 备选，通用工具 | 绘制蛋白结构域和基序示意图。 | [Nucleic Acids Research 2022](https://doi.org/10.1093/nar/gkac373) | Jian Min Ren (Sun Yat-sen University) | 成熟 · 279 次 | 论文摘要：“Here, we present a professional tool called IBS 2.0 for illustrating the organization of both protein and nucleotide sequences.” |
| [drawProteins](https://bioconductor.org/packages/drawProteins/) | 备选 | R/Bioconductor 包，按 UniProt 特征画结构域架构图。 | [F1000Research 2018](https://doi.org/10.12688/f1000research.14541.1) | Paul Brennan (Cardiff University) | 小众 · 66 次 | 无摘要或仓库说明可引；见原文 |

下图以人钙视网膜蛋白（UniProt P22676）为例呈现了这类线性架构。图中 6 个 EF-hand 结构域按序列坐标依次排布，直接标示出重复功能单元的边界与间距。结构域的缺失或扩增因此清晰可辨。

![Protein domain map](../figures/external/GFA_17_S02_uniprot_calretinin_domain_map.png)

*图：人钙视网膜蛋白（UniProt P22676）的线性结构域图，显示 6 个 EF-hand 结构域。图片：[UniProt-P22676 - Calretinin - protein domain map.svg](https://commons.wikimedia.org/wiki/File:UniProt-P22676_-_Calretinin_-_protein_domain_map.svg)，Unknown author, data from UniProtKB/Swiss-Prot，公有领域，来自 Wikimedia Commons。*

<a id="viz-2"></a>
## GO 与富集图

基因本体采用有向无环图结构，父子节点之间存在大量基因重叠，因此全基因组或差异表达基因的富集分析往往产出数百条高度冗余的 GO 条目。直接罗列条目会掩盖主要功能信号。富集可视化需要同时解决两个问题：一是在统计图件中清晰呈现显著性、基因比例及表达变化方向，二是借助语义相似度或基因集重叠关系对冗长结果去冗余并聚类。

在 R 语言分析体系中，clusterProfiler 4.0 支持直接读取 `merged_function_table.tsv` 构建自定义 TERM2GENE 映射，可直接服务于非模式物种。配套工具 enrichplot 将其结果绘制为点图、柱图、cnet 和 emap 图。两者代码库均更新至 2026 年 11 月。若需将富集结果与表达量叠加到弦图或圈图中，基于 ggplot2 的 GOplot 提供了对应图形模板，但其 GitHub 仓库最后更新于 2016 年 12 月，在新版 R 中调用时应核查依赖兼容性。

条目过多时，需先压缩语义冗余。第 14 节收录的三款工具分别采用不同策略：Revigo 按语义相似度将冗长列表归并为精简分组，并以多维尺度散点图、网络图和树状图呈现语义划分；simplifyEnrichment 在 R 中对语义相似度矩阵聚类，再为每个聚类自动生成词云摘要；ClueGO 则借助 Cytoscape 环境，将富集的 GO 术语和通路直接整合为交互式网络。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [enrichplot](https://github.com/YuLab-SMU/enrichplot) | 备选 | clusterProfiler 结果的点图、柱图、cnet 和 emap 图（无单独论文）。 | 无文章 | — | 无论文 | 仓库简介：“Visualization of Functional Enrichment Result”；GitHub 最后提交 2026-11 |
| [GOplot](https://github.com/wencke/wencke.github.io) | 备选 | R 包，把富集结果与表达量结合作图（弦图、圈图）。 | [Bioinformatics 2015](https://doi.org/10.1093/bioinformatics/btv300) | Fátima Sánchez‐Cabo (Spanish National Centre for Cardiovascular Research) +1 | 标准 · 2053 次 | 论文摘要：“Here we present an R package called GOplot, based on ggplot2, for enhanced graphical representation.”；GitHub 最后提交 2016-12 |
| [Revigo](http://revigo.irb.hr/) | 备选 | 按语义相似度将冗长的富集 GO 条目列表归并为精简的分组。（见第 14 节） | [PLoS ONE 2011](https://doi.org/10.1371/journal.pone.0021800) | Fran Supek (Universitat Pompeu Fabra) | 标准 · 7068 次 | 作者摘要原句：“Furthermore, REVIGO visualizes this non-redundant GO term set in multiple ways to assist in interpretation: multidimensional scaling and graph-based visualizations accurately render the subdivisions and the semantic relationships in the data, while treemaps …” |
| [simplifyEnrichment](https://github.com/jokergoo/simplifyEnrichment) | 备选 | 按语义相似度对富集 GO 条目进行聚类，并为每个聚类生成词云摘要。（见第 14 节） | [Genomics Proteomics & Bioinformatics 2022](https://doi.org/10.1016/j.gpb.2022.04.008) | Zuguang Gu (National Center for Tumor Diseases) +1 | 成熟 · 348 次 | GitHub 最后提交 2026-01 |
| [clusterProfiler 4.0](https://github.com/YuLab-SMU/clusterProfiler) | 备选 | R 语言富集分析包，支持直接读取 `merged_function_table.tsv` 构建自定义 TERM2GENE。（见第 14 节） | [The Innovation 2021](https://doi.org/10.1016/j.xinn.2021.100141) | Xiaochen Bo (Beijing Radiation Center) +1 | 标准 · 17017 次 | 论文摘要：“To meet these requirements, we present here an updated version of our popular Bioconductor package, clusterProfiler 4.0.”；GitHub 最后提交 2026-11 |
| [ClueGO](https://apps.cytoscape.org/apps/cluego) | 备选 | Cytoscape 插件，把富集的 GO 术语和通路分组成网络。（见第 14 节） | [Bioinformatics 2009](https://doi.org/10.1093/bioinformatics/btp101) | Jérôme Galon (Inserm) | 标准 · 6926 次 | 作者摘要原句：“We have developed ClueGO, an easy to use Cytoscape plug-in that strongly improves biological interpretation of large lists of genes.” |

下图引自 REVIGO 原始论文，展示了去冗余后的 GO 代表条目按语义相似度在二维平面上的排布效果。节点距离直接反映功能相近程度。借助这类坐标投影，研究者可以跳过大量重叠子条目，迅速把握主导的生物学过程。

![REVIGO scatterplot](../figures/external/revigo2011_fig2_scatterplot.jpg)

*图：REVIGO 散点图：去冗余后的 GO 代表条目按语义相似度排布。引自 Supek et al. 2011，《PLoS ONE》，图 2，[doi:10.1371/journal.pone.0021800](https://doi.org/10.1371/journal.pone.0021800)，CC BY 4.0，未作修改。*

<a id="viz-3"></a>
## 通路图

富集图呈现的是功能类别的统计偏向，通路图则把基因、酶学编号或定量数值直接投射到生化反应与信号级联的拓扑骨架上。具体工具的选择取决于观察尺度与研究物种。若已在第 6 节通过 KOALA 等流程获得 KO 列表，KEGG Mapper 可在线将其直接映射至 KEGG 代谢通路、BRITE 层级与功能模块；需要在 R 环境中把基因表达量或化合物定量数据按连续色阶渲染到单条 KEGG 通路图时，Pathview 是标准方案。

若要横向比较不同物种或样本的整体代谢潜能，单条通路图视野过窄。全局代谢比较需要宏观底图。iPath3.0 提供交互式的代谢总览图，支持按 KO 或 EC 集合为反应路径着色，常用于呈现基因组代谢网络的覆盖度。在植物组学领域，通用数据库对植物特有次生代谢和激素通路的刻画往往偏粗，MapMan (viewer) 与 Mercator4 分箱结果配合使用，能把植物组学定量数据直接映射到植物专用通路示意图上。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [Pathview](https://bioconductor.org/packages/pathview/) | 备选 | 把基因或化合物数据画到 KEGG 通路图上。 | [Bioinformatics 2013](https://doi.org/10.1093/bioinformatics/btt285) | Weijun Luo (University of North Carolina at Charlotte) | 标准 · 2671 次 | 无摘要或仓库说明可引；见原文 |
| [iPath3.0](https://pathways.embl.de/) | 备选 | 代谢总览交互图，可为 KO/EC 集合着色。 | [Nucleic Acids Research 2018](https://doi.org/10.1093/nar/gky299) | Peer Bork (Max Delbrück Center) +1 | 成熟 · 343 次 | 无摘要或仓库说明可引；见原文 |
| [MapMan (viewer)](https://mapman.gabipd.org/) | 备选 | 把植物组学数据画到 MapMan 通路图上；与 Mercator4 分箱配合。 | [The Plant Journal 2004](https://doi.org/10.1111/j.1365-313X.2004.02016.x) | Mark Stitt (Max Planck Society) | 标准 · 3804 次 | 无摘要或仓库说明可引；见原文 |
| [KEGG Mapper](https://www.kegg.jp/kegg/mapper/) | 备选 | 将 KO 列表映射至 KEGG 代谢通路、BRITE 层级与功能模块的工具。（见第 6 节） | [Protein Science 2019](https://doi.org/10.1002/pro.3711) | Minoru I. Kanehisa (Kyoto University Institute for Chemical Research) | 标准 · 1339 次 | 论文摘要：“Here we report a new version of KEGG Mapper, a suite of KEGG mapping tools available at the KEGG website (https://www.kegg.jp/ or https://www.genome.jp/kegg/), together with the KOALA family tools for automatic assignment of KO (KEGG Orthology) identifiers …” |

通路可视化工具高度依赖底层参考数据库。以下两位学者分别主导了 KEGG 与 eggNOG、STRING 等参考数据库的建立，本节收录的 KEGG Mapper 与 iPath3.0 正依托这些数据体系发展而来。

![Minoru Kanehisa](../figures/external/P_minorukanehisa_pcbi2013.jpg)

*图：金久实（Minoru Kanehisa），KEGG 数据库的建立者。图片来源：Minoru Kanehisa。引自 Fogg 与 Kovats 2013，《PLoS Computational Biology》，Image 3，[doi:10.1371/journal.pcbi.1003199](https://doi.org/10.1371/journal.pcbi.1003199)，CC BY 4.0。*

![Peer Bork](../figures/external/P_peerbork_commons_2013.jpg)

*图：皮尔·博克（Peer Bork），eggNOG 和 STRING 的主要开发者。图片：[Peer Bork.jpg](https://commons.wikimedia.org/wiki/File:Peer_Bork.jpg)，Konrad Foerstner，CC BY 3.0，来自 Wikimedia Commons。*

<a id="viz-4"></a>
## 网络图

当研究对象从已知代谢通路转向基因共表达、蛋白互作或跨通路关联时，网络图比固定通路底图更加灵活。这类图形由节点与边构成。节点可表示基因、蛋白或功能条目，边则对应共表达相关性、物理互作或基因重叠度，节点大小与颜色还可同步映射表达量与显著性等属性。Cytoscape 是这一领域的通用基础平台，凭借可扩展的插件体系承担了大量互作网络与富集网络的布局与渲染工作；第 14 节介绍的 ClueGO 正是基于 Cytoscape 的代表性插件，可将大量富集 GO 术语与通路按功能归组为网络，便于识别跨类别的枢纽模块。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [Cytoscape](https://cytoscape.org/) | 备选，通用工具 | 网络可视化平台，用于共表达、蛋白互作和富集网络。 | [Genome Research 2003](https://doi.org/10.1101/gr.1239303) | Trey Ideker (University of California San Diego) | 标准 · 57947 次 | 无摘要或仓库说明可引；见原文 |
| [ClueGO](https://apps.cytoscape.org/apps/cluego) | 备选 | Cytoscape 插件，把富集的 GO 术语和通路分组成网络。（见第 14 节） | [Bioinformatics 2009](https://doi.org/10.1093/bioinformatics/btp101) | Jérôme Galon (Inserm) | 标准 · 6926 次 | 作者摘要原句：“We have developed ClueGO, an easy to use Cytoscape plug-in that strongly improves biological interpretation of large lists of genes.” |

下图展示了 Cytoscape 渲染的酵母网络。节点配色与布局能凸显网络中的模块结构。高连通度枢纽与密集互作子簇借此从复杂连线中分离出来，为筛选关键调控基因提供直观线索。

![Cytoscape network](../figures/external/GFA_17_S03_cytoscape_yeast_network_visualization.png)

*图：在 Cytoscape 中可视化的酵母网络。图片：[Cytoscape network visualization1.png](https://commons.wikimedia.org/wiki/File:Cytoscape_network_visualization1.png)，Keiono，CC BY 3.0，来自 Wikimedia Commons。*

<a id="viz-5"></a>
## 三维结构查看器

随着蛋白结构预测方法进入功能注释流程，单靠一维序列同源性已不足以核验远缘同源基因的功能推断。三维结构检视成为注释复核的常规步骤。检查预测模型时，通常先按残基置信度（pLDDT）着色以区分稳定折叠的结构域和低置信无序区，再通过结构叠合比对预测构象与已知实验结构的活性位点几何排布。

桌面端与网页端查看器各具优势。本节收录的两款工具均为通用三维结构查看器：UCSF ChimeraX 运行于本地桌面环境，提供高性能图形渲染与丰富的结构分析模块，适合对预测模型执行 pLDDT 着色、结构叠合及精细出图；Mol* Viewer 则基于浏览器直接运行，免去本地部署成本，RCSB PDB 和 AlphaFold DB 均将其作为内置网页查看器，适合快速线上核查与交互展示。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [UCSF ChimeraX](https://www.cgl.ucsf.edu/chimerax/) | 备选，通用工具 | 桌面三维结构查看器，可显示预测模型（pLDDT 着色、叠合）。 | [Protein Science 2020](https://doi.org/10.1002/pro.3943) | Thomas E. Ferrin (University of California, San Francisco) | 标准 · 10274 次 | 作者摘要原句：“ChimeraX brings (a) significant performance and graphics enhancements; (b) new implementations of Chimera's most highly used tools, many with further improvements; (c) several entirely new analysis features; (d) support for new areas such as virtual reality, …” |
| [Mol* Viewer](https://molstar.org/) | 备选，通用工具 | 网页三维结构查看器，RCSB PDB 和 AlphaFold DB 使用它。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab314) | Alexander Rose (San Diego Supercomputer Center) | 标准 · 1333 次 | 无摘要或仓库说明可引；见原文 |


# 第 18 章 怎么选框架和加件

功能注释应当先定框架，再选加件。按照本仓库主页“默认路线”与 [`docs/SCENARIOS_FUNCTIONAL.md`](../docs/SCENARIOS_FUNCTIONAL.md) 的要求，每个发布版都须明确声明一套完整的注释框架，并将各类加件单独列出。核心框架决定全蛋白组的基础证据覆盖，加件则面向可读名称、通路绘图或特定家族分类，二者分开记录可以避免混淆注释等级。下表复述了不同场景下的框架与加件选择，并补齐了首选工具背后的文献证据及主要检查项。

| 情况 | 框架或加件 | 工具 | 理由（出处） | 主要检查 |
|---|---|---|---|---|
| 默认的论文发布 | F1 | DIAMOND 比 Swiss-Prot、eggNOG-mapper、InterProScan | 三条独立证据：校对库相似性（[doi:10.1038/s41592-021-01101-x](https://doi.org/10.1038/s41592-021-01101-x)）、直系同源转移（[doi:10.1093/molbev/msab293](https://doi.org/10.1093/molbev/msab293)）、特征签名（[doi:10.1093/bioinformatics/btu031](https://doi.org/10.1093/bioinformatics/btu031)） | 合并表行数接近蛋白数（`examples/plant_sim/01_vitis_s1_s7/plan.md`） |
| 快速初筛 | F2 | eggNOG-mapper，可选 KofamScan | eggNOG 6.0 覆盖 12,535 个参考物种（[doi:10.1093/nar/gkac1022](https://doi.org/10.1093/nar/gkac1022)）；Kofam 使用自适应阈值（[doi:10.1093/bioinformatics/btz859](https://doi.org/10.1093/bioinformatics/btz859)） | 不要把 F2 当作已跑过 InterProScan 来发布（主页“所需数据”） |
| 从头组装转录组的肽段 | F3 EnTAP 或 F5 Trinotate | EnTAP、Trinotate | EnTAP 为非模式真核生物的从头转录组设计（[doi:10.1111/1755-0998.13106](https://doi.org/10.1111/1755-0998.13106)） | 在 METHODS 中写明所用框架 |
| 多个基因组的面板 | F7 | OrthoFinder，再对代表序列跑 F1 | 标准化直系同源评测（[doi:10.1038/nmeth.3830](https://doi.org/10.1038/nmeth.3830)）；OrthoFinder 3 准确度提升（[doi:10.1101/2025.07.15.664860](https://doi.org/10.1101/2025.07.15.664860)） | 标签对应直系同源组代表序列，不是每个基因 |
| 需要可读名称 | F4 加件 | AHRD | 名称是展示层（主页“所需数据”） | 名称本身不提高等级 |
| 计划画 MapMan 图 | F6 加件 | Mercator4 | 植物蛋白分类框架（[doi:10.1016/j.molp.2019.01.003](https://doi.org/10.1016/j.molp.2019.01.003)） | 只有计划画 MapMan 图时才跑（`docs/MERCATOR_WHEN.md`） |
| 有抗病或 NLR 研究主线 | F8 加件 | InterProScan 过滤、NLR-Annotator、NLRtracker | NLR 表达低、家族内序列相似度高，难以注释，NLR-Annotator 为此而建（[doi:10.1104/pp.19.01273](https://doi.org/10.1104/pp.19.01273)）；NLRtracker 附带经实验验证的植物 NLR 参考集（[doi:10.1371/journal.pbio.3001124](https://doi.org/10.1371/journal.pbio.3001124)） | InterProScan 初筛不等于人工校对的 NLR 集 |
| 转录因子或激酶 | F9 加件 | iTAK | 植物转录因子和激酶分类（[doi:10.1016/j.molp.2016.09.014](https://doi.org/10.1016/j.molp.2016.09.014)） | 只在需要该家族时使用 |

框架与加件各有明确边界。常规论文发布以 F1 为基准，借助校对库相似性、直系同源转移与特征签名三条独立证据相互印证；若因时间受限先用 F2 初筛，针对从头组装转录组肽段选用 F3 EnTAP 或 F5 Trinotate，或在多基因组面板中经由 F7 仅对直系同源组代表序列跑 F1，均须如实说明框架与标签的对应范围。F4、F6、F8 与 F9 这类加件只应按研究需要附加，AHRD 生成的可读名称不提升注释等级，InterProScan 初筛结果也不能等同于人工校对的 NLR 集合。下图按数据与时间给出了选择路径。

![Which frame to use](../docs/figures/guide/function_frame_decision_v2.png)

*图：按数据与时间选择框架，再只加论文需要的加件（与第 18 章表格及 `docs/ROADMAP.md` 一致）。示意图，为本仓库绘制；可编辑 SVG：[`function_frame_decision_v2.svg`](../docs/figures/guide/function_frame_decision_v2.svg)。*

## 权威度怎么看

各表标注的权威度按论文被引规模与发表时间分为四档。被引 500 及以上为标准，100 至 499 为成熟，不足 100 且于 2023 年及以后发表为新近，不足 100 且发表更早则为小众。这一分级只衡量论文被引的广度。高被引不代表工具在你的蛋白组上更准，像 UniProt、InterPro、KEGG 和 Cytoscape 这类数据库与通用工具会从所有领域获得引用，其被引总量反映的是使用面，不能直接等同于具体蛋白组的注释精度。

判断准确度，更应看社区评测。CAFA3 的评测结果表明，最好的方法虽然明显优于基线，但整体仍有很大改进空间（[doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)）。下图绘出了目录条目的发表年份与被引数分布，读图时可将权威度作为使用广度的参考，准确度仍以独立评测为准。

![Publication year against citations](../docs/figures/guide/function_catalog_year_citations_v2.png)

*图：184 条有论文的目录条目的发表年份与 OpenAlex 被引数；菱形为本仓库默认工具。数据库和通用工具会从各个领域获得引用；被引数不代表在你的蛋白组上的准确度。数据：`catalog/SOFTWARE_AUTHORITY.tsv`；脚本 `docs/figures/guide/src/make_catalog_charts.py`。*

## 加新工具前要问的问题

向流程中增补新工具，先要核查证据增量。引入前须判断它能否带来新的证据类型，在相似性、签名、直系同源、结构或语言模型之中补上空缺，还是仅仅重复 F1 已有的证据。其次要问它有没有独立评测。相比只有作者自评的结果，CAFA 与 Quest for Orthologs 这类社区独立评测更能支撑选型决策。

输出规范与数据合规同样需要把关。使用新工具前，必须先查明它的输出带什么证据代码，并依照主页“通用注意事项”的规定，让机器预测一律保持 IEA。发布前还须确认所依赖的数据库版本能否完整记录，以及对应许可是否允许再分发。主页中 KEGG 的再分发目前仍标为待确认，涉及这类许可尚未明晰的数据库时，公开发布前务必先行核实。


# 第 19 章 常见问题与质控

功能注释位于基因组分析链条的末端，上游序列质量、数据库版本和统计假设的任何偏差都会在结果中累积放大。质控须贯穿全流程。本章先界定本仓库的职责边界与内部编号体系，再回顾文献中反复出现的注释误区，最后给出可供逐项核验的质控清单。

## 19.1 仓库已列出的问题

主页“蛋白之外还需要的数据”一节和 `docs/EVALUATION.md` 集中记录了本仓库使用过程中最易混淆的规则。本流程不找基因、不做 soft-mask、不建 TE 库，也不改 GFF，这些工作分别属于 gene-structure-annotation 或 TE-Lib。结构术语同样需要区分。Foldseek、DeepFRI 和 AlphaFold DB 中提到的 structure 均指蛋白三维结构，与基因组上的基因结构无关。

阅读 METHODS 文档时，四套外观相近的编号必须逐一分清：框架编号包括 F1、F2、F3 与 F5；脚本文件名独立于框架层级，例如 `F2_eggnog.sh` 实际是 F1 框架里的一步；工具卡记作 F1a、F1b 与 F1c；质量门槛则编为 Gate-F1 至 F7。执行默认 F1 流程时，InterProScan 的计算开销往往偏高，整体运行很慢。在验收层面，F-L1 代表验收标准，与截止时间无关。可选植物加件（F4、F6、F8、F9）本身也不会提高等级。

进入结果汇总阶段，合并产物固定为 `merged_function_table.tsv`，机器预测产生的 GO 和 EC 注释均须保持 IEA，避免与人工校对结果混杂。若启用 F7 框架，注释对象仅限直系同源组代表序列，不逐一处理每个基因。下游富集分析必须明确背景。常规做法是直接采用完整的发布基因集。

## 19.2 文献中的问题

在酶超家族的功能注释中，过度预测是最普遍的失误，典型表现为依据弱匹配强行转移具体分子功能。已有基准研究表明，人工校对的 Swiss-Prot 错误接近 0%，而 NR、TrEMBL 和 KEGG 的平均错误率为 5% 至 63%（[doi:10.1371/journal.pcbi.1000605](https://doi.org/10.1371/journal.pcbi.1000605)）。合并比对结果时，应优先采纳校对过的匹配，并保留证据代码。细胞组分预测同样存在明显短板。CAFA3 评测显示细胞组分预测没有进步（[doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)），任何定位结论都应交由专门的定位工具（SignalP、TargetP、DeepLoc）得出。此外，GO 条目的特异性不平衡，宽泛条目远比具体条目容易预测，导致具体条目整体偏少（[doi:10.1101/gr.280816.125](https://doi.org/10.1101/gr.280816.125)）。

![Error propagation in functional annotation and QC checkpoints](../figures/external/GFA_19_S02_error_propagation_qc_checkpoints.png)

*图：功能注释中的错误传播链与关键质控拦截点。上游基因结构错误（如融合或截短模型）或公共数据库遗留误注经自动化同源传递（IEA）在多物种间放大，最终导致下游富集分析出现假阳性；需在上游模型核查、证据代码与结构域覆盖度过滤以及富集基因抽查三处设卡拦截。示意图，为本仓库绘制。*

在 RNA-seq 富集分析中，长基因和高表达基因更容易被判为差异表达，分析时必须对此进行校正（[doi:10.1186/gb-2010-11-2-r14](https://doi.org/10.1186/gb-2010-11-2-r14)）。富集结果还需要处理列表冗余。面对几百个彼此重叠的 GO 条目，应当先做归纳精简，避免原样罗列全部重叠条目（[doi:10.1371/journal.pone.0021800](https://doi.org/10.1371/journal.pone.0021800)）。

不同注释来源推导出的直系同源结果明显不同（[doi:10.1093/bioinformatics/btaf365](https://doi.org/10.1093/bioinformatics/btaf365)），上游结构注释的质量会直接牵动后续比较分析。分析记录必须写明结构发布标签。当输入蛋白组存在不完整、错误序列、片段化或融合等缺陷时，需要在注释前进行系统评估，下图展示了 OMArk 在模拟缺陷蛋白组上的评估结果及其与 BUSCO 在完整度上的对照。

![OMArk on simulated proteomes](../figures/external/omark2024_fig3_simulated_proteomes.jpg)

*图：在模拟了不完整、错误序列、片段化和融合的蛋白组上，OMArk 的评估结果，完整度部分与 BUSCO 对照。引自 Nevers et al. 2025，《Nature Biotechnology》，图 3，[doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w)，CC BY 4.0，未作修改。*

## 19.3 质控清单

下表按分析流程汇总了六项质控检查，覆盖输入蛋白组完整度与一致性、合并表完整性、版本记录、证据代码及富集背景，同时列明对应工具、出问题的表现与出处。运行结束后应逐项对照核验。

| 检查 | 工具 | 出问题的表现 | 出处 |
|---|---|---|---|
| 输入蛋白组完整度（F0） | BUSCO 蛋白模式 | 完整度低：退回结构注释 | [doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199) |
| 输入一致性（可选） | OMArk | 大量不一致或污染蛋白 | [doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w) |
| 合并完整性 | `pipeline/F_merge_tables.py` | 行数与蛋白数差距大；丢弃未记录 | `examples/plant_sim/01_vitis_s1_s7/plan.md` |
| 版本 | METHODS | 数据库与比对器版本缺失或不匹配 | 主页“所需数据” |
| 证据代码 | 合并表 | 预测 GO 未标 IEA | [doi:10.1093/nar/gkab1025](https://doi.org/10.1093/nar/gkab1025)；主页 |
| 富集背景 | clusterProfiler 或 GOseq | 用子集作背景未说明；未处理长度偏差 | [doi:10.1186/gb-2010-11-2-r14](https://doi.org/10.1186/gb-2010-11-2-r14) |

质控通过后即进入验收判定。完整的验收等级和门槛见 [`docs/EVALUATION.md`](../docs/EVALUATION.md) 和 [`docs/EVALUATION_CHECKLIST.md`](../docs/EVALUATION_CHECKLIST.md)。


# 第 20 章 实例：葡萄蛋白走 F1 框架加 F8 加件

本章依据 [`examples/plant_sim/01_vitis_s1_s7/plan.md`](../examples/plant_sim/01_vitis_s1_s7/plan.md) 的教学计划，逐步演练葡萄蛋白的功能注释流程。输入蛋白取自模拟的葡萄结构发布版（Vitis_sim.v0.1，自报结构等级 L1）。本例重在梳理决策顺序。所用数据仅作教学演示，不对应真实数字。

## 20.1 框架选择

本次演练以 F1 框架作为主干流程，组合运行 DIAMOND、eggNOG-mapper 和 InterProScan 三个工具，并将目标等级设为 F-L1。流程同时搭配 F8 加件，用于处理 NLR 候选。该加件属于可选配置。是否运行 F8，不构成达成 F-L1 等级的门槛。

![Grapevine](../figures/external/P_vitis_airen_vine.jpg)

*图：葡萄（Vitis vinifera ‘Airén’）植株，本书的教学实例物种。图片：[Airén vine.jpg](https://commons.wikimedia.org/wiki/File:Airén_vine.jpg)，BodegasAmbite，公有领域，来自 Wikimedia Commons。*

## 20.2 各阶段

整个演练共分七个阶段，各步之间有清晰的递进与门槛关系。流程从 F0 蛋白检查起步。若 BUSCO 蛋白模式的评估结果很差，应直接退回结构注释，暂停后续功能分析。通过前置检查后，流程运行 F1 框架下的 F1a、F1b 和 F1c 三个子阶段，分别依托相似性比对、直系同源转移和特征签名识别收集功能证据，再汇总为每个基因一行的合并表。随后可按需执行 F8 阶段筛选 NLR 候选，最后进入发布阶段生成发布目录，并对照 `docs/EVALUATION.md` 核验 F-L0 和 F-L1 门槛。下表列出各阶段的工具、产出与设计依据。

| 序号 | 阶段 | 工具 | 产出 | 为什么 |
|---|---|---|---|---|
| 1 | F0 蛋白检查 | BUSCO 蛋白模式 | 带谱系的 BUSCO 汇总 | 结果很差就退回结构注释（[doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199)） |
| 2 | F1a 相似性 | DIAMOND 比 Swiss-Prot | `function/diamond/` | 校对库匹配给出的名称错误率最低（[doi:10.1371/journal.pcbi.1000605](https://doi.org/10.1371/journal.pcbi.1000605)） |
| 3 | F1b 直系同源 | eggNOG-mapper，EGGNOG_TAX_SCOPE 设为所属类群 | `function/emapper/` | 通过直系同源转移 GO、KEGG 和 COG（[doi:10.1093/molbev/msab293](https://doi.org/10.1093/molbev/msab293)） |
| 4 | F1c 特征签名 | InterProScan | `function/interpro/` | 结构域、位点和成员数据库签名（[doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)） |
| 5 | 合并 | `pipeline/F_merge_tables.py` | `merged_function_table.tsv` | 每个基因一行；行数接近蛋白数 |
| 6 | F8 NLR 初筛 | InterProScan 过滤，可选 HRP | `nlr_candidates.tsv` | 抗病基因窗口的候选；用 `pipeline/F8b_nlr_to_families.py` 转换后可回馈结构叠加层 S7 |
| 7 | 发布 | `pipeline/F_release.sh` | `function/release/<TAG>/` | 门槛 F-L0 和 F-L1 见 `docs/EVALUATION.md` |

## 20.3 要点

F1 之所以被定为默认框架，在于它组合的三个工具能够给出三种相互独立的功能证据。具体执行时，脚本名与框架名各自独立。以 `F2_eggnog.sh` 为例，该脚本指代 F1 框架的第 2 步，与快速框架 F2 属于两套编号，调用与排错时应注意区分。

对于 F8 模块的输出，同样需要把握其边界。该阶段产出的只是一份候选列表，不能直接等同于人工校对的 NLR 集。这些候选可回到结构注释环节继续校对。除本章的葡萄实例外，另外两个教学例子见 `examples/plant_sim/02_oryza_s1/` 和 `examples/plant_sim/03_solanum_s11/`，可供读者对照演练。


# 附录 A 术语表

基因组功能注释涵盖序列特征预测、本体归类、同源推断与富集检验等环节，分析报告常并行出现来自不同数据库与工具体系的缩略语。本附录整理全书高频术语的定义与出处，覆盖完整度评估、人工校对参考库、本体与通路编号、证据代码、结构域与信号肽识别，以及植物免疫受体与跨基因组同源分组。不同体系对概念边界的界定各有侧重。解读注释输出时，应核对来源数据库与证据级别，分清人工校对记录与自动预测标签。

| 术语 | 含义 | 出处 |
|---|---|---|
| BUSCO (protein mode) | 用某谱系的保守单拷贝直系同源基因检查蛋白组完整度。 | [doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199) |
| ECO | 证据与结论本体：描述注释背后证据类型的术语。 | [doi:10.1093/nar/gkab1025](https://doi.org/10.1093/nar/gkab1025) |
| Enrichment | 检验一个基因列表是否比背景更常带某个标签。 | [doi:10.1186/gb-2010-11-2-r14](https://doi.org/10.1186/gb-2010-11-2-r14) |
| GO | 基因本体：描述基因功能的资源，定期更新。 | [doi:10.1093/nar/gkaf1292](https://doi.org/10.1093/nar/gkaf1292) |
| GO-CAM | GO 因果活动模型：把 GO 注释连成通路模型。 | [doi:10.1093/nar/gkaf1292](https://doi.org/10.1093/nar/gkaf1292) |
| IEA | 电子注释推断：机器预测使用的证据代码。 | `README.md (Cross-cutting pitfalls)` |
| InterPro signature | 成员数据库提供的预测模型（HMM、模式），定义家族、结构域或位点。 | [doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082) |
| KO | KEGG 直系同源编号：把基因连到通路图的通用标识。 | [doi:10.1093/nar/gkae909](https://doi.org/10.1093/nar/gkae909) |
| MapMan bin | MapMan4 植物蛋白分类中的一个类别。 | [doi:10.1016/j.molp.2019.01.003](https://doi.org/10.1016/j.molp.2019.01.003) |
| NLR | 含核苷酸结合位点和富亮氨酸重复的植物免疫受体蛋白。 | [doi:10.1104/pp.19.01273](https://doi.org/10.1104/pp.19.01273) |
| Orthogroup | OrthoFinder 在所比较基因组间推断出的一组基因；F7 框架对每个直系同源组注释一条代表序列。 | `docs/SCENARIOS_FUNCTIONAL.md (frame F7)` |
| Signal peptide | 控制蛋白分泌和转运的 N 端短序列。 | [doi:10.1038/s41587-021-01156-3](https://doi.org/10.1038/s41587-021-01156-3) |
| Swiss-Prot | UniProtKB 中人工校对的部分。 | [doi:10.1371/journal.pcbi.1000605](https://doi.org/10.1371/journal.pcbi.1000605) |

上表中的多项概念依赖准确的演化关系判别。BUSCO (protein mode) 依靠谱系保守的单拷贝直系同源基因衡量蛋白组完整度，KO 借助直系同源编号将基因连入通路图，Orthogroup 则是 OrthoFinder 在多基因组比较中推断出的同源基因集合，在 F7 框架下会对每个直系同源组注释一条代表序列。解析这类输出时，必须区分直系同源、旁系同源与异源同源。三者的演化成因并不相同。直系同源基因源于共同祖先，随物种形成事件分化，通常作为跨物种功能迁移的基准；旁系同源基因源于基因复制事件，复制拷贝之间容易出现功能分化或冗余；异源同源基因缺乏共同祖先，由独立演化形成相近功能，无法通过序列同源检索直接推断。下图以基因复制、物种形成和独立演化为线索，直观区分这三类关系。

![Orthologs, paralogs and analogs](../figures/external/SCH_GFA_02_ortholog_paralog_analog.png)

*图：直系同源、旁系同源和异源同源，由基因复制和物种形成事件区分。图片：[Ortholog paralog analog examples.svg](https://commons.wikimedia.org/wiki/File:Ortholog_paralog_analog_examples.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*
