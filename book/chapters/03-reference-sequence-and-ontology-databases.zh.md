# 第 3 章 参考序列与本体数据库

蛋白功能注释离不开外部参考资源。序列搜索与基因命名步骤所需的参考序列及本体数据库，直接决定了下游注释的精度与可重复性。启动流程前，研究人员必须准备好 UniProt、GO、eggNOG 以及 InterPro 成员库等数据库文件本体，同时锁定对应的版本号。这些信息无法仅凭待测蛋白序列推算出来，具体配置可对照[按场景列出的数据需求](../../README.zh.md#data-needs)。全章内容对应仓库[主页第 2 节](../../README.zh.md#section-2)，正文按功能分组说明各类互补资源的分工与评测要点，文末列出包含原始论文、实验室、权威度和评价的完整工具表，文中相对链接均指回仓库。

第一类资源是彼此互补的序列检索库，涵盖 UniProt 2025、UniRef、TAIR、Ensembl Plants 与 Carbon Annotation Database (CADB)。选库时须权衡精度与覆盖度。在 F1 阶段，流程通常使用 DIAMOND 将待测序列比对至 Swiss-Prot，以获取高可信度的同源线索；若需更广的覆盖范围，则转向按序列相似性聚类的 UniRef（UniRef100/90/50），该库通过增加序列长度重叠阈值提升了非冗余度与簇内同质性。人工审校的基因名称主要取自 TAIR 与 Swiss-Prot，前者维护着人工审定的拟南芥基因功能与命名体系，是植物基因命名的常用参照。Swiss-Prot 与 TrEMBL 均归属 UniProt 体系，UniProt 2025 正持续调整生产流程，将 UniProtKB 中的序列限定于高质量、非冗余的参考蛋白组；撰写 METHODS 部分时，建议直接引用最新的《Nucleic Acids Research》年度更新论文。对于植物谱系比较与广谱真核检索，Ensembl Plants 提供植物基因组、基因树与投射注释，Carbon Annotation Database (CADB) 则收录了 Carbon-A 预测的约 48k 个 GenBank 真核组装的蛋白编码位点与蛋白序列，可供跨物种同源搜索时补充调用。

第二类资源由相互补充的特征与家族数据库构成，包括 Pfam (2025)、InterPro 2025 与 eggNOG 6。全长比对常会遗漏远缘同源物。在保守结构域扫描中，Pfam 与 InterPro 共同支撑 InterProScan 的运行。Pfam (2025) 是常用的蛋白家族 HMM 库，现已并入 InterPro 体系，其 2025 年论文介绍了 AI 辅助的蛋白家族构建方法。作为综合特征数据库，InterPro 2025（101.0 版）汇总了各成员库的特征模型，并新增 AI 辅助整理的 Pfam 家族与基于三维结构的视图。下方两幅图分别展示了 InterPro 对 UniProtKB 序列与残基覆盖度的长期增长趋势，以及 AI 自动生成并经人工审核后的 InterPro 条目形态。

![InterPro coverage of UniProtKB](../../figures/external/interpro2025_fig1_uniprotkb_coverage.jpg)

*图：InterPro 对 UniProtKB 序列的覆盖随时间的变化，以及氨基酸残基按覆盖类型的构成。引自 Blum et al. 2025，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)，CC BY 4.0，未作修改。*

![InterPro AI-generated entry](../../figures/external/interpro2025_fig2_ai_entry_example.jpg)

*图：由 AI 注释自动生成、后经人工审核的 InterPro 条目页面。引自 Blum et al. 2025，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)，CC BY 4.0，未作修改。*

在特征与家族体系中，eggNOG 6 负责直系同源分组与功能迁移，直接支撑 eggNOG-mapper 的运行。该库按分类层级组织直系同源组。版本 6.0 将覆盖范围扩大至 12 535 个参考物种，同时扩充了功能注释内容并新增了多项分析功能。借助层级化的直系同源关系，注释流程能够更细致地区分直系同源与旁系同源，减少跨支系误注释。下图给出了 eggNOG v6 与 v7 中功能同源组的 F-score 分布，可用于评估版本演进中的功能同源组准确性。

![eggNOG functional group F-scores](../../figures/external/eggnogv7_fig2_functional_og_fscores.jpg)

*图：eggNOG v6 与 v7 中功能同源组的 F-score 分布。引自 Hernández-Plaza et al. 2026，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkaf1249](https://doi.org/10.1093/nar/gkaf1249)，CC BY 4.0，未作修改。*

第三类互补资源由本体、反应与网络数据库组成，包含 Gene Ontology knowledgebase (2026)、Rhea 与 STRING (2025)。功能解释还需要本体与网络背景。Gene Ontology knowledgebase (2026) 会定期更新和改进，其 2026 年《Nucleic Acids Research》发布论文还附有一篇更正声明（doi 10.1093/nar/gkag678），因此在流程部署与富集分析中必须锁定 GO 版本，避免词条变更造成统计口径偏移。涉及精确生化反应时，应采用经专家审校的 Rhea 数据库，它服务于 UniProt 的酶功能注释，负责将 EC 编号关联至具体化学反应。若分析需要互作网络背景，则可调用覆盖数千个基因组（含葡萄属）的 STRING (2025)，该库支持基于网络的功能推断与富集分析，新版还改进了聚类网络注释并提供可下载的网络嵌入，便于后续开展机器学习建模与跨物种蛋白信息迁移。

公共参考库需要长期稳定的团队维护。从序列检索框架到蛋白家族模型与互作网络平台，本章收录的标准数据库大多依托国际研究机构持续更新。以下三位学者分别在各自方向上推动了这类公共资源的建设：亚历克斯·贝特曼（Alex Bateman）在 EMBL-EBI 负责 Pfam 和 Rfam，戴维·利普曼（David Lipman）是 BLAST 的作者之一并曾任 NCBI 主任，皮尔·博克（Peer Bork）则是 eggNOG 和 STRING 的主要开发者。

![Alex Bateman](../../figures/external/P_alexbateman_ismb2013.jpg)

*图：亚历克斯·贝特曼（Alex Bateman），EMBL-EBI 的 Pfam 和 Rfam 负责人。图片：[Alex Bateman ISMBECCB 2013.jpg](https://commons.wikimedia.org/wiki/File:Alex_Bateman_ISMBECCB_2013.jpg)，ismb，CC BY 2.0，来自 Wikimedia Commons。*

![David Lipman](../../figures/external/P_lipman_2013.jpg)

*图：戴维·利普曼（David Lipman），BLAST 的作者之一，曾任 NCBI 主任。图片：[Paul Ginsparg and David Lipman (cropped).jpg](https://commons.wikimedia.org/wiki/File:Paul_Ginsparg_and_David_Lipman_(cropped).jpg)，Brian Glanz / Open Science Federation，CC BY 2.0，来自 Wikimedia Commons。*

![Peer Bork](../../figures/external/P_peerbork_commons_2013.jpg)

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