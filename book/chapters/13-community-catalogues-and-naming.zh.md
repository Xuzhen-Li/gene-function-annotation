# 第 13 章 社区目录与命名

完成基因结构预测与功能注释后，命名一致性成为结果复用的第一道门槛。不同文献对同一基因常给出互不兼容的别名，跨版本参考基因组的编号也会发生漂移。跨研究整合数据很容易因此受阻。本章对应仓库中的[主页第 12 节](../../README.zh.md#section-12)，围绕经整理的社区目录与命名参考源展开说明，并在文末附上包含原始论文、实验室、权威度与评价出处的完整工具表。调用这类外部目录时，分析人员须能够访问指定的社区目录，并准确记录所用版本号或访问日期，具体输入要求可对照[按场景列出的数据需求](../../README.zh.md#data-needs)逐项核验。

在葡萄命名这一场景下，常用参考源按顺序包括 The grapevine gene nomenclature system、Grapedia Grapevine Reference Gene Catalogue 与 PN40024 reference annotation (PN_T2T / v5)。操作顺序不能颠倒。分析时应先将基因 ID 映射至当前 PN_T2T 版本，再按命名规范从 Grapedia 目录提取基因符号。参考组装 PN40024 虽历经九代自交，基因组内仍保留九处与氧化还原过程和蛋白磷酸化相关的杂合位点热点。从 12X.v2 上的 VCost.v3 与早期 v4 演进至 PN_T2T（v5）后，参考基因 ID 已发生多轮变更，因此发布前须将基因名称与 ID 映射至当前版本。对于已测序物种，国际社区需要协调一致的命名规范才能充分复用既有成果，Grimplet 等（2014）构建的命名规则体系为此提供了明确的判定流程。

![Grapevine gene naming decision tree](../../figures/external/GFA_13_S01_grapevine_gene_naming_decision_tree_bmcgenomics2014_fig3.jpg)

*图：葡萄基因命名和重命名规则的决策树。引自 Grimplet et al. 2014，《BMC Genomics》，图 3，[doi:10.1186/1471-2164-15-1077](https://doi.org/10.1186/1471-2164-15-1077)，CC BY 4.0，未作修改。*

物种专属目录往往优先覆盖研究基础较充分的基因，面对大量缺乏人工审校的蛋白序列，分析流程仍需依托跨物种蛋白数据库补充命名信息。人工审校难以追上测序数据的增速。在 UniProtKB 条目页面中，功能描述、GO 注释、关键词和特征查看器整合在同一视图内，便于核对蛋白功能背景与序列特征。针对尚未审定的条目，UniProt 采用 Google 蛋白命名模型 ProtNLM (UniProt names) 提供推荐名称，并附带自动注释证据标签。读取这类名称时保留证据标签，能够把模型推断结果与人工审校条目清晰区分开来。

![UniProtKB entry page](../../figures/external/GFA_13_S02_uniprot_entry_page_nar2025_fig1.jpg)

*图：UniProtKB 条目页面，包含功能描述、GO 注释、关键词和特征查看器。引自 The UniProt Consortium 2025，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkae1010](https://doi.org/10.1093/nar/gkae1010)，CC BY 4.0，未作修改。*

在葡萄研究体系中，将命名规则落实到具体基因座的实际依托是经人工审校的基因参考目录。该资源最早以 Grape Gene Reference Catalogue 为名发表（Navarro-Payá 等，2022），目前由 Grapedia Grapevine Reference Gene Catalogue 持续维护，收录欧亚葡萄（V. vinifera）的基因 ID 与符号对照表，同时附带功能描述、支持文献及置信度。目录随参考基因组同步更新。截至 2025 年 11 月发布的 v3.1 版，该目录已对齐至 T2T v5.1 注释。如下图所示，这一目录把已发表研究、转录组数据和基因组注释衔接在同一框架内，使不同课题组产出的结果能够使用统一的基因符号进行比对。

![Grape Gene Reference Catalogue](../../figures/external/GFA_13_S02_grape_gene_reference_catalogue_context_fps2021_fig2.jpg)

*图：葡萄基因参考目录与已发表研究、转录组数据和基因组注释之间的关系。引自 Navarro-Payá et al. 2022，《Frontiers in Plant Science》，图 2，[doi:10.3389/fpls.2021.803977](https://doi.org/10.3389/fpls.2021.803977)，CC BY 4.0，未作修改。*

下表汇总了本章涉及的四项社区目录与命名思路，按角色、用途、原始论文、通讯作者实验室、权威度档位及出处评价逐项列明。选型时可按任务边界区分对待。若研究对象为葡萄，应以 PN40024 reference annotation (PN_T2T / v5) 为坐标基准，结合 The grapevine gene nomenclature system 与 Grapedia Grapevine Reference Gene Catalogue 完成符号标准化；若面对尚未人工审定的跨物种蛋白条目，则可采用 UniProt 中附带自动注释证据标签的 ProtNLM 推荐名称，并在方法部分写明所有参考目录的版本号或访问日期。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| The grapevine gene nomenclature system | 思路 | 葡萄基因命名规则建议。 | [BMC Genomics 2014](https://doi.org/10.1186/1471-2164-15-1077) | Jérôme Grimplet (Consejo Superior de Investigaciones Científicas) | 成熟 · 124 次 | 作者摘要原句：“To better exploit the results obtained by the international community, we think that a coordinated nomenclature for gene naming in species with sequenced genomes is essential.” |
| [Grapedia Grapevine Reference Gene Catalogue](https://grapedia.org/genes/) | 资源 | 经人工审校的欧亚葡萄（V. vinifera）基因 ID 与符号对照目录，附带功能描述、文献及置信度；v3.1 版（2025 年 11 月）已对齐至 T2T v5.1 注释。最早以 Grape Gene Reference Catalogue 为名发表（doi:10.3389/fpls.2021.803977）。 | 无文章 | — | 无论文 | 无摘要或仓库说明可引；见原文 |
| [ProtNLM (UniProt names)](https://www.uniprot.org/help/ProtNLM) | 思路 | UniProt 采用 Google 蛋白命名模型为未审定条目提供推荐名称，并附带自动注释证据标签。 | 无文章 | — | 无论文 | 无摘要或仓库说明可引；见原文 |
| [PN40024 reference annotation (PN_T2T / v5)](https://grapedia.org/) | 资源 | PN_T2T（v5）参考基因 ID，并含早期 v4（doi:10.1093/g3journal/jkad067）及 12X.v2 上的 VCost.v3（doi:10.1016/j.gdata.2017.09.002）；发布前须将基因名称与 ID 映射至当前版本。 | [Horticulture Research 2023](https://doi.org/10.1093/hr/uhad061) | Camille Rustenholz (Institut National de Recherche pour l'Agriculture, l'Alimentation et l'Environnement) +3 | 成熟 · 294 次 | 作者摘要原句：“Even though PN40024 derives from nine generations of selfing, we still found nine genomic hotspots of heterozygous sites associated with biological processes, such as the oxidation-reduction process and protein phosphorylation.” |