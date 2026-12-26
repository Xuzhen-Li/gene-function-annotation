# 第 1 章 概念与原理

## 1.1 功能注释产出什么

结构注释确定了基因的坐标与外显子边界，却不说明蛋白在细胞内承担什么工作。功能注释负责补齐这一环。它为结构发布版的每条蛋白赋予可读名称、Gene Ontology（GO）条目、KEGG 直系同源和通路以及蛋白结构域与家族归属，在植物基因组项目中还可以按需加入 MapMan 类别、NLR 或转录因子家族等分类结果（参见主页“概述”）。

这套流程的输入是每个基因对应一条代表序列的 `proteins.faa`，最终产物则是整合后的 `merged_function_table.tsv`（参见主页“蛋白之外还需要的数据”）。至于找基因和修改 GFF，都在 gene-structure-annotation 中完成。功能注释不改动基因结构。

![Frederick Sanger](../../figures/external/P_sanger_nlm.jpg)

*图：弗雷德里克·桑格（Frederick Sanger），蛋白质和 DNA 测序方法的开创者。图片：[Frederick Sanger2.jpg](https://commons.wikimedia.org/wiki/File:Frederick_Sanger2.jpg)，Unknown author, U.S. National Library of Medicine，公有领域，来自 Wikimedia Commons。*

![Christiane Nüsslein-Volhard](../../figures/external/P_nussleinvolhard_2018.jpg)

*图：克里斯蒂安娜·纽斯林-沃尔哈德（Christiane Nüsslein-Volhard），她在模式生物中的遗传筛选影响了基因研究的方式。图片：[Presidential Lecture Series2- Dr. Christiane Nüsslein-Volhard (44327292594).jpg](https://commons.wikimedia.org/wiki/File:Presidential_Lecture_Series2-_Dr._Christiane_Nüsslein-Volhard_(44327292594).jpg)，OIST，CC BY 2.0，来自 Wikimedia Commons。*

## 1.2 推断功能的三条路

逐一靠实验鉴定全基因组蛋白并不现实。计算功能注释长期依托三条经典路径，分别从全局序列相似性、局部保守特征和直系同源关系切入。最直接的做法，是借助高速比对器把待测蛋白组比对到 Swiss-Prot 等人工校对数据库。在工具性能上，DIAMOND v2 作者称可在数小时内完成生命之树规模的搜索，灵敏度与 BLASTP 相当（[doi:10.1038/s41592-021-01101-x](https://doi.org/10.1038/s41592-021-01101-x)）。参考库的质量同样制约这条路径的上限，UniProtKB 依据文献人工校对持续补充功能信息，并正在把序列限定为高质量、非冗余的参考蛋白组（[doi:10.1093/nar/gkae1010](https://doi.org/10.1093/nar/gkae1010)）。

许多蛋白在漫长演化中全长序列已经高度分歧，局部催化位点或结构域却依然保守。第二条路因此转向特征签名与结构域。InterPro 整合多个成员数据库的签名，将序列归入对应家族，预测结构域和位点，并映射到 GO（[doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)）；在大规模分析中，研究者通过 InterProScan 在本地对大量序列运行这些签名（[doi:10.1093/bioinformatics/btu031](https://doi.org/10.1093/bioinformatics/btu031)）。第三条路借助直系同源关系转移注释，用来减少旁系同源扩张引发的功能偏离。eggNOG-mapper 通过预先计算的直系同源关系完成注释传递（[doi:10.1093/molbev/msab293](https://doi.org/10.1093/molbev/msab293)），其配套的 eggNOG 6.0 数据库覆盖了 12,535 个参考物种（[doi:10.1093/nar/gkac1022](https://doi.org/10.1093/nar/gkac1022)）。

近年来的新方法突破了纯序列比对的局限。蛋白语言模型与三维结构检索陆续加入注释体系，在传统序列相似性衰减时仍能提供推断线索。FANTASIA 应用于约 1,000 个动物蛋白组时，为同源方法未能注释的蛋白中最多 50% 预测了功能（[doi:10.1038/s42003-025-08651-2](https://doi.org/10.1038/s42003-025-08651-2)）。在三维结构方向上，AlphaFold DB 已收录超过 2.14 亿个预测结构（[doi:10.1093/nar/gkad1011](https://doi.org/10.1093/nar/gkad1011)），而 Foldseek 搜索结构的速度比旧的结构比对工具快四到五个数量级，使全蛋白组尺度的三维检索具备实用效率（[doi:10.1038/s41587-023-01773-0](https://doi.org/10.1038/s41587-023-01773-0)）。

![Three F1 evidence lines merged into one row](../../docs/figures/guide/function_evidence_merge_v2.png)

*图：一条蛋白的三条 F1 证据如何合成 `merged_function_table.tsv` 中的一行：每个 GO 词条都保留给出它的来源，机器预测一律标 IEA。数值取自 `testdata/function_aggregate/expected/merged_function_table.tsv` 中的模拟测试行 FAKE_g0001，不是真实基因；示意图，为本仓库绘制。*

![DNA to protein or ncRNA](../../figures/external/SCH_GSA_08_dna_to_protein_or_ncrna.png)

*图：DNA 转录为 mRNA 再翻译成蛋白，或转录为非编码 RNA；两条路径都产生有功能的产物。图片：[DNA to protein or ncRNA.svg](https://commons.wikimedia.org/wiki/File:DNA_to_protein_or_ncRNA.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

## 1.3 词表与证据

自由文本式的名称描述难以跨物种检索，也无法直接参与统计检验，因此功能注释普遍采用受控词表。GO 是描述基因功能的标准资源，体系本身定期更新（[doi:10.1093/nar/gkaf1292](https://doi.org/10.1093/nar/gkaf1292)），其功能预测按分子功能、生物过程和细胞组分三个方面分别评测（[doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)）。词条之外，证据来源同样必须可查。Evidence and Conclusion Ontology 专门记录每条注释背后的证据类型，便于追溯依据（[doi:10.1093/nar/gkab1025](https://doi.org/10.1093/nar/gkab1025)）。据此，本仓库对机器预测的 GO 和 EC 一律保持 IEA（电子注释推断）代码（参见主页“通用注意事项”）。

![Gene Ontology DAG hierarchies and true-path propagation](../../figures/external/GFA_01_S05_go_dag_three_ontologies_true_path.png)

*图：基因本体（GO）三个独立本体（分子功能 MF、生物学过程 BP、细胞组分 CC）的有向无环图（DAG）层级结构示意。子术语可通过 is_a 或 part_of 关系连接到多个父节点，并按真路径规则（true-path rule）将叶节点注释自动向上传递至全部祖先节点。示意图，为本仓库绘制。*

代谢通路与植物分类各有专用框架。在 KEGG 体系里，每个 KEGG Ortholog（KO）都是通用基因标识，通路图则是由 KO 节点构成的网络（[doi:10.1093/nar/gkae909](https://doi.org/10.1093/nar/gkae909)）。在自动分配环节，KofamKOALA 结合 profile HMM 和预先计算的自适应阈值，为输入序列判定对应的 KO（[doi:10.1093/bioinformatics/btz859](https://doi.org/10.1093/bioinformatics/btz859)）。面向植物研究场景，MapMan4 提供了专门的蛋白分类框架，并配套 Mercator 工具实现自动注释（[doi:10.1016/j.molp.2019.01.003](https://doi.org/10.1016/j.molp.2019.01.003)）。

![InterPro coverage of UniProtKB](../../figures/external/interpro2025_fig1_uniprotkb_coverage.jpg)

*图：InterPro 对 UniProtKB 序列的覆盖随时间的变化，以及氨基酸残基按覆盖类型的构成。引自 Blum et al. 2025，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)，CC BY 4.0，未作修改。*

## 1.4 错误为什么要紧

一旦公共数据库中的某条序列获得错误描述，后续依赖同源转移的项目就会把这项偏差不断复制下去。一项针对 37 个酶家族的评估发现，GenBank NR、TrEMBL 和 KEGG 的错误注释率平均为 5% 至 63%，而人工校对的 Swiss-Prot 接近 0%，多数错误来自对分子功能的过度预测（[doi:10.1371/journal.pcbi.1000605](https://doi.org/10.1371/journal.pcbi.1000605)）。盲测结果同样说明预测仍有明显局限。CAFA3 评测发现，分子功能和生物过程的预测只略有进步，细胞组分没有进步（[doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)）；在词表层级上，很具体的 GO 条目比宽泛条目更难预测（[doi:10.1101/gr.280816.125](https://doi.org/10.1101/gr.280816.125)）。因此，本仓库将预测标签始终标为预测，并在 METHODS 中记录所用数据库版本。

## 1.5 先结构后功能

功能标签会直接继承基因模型的所有错误，上游蛋白组一旦残缺或失真，后续比较分析也会随之偏离。已有研究表明，对同一批基因组采用不同的注释来源，推导出的直系同源结果会明显不同（[doi:10.1093/bioinformatics/btaf365](https://doi.org/10.1093/bioinformatics/btaf365)）。仓库因此把质控关口设在最前面。流程启动前先做 F0 蛋白 BUSCO 检查，蛋白组质量偏低就直接退回结构注释环节修正，不在功能注释阶段就地修补（参见 `examples/plant_sim/01_vitis_s1_s7/plan.md` 与主页“所需数据”）。

## 1.6 跨基因组的直系同源

在多物种比较中，准确划分直系同源基因是跨基因组整合功能的前提。算法很难兼得高精确率与高召回率。Quest for Orthologs 服务曾用 20 个基准评测了 15 种直系同源推断方法，直观呈现了不同策略在这两项指标间的取舍（[doi:10.1038/nmeth.3830](https://doi.org/10.1038/nmeth.3830)）。随着推断框架的演进，工具精度仍在提升，OrthoFinder 3 称其直系同源组准确度比上一版相对提高了 7%（[doi:10.1101/2025.07.15.664860](https://doi.org/10.1101/2025.07.15.664860)）。面对多基因组面板时，逐一注释全部基因既耗时又冗余，因此本仓库在 F7 框架下只注释直系同源组的代表序列，免去对每个基因重复注释的开销（参见主页“通用注意事项”）。

![Orthologs, paralogs and analogs](../../figures/external/SCH_GFA_02_ortholog_paralog_analog.png)

*图：直系同源、旁系同源和异源同源，由基因复制和物种形成事件区分。图片：[Ortholog paralog analog examples.svg](https://commons.wikimedia.org/wiki/File:Ortholog_paralog_analog_examples.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

## 1.7 定位与拓扑

蛋白的空间定位同样决定其生理功能。序列前端的分选信号与跨膜结构，为预测蛋白在细胞内的去向和膜整合方式提供了直接线索。针对 N 端分选信号，SignalP 6.0 能识别全部五类信号肽（[doi:10.1038/s41587-021-01156-3](https://doi.org/10.1038/s41587-021-01156-3)），TargetP 2.0 识别通往分泌途径、线粒体和叶绿体的 N 端信号，便于判断植物细胞器蛋白的归属（[doi:10.26508/lsa.201900429](https://doi.org/10.26508/lsa.201900429)）。在整体定位与膜拓扑层面，DeepLoc 2.1 预测亚细胞定位和膜蛋白类型（[doi:10.1093/nar/gkae237](https://doi.org/10.1093/nar/gkae237)），DeepTMHMM 则预测 α 螺旋和 β 桶跨膜蛋白的拓扑（[doi:10.1101/2022.04.08.487609](https://doi.org/10.1101/2022.04.08.487609)）。

## 1.8 富集分析

整理完注释表后，富集检验是最常见的下游统计手段，用来判断目标基因列表是否比背景更常带有某些功能标签。实际应用中有两处常见隐患。在 RNA-seq 数据上，标准方法存在固有偏差，因为长转录本和高表达转录本更容易被检出，从而推高这些基因进入差异列表的概率（[doi:10.1186/gb-2010-11-2-r14](https://doi.org/10.1186/gb-2010-11-2-r14)）。检验产出较长的 GO 列表后，由于层级条目冗余度高，往往还需要按语义相似性做归纳整理（[doi:10.1371/journal.pone.0021800](https://doi.org/10.1371/journal.pone.0021800)）。背景应统一使用完整的发布基因集（参见主页“所需数据”）。