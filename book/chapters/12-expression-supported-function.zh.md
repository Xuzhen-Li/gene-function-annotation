# 第 12 章 表达支持的功能

序列同源性与结构域检索可以推测基因的潜在生化活性，却难以回答它在生物体内究竟何时、何处发挥作用。引入基因表达或共表达数据，能够为这类功能假说补充时空与调控语境。不过，表达数据不能作为实验级 GO 证据。转录本检出与表达相关只提供间接佐证，无法直接证明催化功能或分子互作。若要借助表达谱评估基因功能，前期需准备 RNA-seq 数据，且样本最好来自同一基因型，以减少跨基因型变异带来的定量偏差。各分析流程的输入门槛，可查阅仓库中的[按场景列出的数据需求](../../README.zh.md#data-needs)。本章对应仓库[主页第 11 节](../../README.zh.md#section-11)，整合了该节的说明、涵盖论文、实验室、权威度与评价的完整工具表以及评测要点。

实际分析通常先从公共资源入手。表达图谱类资源之间呈互补关系，适合用来查询葡萄基因的时空表达模式。Grapevine Expression Atlas 基于欧亚葡萄（V. vinifera Corvina）多器官与发育时期的 54 份转录组样本，直接给出葡萄特异的时空表达谱；Expression Atlas (2024) 由 EMBL-EBI 维护，汇总了包含植物实验在内的 bulk 与单细胞基线及差异表达数据集；scPlantDB 则面向植物单细胞图谱，专门收录细胞类型与标记基因信息。在无需自行建网的场景下，共表达门户类资源同样彼此互补。借助 ATTED-II v11 与 CoNekT，研究者可以直接按共表达邻域快速完成关联推断功能核查，前者侧重植物基因共表达检索与跨物种比较，后者提供交互式的共表达网络在线分析与可视化。

当公共图谱缺少目标基因型或特定处理条件的数据时，研究者需要基于自测表达矩阵自行建网。这类网络构建工具彼此可以替代。按数据形态与推断目标区分，常规 bulk 转录组数据适合用 WGCNA 构建加权基因共表达模块，以共表达关联推断基因功能；单细胞与空间转录组数据则应改用与 Seurat 直接兼容的 hdWGCNA。若要推断有向的转录因子-靶基因调控关系，可选用基于树集成算法的 GENIE3，并配合 iTAK/PlantTFDB 的转录因子列表使用；当数据规模扩大时，GRNBoost2 / Arboreto 提供了可扩展的 GENIE3 式基因调控网络推断实现。

![Gene co-expression networks and guilt-by-association inference](../../figures/external/GFA_12_S02_coexpression_network_guilt_by_association.png)

*图：基因共表达网络与关联推断（guilt by association）机制示意。多组织与多胁迫 RNA-seq 表达矩阵构建出共表达模块，未知基因若与已知花青素合成酶基因紧密聚集，可提出可检验的功能假说，但共表达仅反映相关性而非因果关系，仍需实验验证。示意图，为本仓库绘制。*

判读表达图谱时，研究者首先要区分组织特异表达与广泛持家表达。下面两幅图展示了典型的图谱呈现方式。第一幅图取自 Expression Atlas 的 GTEx v8 数据集，展示了 40 个人体组织中特异性最强的标志基因热图，说明多组织图谱如何刻画器官特异基因的分布格局。第二幅图以野生草莓（Fragaria vesca）为例，将植物中的组织特异基因与持家基因置于多组织和多发育阶段热图中对照呈现，并辅以按基因类别和主要组织统计的组织特异性指数（Tau），便于定量衡量候选基因的表达专一程度。

![Expression Atlas heatmap](../../figures/external/expressionatlas2026_fig1_gtex_heatmap.jpg)

*图：Expression Atlas 中 GTEx v8 在 40 个人体组织中特异性最强的标志基因热图。引自 Madrigal et al. 2026，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkaf1238](https://doi.org/10.1093/nar/gkaf1238)，CC BY 4.0，未作修改。*

![Wild strawberry expression atlas](../../figures/external/GFA_12_S03_strawberry_atlas2026_fig2_expression_heatmap.jpg)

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