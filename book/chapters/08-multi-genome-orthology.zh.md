# 第 8 章 多基因组直系同源

多基因组比较研究常以跨物种的直系同源基因群划分为起点，本章对应[主页第 7 节](../../README.zh.md#section-7)所涵盖的工具体系与基准评测脉络。启动分析前，研究者需准备好数据集中各个基因组的蛋白 FASTA 文件，具体输入规范可对照[按场景列出的数据需求](../../README.zh.md#data-needs)。在框架 F7 的流程里，功能注释只针对每个直系同源群的代表序列执行，跳过对全部基因逐一注释的冗余步骤。这一设计大幅压低了计算开销。以默认流程为例，OrthoFinder 3 能够从多物种蛋白组直接输出直系同源群、基因树、物种树以及基因复制事件等一整套比较基因组学结果。

![OrthoFinder Chordata](../../docs/figures/catalog/06_orthofinder_chordata_summary.jpg)

*OrthoFinder 在脊索动物数据集上的分析结果概览（图 3）。 Emms 与 Kelly 2019，《Genome Biology》图 3，doi:10.1186/s13059-019-1832-y，PMC6857279，CC BY。*

要读懂这类输出，先要分清三类容易混淆的基因关系。直系同源基因源于物种形成事件，分布于谱系分叉后的不同物种中，通常更倾向于保留祖先功能；旁系同源基因源于同一谱系内的基因复制，复制拷贝随后可能走向新功能化、亚功能化或丢失，常在跨物种比对中干扰对应关系的判断。异源同源基因缺乏共同祖先序列，仅因趋同演化而具备相似功能或结构特征。序列相似性本身不足以定论。只有把基因复制与物种形成节点放回进化树中定位，才能准确界定同源性质。

![Orthologs, paralogs and analogs](../../figures/external/SCH_GFA_02_ortholog_paralog_analog.png)

*图：直系同源、旁系同源和异源同源，由基因复制和物种形成事件区分。图片：[Ortholog paralog analog examples.svg](https://commons.wikimedia.org/wiki/File:Ortholog_paralog_analog_examples.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

在实际分析中，直系同源群推断工具彼此可以替代，不同方法在算法路线与准确度上各有侧重。早期研究广泛采用基于马尔可夫聚类的图算法工具 OrthoMCL，该工具至今仍有大量文献引用，但新项目已普遍转向基于系统发育框架的 OrthoFinder 系列。框架 F7 默认采用 OrthoFinder 3，它在 v3.x 版本中改用 FAMSA 执行多序列比对，在保持高准确度的同时显著改善了可扩展性。同属可替代方案的工具还包括将系统发育树与网络标签传播相结合的 Broccoli、面向大规模数据的图算法工具 Proteinortho6、结合机器学习与语言模型的 SonicParanoid2，以及基于 OMAmer 归置实现线性扩展的 FastOMA；若希望在自有基因组与转录组上运行 OMA 算法并并入 OMA 公共基因组，也可以选用 OMA standalone。不同算法在分组边界上差异明显。在 OrthoBench 等评测基准上，系统发育推断与图聚类路线往往在精确度与召回率之间呈现不同取舍。

![OrthoBench comparison](../../figures/external/orthofinder2026_fig2_orthobench.webp)

*图：各 orthogroup 推断工具在 OrthoBench 七项指标上的表现及综合排名。引自 Emms et al. 2026，《Nature Methods》，图 2，[doi:10.1038/s41592-026-03126-6](https://doi.org/10.1038/s41592-026-03126-6)，CC BY 4.0，未作修改。*

准确度之外，计算规模往往直接决定工具能否落地运行。传统的全对全序列比对计算量随输入蛋白组数量呈平方级增长，一旦物种面板扩展至数百乃至上千个基因组，运行时间与峰值内存都会迅速逼近计算节点的承受上限。物种增多后计算瓶颈很快显现。当物种面板体量非常大时，F7 建议选用 FastOMA 或 SonicParanoid2：前者凭借 OMAmer 归置实现线性扩展，一天内即可处理数千个真核基因组；后者借助机器学习与语言模型缓解全对全比对耗时与复杂结构域蛋白带来的难题，兼顾速度与精度。

![Orthology tool runtime and memory](../../figures/external/orthofinder2026_fig4_runtime_memory.webp)

*图：输入蛋白组从 2 个增加到 1,024 个时，各直系同源推断工具的运行时间和峰值内存。引自 Emms et al. 2026，《Nature Methods》，图 4，[doi:10.1038/s41592-026-03126-6](https://doi.org/10.1038/s41592-026-03126-6)，CC BY 4.0，未作修改。*

仅凭蛋白序列相似性或单基因树推断直系同源，在经历多轮全基因组复制的植物类群中仍会留下歧义。染色体片段加倍后的差异性基因丢失与串联扩增，常使多个旁系拷贝在序列距离上极为接近。此时需要引入共线性信息辅助判别。将同源聚类与染色体上的基因排列顺序结合后，研究者可以识别保留祖先基因组位置的同线性直系同源基因，也能直接统计参考基因模型在近缘基因组中缺失同线性对应拷贝的比例。GENESPACE 在八个禾本科基因组间的比较结果，直观体现了序列聚类与同线性约束相结合的解析能力。

![GENESPACE synteny map](../../figures/external/genespace2022_fig3_grass_riparian_synteny.jpg)

*图：GENESPACE 在八个禾本科基因组间的同线性图，并给出玉米基因模型在各基因组中缺少同线性直系同源基因的比例。引自 Lovell et al. 2022，《eLife》，图 3，[doi:10.7554/eLife.78526](https://doi.org/10.7554/eLife.78526)，CC BY 4.0，未作修改。*

完成本地从头聚类后，通常还需借助互补的公共参考目录交叉核对直系同源群。面向植物比较基因组学的 PLAZA 5.0 整合了基因家族、直系同源关系以及 GO 与 InterPro 功能注释投射；OrthoDB v12 提供附带功能描述的层级直系同源数据库；OMA browser 2024 持续维护高质量的直系同源知识库；PhylomeDB V5 收录全基因组基因树目录及基于进化树的直系同源预测，适合用来核查图聚类算法划定的分组边界；若需要在网页端跨多个基因组聚类对比并查看韦恩图、系统发育视图、共线性及家族扩张收缩结果，则可借助 OrthoVenn3。交叉核对有助于尽早发现过聚或拆分偏差。这种将同源基因按演化层级归类编目的思路，源头可追溯至尤金·库宁（Eugene Koonin）建立的直系同源基因簇（COG）体系，它为跨基因组功能注释确立了最早的分类框架。

![Eugene Koonin](../../figures/external/P_koonin_2013.jpg)

*图：尤金·库宁（Eugene Koonin），直系同源基因簇（COG）的建立者。图片：[Eugene Koonin.jpg](https://commons.wikimedia.org/wiki/File:Eugene_Koonin.jpg)，Konrad Foerstner，CC BY 3.0，来自 Wikimedia Commons。*

无论采用图聚类还是系统发育树路线，直系同源推断都依赖可靠的序列比对基础。多序列比对直接制约着基因树拓扑结构的稳健程度，也决定了远缘物种间同源信号的检出灵敏度。比对质量决定了上游信号的上限。德斯·希金斯（Des Higgins）编写的 Clustal 多序列比对程序普及了渐进比对算法，使大规模蛋白序列的演化比较得以进入常规分析流程。

![Des Higgins](../../figures/external/P_deshiggins_ismb2015.jpg)

*图：德斯·希金斯（Des Higgins），Clustal 多序列比对程序的作者。图片：[Des Higgins ISMB 2015.jpg](https://commons.wikimedia.org/wiki/File:Des_Higgins_ISMB_2015.jpg)，ismb，CC BY 2.0，来自 Wikimedia Commons。*

随着推断算法日益分化，直系同源领域逐渐形成了统一基准评测与公共知识库并重的格局。自然界基因的真实演化史通常难以直接观测，不同下游任务对精确度与召回率的侧重又各不相同，单靠局部经验很难客观评判算法优劣。社区基准由此成为衡量方法的标尺。克里斯托夫·德西莫兹（Christophe Dessimoz）长期从事直系同源推断算法与 OMA 数据库的研发，并深度参与 Quest for Orthologs 社区建设，推动了跨方法的系统化评测。

![Christophe Dessimoz](../../figures/external/P_christophedessimoz_ismbeccb2019.jpg)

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