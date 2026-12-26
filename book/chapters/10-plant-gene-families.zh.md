# 第 10 章 植物基因家族

通用同源比对流程虽能覆盖多数保守蛋白的功能注释，但难以精确解析高度扩增且结构域组合严苛的植物特有基因家族。本章对应仓库[主页第 9 节](../../README.zh.md#section-9)的植物特定基因家族分类体系，围绕抗病受体分析框架 F8（NLR）与转录调控分析框架 F9（TF 与激酶）展开方法梳理，并汇集相关工具的原始文献、研发机构、权威度与评价要点。两套框架的输入前提各不相同。在框架 F8 中，NLR 分类需以 InterProScan 的结构域注释结果作为输入，并可附上可选的 HRP 窗口列表；若课题不涉及抗病或 NLR 分析，直接跳过 F8 即可。框架 F9 针对转录因子与蛋白激酶的分类则要求采用 iTAK，或选用附带书面说明的同等级替代工具，各分析场景的具体输入清单可查阅[按场景列出的数据需求](../../README.zh.md#data-needs)。

转录因子与蛋白激酶的注释涵盖家族归类与顺式调控解析两个互补环节。在全蛋白组尺度上，家族识别与分类主要选用 iTAK 或 TAPscan v4，前者同时覆盖植物转录因子与蛋白激酶体系，后者依据家族规则检测转录相关蛋白，并配套链型植物（streptophyte）范围的物种数据库。成员归属确定后，结合基序与调控网络分析依托 PlantTFDB / PlantRegMap、PlantPAN (latest) 与 JASPAR 2026。PlantTFDB / PlantRegMap 收录植物转录因子家族、结合基序及调控网络，PlantPAN (latest) 面向启动子区结合位点检索与实验条件聚类，JASPAR 2026 则提供开放且经审校的结合谱，可用于核查 PlantTFDB 与 PlantPAN 预测结果背后的基序依据。植物转录因子家族的规模差异悬殊。这种长尾分布直接影响分类模型的数据集构建与序列 k-mer 编码，而 JASPAR CORE 跨类群结合谱自 2004 年至 2026 年的持续积累，也使启动子基序扫描的覆盖范围不断扩大。

![Plant transcription factor family distribution](../../figures/external/GFA_10_S05_megaplanttf2026_fig1_tf_family_distribution.jpg)

*图：PlantTFDB v4.0 中植物转录因子家族的分布（线性尺度和对数尺度），以及用于转录因子家族分类的二分类数据集构建和蛋白序列 k-mer 频率编码。引自 Akotenou et al. 2026，《Bioinformatics》，图 1，[doi:10.1093/bioinformatics/btaf678](https://doi.org/10.1093/bioinformatics/btaf678)，CC BY 4.0，未作修改。*

![JASPAR CORE growth](../../figures/external/jaspar2026_fig1_core_growth.jpg)

*图：JASPAR CORE 转录因子结合谱从 2004 年到 2026 年版本的增长，按类群分色。引自 Ovek Baydar et al. 2026，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkaf1209](https://doi.org/10.1093/nar/gkaf1209)，CC BY 4.0，未作修改。*

![Plant transcription factor architecture and TF versus TR distinction](../../figures/external/GFA_10_S04_plant_tf_architecture_tf_vs_tr.png)

*图：植物转录因子（TF）典型模块化结构、作用机制及与转录调控因子（TR）的区分。TF 通过序列特异性 DNA 结合域（DBD）结合启动子顺式作用元件并招募转录机器；不含 DBD 的 TR 通过蛋白互作或染色质重塑发挥调控作用，注释时需结合多结构域规则避免混淆。示意图，为本仓库绘制。*

植物核苷酸结合富亮氨酸重复序列受体（NLR）介导胞内免疫识别，按 LRR、NB-ARC、CC 与 TIR 等结构域的组合可划分为多个亚组。蛋白组层面的识别工具互为替代。在 NLRtracker + RefPlantNLR、Resistify、NLRexpress 与 RGAugury 之中，框架 F8 建议将 NLRtracker 与 Resistify 对比使用：NLRtracker 依托经实验验证的参考集 RefPlantNLR，读取 InterProScan 输出的结构域结果并提取分类；Resistify 则直接从蛋白序列出发，借助 NLRexpress 基于机器学习预测的 CC、TIR、NB-ARC 与 LRR 基序完成快速分型，二者对照可减少边界序列的误判。若课题涉及 NBS、RLK 与 RLP 等广义抗病基因类似物，可选用 RGAugury；在运行 NLR-Annotator 或 NLRtracker 之前，也可先用基于 MEME 基序的 NLR-Parser 做快速初筛。抗病基因注释的参考数据库以 PRGdb 4.0 为主，该库配套提供自动预测流程 DRAGO3。

仅靠蛋白组注释容易低估真实拷贝数。由于植物 NLR 基因常在染色体上呈串联簇排列，序列同源性高且结构多变，常规基因注释往往会漏掉其中不少成员。基因组序列上的位点定位由此与蛋白侧识别形成互补，具体流程在 NLR-Annotator 与 NLRSeek 中二选一即可。单独使用 NLR-Annotator 时，程序不依赖已有基因模型或转录本支持，直接在基因组上定位结构层的 NLR 位点；NLRSeek 则在整合 NLR-Annotator 的基础上衔接定点重注释与 NLRtracker，能够找回蛋白组中遗漏的 NLR 并直接完成归类。

![Plant NLR domain structures](../../figures/external/GFA_10_S03_nlr_subgroups_domain_structures_plants2023_fig1.jpg)

*图：植物 NLR 按结构域组成划分的亚组，显示 LRR、NB-ARC、CC 和 TIR 结构域。引自 Hao et al. 2023，《Plants》，图 1，[doi:10.3390/plants12152794](https://doi.org/10.3390/plants12152794)，CC BY 4.0，未作修改。*

除转录调控因子与抗病受体外，碳水化合物活性酶、蛋白酶及膜转运蛋白也分别有对应的专有分类体系，所用工具按功能彼此互补。碳水化合物活性酶（CAZyme）以 CAZy 作为家族分类标准，实际注释主要借助 dbCAN3 分配 CAZy 家族并基于亚家族 HMM 数据库推断底物；若希望脱离 HMM 框架做独立参照，可选用基于保守肽段模式的 CUPP。肽酶与蛋白酶抑制剂家族的整理依托 MEROPS 及其经审校的底物信息，适合生成规范的蛋白酶家族列表。膜转运蛋白的归类以 TCDB (2021) 为主，用于为膜转运蛋白（如浆果中的糖和离子转运蛋白）分配 TC 家族；面向已测序基因组的自动化转运蛋白注释可辅以带 TransAAP 流程的 TransportDB 2.0，查看拟南芥膜蛋白的共识拓扑与亚细胞定位预测则可参考 ARAMEMNON。次生代谢酶基因常在染色体上成簇分布。在分析这类生物合成基因簇时，可结合 plantiSMASH 等工具联合展示基因簇概览、共表达热图与 hive plot，将单家族酶的分类延伸至完整代谢通路。

![plantiSMASH outputs](../../figures/external/plantismash2017_fig2_outputs.jpg)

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