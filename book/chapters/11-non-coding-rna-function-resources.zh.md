# 第 11 章 非编码 RNA 功能资源

植物基因组的功能注释不能止步于蛋白编码基因。DNA 转录后存在两条并行通路，一条经由 mRNA 翻译为蛋白质，另一条则直接生成具备调控或结构功能的非编码 RNA（ncRNA）。单靠蛋白表无法推导这类位点的功能。开展非编码 RNA 功能注释时，分析通常必须依托转录组数据或已知的 ncRNA 位点；至于基因结构预测与转座子库构建，则分别归属结构注释库与 TE-Lib，具体输入条件可对照[按场景列出的数据需求](../../README.zh.md#data-needs)。本章对应仓库[主页第 10 节](../../README.zh.md#section-10)的内容，除将各类资源的适用范围、组合逻辑与评测要点融入正文讲解外，也在章末完整保留涵盖原始论文、通讯实验室、权威度档位与出处评价的工具总表，相关链接均指回仓库。

![DNA to protein or ncRNA](../../figures/external/SCH_GSA_08_dna_to_protein_or_ncrna.png)

*图：DNA 转录为 mRNA 再翻译成蛋白，或转录为非编码 RNA；两条路径都产生有功能的产物。图片：[DNA to protein or ncRNA.svg](https://commons.wikimedia.org/wiki/File:DNA_to_protein_or_ncRNA.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

跨物种通用型非编码 RNA 家族数据库（如 Rfam 15）收录了跨细胞生物各大类群的保守序列家族，但在植物基因组注释中仍需配合植物专用资源使用。原因在于植物小 RNA 的生成机制、靶标配对规则以及长链非编码 RNA 的谱系特异性，都与通用结构家族模型存在明显差异。通用目录难以替代植物专用库。从实际分析流程看，本章整理的 11 项功能注释资源按职责分为三组：互补使用的 miRNA 参考库、按先后顺序衔接的小 RNA 靶标预测与验证资源，以及用于比对检索的 lncRNA 与 circRNA 目录库。

![Rfam taxonomic distribution](../../figures/external/rfam15_fig1_taxonomic_distribution.jpg)

*图：Rfam 15 序列库中细胞生物的分类分布。引自 Ontiveros-Palacios et al. 2025，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkae1023](https://doi.org/10.1093/nar/gkae1023)，CC BY 4.0，未作修改。*

识别小 RNA 位点后的首要任务是规范命名与家族归类，这一环节需要互补使用 miRBase、PmiREN 2.0 与 sRNAanno。miRBase 是长期通行的 microRNA 参考序列与命名基准，其更新版本进一步补充了 microRNA 基因注释质量以及产物细胞功能信息。针对植物类群，PmiREN 2.0 在原有基础上新增了来自 91 个植物物种的 19 363 条 miRNA 记录，使数据规模翻倍，更适合作为植物 miRNA 百科加以对照。实际为植物物种命名 miRNA 时，通常将 miRBase 与 PmiREN 2.0 配合检索，以提高家族归属的准确性。若分析对象扩展至次级小干扰 RNA，尤其是 phasiRNA 位点注释，则应选用 sRNAanno，该库在包括葡萄在内的多个植物物种中以统一标准注释了 miRNA、phasiRNA 与 hc-siRNA。三类参考库各有侧重。整理物种级注释结果时，常需将整体统计与单个位点的详细报告结合呈现，例如 iwa-miRNA 对汇总页和 ath-MIR156b 单基因报告页的组织方式，便于逐项核查注释质量与位点细节。

![iwa-miRNA report pages](../../figures/external/iwamirna2022_fig3_summary_report.jpg)

*图：iwa-miRNA 的汇总页和 ath-MIR156b 的报告页。引自 Zhang et al. 2022，《Genomics》，Proteomics & Bioinformatics，图 3，[doi:10.1016/j.gpb.2021.02.010](https://doi.org/10.1016/j.gpb.2021.02.010)，CC BY 4.0，未作修改。*

完成小 RNA 命名后，推断其生物学功能还需明确下游靶标。microRNA 经由前体加工成熟后，通过序列互补识别并调控靶 mRNA，这一作用机制构成了计算预测的依据，也是靶标分析必须按顺序推进的原因。流程的第一步是利用序列互补与评分模型预测候选靶标，可在 psRNATarget (2017 release) 与 psRobot 两项备选工具之间择一使用。psRNATarget (2017 release) 作为广泛采用的在线预测服务，通过改进评分体系在不显著增加总预测输出的前提下提高了 miRNA 与 mRNA 互作的召回率；psRobot 则在靶基因预测之外兼顾植物小 RNA 荟萃分析。仅靠序列预测仍存在假阳性风险。流程的第二步需要进入 TarDB 核验实验证据，该库汇总了跨物种保守靶标以及具备降解组与 PARE（Parallel Analysis of RNA Ends）测序支持的植物 miRNA 靶标和 miRNA 触发的 phasiRNA，可直接用于检验 psRNATarget 等工具给出的候选结果。

![microRNA biogenesis](../../figures/external/SCH_GFA_01_mirna_biogenesis.png)

*图：microRNA 的生成过程及其作用于靶 mRNA 的方式。图片：[MiRNA.svg](https://commons.wikimedia.org/wiki/File:MiRNA.svg)，Kelvinsong，CC BY 3.0，来自 Wikimedia Commons。*

与作用机制相对清晰的小 RNA 相比，长链非编码 RNA（lncRNA）和环状 RNA（circRNA）的序列保守性普遍较低，常需先依据其与蛋白编码基因的相对位置划分为基因间、内含子、正义、反义或双向等类别，再对照已有目录开展比对。针对这一需求，PLncDB V2.0、GreeNC 2.0、CANTATAdb 3.0、PlantCircRNA 与 ncPlantDB 五个数据库构成了互补检索体系。在 lncRNA 领域，PLncDB V2.0 定位为植物 lncRNA 百科数据库，GreeNC 2.0 在更新 16 个物种并新增 78 个物种后累计注释了超过 495 000 条 lncRNA，CANTATAdb 3.0 则提供了更新版本的植物 lncRNA 收录。环状 RNA 方向则可检索 PlantCircRNA。综合性的 ncPlantDB 覆盖 43 个植物物种，整合了 353 140 条 ncRNA、3799 个潜在 ncRNA 编码小肽（ncPEP）以及 4 647 071 条互作记录，涵盖细胞类型层面的互作信息。这些目录库本身不直接赋予功能注释。它们仅用于背景查询与存在性核对，具体生物学功能仍须结合表达谱或实验验证另行推断。

![Types of long non-coding RNA](../../figures/external/SCH_GSA_07_lncrna_types.jpg)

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