# 第 5 章 基于直系同源的名称、GO 与 KEGG

结构预测完成后，接下来是功能注释。通过直系同源关系或序列相似性，研究者可以为编码基因批量分配名称、基因本体（GO）条目与 KEGG 通路信息。本章对应仓库中的[主页第 4 节](../../README.zh.md#section-4)，整理了这一环节的方法脉络与完整工具表，涵盖标准流程中的 F1 直系同源步骤、快速框架 F2、EnTAP 框架 F3、F4 可读名称步骤以及 F5 转录组注释路线。

运行直系同源注释前，需先备妥本地数据库。核心输入为 eggNOG-mapper 数据库；若流程需要生成可读名称，再补充可选的 AHRD / PANNZER 输入，不同分析路线的具体前置文件详见[按场景列出的数据需求](../../README.zh.md#data-needs)。在结果解读上必须明确证据边界：机器自动分配的 GO 条目在本体规范中仍归类为电子注释证据（IEA），其可信度不同于经过实验证实的功能标注。

现有工具按功能角色可分为三组。直系同源转移与定位组内的软件彼此互补：eggNOG-mapper v2 是 F1 流程中 GO、KEGG 和 EC 注释的默认来源，同时输出基因名称与 COG 分类；OMAmer 采用免比对策略，用于快速定位蛋白所属家族并区分亚家族，也是 OMArk 底层调用的引擎；FANTASIA 依据嵌入相似度在全蛋白组范围转移 GO 条目，只用于没有同源命中的蛋白。可读名称组内的工具互为可替代方案，包括 AHRD、PANNZER2 与 Sma3s v2。F4 默认使用 AHRD 根据 BLAST 结果生成可读功能描述，PANNZER2 在提供自由文本描述的同时输出带评分的 GO 预测，Sma3s v2 则通过比对 UniProt 为蛋白组或转录组分配 GO、关键词与代谢通路。

第三组一体化套件包含 EnTAP、Trinotate、Blast2GO、FA-nf、GOMAP 与 TRAPID 2.0，彼此同样互为可替代方案。这些套件直接替代 F1，不作为附加步骤。其中 EnTAP 对应 F3 框架，面向非模式真核生物的从头组装转录组整合了序列过滤、相似性搜索、污染标记、eggNOG 与 InterPro 分析；Trinotate 对应 F5 路线，将从头组装转录组预测肽段的 BLAST、Pfam、SignalP 和 GO 结果汇总至 SQLite 数据库。面向植物数据时，GOMAP 融合序列相似性、结构域与混合方法生成植物 GO 集，TRAPID 2.0 则基于 PLAZA 参考库提供网页端分类学与功能分析。FA-nf 通过 Nextflow 串联 BLAST、InterProScan、KEGG 与信号肽预测，Blast2GO 则是经典的基于 BLAST 的 GO 注释与可视化工具，现已并入商业软件 OmicsBox。

大规模注释任务首先受限于运行效率。当待注释蛋白达到数万乃至数十万条规模时，常规全库两两比对容易造成算力瓶颈。eggNOG-mapper v2 依托预计算的直系同源分配体系，并针对海量基因组与宏基因组数据集完成了工程优化，大幅压缩了运行耗时，在速度上明显领先于多种传统注释工具，这也是 F1 将其设为默认引擎的实际考量。

![eggNOG-mapper v2 runtime](../../docs/figures/catalog/01_eggnogmapper_v2_runtime.jpg)

*eggNOG-mapper v2 与其他功能注释工具的运行耗时对比（图 2）。 Cantalapiedra 等 2021，《Molecular Biology and Evolution》图 2，doi:10.1093/molbev/msab293，PMC8662613，CC BY。*

速度之外，注释粒度也直接影响下游分析。InterProScan 主要依据保守结构域和家族特征标签赋予功能，所得 GO 条目常停留在较宽泛的通用层级；eggNOG-mapper 则把查询序列锚定至预计算的直系同源群，仅从直系同源成员中筛选并转移注释，从而过滤掉远缘旁系同源带来的噪声。两类策略在实际研究中常配合使用。下面两幅图依次展示了 eggNOG-mapper 与 InterProScan 的注释结果对比，以及单个基因实例上的 GO 逐级分配过程。

![eggNOG-mapper versus InterProScan](../../docs/figures/catalog/02_eggnogmapper_vs_interproscan.jpg)

*eggNOG-mapper 与 InterProScan 的注释结果对比（图 3）。 Huerta-Cepas 等 2017，《Molecular Biology and Evolution》图 3，doi:10.1093/molbev/msx148，PMC5850834，CC BY。*

![eggNOG-mapper GO example](../../docs/figures/catalog/03_eggnogmapper_rhogap1_go.jpg)

*eggNOG-mapper 在具体实例上的 GO 分配过程（图 4）。 Huerta-Cepas 等 2017，《Molecular Biology and Evolution》图 4，doi:10.1093/molbev/msx148，PMC5850834，CC BY。*

该策略的依据来自基因的进化规律。物种形成事件将共同祖先的基因拆分到不同物种中，产生直系同源基因，它们通常保留保守的生化功能。基因复制事件则在同一谱系内制造旁系同源副本，冗余拷贝脱离原始选择约束后，更容易发生亚功能化或新功能化。异源同源基因起源各自独立，仅因趋同进化执行相近功能。将直系同源从旁系同源和异源同源中准确剥离出来，自动功能转移才能减少误标。

![Orthologs, paralogs and analogs](../../figures/external/SCH_GFA_02_ortholog_paralog_analog.png)

*图：直系同源、旁系同源和异源同源，由基因复制和物种形成事件区分。图片：[Ortholog paralog analog examples.svg](https://commons.wikimedia.org/wiki/File:Ortholog_paralog_analog_examples.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

直系同源库的质量决定了注释上限。随着测序物种覆盖度不断扩大，同源群的聚类边界与功能一致性需要随版本更新持续重估。eggNOG 在从 v6 迭代至 v7 的过程中，通过统计功能同源组的 F-score 分布检验群内注释的精确度与召回率，为跨类群功能转移的稳定性提供了定量参照。

![eggNOG functional group F-scores](../../figures/external/eggnogv7_fig2_functional_og_fscores.jpg)

*图：eggNOG v6 与 v7 中功能同源组的 F-score 分布。引自 Hernández-Plaza et al. 2026，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkaf1249](https://doi.org/10.1093/nar/gkaf1249)，CC BY 4.0，未作修改。*

这一方法体系承接了两条发展脉络。尤金·库宁（Eugene Koonin）建立的直系同源基因簇（COG）率先将跨物种直系同源聚类制度化，为微生物与真核生物的基因功能归类确立了基础框架。随后，皮尔·博克（Peer Bork）团队开发了 eggNOG 与 STRING，把预计算直系同源体系拓展到更精细的进化层级与蛋白互作网络，推动自动功能注释成为常规基因组学流程。

![Eugene Koonin](../../figures/external/P_koonin_2013.jpg)

*图：尤金·库宁（Eugene Koonin），直系同源基因簇（COG）的建立者。图片：[Eugene Koonin.jpg](https://commons.wikimedia.org/wiki/File:Eugene_Koonin.jpg)，Konrad Foerstner，CC BY 3.0，来自 Wikimedia Commons。*

![Peer Bork](../../figures/external/P_peerbork_commons_2013.jpg)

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