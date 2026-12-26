# 第 6 章 机器学习 GO 预测

基于机器学习的基因本体（GO）预测属于框架 F1 之后的可选附加步骤，对应仓库[主页第 5 节](../../README.zh.md#section-5)的说明、完整工具表及评测要点。这类方法不能替代 F1。当主流程 F1 在部分蛋白上未能给出注释时，机器学习模型可用来补充候选条目。大多数工具只需输入蛋白序列，配合工具自带的模型即可运行；不同分析场景的具体输入条件参见[按场景列出的数据需求](../../README.zh.md#data-needs)。

按输入特征与建模思路划分，本章工具分为序列与语言模型预测器、利用结构的预测器两大可替代类别。序列与语言模型类包含 DeepGO-SE、GoPredSim、SPROF-GO、TALE、NetGO 3.0、ProtGO、AltereGO 与 DeepGOPlus。较早的 DeepGOPlus 结合 CNN 与 DIAMOND 序列比对，目前主要用于复现旧表；GoPredSim、DeepGO-SE、SPROF-GO 与 TALE 则借助蛋白语言模型嵌入或 Transformer 联合表示，分别通过向量相似性迁移、GO 公理近似语义蕴涵、同源标签扩散及序列标签联合排序来推断功能。在此基础上，NetGO 3.0、ProtGO 与 AltereGO 进一步引入在线多源语言模型服务、多模态特征整合以及多预测器打分融合。填补 F1 注释空白时，优先选用 DeepGO-SE 或 GoPredSim。预测所得 GO 须单独存为一列证据。

利用结构的预测器以 DeepFRI 与 DPFunc 为代表，同样属于可替代方案。蛋白三维折叠往往比一级序列更保守。对于序列分化较大的蛋白家族，仅靠序列比对难以检出远缘信号，结合空间结构特征往往更有优势。这类工具依赖第 13 节生成的预测三维结构，其中 DeepFRI 采用图卷积网络联合建模三维结构与序列，其规模化流程 metagenomic-DeepFRI 已扩展至大规模蛋白集，DPFunc 则以结构域信息引导三维结构特征学习。下文三组基准图分别呈现了代表性方法的指标对比、GO 有向无环图上的逐条目预测差异以及社区盲测格局。

![Machine learning pipeline for Gene Ontology prediction](../../figures/external/GFA_06_S03_ml_go_prediction_pipeline.png)

*图：基于机器学习与深度学习的 GO 功能预测流程。输入蛋白序列经蛋白语言模型嵌入（PLM）、三维结构与结构域以及互作共表达网络提取多模态特征后，由多标签分类器输出原始概率，再经 GO DAG 真路径一致性校正满足 P(parent) >= P(child) 得到最终预测。示意图，为本仓库绘制。*

![NetGO 3.0 benchmark](../../figures/external/netgo3_2023_fig1_benchmark_fmax_smin.jpg)

*图：NetGO 3.0 与基线方法在三个 GO 分支上的 Fmax 和 Smin。引自 Wang et al. 2023，《Genomics》，Proteomics & Bioinformatics，图 1，[doi:10.1016/j.gpb.2023.04.001](https://doi.org/10.1016/j.gpb.2023.04.001)，CC BY 4.0，未作修改。*

除整体数据集上的 Fmax 与 Smin 汇总表现外，单个蛋白的注释质量还取决于模型在 GO 有向无环图（DAG）各层级上的命中情况。层级越深，预测难度越高。不同方法在较宽泛的上层条目上容易接近，在特异分支上则常出现明显的漏报或误报差异。

![GO directed acyclic graph](../../figures/external/netgo3_2023_fig4_go_dag_example.jpg)

*图：一个蛋白的生物过程 GO 有向无环图，标出各方法是否正确预测了每个条目。引自 Wang et al. 2023，《Genomics》，Proteomics & Bioinformatics，图 4，[doi:10.1016/j.gpb.2023.04.001](https://doi.org/10.1016/j.gpb.2023.04.001)，CC BY 4.0，未作修改。*

单一论文的内部评测易受数据划分影响。相比之下，CAFA 社区盲测更能反映算法在未知蛋白上的真实泛化水平。下图展示了 CAFA3 中三个 GO 本体表现最佳的方法相对于 Naive 与 BLAST 基线的 Fmax 及精确率与召回率曲线。

![CAFA3 Fmax across GO ontologies](../../figures/external/GFA_06_S05_cafa3_2019_fig3_fmax_top_methods.jpg)

*图：CAFA3 社区评测：三个 GO 本体（分子功能、生物过程和细胞组分）中表现最好的方法的 Fmax（附 bootstrap 95% 置信区间）及相应的精确率-召回率曲线，并以 Naive 和 BLAST 基线作对照。引自 Zhou et al. 2019，《Genome Biology》，图 3，[doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)，CC BY 4.0，未作修改。*

下表汇总了本章全部工具与评测文献。各行依次列出工具角色、适用场景、原始论文、通讯作者与所属机构、权威度分层及评测出处，便于实际分析时按需检索与比对。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [DeepGOPlus](https://github.com/bio-ontology-research-group/deepgoplus) | 备选 | 结合 CNN 与 DIAMOND 从序列预测 GO 的工具。 | [Bioinformatics 2019](https://doi.org/10.1093/bioinformatics/btz595) | Robert Hoehndorf (King Abdullah University of Science and Technology) | 标准 · 562 次 | 作者摘要原句：“DeepGOPlus can annotate around 40 protein sequences per second on common hardware, thereby making fast and accurate function predictions available for a wide range of proteins.”；GitHub 最后提交 2026-10 |
| NetGO 3.0 | 备选 | 基于蛋白语言模型的 GO 预测在线服务（CAFA 评测名列前茅）。 | [Genomics Proteomics & Bioinformatics 2023](https://doi.org/10.1016/j.gpb.2023.04.001) | Shanfeng Zhu (Fudan University) | 成熟 · 108 次 | 作者摘要原句：“As one of the state-of-the-art automated function prediction (AFP) methods, NetGO 2.0 integrates multi-source information to improve the performance.” |
| [DeepFRI](https://github.com/flatironinstitute/DeepFRI) | 备选 | 结合三维结构与蛋白序列预测功能的图卷积网络工具。规模化流程 metagenomic-DeepFRI（2026 预印本，doi:10.64898/2026.04.27.720983）将该算法扩展至大规模蛋白集。 | [Nature Communications 2021](https://doi.org/10.1038/s41467-021-23303-9) | Vladimir Gligorijević (Flatiron Institute) +1 | 标准 · 1186 次 | 作者摘要原句：“It outperforms current leading methods and sequence-based Convolutional Neural Networks and scales to the size of current sequence repositories.”；GitHub 最后提交 2023-03 |
| [GoPredSim](https://github.com/Rostlab/goPredSim) | 备选 | 基于序列嵌入向量（SeqVec/ProtT5）相似性转移 GO 标签的工具。 | [Scientific Reports 2021](https://doi.org/10.1038/s41598-020-80786-0) | Maria Littmann (Technical University of Munich) | 成熟 · 216 次 | GitHub 最后提交 2024-12 |
| [DeepGO-SE](https://github.com/bio-ontology-research-group/deepgo2) | 备选 | 基于 ESM2 嵌入向量与 GO 公理、通过近似语义蕴涵预测 GO 的工具。 | [Nature Machine Intelligence 2024](https://doi.org/10.1038/s42256-024-00795-w) | Maxat Kulmanov (King Abdullah University of Science and Technology) +1 | 成熟 · 173 次 | 作者摘要原句：“We show, using several benchmarks, that the approach effectively exploits background knowledge in the GO and improves protein function prediction compared to state-of-the-art methods.”；GitHub 最后提交 2026-10 |
| [ProtGO](https://github.com/sunyatawang/ProtGO) | 备选 | 多模态 GO 预测工具（整合蛋白语言模型、文本、分类学信息与 GO 图结构）。 | [Bioinformatics 2025](https://doi.org/10.1093/bioinformatics/btaf390) | Jie Tang (Tsinghua University) +1 | 较新 · 15 次 | 作者摘要原句：“Extensive experiments demonstrate that ProtGO significantly advances the abilities of state-of-the-art PLMs to predict protein functions: approximately 8% to 27% increase in the maximum F1 measure (Fmax) compared to base models.”；GitHub 最后提交 2024-07 |
| AltereGO | 备选 | 在打分层面融合 ESM2、ProtT5、Ankh 与 ProstT5-3Di 预测器以预测 GO 分子功能的工具（2026 预印本）。 | [bioRxiv (Cold Spring Harbor Laboratory) 2026](https://doi.org/10.64898/2026.10.23.761425) | J. Andrew Amburn (University of Tennessee at Knoxville) | 较新 · 0 次 | 作者摘要原句：“In matched comparisons with eight released prediction methods, AltereGO achieved significantly improved ranking capabilities AUPRC in every comparison and significantly better F max and S min in six.” |
| [DPFunc](https://github.com/CSUBioGroup/DPFunc) | 备选 | 结合结构域与三维结构信息的深度学习 GO 预测工具。 | [Nature Communications 2025](https://doi.org/10.1038/s41467-024-54816-8) | Min Li (Central South University) | 较新 · 81 次 | 作者摘要原句：“In this study, we propose a deep learning-based solution, named DPFunc, for accurate protein function prediction with domain-guided structure information.”；GitHub 最后提交 2026-03 |
| [SPROF-GO](https://github.com/biomed-AI/SPROF-GO) | 备选 | 结合蛋白语言模型特征与基于同源的标签扩散算法预测 GO 条目。 | [Briefings in Bioinformatics 2023](https://doi.org/10.1093/bib/bbad117) | Huiying Zhao (Sun Yat-sen University) +1 | 成熟 · 107 次 | 作者摘要原句：“Due to the explosive growth of proteins in sequence databases and the diversity of their functions, it remains challenging to fast and accurately predict protein functions from sequences alone.”；GitHub 最后提交 2024-07 |
| [TALE](https://github.com/Shen-Lab/TALE) | 备选 | 用 Transformer 把序列和 GO 标签联合嵌入，因此能为很少被注释的条目排序。 | [Bioinformatics 2021](https://doi.org/10.1093/bioinformatics/btab198) | Yang Shen (Texas A&M University) | 成熟 · 178 次 | 作者摘要原句：“Combining TALE and a sequence similarity-based method, TALE+ outperformed competing methods when only sequence input is available.”；GitHub 最后提交 2024-12 |
| [CAFA3 assessment](https://biofunctionprediction.org/cafa/) | 参考 | 蛋白功能预测方法的社区评测。 | [Genome biology 2019](https://doi.org/10.1186/s13059-019-1835-8) | Iddo Friedberg (Iowa State University) | 标准 · 561 次 | 作者摘要原句：“We conclude that while predictions of the molecular function and biological process annotations have slightly improved over time, those of the cellular component have not.” |

从社区评测的长期结果来看，机器学习功能预测仍存在明确的能力边界。CAFA3 的系统评估表明，分子功能与生物过程注释的预测水平较早期略有提升，细胞组分注释未见提升，表现最好的方法仍有很大改进空间（doi:10.1186/s13059-019-1835-8）。机器学习得到的 GO 只能当候选。在下游分析中，应将其与框架 F1 产出的注释分列管理，以便按证据等级随时筛选与复核。