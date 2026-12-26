# 第 14 章 蛋白三维结构

*本章收录[主页第 13 节](../../README.zh.md#section-13)：该节说明、含论文、实验室、权威度和评价的完整工具表，以及评测要点。链接指回仓库。*

蛋白三维结构预测、搜索与结构域划分。此处的 structure 指蛋白三维空间结构，而非基因模型。

**需要：** 蛋白序列；部分工具还需搭配 AlphaFold / PDB 类结构库。此处的 “structure” 指蛋白三维结构，不是基因模型。[按场景列出的数据需求](../../README.zh.md#data-needs)

![Foldseek workflow](../../docs/figures/guide/published/foldseek_2024_fig1.png)

*图：Foldseek：查询和目标结构先转成 3Di 序列，以同一对角线上的两个 k-mer 命中预筛，再做无空位和有空位比对（a）；每个残基的 3Di 状态由该残基及其空间最近邻残基的特征学习得到（b）。原图未修改，引自 van Kempen M、Kim SS、Tumescheit C、Mirdita M、Lee J、Gilchrist CLM、Söding J、Steinegger M（2024），Fast and accurate protein structure search with Foldseek，Nature Biotechnology 42:243-246，Fig. 1，doi:10.1038/s41587-023-01773-0，PMC10869269，许可 CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)。*

**分组：**
- *整组蛋白单体预测*（可替代）：ColabFold、ESMFold / ESM-2、AlphaFold2。整个蛋白组用 ColabFold（带快速多序列比对的 AlphaFold2）或 ESMFold；AlphaFold2 本身的代码和权重都是开放的。
- *复合物预测*（可替代）：AlphaFold 3、RoseTTAFold All-Atom、Boltz-1。只用于蛋白与蛋白、核酸或配体的复合物；AlphaFold 3 的权重仅限非商业用途，需申请获取。
- *结构检索后确认*（按顺序）：Foldseek 或 TM-Vec 2s 或 AlphaFind v2 或 DALI、TM-align 或 US-align。先检索（默认用 Foldseek 搜 AFDB），再用 TM-align 逐对确认命中；复合物用 US-align。
- *结构检索目标库*（互补）：AlphaFold Protein Structure Database (2024)、AFDB clusters (Foldseek)。它们是检索的目标库，不是工具：先用 AFDB clusters 快速初筛，再用完整的 AFDB 看细节。
- *基于结构的结构域*（互补）：TED (The Encyclopedia of Domains)、CATH (2021)、Merizo。Merizo 用于切分自建结构模型；TED 和 CATH 提供参考结构域定义。
- *嵌入*（互补）：ProtTrans (ProtT5)、ESM3、ProstT5。为第 1、5、8 节中的语言模型工具提供特征输入。
- *位点与口袋*（互补）：PARSE、WASP。从三维结构推断功能位点；仅用于后续深入分析。

![Levels of protein structure](../../figures/external/SCH_GFA_05_protein_structure_levels.png)

*图：蛋白质结构的四个层次：一级、二级、三级和四级。图片：[Protein structure (full).png](https://commons.wikimedia.org/wiki/File:Protein_structure_(full).png)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

![AlphaFold on CASP14](../../figures/external/alphafold2021_fig1_casp14.jpg)

*图：AlphaFold 在 CASP14 上的精度、预测结构与实验结构的对比，以及模型架构。引自 Jumper et al. 2021，《Nature》，图 1，[doi:10.1038/s41586-021-03819-2](https://doi.org/10.1038/s41586-021-03819-2)，CC BY 4.0，未作修改。*

![Foldseek sensitivity and speed](../../figures/external/foldseek2024_fig2_sensitivity_speed.png)

*图：Foldseek 与结构和序列比对工具在灵敏度、精确率-召回率、运行时间和比对质量上的比较。引自 van Kempen et al. 2024，《Nature Biotechnology》，图 2，[doi:10.1038/s41587-023-01773-0](https://doi.org/10.1038/s41587-023-01773-0)，CC BY 4.0，未作修改。*

![John Jumper](../../figures/external/GFA_14_S06_john_jumper_national_academies_2024.jpg)

*图：约翰·江珀（John Jumper，Google DeepMind），AlphaFold 研发的领导者。图片：[John M Jumper Google DeepMind (14 Sep 2024) - img 03.jpg](https://commons.wikimedia.org/wiki/File:John_M_Jumper_Google_DeepMind_(14_Sep_2024)_-_img_03.jpg)，National Academies - Earth and Life Studies，CC BY 3.0，来自 Wikimedia Commons。*

![Janet Thornton](../../figures/external/P_janetthornton_plos.jpg)

*图：珍妮特·桑顿（Janet Thornton），蛋白质结构、CATH 分类和生物信息学资源的研究者。图片：[Plos thornton.jpg](https://commons.wikimedia.org/wiki/File:Plos_thornton.jpg)，PLoS，CC BY 3.0，来自 Wikimedia Commons。*


![AlphaFold DB structure in Mol*](../../figures/external/GFA_14_S07_alphafolddb2024_fig6_molstar_plddt_coloring.jpg)

*图：在 Mol* 查看器中显示的 AlphaFold DB 结构条目，结构按 pLDDT 置信度着色，并标出一段 51.24 Å 的测量距离。引自 Varadi et al. 2024，《Nucleic Acids Research》，图 6，[doi:10.1093/nar/gkad1011](https://doi.org/10.1093/nar/gkad1011)，CC BY 4.0，未作修改。*

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [AlphaFold2](https://github.com/google-deepmind/alphafold) | 备选 | 蛋白三维结构预测工具。 | [Nature 2021](https://doi.org/10.1038/s41586-021-03819-2) | John Jumper (Google DeepMind (United Kingdom)) +1 | 标准 · 51454 次 | GitHub 最后提交 2026-04 |
| [ColabFold](https://github.com/sokrypton/ColabFold) | 备选 | 采用 MMseqs2 生成多序列比对的快速 AlphaFold2 流程。 | [Nature Methods 2022](https://doi.org/10.1038/s41592-022-01488-1) | Milot Mirdita (Max Planck Institute for Multidisciplinary Sciences) +2 | 标准 · 9964 次 | 作者摘要原句：“ColabFold's 40-60-fold faster search and optimized model utilization enables prediction of close to 1,000 structures per day on a server with one graphics processing unit.”；GitHub 最后提交 2026-11 |
| [ESMFold / ESM-2](https://github.com/facebookresearch/esm) | 备选 | 基于蛋白语言模型的单序列三维结构预测工具。 | [Science 2023](https://doi.org/10.1126/science.ade2574) | Alexander W. Rives (New York University) | 标准 · 7612 次 | GitHub 已归档（最后提交 2024-02） |
| [AlphaFold 3](https://github.com/google-deepmind/alphafold3) | 备选 | 联合预测蛋白与核酸、配体及离子复合物三维结构的工具。 模型权重只按申请提供，且仅限非商业用途；批量预测单体时，开放的 AlphaFold2（另列一条）仍是可用选择。 | [Nature 2024](https://doi.org/10.1038/s41586-024-07487-w) | Max Jaderberg +2 | 标准 · 19677 次 | 作者摘要原句：“The new AlphaFold model demonstrates substantially improved accuracy over many previous specialized tools: far greater accuracy for protein–ligand interactions compared with state-of-the-art docking tools, much higher accuracy for protein–nucleic acid …”；GitHub 最后提交 2026-11 |
| [TED (The Encyclopedia of Domains)](https://ted.cathdb.info/) | 资源 | 对 AlphaFold DB 做基于三维结构的结构域切分数据库（TED）。 | [Science 2024](https://doi.org/10.1126/science.adq4946) | Christine Anne Orengo (Institute of Structural and Molecular Biology) +1 | 成熟 · 181 次 | 无摘要或仓库说明可引；见原文 |
| [CATH (2021)](https://www.cathdb.info/) | 资源 | 蛋白三维结构域层级分类数据库。 | [Nucleic Acids Research 2020](https://doi.org/10.1093/nar/gkaa1079) | Ian Sillitoe (Institute of Structural and Molecular Biology) | 标准 · 578 次 | 作者摘要原句：“Finally, we have improved links to and from CATH including SCOP, InterPro, Aquaria and 2DProt.” |
| [TM-align](https://zhanggroup.org/TM-align/) | 备选 | 基于 TM-score 的蛋白三维结构比对工具。 | [Nucleic Acids Research 2005](https://doi.org/10.1093/nar/gki524) | Yang Zhang (University at Buffalo, State University of New York) | 标准 · 4278 次 | 作者摘要原句：“On average, the resulting structure alignments have higher accuracy and coverage than those provided by these most often-used methods.” |
| [US-align](https://github.com/pylelab/USalign) | 备选 | 通用于蛋白与核酸的三维结构比对工具。 | [Nature Methods 2022](https://doi.org/10.1038/s41592-022-01585-1) | Yang Zhang (University of Michigan) | 标准 · 595 次 | 作者摘要原句：“Detailed analyses showed that the main advantage of US-align lies in the extensive optimization of the unified objective function powered by efficient heuristic search iterations, which substantially improve the accuracy and speed of the structural alignment …”；GitHub 最后提交 2026-10 |
| [DALI](http://ekhidna2.biocenter.helsinki.fi/dali/) | 备选 | 比对 PDB 或 AlphaFold DB 的三维结构比较在线服务。 | [Protein Science 2019](https://doi.org/10.1002/pro.3749) | Liisa Holm (University of Helsinki) | 标准 · 737 次 | 作者摘要原句：“Meta-analysis of independent reference-based evaluations of alignment accuracy and fold discrimination shows DALI at top rank in six out of 12 studies.” |
| [Foldseek](https://github.com/steineggerlab/foldseek) | 默认（结构搜索） | 基于 3Di 字母表的蛋白三维结构搜索工具，可检出序列搜索遗漏的远缘同源蛋白。 | [Nature Biotechnology 2023](https://doi.org/10.1038/s41587-023-01773-0) | Johannes Söding (Max Planck Institute for Multidisciplinary Sciences) +1 | 标准 · 3169 次 | 作者摘要原句：“Foldseek decreases computation times by four to five orders of magnitude with 86%, 88% and 133% of the sensitivities of Dali, TM-align and CE, respectively.”；GitHub 最后提交 2026-11 |
| [ProstT5](https://github.com/mheinzinger/ProstT5) | 备选 | 将氨基酸序列直接翻译为 3Di 符号的蛋白语言模型，使 Foldseek 无需预先预测三维结构即可运行。 | [NAR Genomics and Bioinformatics 2024](https://doi.org/10.1093/nargab/lqae150) | Michael Heinzinger (Technical University of Munich) | 成熟 · 454 次 | 作者摘要原句：“As a proof-of-concept for our novel approach, dubbed Protein ‘structure-sequence’ T5 (ProstT5), we showed improved performance for subsequent, structure-related prediction tasks, leading to three orders of magnitude speedup for deriving 3Di.”；GitHub 最后提交 2026-03 |
| TM-Vec 2s | 备选 | 基于嵌入向量做远缘同源检测与 TM-score 预测的工具（2026 预印本）。 | [bioRxiv (Cold Spring Harbor Laboratory) 2026](https://doi.org/10.64898/2026.02.05.704073) | Qiyun Zhu (Arizona State University) | 较新 · 2 次 | 作者摘要原句：“Benchmarks on the CATH and SCOPe domains for large-scale database queries showed that TM-Vec 2s is 185× faster than the original TM-Vec, while achieving higher TM-score prediction accuracy.” |
| [AlphaFold Protein Structure Database (2024)](https://alphafold.ebi.ac.uk) | 资源 | 覆盖 UniProt 的预测蛋白三维结构数据库；常作为 Foldseek 的搜索目标库。 | [Nucleic Acids Research 2023](https://doi.org/10.1093/nar/gkad1011) | Demis Hassabis (Google DeepMind (United Kingdom)) +1 | 标准 · 2431 次 | 作者摘要原句：“We also discuss the improvements and services added since its initial release, including enhancements to the Predicted Aligned Error viewer, customisation options for the 3D viewer, and improvements in the search engine of AlphaFold DB.” |
| [AlphaFind v2](https://alphafind.fi.muni.cz) | 备选 | 在 AlphaFold DB 与 TED 结构域上做三维结构相似性搜索的工具。 | [Nucleic Acids Research 2026](https://doi.org/10.1093/nar/gkag372) | Matej Antol (Masaryk University) | 较新 · 2 次 | 论文摘要：“In this paper, we present AlphaFind v2, an application for finding structurally similar proteins in the AlphaFold Database (https://alphafold.ebi.ac.uk/) of predicted structures.” |
| [WASP](https://github.com/gioodm/wasp-proteins-annotation) | 备选 | 通过 Foldseek 比对 AlphaFold DB 完成全蛋白组注释（涵盖 GO、Pfam、PANTHER、CATH、Rhea、EC）的工具。 | 无文章 | — | 无论文 | 仓库简介：“Python command-line software for whole-proteomes annotation based on structural homology.”；GitHub 最后提交 2026-10 |
| PARSE | 备选 | 利用局部三维结构嵌入向量注释蛋白功能位点的工具。 | [Proceedings of the National Academy of Sciences 2025](https://doi.org/10.1073/pnas.2513219122) | Russ Biagio Altman (Stanford Medicine) | 较新 · 27 次 | 作者摘要原句：“For the task of predicting the catalytic function of enzymes, PARSE achieves comparable or superior global performance to state-of-the-art machine learning methods (F1 score [Formula: see text] 85%) while simultaneously annotating the specific residues …” |
| [Merizo](https://github.com/psipred/Merizo) | 备选 | 对预测的蛋白三维结构做结构域切分的工具。 | [Nature Communications 2023](https://doi.org/10.1038/s41467-023-43934-4) | David T. Jones (University College London) | 较新 · 63 次 | 论文摘要：“Here, we describe a deep learning method for domain segmentation called Merizo, which learns to cluster residues into domains in a bottom-up manner.”；GitHub 最后提交 2025-05 |
| [RoseTTAFold All-Atom](https://github.com/baker-laboratory/RoseTTAFold-All-Atom) | 备选 | 联合预测蛋白与配体、核酸及修饰的三维结构；是复合物建模的开源替代方案。 | [Science 2024](https://doi.org/10.1126/science.adl2528) | Rohith Krishna (University of Washington) +6 | 标准 · 1298 次 | 论文摘要：“We describe RoseTTAFold All-Atom (RFAA), which combines a residue-based representation of amino acids and DNA bases with an atomic representation of all other groups to model assemblies that contain proteins, nucleic acids, small molecules, metals, and …”；GitHub 最后提交 2026-05 |
| [Boltz-1](https://github.com/jwohlwend/boltz) | 备选 | 开源生物分子复合物结构预测工具（MIT 许可），准确度接近 AlphaFold 3，且不受 AF3 权重条款限制。 [preprint] | [bioRxiv (Cold Spring Harbor Laboratory) 2024](https://doi.org/10.1101/2024.11.19.624167) | Jeremy Wohlwend (MIT Computer Science and Artificial Intelligence Laboratory) | 标准 · 795 次 | 作者摘要原句：“In this paper, we introduce Boltz-1, an open-source deep learning model incorporating innovations in model architecture, speed optimization, and data processing achieving Alphafold3-level accuracy in predicting the 3D structures of biomolecular complexes.”；GitHub 最后提交 2026-05 |
| [ESM3](https://github.com/evolutionaryscale/esm) | 备选 | 融合序列、结构与功能的多模态蛋白语言模型；提供开源轻量模型用于特征嵌入提取与蛋白设计。 | [Science 2025](https://doi.org/10.1126/science.ads0018) | Alexander W. Rives | 标准 · 1442 次 | 作者摘要原句：“ESM3 can follow complex prompts combining its modalities and is highly responsive to alignment to improve its fidelity.”；GitHub 最后提交 2026-11 |
| [ProtTrans (ProtT5)](https://github.com/agemagician/ProtTrans) | 备选 | 预训练蛋白语言模型；其生成的 ProtT5 嵌入是本目录中 goPredSim、TMbed、ProstT5 等多款工具的输入特征。 | [IEEE Transactions on Pattern Analysis and Machine Intelligence 2021](https://doi.org/10.1109/TPAMI.2021.3095381) | Burkhard Rost (Technical University of Munich) | 标准 · 3008 次 | 作者摘要原句：“We validated the advantage of using the embeddings as exclusive input for several subsequent tasks: (1) a per-residue (per-token) prediction of protein secondary structure (3-state accuracy Q3=81%-87%); (2) per-protein (pooling) predictions of protein …”；GitHub 最后提交 2025-05 |
| [AFDB clusters (Foldseek)](https://cluster.foldseek.com/) | 资源 | 基于三维结构的 AlphaFold 数据库聚类资源；可揭示哪些缺乏注释的"暗"蛋白家族与已知家族共享折叠构象。 | [Nature 2023](https://doi.org/10.1038/s41586-023-06510-w) | Pedro Beltrão (SIB Swiss Institute of Bioinformatics) +1 | 成熟 · 421 次 | 论文摘要：“Here, we developed a structural-alignment-based clustering algorithm—Foldseek cluster—that can cluster hundreds of millions of structures.” |
| [SWISS-MODEL](https://swissmodel.expasy.org/) | 备选 | 基于模板的同源建模服务。 | [Nucleic Acids Research 2018](https://doi.org/10.1093/nar/gky427) | Torsten F. Schwede (SIB Swiss Institute of Bioinformatics) | 标准 · 14323 次 | 论文摘要：“Here, we present an update to the SWISS-MODEL server, which pioneered the field of automated modelling 25 years ago and been continuously further developed.” |
