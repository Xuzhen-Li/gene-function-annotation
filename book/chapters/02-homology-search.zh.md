# 第 2 章 同源搜索

同源搜索是基因功能注释的起点。在注释流程框架的 F1 步骤中，研究者通过序列相似性比对为预测蛋白寻找进化同源体，从而初步推断其分子功能。本章对应仓库中的[主页第 1 节](../../README.zh.md#section-1)，涵盖该节的方法说明、评测要点，以及列出原始论文、所属实验室、权威度与评价的完整工具表，文内链接均指回仓库。启动 F1 检索之前，运行环境须预先配置本地 DIAMOND 或 BLAST 参考数据库。参考库通常选用人工审校质量较高的 Swiss-Prot，或经书面说明、质量相当的同等级库。无论选用何种参考集，数据库版本号都必须完整记入 METHODS 部分，以保证注释结果可复现；不同应用场景对应的数据配置可参见[按场景列出的数据需求](../../README.zh.md#data-needs)。

按算法原理与应用场景划分，同源搜索工具可分为快速两两搜索、谱搜索和语言模型远缘同源三类。快速两两搜索直接比较单条查询序列与数据库中的目标序列，代表工具包括 DIAMOND (v2)、MMseqs2 与 BLAST+。这一层级的工具彼此可替代。在 F1 常规流程中，默认选用 DIAMOND (v2)，其高灵敏度模式（如 `--ultra-sensitive`）在大幅提速的同时可达到与 BLASTP 相近的检出灵敏度，能在数小时内完成生命之树尺度的蛋白比对。需要处理序列聚类或超大蛋白数据集时，通常改用支持 CPU 与 GPU 计算的 MMseqs2；基于同一套代码实现的 MMseqs2-GPU（doi:10.1038/s41592-025-02819-8）还能加快 ColabFold 的多序列比对构建。仅需开展小规模参考核对时，直接调用 NCBI 命令行工具集 BLAST+（含 `blastp` 与 `makeblastdb`）即可完成对照验证。

![DIAMOND speed and sensitivity](../../docs/figures/guide/published/diamond_2021_fig1.png)

*图：DIAMOND、MMseqs2 等各搜索模式相对 BLASTP 的加速倍数与比对灵敏度（a），以及每条查询的错误数与蛋白家族覆盖度的关系（b）。原图未修改，引自 Buchfink B、Reuter K、Drost H-G（2021），Sensitive protein alignments at tree-of-life scale using DIAMOND，Nature Methods 18:366-368，Fig. 1，doi:10.1038/s41592-021-01101-x，PMC8026399，许可 CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)。*

![Homology search and ortholog assignment beyond E-value alone](../../figures/external/GFA_02_S07_homology_search_ortholog_coverage_rbh.png)

*图：同源搜索与直系同源判定的关键指标对比。真正的全长直系同源应同时具备高序列覆盖度与双向最佳匹配（RBH）；若仅看 E 值或局部高相似度，容易把仅共享单个保守结构域（如激酶结构域）的多结构域旁系同源误判为直系同源。示意图，为本仓库绘制。*

单纯依赖两两序列比对存在灵敏度上限。当两个同源蛋白分化时间较长、整体序列一致性持续走低时，单条序列之间的局部打分容易淹没在随机背景噪声中。若先将同一蛋白家族的已知成员构建为多序列比对，不同位点的进化约束差异便会清晰显现：维持蛋白折叠或功能界面的位点高度保守，其余区域则允许较多氨基酸替换与插入缺失。将这种位点特异性保守模式写成统计模型，便构成谱搜索识别远缘同源关系的方法基础。

![Multiple sequence alignment](../../figures/external/SCH_GFA_03_multiple_sequence_alignment_histone.png)

*图：哺乳动物组蛋白的多序列比对，标出了保守残基。图片：[Histone Alignment.png](https://commons.wikimedia.org/wiki/File:Histone_Alignment.png)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

谱搜索与快速两两搜索在注释流程中构成互补关系，常用工具为 HMMER 3 与 HH-suite3。HMMER 3 以 profile HMM 刻画蛋白家族的位点替换与空位分布，提供 `hmmscan`、`hmmsearch` 和 `jackhmmer` 等程序，专门承担 Pfam 式的序列对谱检索；相较于前代 HMMER2，HMMER 3 在灵敏度大幅提升的同时将运算速度加快了 100 至 1000 倍。对于常规序列对谱检索仍难以定位同源关系的疑难蛋白，则需要进一步动用 HH-suite3。该工具集通过 `HHblits` 与 `HHsearch` 执行 HMM-HMM 谱对谱比对，同时利用查询侧与目标侧的进化谱信息，能够检出序列高度分化的远缘同源体。迭代式谱搜索的计算开销依然较高。当数据库规模持续扩大时，传统 BLAST 与迭代检索工具 JackHMMER 的耗时随之急剧攀升，这也推动了 MMseqs2-GPU 等 GPU 加速方案的发展，使其在运行时间上明显快于 BLAST、JackHMMER 与常规 CPU 模式。

![MMseqs2-GPU runtimes](../../figures/external/mmseqs2gpu2025_fig2_runtimes.jpg)

*图：MMseqs2-GPU 同源搜索与 BLAST、JackHMMER 及 CPU 模式的运行时间比较。引自 Kallenborn et al. 2025，《Nature Methods》，图 2，[doi:10.1038/s41592-025-02819-8](https://doi.org/10.1038/s41592-025-02819-8)，CC BY 4.0，未作修改。*

即便完成 DIAMOND 两两检索与 HMMER 谱搜索，新测序基因组中仍会残留一部分缺乏命中的未知蛋白。针对这部分高度分化的序列，基于蛋白语言模型的远缘同源工具提供了第三类检索方法，代表软件包括 PLMSearch、pLM-BLAST 与 Dense Homolog Retriever (DHR)。三款工具彼此可替代。PLMSearch 通过比对蛋白语言模型生成的嵌入表示识别远缘同源蛋白，能检出在低序列一致性条件下被 BLAST 和 DIAMOND 遗漏的命中，并在秒级时间内完成数百万对查询与目标蛋白的检索，速度接近 MMseqs2，灵敏度提高三倍以上且可与主流结构比对方法相比。pLM-BLAST 对逐残基语言模型嵌入执行局部比对，既能检出远缘同源关系，又能定位匹配区域；基准测试表明，无论在高于 50% 的高一致性区间，还是低于 30% 的高度分化区间，其准确度均与 HHsearch 相当，运行速度明显更快。Dense Homolog Retriever (DHR) 将蛋白语言模型与稠密检索技术结合，兼顾速度与灵敏度，同时可为结构预测构建多序列比对。在使用策略上，这类方法仅用于经 DIAMOND 和 HMMER 检索后仍无命中的蛋白，所得结果须作为独立证据类别单独报告，不得与传统比对结果混同。

现代同源搜索工具虽在工程上持续提速，其底层思想仍源自经典算法传统。启发式局部比对让全库蛋白检索摆脱了严格动态规划的算力束缚，这一路径离不开 BLAST 作者之一、曾任 NCBI 主任的戴维·利普曼（David Lipman），以及序列比对与基因组组装算法研究者吉恩·迈尔斯（Gene Myers）的早期工作。多序列比对则由德斯·希金斯（Des Higgins）开发的 Clustal 程序普及开来，直接推动了保守位点识别与谱搜索模型的发展。以下肖像记录了三位奠基者。

![David Lipman](../../figures/external/P_lipman_2013.jpg)

*图：戴维·利普曼（David Lipman），BLAST 的作者之一，曾任 NCBI 主任。图片：[Paul Ginsparg and David Lipman (cropped).jpg](https://commons.wikimedia.org/wiki/File:Paul_Ginsparg_and_David_Lipman_(cropped).jpg)，Brian Glanz / Open Science Federation，CC BY 2.0，来自 Wikimedia Commons。*

![Des Higgins](../../figures/external/P_deshiggins_ismb2015.jpg)

*图：德斯·希金斯（Des Higgins），Clustal 多序列比对程序的作者。图片：[Des Higgins ISMB 2015.jpg](https://commons.wikimedia.org/wiki/File:Des_Higgins_ISMB_2015.jpg)，ismb，CC BY 2.0，来自 Wikimedia Commons。*

![Gene Myers](../../figures/external/P_genemyers_ismb2014.jpg)

*图：吉恩·迈尔斯（Gene Myers），序列比对和基因组组装算法的研究者。图片：[Gene Myers ISMB 2014.jpg](https://commons.wikimedia.org/wiki/File:Gene_Myers_ISMB_2014.jpg)，ismb，CC BY 2.0，来自 Wikimedia Commons。*

下表汇总了本章涉及的八款同源搜索工具，逐项列出其流程角色、用途与适用时机、原始论文、通讯作者与所属机构、权威度档位及被引次数，以及文献与代码仓库的评价依据。表内各条目的单句简介均译自英文目录，英文原句见英文版 README。实际选型可直接按需查表。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [BLAST+](https://blast.ncbi.nlm.nih.gov/) | 备选 | NCBI BLAST 命令行工具集（含 blastp、makeblastdb）。 | [BMC Bioinformatics 2009](https://doi.org/10.1186/1471-2105-10-421) | Thomas Madden (National Institutes of Health) | 标准 · 25016 次 | 无摘要或仓库说明可引；见原文 |
| [DIAMOND (v2)](https://github.com/bbuchfink/diamond) | 默认（F1） | 高速蛋白序列比对工具，支持类 BLAST 的高灵敏度模式（`--ultra-sensitive`）。 | [Nature Methods 2021](https://doi.org/10.1038/s41592-021-01101-x) | Hajk‐Georg Drost (Max Planck Institute for Developmental Biology) | 标准 · 5873 次 | 作者摘要原句：“Here, we introduce an improved version of DIAMOND that greatly exceeds previous search performances and harnesses supercomputing to perform tree-of-life scale protein alignments in hours, while matching the sensitivity of the gold standard BLASTP.”；GitHub 最后提交 2026-11 |
| [MMseqs2](https://github.com/soedinglab/MMseqs2) | 备选 | 快速、高灵敏度的蛋白序列搜索与聚类工具。GPU 加速版（MMseqs2-GPU，doi:10.1038/s41592-025-02819-8）基于同一套代码，并能加速 ColabFold 的多序列比对。 | [Nature Biotechnology 2017](https://doi.org/10.1038/nbt.3988) | Johannes Söding (Max Planck Institute for Biophysical Chemistry) | 标准 · 5716 次 | GitHub 最后提交 2026-11 |
| [HMMER 3](https://github.com/EddyRivasLab/hmmer) | 备选 | 基于 profile HMM 的同源搜索工具（含 hmmscan、hmmsearch、jackhmmer）。 | [PLoS Computational Biology 2011](https://doi.org/10.1371/journal.pcbi.1002195) | Sean R. Eddy (Howard Hughes Medical Institute) | 标准 · 7895 次 | 作者摘要原句：“HMMER3 is substantially more sensitive and 100- to 1000-fold faster than HMMER2.”；GitHub 最后提交 2026-10 |
| [HH-suite3](https://github.com/soedinglab/hh-suite) | 备选 | 用于远缘同源检测的 HMM-HMM 比对工具（含 HHblits、HHsearch）。 | [BMC Bioinformatics 2019](https://doi.org/10.1186/s12859-019-3019-7) | Johannes Söding (Max Planck Institute for Biophysical Chemistry) | 标准 · 1253 次 | GitHub 最后提交 2026-10 |
| [PLMSearch](https://github.com/maovshao/PLMSearch) | 备选 | 通过比对蛋白语言模型嵌入检测远缘同源蛋白；能检出低序列一致性下被 BLAST 和 DIAMOND 遗漏的命中。 | [Nature Communications 2024](https://doi.org/10.1038/s41467-024-46808-5) | Jianyi Yang (Shandong University) +1 | 成熟 · 125 次 | 作者摘要原句：“Extensive experimental results show that PLMSearch can search millions of query-target protein pairs in seconds like MMseqs2 while increasing the sensitivity by more than threefold, and is comparable to state-of-the-art structure search methods.”；GitHub 最后提交 2025-09 |
| [pLM-BLAST](https://github.com/labstructbioinf/pLM-BLAST) | 备选 | 对逐残基语言模型嵌入执行局部比对，用于检测远缘同源关系并定位匹配区域。 | [Bioinformatics 2023](https://doi.org/10.1093/bioinformatics/btad579) | Stanisław Dunin-Horkawicz (Max Planck Institute for Biology) | 较新 · 96 次 | 作者摘要原句：“Our benchmarks reveal that pLM-BLAST maintains a level of accuracy on par with HHsearch for both highly similar sequences (with >50% identity) and markedly divergent sequences (with <30% identity), while being significantly faster.”；GitHub 最后提交 2026-10 |
| [Dense Homolog Retriever (DHR)](https://github.com/ml4bio/Dense-Homolog-Retrieval) | 备选 | 基于稠密检索的远缘同源搜索工具，兼顾速度与灵敏度；同时可为结构预测构建多序列比对。 | [Nature Biotechnology 2024](https://doi.org/10.1038/s41587-024-02353-6) | Siqi Sun (Fudan University) +2 | 较新 · 58 次 | 作者摘要原句：“Here, we offer an ultrafast, highly sensitive method, dense homolog retriever (DHR), for detecting homologs on the basis of a protein language model and dense retrieval techniques.”；GitHub 最后提交 2026-06 |