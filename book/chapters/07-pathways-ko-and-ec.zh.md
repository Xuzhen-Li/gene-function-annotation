# 第 7 章 通路、KO 与 EC

单基因注释难以直接反映代谢网络全貌。本章讨论代谢通路、KO（KEGG Orthology）与 EC 编号注释，对应仓库[主页第 6 节](../../README.zh.md#section-6)的说明与评测要点，重点覆盖 F1+ Kofam、框架 F6 MapMan 及相关附加项。文中链接均指回仓库，文末完整工具表汇总了各工具的原始论文、实验室、权威度与评价出处。

![Hierarchical mapping from orthologous genes to KO, EC and metabolic reaction](../../figures/external/GFA_07_S03_ortholog_ko_ec_reaction_mapping.png)

*图：跨物种直系同源基因、KEGG 直系同源编号（KO）、酶学委员会（EC）四级编号与代谢通路反应节点之间的层级映射示意。不同物种的乙醇脱氢酶基因归入同一 KO（K00001），对应四级 EC 编号（EC 1.1.1.1）并锚定到具体生化反应步骤。示意图，为本仓库绘制。*

启动注释前需先备齐参考数据。运行 Kofam / KO 注释时，需要预先准备 HMM 模型库及对应的打分阈值。部署 MapMan（F6）则依赖 Mercator4 结果，网页版与本地版的取舍见 `docs/MERCATOR_WHEN.md`。KEGG 的再分发规定目前标为 `[待确认]`，此处不作预设。各分析场景对应的完整输入清单见[按场景列出的数据需求](../../README.zh.md#data-needs)。

面向 KO 分配的工具属于可替代方案，主要差别在于检索策略与运行环境。KofamKOALA / KofamScan 采用自适应阈值 profile HMM 分配 KO 编号，兼顾速度与精度；其中 KofamScan 支持本地运行，可作为 F1+ 阶段的可选步骤接入常规流程。BlastKOALA / GhostKOALA 与 KAAS 则属于网页端替代方案，前者基于序列相似性分配 KO 编号，后者通过双向最佳命中策略分配 KO 编号并重建通路图。不同工具在产出与耗时上各有取舍。

![DeepKOALA comparison](../../figures/external/deepkoala2026_fig4_performance_efficiency.webp)

*图：DeepKOALA 与 KofamScan、GhostKOALA、BlastKOALA 在注释数量和运行时间上的比较。引自 Yu et al. 2026，《Briefings in Bioinformatics》，图 4，[doi:10.1093/bib/bbag445](https://doi.org/10.1093/bib/bbag445)，CC BY 4.0，未作修改。*

通用 KO 体系难以涵盖植物特有代谢。植物通路框架与酶参考资源之间呈互补关系，通常需结合使用。针对植物功能分类，框架 F6 采用 MapMan4 / Mercator4 体系，由 Mercator4 为基因分配植物专用 BIN 编号。若需对照人工审定的植物参考网络，Plant Reactome (2024) 以水稻（*Oryza sativa*）为基准，并基于基因直系同源关系将通路投射至其余 129 个物种，涵盖单细胞光合自养生物、非维管植物与高等植物。当项目需要自建葡萄通路数据库时，可沿用 Plant Metabolic Network / E2P2 与 Pathway Tools 的串联方案，先通过 E2P2 预测酶功能，再由 Pathway Tools 构建物种专属的通路/基因组数据库，PlantCyc 本身即按此流程建成。

![Plant MapMan and Mercator4 bin hierarchy versus KO and EC catalogs](../../figures/external/GFA_07_S05_mapman_mercator4_bins_vs_ko_ec.png)

*图：植物专属 MapMan / Mercator4 功能 bin 树状分类体系与通用 KO / EC 体系的对照。MapMan 为光合作用、植物激素信号和细胞壁组装等植物生理模块提供细粒度层级划分，实际分析中常与跨界通用的 KO / EC 体系互补使用。示意图，为本仓库绘制。*

在植物专用体系之外，跨物种参考数据库为通路映射与酶学核验提供底层依据。KEGG (2025 NAR) 是当前执行 KO 与代谢通路映射时的标准引用文献，其体系由金久实建立并持续维护。MetaCyc 汇总了跨物种的人工审定代谢通路与酶信息，便于在不同类群之间比对反应路径。BRENDA 则聚焦酶功能与 EC 编号的综合整理，核对预测所得的 EC 结果时通常以 BRENDA 为酶参考。三类数据库侧重不同，互为补充。

![Minoru Kanehisa](../../figures/external/P_minorukanehisa_pcbi2013.jpg)

*图：金久实（Minoru Kanehisa），KEGG 数据库的建立者。图片来源：Minoru Kanehisa。引自 Fogg 与 Kovats 2013，《PLoS Computational Biology》，Image 3，[doi:10.1371/journal.pcbi.1003199](https://doi.org/10.1371/journal.pcbi.1003199)，CC BY 4.0。*

部分酶蛋白无法获得 KO 编号。针对这类序列，独立 EC 预测工具提供了可替代的注释方案，涵盖 DeepEC、DeepECtransformer、CLEAN、EZpred 与 ProteEC-CLA。实际分析中，没有 KO 的酶先用 CLEAN 预测，所得结果再对照 BRENDA 核对；该方法基于对比学习分配 EC 编号，在准确性、可靠性与灵敏度上均优于常规 BLASTp。DeepEC 与 DeepECtransformer 同样面向蛋白质序列的高通量 EC 预测，分别依托深度学习框架与 Transformer 神经网络架构。新近发布的工具着力改善低同源蛋白的预测效果。发表于 *Advanced Science* 2026 的 EZpred 利用无标签同源序列，在测试酶与训练集蛋白序列一致性低于 30% 时，其 F1 值较现有主流 EC 预测模型至少提高 34%。ProteEC-CLA 则在 ESM2 基础上结合对比学习与代理注意力机制（agent attention），用于增强序列特征提取并提高无标签数据利用率。

拿到 KO 集合后，还需评估通路完整度。完整度评估与基因簇检测工具之间呈互补关系，涵盖 KEGG Mapper、kegg-pathways-completeness 与 plantiSMASH 2.0。KEGG Mapper 将 KO 列表映射至 KEGG 代谢通路、BRITE 层级与功能模块，kegg-pathways-completeness 则依据 KO 的有无定量估算各 KEGG 功能模块的完整度。植物生物合成基因簇（BGC）识别由 plantiSMASH 2.0 承担。该工具支持部分酶家族底物预测与启动子 TF 结合位点分析，内置覆盖 430 个基因组约 30k 个 BGC 的数据库，其典型分析输出包括基因簇概览、共表达热图和 hive plot。

![plantiSMASH outputs](../../figures/external/plantismash2017_fig2_outputs.jpg)

*图：plantiSMASH 对植物生物合成基因簇的输出，包括基因簇概览、共表达热图和 hive plot。引自 Kautsar et al. 2017，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkx305](https://doi.org/10.1093/nar/gkx305)，CC BY 4.0，未作修改。*

下表汇总了本章全部工具与参考资源。表中依次列出各条目的角色定位、适用场景、原始论文、通讯作者实验室、权威度档位与被引次数，以及摘自原论文摘要或仓库简介的评价出处，便于按实际数据条件选型。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [MapMan4 / Mercator4](https://www.plabipd.de/mercator_main.html) | 备选 | 由 Mercator4 分配的植物专用功能分类体系（MapMan4）。 | [Molecular Plant 2019](https://doi.org/10.1016/j.molp.2019.01.003) | Marie Bolger (Forschungszentrum Jülich) | 标准 · 585 次 | 论文摘要：“Here we present a redesigned and significantly enhanced MapMan4 framework, together with a revised version of the associated online Mercator annotation tool.” |
| [KofamKOALA / KofamScan](https://www.genome.jp/tools/kofamkoala/) | 备选 | 利用自适应阈值 profile HMM 分配 KEGG Orthology（KO）的工具。 | [Bioinformatics 2019](https://doi.org/10.1093/bioinformatics/btz859) | Hiroyuki Ogata (Kyoto University) | 标准 · 2358 次 | 作者摘要原句：“KofamKOALA is faster than existing KO assignment tools with its accuracy being comparable to the best performing tools.” |
| [BlastKOALA / GhostKOALA](https://www.kegg.jp/blastkoala/) | 备选 | 基于序列相似性分配 KO 编号的 KEGG 在线服务。 | [Journal of Molecular Biology 2015](https://doi.org/10.1016/j.jmb.2015.11.006) | Minoru I. Kanehisa (Kyoto University) | 标准 · 4552 次 | 无摘要或仓库说明可引；见原文 |
| [KEGG Mapper](https://www.kegg.jp/kegg/mapper/) | 备选 | 将 KO 列表映射至 KEGG 代谢通路、BRITE 层级与功能模块的工具。 | [Protein Science 2019](https://doi.org/10.1002/pro.3711) | Minoru I. Kanehisa (Kyoto University Institute for Chemical Research) | 标准 · 1339 次 | 论文摘要：“Here we report a new version of KEGG Mapper, a suite of KEGG mapping tools available at the KEGG website (https://www.kegg.jp/ or https://www.genome.jp/kegg/), together with the KOALA family tools for automatic assignment of KO (KEGG Orthology) identifiers …” |
| [kegg-pathways-completeness](https://github.com/EBI-Metagenomics/kegg-pathways-completeness-tool) | 备选 | 根据 KO 列表计算 KEGG 功能模块完整度的工具。 | 无文章 | — | 无论文 | 仓库简介：“This tool estimates the completeness of KEGG pathway modules from the presence or absence of KEGG orthologues (KOs)”；GitHub 最后提交 2026-10 |
| [MetaCyc](https://metacyc.org/) | 资源 | 跨物种的人工审定代谢通路与酶数据库。 | [Nucleic Acids Research 2019](https://doi.org/10.1093/nar/gkz862) | Ron Caspi (SRI International) +1 | 标准 · 1617 次 | 无摘要或仓库说明可引；见原文 |
| [BRENDA](https://www.brenda-enzymes.org/) | 资源 | 综合性的酶功能与 EC 编号数据库。 | [Nucleic Acids Research 2020](https://doi.org/10.1093/nar/gkaa1025) | Dietmar Schomburg (Technische Universität Braunschweig) | 标准 · 899 次 | 无摘要或仓库说明可引；见原文 |
| DeepEC | 备选 | 基于深度学习预测 EC 编号的工具。 | [Proceedings of the National Academy of Sciences 2019](https://doi.org/10.1073/pnas.1821905116) | Sang Yup Lee (Korea Advanced Institute of Science and Technology) | 成熟 · 346 次 | 作者摘要原句：“Here, we report DeepEC, a deep learning-based computational framework that predicts EC numbers for protein sequences with high precision and in a high-throughput manner.” |
| [KEGG (2025 NAR)](https://www.kegg.jp) | 资源 | 用于 KO 与代谢通路映射的当前 KEGG 引用文献（2025 NAR）。 | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae909) | Minoru I. Kanehisa (Kyoto University) | 标准 · 3418 次 | 无摘要或仓库说明可引；见原文 |
| [Plant Reactome (2024)](https://plantreactome.gramene.org) | 资源 | 人工审定的植物代谢通路数据库（以水稻为参考并投射至其他植物）。 | [Nucleic Acids Research 2023](https://doi.org/10.1093/nar/gkad1052) | Pankaj Jaiswal (Oregon State University) +1 | 较新 · 16 次 | 作者摘要原句：“It provides curated reference pathways from rice (Oryza sativa) and gene-orthology-based pathway projections to 129 additional species, spanning single-cell photoautotrophs, non-vascular plants, and higher plants, thus encompassing a wide-ranging taxonomic …” |
| [Plant Metabolic Network / E2P2](https://plantcyc.org) | 备选 | 利用 E2P2 酶预测工具构建的 PlantCyc 及各物种代谢通路数据库。 | 无文章 | — | 无论文 | 无摘要或仓库说明可引；见原文 |
| [CLEAN](https://github.com/tttianhao/CLEAN) | 备选 | 基于对比学习预测 EC 编号的工具。 | [Science 2023](https://doi.org/10.1126/science.adf2465) | Tianhao Yu (University of Illinois Urbana-Champaign) +2 | 标准 · 566 次 | 作者摘要原句：“We present a machine learning algorithm named CLEAN (contrastive learning-enabled enzyme annotation) to assign EC numbers to enzymes with better accuracy, reliability, and sensitivity compared with the state-of-the-art tool BLASTp.”；GitHub 最后提交 2025-04 |
| EZpred | 备选 | 利用无标签同源序列预测 EC 编号的工具（发表于 Advanced Science 2026）。 | [Advanced Science 2026](https://doi.org/10.1002/advs.78703) | Quancheng Liu (University of Michigan) +1 | 较新 · 1 次 | 作者摘要原句：“For test enzymes with < 30% sequence identity to any training proteins, the F1‐score of EZpred EC number prediction is at least 34% higher than state‐of‐the‐art EC number prediction models.” |
| ProteEC-CLA | 备选 | 在 ESM2 基础上结合对比学习与代理注意力机制（agent attention）预测 EC 编号的工具。 | [Proteins Structure Function and Bioinformatics 2025](https://doi.org/10.1002/prot.26822) | Yue Zhao (Beijing Forestry University) | 较新 · 3 次 | 作者摘要原句：“ProteEC-CLA utilizes contrastive learning to construct positive and negative sample pairs, which not only enhances sequence feature extraction but also improves the utilization of unlabeled data.” |
| [plantiSMASH 2.0](https://github.com/plantismash/plantismash) | 备选 | 植物生物合成基因簇（BGC）检测工具，支持部分酶家族底物预测与启动子 TF 结合位点分析；内置覆盖 430 个基因组约 30k 个 BGC 的数据库。 | [Journal of Molecular Biology 2026](https://doi.org/10.1016/j.jmb.2026.169798) | Elena Del Pup (Wageningen University & Research) +3 | 较新 · 21 次 | 作者摘要原句：“Together, these improvements make plantiSMASH 2.0 a powerful and comprehensive platform for the detection and characterization of plant biosynthetic pathways, supporting and accelerating research in plant specialized metabolism and plant natural product …”；GitHub 最后提交 2026-02 |
| [KAAS](https://www.genome.jp/kegg/kaas/) | 备选 | KEGG 在线注释服务，通过双向最佳命中分配 KO 编号并重建通路图。 | [Nucleic Acids Research 2007](https://doi.org/10.1093/nar/gkm321) | Minoru I. Kanehisa (Kyoto University Institute for Chemical Research) | 标准 · 4594 次 | 论文摘要：“Here, we have developed a web-based server called KAAS (KEGG Automatic Annotation Server: http://www.genome.jp/kegg/kaas/) i.e. an implementation of a rapid method to automatically assign K numbers to genes in the genome, enabling reconstruction of KEGG …” |
| [Pathway Tools](https://bioinformatics.ai.sri.com/ptools/) | 备选 | 构建物种专属的通路/基因组数据库；在 PMN 流程中，先由 E2P2 预测酶，再用 Pathway Tools 建库（PlantCyc 即如此构建）。 | [Briefings in Bioinformatics 2019](https://doi.org/10.1093/bib/bbz104) | Peter E Midford (SRI International) | 成熟 · 260 次 | 作者摘要原句：“It can now support metabolic-model execution through the Web, it provides a more accurate gap filler for metabolic models; it supports development of models for organism communities distributed across a spatial grid; and model results may be visualized …” |
| [DeepECtransformer](https://github.com/kaistsystemsbiology/DeepProZyme) | 备选 | 基于 Transformer 从序列预测 EC 号。 | [Nature Communications 2023](https://doi.org/10.1038/s41467-023-43216-z) | Sang Yup Lee (Korea Advanced Institute of Science and Technology) | 成熟 · 144 次 | 论文摘要：“Here we present a deep learning model, DeepECtransformer, which utilizes transformer layers as a neural network architecture to predict EC numbers.”；GitHub 最后提交 2023-10 |