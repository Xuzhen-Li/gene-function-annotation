# 第 17 章 可视化工具

基因组功能注释产出的多为大型制表符结果表、基因模型与本体条目清单，仅靠文本检视难以把握结构域排布、富集聚类和代谢流向的整体格局。图形化展示能直接暴露注释异常。本章对应仓库[主页“可视化工具”一节](../../README.zh.md#visualization)，用于汇总查看基因模型和绘制注释图件的工具，并完整收录各工具的原始论文、通讯作者实验室、权威度与被引记录以及来源可查的评价要点，相关链接均指回仓库。

选型时需留意角色标注与跨节收录规则。表中标为“通用工具”的软件面向更广泛的生物信息学作图或结构检视场景，并不专属于功能注释流程。部分已在前文第 6 节或第 14 节按分析类型收录的条目在本章再次列出，以便在同一视图下横向比较不同作图方案；此类复用条目均已注明原属小节，在全书工具统计中不重复计数。

<a id="viz-1"></a>
## 结构域与基序图

在单基因核验与基因家族比较中，一维线性示意图适合直接展示蛋白结构域的排布顺序、重复拷贝数与保守基序坐标。交互式绘图与脚本化出图各有侧重。IBS 2.0 同时支持蛋白与核酸序列的组织结构绘制，适合针对少量候选基因精细调整比例尺、配色与注释标注；当分析运行在 R 环境且目标蛋白已收录于 UniProt 时，drawProteins 可直接读取 UniProt 特征数据绘制结构域架构图，更容易融入批量化、可复现的 Bioconductor 流程。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [IBS 2.0](https://ibs.renlab.org/) | 备选，通用工具 | 绘制蛋白结构域和基序示意图。 | [Nucleic Acids Research 2022](https://doi.org/10.1093/nar/gkac373) | Jian Min Ren (Sun Yat-sen University) | 成熟 · 279 次 | 论文摘要：“Here, we present a professional tool called IBS 2.0 for illustrating the organization of both protein and nucleotide sequences.” |
| [drawProteins](https://bioconductor.org/packages/drawProteins/) | 备选 | R/Bioconductor 包，按 UniProt 特征画结构域架构图。 | [F1000Research 2018](https://doi.org/10.12688/f1000research.14541.1) | Paul Brennan (Cardiff University) | 小众 · 66 次 | 无摘要或仓库说明可引；见原文 |

下图以人钙视网膜蛋白（UniProt P22676）为例呈现了这类线性架构。图中 6 个 EF-hand 结构域按序列坐标依次排布，直接标示出重复功能单元的边界与间距。结构域的缺失或扩增因此清晰可辨。

![Protein domain map](../../figures/external/GFA_17_S02_uniprot_calretinin_domain_map.png)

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

![REVIGO scatterplot](../../figures/external/revigo2011_fig2_scatterplot.jpg)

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

![Minoru Kanehisa](../../figures/external/P_minorukanehisa_pcbi2013.jpg)

*图：金久实（Minoru Kanehisa），KEGG 数据库的建立者。图片来源：Minoru Kanehisa。引自 Fogg 与 Kovats 2013，《PLoS Computational Biology》，Image 3，[doi:10.1371/journal.pcbi.1003199](https://doi.org/10.1371/journal.pcbi.1003199)，CC BY 4.0。*

![Peer Bork](../../figures/external/P_peerbork_commons_2013.jpg)

*图：皮尔·博克（Peer Bork），eggNOG 和 STRING 的主要开发者。图片：[Peer Bork.jpg](https://commons.wikimedia.org/wiki/File:Peer_Bork.jpg)，Konrad Foerstner，CC BY 3.0，来自 Wikimedia Commons。*

<a id="viz-4"></a>
## 网络图

当研究对象从已知代谢通路转向基因共表达、蛋白互作或跨通路关联时，网络图比固定通路底图更加灵活。这类图形由节点与边构成。节点可表示基因、蛋白或功能条目，边则对应共表达相关性、物理互作或基因重叠度，节点大小与颜色还可同步映射表达量与显著性等属性。Cytoscape 是这一领域的通用基础平台，凭借可扩展的插件体系承担了大量互作网络与富集网络的布局与渲染工作；第 14 节介绍的 ClueGO 正是基于 Cytoscape 的代表性插件，可将大量富集 GO 术语与通路按功能归组为网络，便于识别跨类别的枢纽模块。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [Cytoscape](https://cytoscape.org/) | 备选，通用工具 | 网络可视化平台，用于共表达、蛋白互作和富集网络。 | [Genome Research 2003](https://doi.org/10.1101/gr.1239303) | Trey Ideker (University of California San Diego) | 标准 · 57947 次 | 无摘要或仓库说明可引；见原文 |
| [ClueGO](https://apps.cytoscape.org/apps/cluego) | 备选 | Cytoscape 插件，把富集的 GO 术语和通路分组成网络。（见第 14 节） | [Bioinformatics 2009](https://doi.org/10.1093/bioinformatics/btp101) | Jérôme Galon (Inserm) | 标准 · 6926 次 | 作者摘要原句：“We have developed ClueGO, an easy to use Cytoscape plug-in that strongly improves biological interpretation of large lists of genes.” |

下图展示了 Cytoscape 渲染的酵母网络。节点配色与布局能凸显网络中的模块结构。高连通度枢纽与密集互作子簇借此从复杂连线中分离出来，为筛选关键调控基因提供直观线索。

![Cytoscape network](../../figures/external/GFA_17_S03_cytoscape_yeast_network_visualization.png)

*图：在 Cytoscape 中可视化的酵母网络。图片：[Cytoscape network visualization1.png](https://commons.wikimedia.org/wiki/File:Cytoscape_network_visualization1.png)，Keiono，CC BY 3.0，来自 Wikimedia Commons。*

<a id="viz-5"></a>
## 三维结构查看器

随着蛋白结构预测方法进入功能注释流程，单靠一维序列同源性已不足以核验远缘同源基因的功能推断。三维结构检视成为注释复核的常规步骤。检查预测模型时，通常先按残基置信度（pLDDT）着色以区分稳定折叠的结构域和低置信无序区，再通过结构叠合比对预测构象与已知实验结构的活性位点几何排布。

桌面端与网页端查看器各具优势。本节收录的两款工具均为通用三维结构查看器：UCSF ChimeraX 运行于本地桌面环境，提供高性能图形渲染与丰富的结构分析模块，适合对预测模型执行 pLDDT 着色、结构叠合及精细出图；Mol* Viewer 则基于浏览器直接运行，免去本地部署成本，RCSB PDB 和 AlphaFold DB 均将其作为内置网页查看器，适合快速线上核查与交互展示。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [UCSF ChimeraX](https://www.cgl.ucsf.edu/chimerax/) | 备选，通用工具 | 桌面三维结构查看器，可显示预测模型（pLDDT 着色、叠合）。 | [Protein Science 2020](https://doi.org/10.1002/pro.3943) | Thomas E. Ferrin (University of California, San Francisco) | 标准 · 10274 次 | 作者摘要原句：“ChimeraX brings (a) significant performance and graphics enhancements; (b) new implementations of Chimera's most highly used tools, many with further improvements; (c) several entirely new analysis features; (d) support for new areas such as virtual reality, …” |
| [Mol* Viewer](https://molstar.org/) | 备选，通用工具 | 网页三维结构查看器，RCSB PDB 和 AlphaFold DB 使用它。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab314) | Alexander Rose (San Diego Supercomputer Center) | 标准 · 1333 次 | 无摘要或仓库说明可引；见原文 |