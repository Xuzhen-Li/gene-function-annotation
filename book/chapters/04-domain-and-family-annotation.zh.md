# 第 4 章 结构域与家族注释

蛋白质常以结构域为基本模块。即便全长序列在漫长演化中发生显著分歧或重组，承担催化与结合功能的结构域往往仍保留可辨识的保守特征。在框架 F1 的结构域步骤中，蛋白结构域与家族注释以 InterProScan 及配套数据为执行主体，借此将局部序列特征转化为标准化的家族归属与功能条目。本章对应仓库[主页第 3 节](../../README.zh.md#section-3)，系统展开该节的方法原理、工具分工与评测要点，文末附有包含原始论文、实验室、权威度与评价出处的完整工具表。以人类 PIK3CA 蛋白为例，InterPro 将多个成员库的注释结果叠加在同一条序列坐标上，使各功能区的边界与重叠关系一目了然。

![InterPro PIK3CA domains](../../docs/figures/catalog/04_interpro_pik3ca_domains.jpg)

*InterPro 对 PIK3CA 蛋白的结构域注释展示（图 4）。 Blum、Andreeva、Florentino 等 2025，《Nucleic Acids Research》图 4，doi:10.1093/nar/gkae1082，PMC11701551，CC BY。*

在本地部署结构域注释步骤前，须准备好正常可用的 InterProScan 程序及配套数据库，不同流程下的存储与数据前置条件见[按场景列出的数据需求](../../README.zh.md#data-needs)。全蛋白组逐条扫描数万个模型相当耗时。正因如此，该步骤虽属默认框架 F1，但 F-L1 并不要求当天跑完 IPS。版本迭代同样关系到流程稳定性：InterProScan 6 于 2025 至 2026 年基于 Nextflow 发布，文献引用仍沿用 InterProScan 5，而本仓库 F1 脚本针对 v5 编写，切换至 v6 前需要先测试输出列。Blum 等（2025）在人类蛋白组上的运行耗时评测，直观呈现了这一步在全蛋白组尺度下的时间成本。

![InterProScan human runtime](../../docs/figures/catalog/05_interproscan_human_runtime.jpg)

*InterProScan 在人类蛋白组上的运行耗时表现（图 6）。 Blum、Andreeva、Florentino 等 2025，《Nucleic Acids Research》图 6，doi:10.1093/nar/gkae1082，PMC11701551，CC BY。*

位点保守性在蛋白家族内极不均匀。常规双序列比对在整条序列上使用统一的替换矩阵与空位罚分，往往会在远源同源检索中丢失信号。profile 隐马尔可夫模型（profile HMM）将结构域抽象为匹配、插入和删除三种状态的概率网络，逐位点刻画氨基酸出现频率与空位代价。在催化中心等高度保守的位置，模型施加严格的插入与删除惩罚；在长度可变的表面环区，空位转移概率则明显放宽。依靠这种位置特异的概率结构，结构域检索得以跨越低序列一致性的障碍。

![Profile hidden Markov model](../../figures/external/SCH_GFA_04_profile_hmm.png)

*图：profile 隐马尔可夫模型的状态：匹配、插入和删除。图片：[Profile Hidden Markov Model.png](https://commons.wikimedia.org/wiki/File:Profile_Hidden_Markov_Model.png)，Accelrys，CC BY 4.0，来自 Wikimedia Commons。*

profile 隐马尔可夫模型的参数取自手工校对的多序列比对。研究者收集同一家族的典型同源序列并对齐保守残基，据此统计每个位置上的氨基酸频次以及插入、删除的分布规律。哺乳动物组蛋白的多序列比对清楚呈现了这种位点分化：承担核小体组装与表观修饰功能的位点在物种间高度一致，而相邻非保守区域则允许替换发生。种子比对质量直接决定模型边界。这也解释了不同数据库面对同一蛋白时，为何会给出略有差异的结构域坐标。

![Multiple sequence alignment](../../figures/external/SCH_GFA_03_multiple_sequence_alignment_histone.png)

*图：哺乳动物组蛋白的多序列比对，标出了保守残基。图片：[Histone Alignment.png](https://commons.wikimedia.org/wiki/File:Histone_Alignment.png)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

单一特征库难以覆盖全部结构域边界。在 HMM 特征这一互补分组中，InterProScan 6、SMART (2021 update) 与 CDD / CD-Search (2023) 承担着彼此补充的角色。流程 F1 默认调用 InterProScan，一次扫描即可汇总 Pfam、PANTHER、SMART、CDD 与 Gene3D 等多个 InterPro 成员库，并通过 InterPro2GO 完成向基因本体条目的映射。当研究聚焦于信号转导通路、胞外模块或精细结构域排布时，单独核对 SMART (2021 update) 的信号域与胞外结构域注释，或借助 CDD / CD-Search (2023) 查询 NCBI 保守结构域模型及 SPARCLE 结构域架构，往往能补足默认汇总视图的细节。成员库在种子比对和边界截断规则上的差异会直接影响变异解读：在人类 PIK3CA 蛋白上，N345K 变异落在 Pfam 定义的 C2 结构域之外，却位于代表性的 CDD C2 结构域之内。跨库对照可有效避免边界漏判。

![Variant on domain tracks](../../figures/external/interpro2025_fig5_variant_domain_tracks.jpg)

*图：人类 PIK3CA 结构域轨道上的 N345K 变异：它在 Pfam C2 结构域之外，但在代表性的 CDD C2 结构域之内。引自 Blum et al. 2025，《Nucleic Acids Research》，图 5，[doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)，CC BY 4.0，未作修改。*

结构域组成相同，功能却可能分化。经历基因复制后，大型超家族内的旁系同源蛋白常保留一致的结构域架构，底物特异性或生理角色却已发生改变。面对这类场景，家族树定位分组按顺序组合了 PANTHER 与 TreeGrafter。PANTHER 维护着附带进化树推断 GO 注释的系统发育蛋白家族与亚家族数据库，InterProScan 也会在扫描结果中直接报告 PANTHER 命中。作为备选精修步骤，TreeGrafter 将查询蛋白嫁接至 PANTHER 家族进化树，并从最近的已注释祖先节点转移 GO 条目，由此实现基于系统发育关系的精细 GO 注释，其亚家族归属精度优于单纯的亚家族 HMM 打分。

即便综合多套 HMM 特征库与进化树定位，快速演化的谱系或低同源性蛋白仍会出现无显著命中的空白。深度学习能够补足这类盲区。相关模型跳过显式多序列比对，直接从原始氨基酸序列中提取隐含的家族与功能特征。在 InterPro 体系内，基于深度学习的 Pfam-N 提升了传统 Pfam 在多个物种和模式生物中的注释覆盖度。作为独立备选工具，ProteInfer 同样采用深度卷积神经网络，直接从未比对的氨基酸序列预测 Pfam 家族、酶学委员会编号（EC）与 GO 标签，适合在主流程结束后快速核查无 HMM 命中的蛋白。

![Pfam and Pfam-N coverage](../../figures/external/interpro2025_fig7_pfam_pfamn_coverage.jpg)

*图：Pfam 与 Pfam-N 在多个物种和模式生物中的注释覆盖度。引自 Blum et al. 2025，《Nucleic Acids Research》，图 7，[doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)，CC BY 4.0，未作修改。*

蛋白结构域资源的演进贯穿三条脉络。在序列模型层面，EMBL-EBI 的亚历克斯·贝特曼（Alex Bateman）长期主持 Pfam 与 Rfam，确立了以 profile HMM 描述保守家族的行业框架。在三维折叠层面，珍妮特·桑顿（Janet Thornton）推动了蛋白质结构分析与 CATH 分类体系的发展，使序列结构域能够与空间拓扑分类相互印证。在信号模块与互作网络层面，皮尔·博克（Peer Bork）既领衔 SMART 资源维护，也是 eggNOG 与 STRING 的主要开发者，将局部结构域注释延伸至直系同源群与蛋白互作网络。

![Alex Bateman](../../figures/external/P_alexbateman_ismb2013.jpg)

*图：亚历克斯·贝特曼（Alex Bateman），EMBL-EBI 的 Pfam 和 Rfam 负责人。图片：[Alex Bateman ISMBECCB 2013.jpg](https://commons.wikimedia.org/wiki/File:Alex_Bateman_ISMBECCB_2013.jpg)，ismb，CC BY 2.0，来自 Wikimedia Commons。*

![Janet Thornton](../../figures/external/P_janetthornton_plos.jpg)

*图：珍妮特·桑顿（Janet Thornton），蛋白质结构、CATH 分类和生物信息学资源的研究者。图片：[Plos thornton.jpg](https://commons.wikimedia.org/wiki/File:Plos_thornton.jpg)，PLoS，CC BY 3.0，来自 Wikimedia Commons。*

![Peer Bork](../../figures/external/P_peerbork_commons_2013.jpg)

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