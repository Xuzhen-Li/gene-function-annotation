# 第 15 章 下游富集

下游富集不产出新的功能标签。这一步骤位于功能注释总表合并完成之后，直接读取已生成的注释总表进行 GO/KEGG 富集分析。运行前须准备两项输入：已完成的功能注释表，以及界定清晰的背景基因集，背景集通常取当次发布的全部基因。各场景下的具体输入条件可查阅仓库中的[按场景列出的数据需求](../../README.zh.md#data-needs)。本章对应仓库[主页第 14 节](../../README.zh.md#section-14)，整理了该节说明、评测要点，以及含论文、实验室、权威度和评价的完整工具表，文中相关链接均指回仓库。

过表示分析是下游富集最常用的方法，该组内的候选工具彼此可替代，涵盖 topGO、GOATOOLS、clusterProfiler 4.0、GOseq、g:Profiler (2023)、ShinyGO、DAVID (2025 update) 与 agriGO v2.0。以葡萄背景集分析时，运行 topGO 或 clusterProfiler 即可。topGO 在统计检验中兼顾 GO 图拓扑结构；clusterProfiler 4.0 作为 R 语言富集分析包，支持直接读取 `merged_function_table.tsv` 构建自定义 TERM2GENE 映射。当数据存在基因长度检出偏倚时，应选用 GOseq 校正 RNA-seq 带来的长度偏好性。偏好 Python 环境时，GOATOOLS 支持有向无环图（DAG）向上传播、GO slim 提取与富集分析。若倾向网页端服务，g:Profiler (2023) 整合了基因 ID 转换、驱动条目过滤与图可视化，ShinyGO 收录了 Ensembl/STRING 植物物种注释，agriGO v2.0 面向农业物种，DAVID (2025 update) 则新增了用于跨物种分析的 DAVID Ortholog。不同工具的检出比例存在差异。Klopfenstein et al. (2018) 对比了 GOATOOLS、DAVID 与 GOstats 在五个基因簇上检出显著 GO 条目相关基因的比例，如下图所示。

![Enrichment tool comparison](../../figures/external/goatools2018_fig4_enrichment_tool_comparison.jpg)

*图：GOATOOLS、DAVID 和 GOstats 在五个基因簇上找到显著 GO 条目相关基因的比例。引自 Klopfenstein et al. 2018，《Scientific Reports》，图 4，[doi:10.1038/s41598-018-28948-z](https://doi.org/10.1038/s41598-018-28948-z)，CC BY 4.0，未作修改。*

许多下游信号无法简单截断为离散名单。当差异表达呈现连续梯度、信号为不设阈值的排序列表时，GSEA 与 clusterProfiler 4.0 可互相替代，在 R 环境中直接调用 clusterProfiler 的 GSEA 模式即可。除了本地 R 与 Python 工具外，几款综合平台把多种富集流程整合到了同一入口。KOBAS-i 同时提供网页与命令行接口，支持多物种 GO/KEGG 富集并绘制探索性图；WebGestalt 2024 在网页端涵盖 ORA、GSEA 与网络分析并支持出图，采用 Rust 后端后，基因集富集分析耗时从 270.64 s 降至 12.41 s（缩短 95%），网络拓扑分析耗时从 159.59 s 降至 17.31 s（缩短 89%）。如果需要将富集的 GO 术语和通路进一步归类为关联图谱，还可借助 Cytoscape 插件 ClueGO 将其分组成网络。

![Over-representation analysis versus GSEA](../../figures/external/GFA_15_S04_ora_vs_gsea_enrichment.png)

*图：下游功能富集分析中过表达分析（ORA）与基因集富集分析（GSEA）的原理对比。ORA 依赖硬阈值筛选差异基因后做超几何或 Fisher 精确检验，对阈值选择敏感；GSEA 基于全部表达基因的连续排序计算滑动富集得分（ES），能够捕捉整条通路的协同微弱变化。示意图，为本仓库绘制。*

正式报告前须先去掉冗余条目。富集分析的原始结果往往包含大量含义重叠的 GO 条目，直接呈现不利于提炼主要生物学结论。在条目精简环节，Revigo 与 simplifyEnrichment 可互相替代。Revigo 按语义相似度将冗长的富集 GO 条目列表归并为精简分组，并借助多维尺度变换、图结构与矩形树图辅助解读；simplifyEnrichment 同样按语义相似度对富集 GO 条目聚类，并为每个聚类生成词云摘要。这类聚类所依据的语义相似度由底层工具 GOSemSim 计算，做自定义比较时直接调用该工具即可计算 GO 条目间及基因间的语义相似度。下图引自 Supek et al. (2011)，展示了去冗余后的 GO 代表条目在 REVIGO 散点图中的语义排布。

![REVIGO scatterplot](../../figures/external/revigo2011_fig2_scatterplot.jpg)

*图：REVIGO 散点图：去冗余后的 GO 代表条目按语义相似度排布。引自 Supek et al. 2011，《PLoS ONE》，图 2，[doi:10.1371/journal.pone.0021800](https://doi.org/10.1371/journal.pone.0021800)，CC BY 4.0，未作修改。*

GO 体系采用有向无环图结构。单个蛋白的生物过程注释沿层级分布在多个节点上，前文讨论的拓扑检验与条目精简均源于这种层级关联。上游注释在各个节点上的预测结果会随注释总表传递至下游富集步骤，下方 Wang et al. (2023) 的示例标出了各方法对单个蛋白生物过程有向无环图节点的预测情况。结合背景基因集、输入形态与运行环境，可在图后的完整工具表中对比各候选软件的适用场景、原始论文、通讯作者实验室与维护评价。

![GO directed acyclic graph](../../figures/external/netgo3_2023_fig4_go_dag_example.jpg)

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