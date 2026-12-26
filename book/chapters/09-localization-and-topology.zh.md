# 第 9 章 定位与拓扑

蛋白的定位决定其功能边界。在全基因组功能注释中，信号肽识别、跨膜拓扑结构预测与亚细胞定位判定通常作为 F1+ 阶段的附加分析项，对应仓库[主页第 8 节](../../README.zh.md#section-8)整理的工具说明、原始论文、实验室信息、权威度档位、文献评价与评测要点。新合成的多肽链往往携带 N 端靶向肽或疏水跨膜区段，借此进入内质网和高尔基体构成的分泌途径，或定位于质体、线粒体与细胞核等区室。结合这些定位与拓扑证据，才能把序列相似性注释落到具体的细胞区室和膜作用场景中。

这类预测对输入数据的要求很低。运行 SignalP、TargetP 等工具时，通常只需准备蛋白序列，完整清单可对照[按场景列出的数据需求](../../README.zh.md#data-needs)。结果管理上应坚持单表整合：所有定位与拓扑输出都作为 F1+ 附加列直接并入功能注释总表，不要另建第二张主表，以免后续按分泌特征或膜区段筛选基因时出现编号错位。

![Secretory pathway organelles](../../figures/external/SCH_GFA_06_secretory_pathway_organelles.png)

*图：分泌途径涉及的细胞器，许多亚细胞定位预测的背景。图片：[Organelles of the Secretory Pathway.png](https://commons.wikimedia.org/wiki/File:Organelles_of_the_Secretory_Pathway.png)，Holly Fischer, University of Michigan，CC BY 3.0，来自 Wikimedia Commons。*

围绕分泌途径与膜系统归属，常用预测工具可分为信号肽与拓扑、细胞器定位以及植物分泌组三组。信号肽与跨膜拓扑必须互补判定。N 端信号肽的疏水核心与首个跨膜螺旋在理化特征上颇为接近，单靠一类算法容易把分泌蛋白误判为单次跨膜蛋白。因此默认用 SignalP 6.0 识别信号肽，再搭配一个跨膜拓扑工具区分真实的膜区段和内外朝向。SignalP 6.0 借助蛋白语言模型检测全部五类信号肽及其切割位点，并可直接应用于宏基因组数据。

![Signal peptide types](../../figures/external/GFA_09_S04_signalp6_five_signal_peptide_types_fig1.jpg)

*图：SignalP 6.0 区分的五类信号肽的区域结构。引自 Teufel et al. 2022，《Nature Biotechnology》，图 1，[doi:10.1038/s41587-021-01156-3](https://doi.org/10.1038/s41587-021-01156-3)，CC BY 4.0，未作修改。*

在跨膜拓扑预测环节，默认方案是 DeepTMHMM 或 TMbed。两款默认拓扑工具各有侧重。DeepTMHMM 基于深度学习蛋白语言模型，能够高精度识别并预测 α-螺旋和 β-桶两类膜蛋白的拓扑结构与胞内、胞外朝向。TMbed 基于 ProtT5 嵌入同时预测跨膜螺旋、β-桶和信号肽，在全蛋白组规模下运行很快，单台消费级台式机数小时内即可完成，其性能持平或优于依赖多序列比对（MSA）演化信息的传统方法。备选方案中，Phobius 同样支持联合预测跨膜拓扑结构与信号肽；基于 HMM 的 TMHMM 2.0 则仅用于复现历史文献中的旧表，常规新分析不必再用。

![Transmembrane topology](../../figures/external/GFA_09_S04_transmembrane_topology_tmem141.png)

*图：TMEM141 预测的跨膜拓扑，标出胞内和胞外朝向。图片：[TMEM141 Transmembrane Diagram.png](https://commons.wikimedia.org/wiki/File:TMEM141_Transmembrane_Diagram.png)，Doodlendoodle21，CC0，来自 Wikimedia Commons。*

从算法脉络看，信号肽与跨膜拓扑预测已由早期隐马尔可夫模型和常规深度神经网络转向蛋白语言模型。这一演进直接抬高了预测上限。借助大规模序列预训练表征，SignalP 6.0、DeepTMHMM 和 TMbed 无需构建耗时的多序列比对，即可捕捉更丰富的进化与结构上下文。在 SignalP 6.0 与 5.0 的基准对比中，新架构在信号肽检测与切割位点预测上的提升清晰可见，因此成为当前优先采用的默认工具。

![SignalP 6.0 performance](../../figures/external/signalp6_fig2_performance.jpg)

*图：SignalP 6.0 与 5.0 在信号肽检测和切割位点预测上的比较。引自 Teufel et al. 2022，《Nature Biotechnology》，图 2，[doi:10.1038/s41587-021-01156-3](https://doi.org/10.1038/s41587-021-01156-3)，CC BY 4.0，未作修改。*

第二组工具面向细胞器与全细胞亚细胞定位，包括 TargetP 2.0、LOCALIZER、DeepLoc 2.1 与 WoLF PSORT，彼此属于可替代方案。具体选型取决于目标区室。若需要覆盖多个亚细胞区室并判定膜蛋白类型，选用基于蛋白语言模型的 DeepLoc 2.1，其中规模更大的 ProtT5 模型较 ESM-1B 模型略有优势。在植物与病原互作分析中，LOCALIZER 专门预测植物蛋白和病原效应蛋白在叶绿体、线粒体及细胞核中的定位，在 652 个植物蛋白测试集上的叶绿体与线粒体靶向准确率高于对比方法；内置植物模型的 WoLF PSORT 可作为经典备选，拟南芥等植物体系的结果还可对照整合实验与预测数据的 SUBA3 数据库进行核对。当研究聚焦于质体与线粒体靶向时，优先采用 TargetP 2.0，它通过识别 N 端靶向肽区分分泌信号肽以及线粒体、叶绿体和其他质体、类囊体腔转运肽，其多类靶向信号识别的 ROC 表现见下图。

![TargetP 2.0 ROC curves](../../figures/external/targetp2_fig3_roc.jpg)

*图：TargetP 2.0 与其他方法识别信号肽以及线粒体、叶绿体和类囊体腔转运肽的 ROC 曲线。引自 Almagro Armenteros et al. 2019，《Life Science Alliance》，图 3，[doi:10.26508/lsa.201900429](https://doi.org/10.26508/lsa.201900429)，CC BY 4.0，未作修改。*

第三组工具服务于植物分泌组鉴定，由 SignalP 6.0 与 ApoplastP 按顺序串联构成。仅有信号肽预测还不够。植物蛋白经 SignalP 检出分泌信号肽后，仍可能滞留在内质网或高尔基体等胞内区室，需要继续用 ApoplastP 区分其是否真正定位于细胞外的质外体。ApoplastP 同样适用于病原效应蛋白分析，在效应蛋白质外体定位预测中达到 75% 的灵敏度与 5% 的假阳性率，将富含半胱氨酸分类器的准确率提升超过 13%。下表汇总了本章涉及的全部定位与拓扑预测工具，完整列出各自的角色定位、适用场景、原始论文、通讯作者实验室、权威度与文献评价。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [SignalP 6.0](https://services.healthtech.dtu.dk/services/SignalP-6.0/) | 默认（信号肽） | 基于蛋白语言模型预测全部五类信号肽的工具。 | [Nature Biotechnology 2022](https://doi.org/10.1038/s41587-021-01156-3) | Henrik Nielsen (Technical University of Denmark) | 标准 · 3441 次 | 论文摘要：“We introduce SignalP 6.0, a machine learning model that detects all five SP types and is applicable to metagenomic data.” |
| [TMHMM 2.0](https://services.healthtech.dtu.dk/services/TMHMM-2.0/) | 备选 | 基于 HMM 预测跨膜螺旋的工具。 | [Journal of Molecular Biology 2001](https://doi.org/10.1006/jmbi.2000.4315) | Anders Krogh (Technical University of Denmark) | 标准 · 14533 次 | 无摘要或仓库说明可引；见原文 |
| [Phobius](https://phobius.sbc.su.se/) | 备选 | 联合预测跨膜拓扑结构与信号肽的工具。 | [Journal of Molecular Biology 2004](https://doi.org/10.1016/j.jmb.2004.03.016) | Erik L. L. Sonnhammer (Karolinska Institutet) | 标准 · 2783 次 | 无摘要或仓库说明可引；见原文 |
| [WoLF PSORT](https://wolfpsort.hgc.jp/) | 备选 | 内置植物模型的亚细胞定位预测工具。 | [Nucleic Acids Research 2007](https://doi.org/10.1093/nar/gkm259) | Kenta Nakai (Korea Center for Disease Control and Prevention) | 标准 · 4718 次 | 无摘要或仓库说明可引；见原文 |
| [LOCALIZER](https://localizer.csiro.au/) | 备选 | 预测植物蛋白与病原效应蛋白在叶绿体、线粒体及细胞核定位的工具。 | [Scientific Reports 2017](https://doi.org/10.1038/srep44598) | Jana Sperschneider (Commonwealth Scientific and Industrial Research Organisation) | 标准 · 521 次 | 作者摘要原句：“LOCALIZER shows greater prediction accuracy for chloroplast and mitochondrial targeting compared to other methods for 652 plant proteins.” |
| [DeepLoc 2.1](https://services.healthtech.dtu.dk/services/DeepLoc-2.1/) | 备选 | 基于蛋白语言模型预测亚细胞定位与膜蛋白类型的工具。 | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae237) | Henrik Nielsen (Technical University of Denmark) | 成熟 · 290 次 | 作者摘要原句：“Notably, DeepLoc 2.1 outperforms existing models, with the larger ProtT5 model exhibiting a marginal advantage over the ESM-1B model.” |
| [TargetP 2.0](https://services.healthtech.dtu.dk/services/TargetP-2.0/) | 备选 | 预测 N 端靶向肽（信号肽、线粒体、叶绿体与类囊体转运肽）的工具。 | [Life Science Alliance 2019](https://doi.org/10.26508/lsa.201900429) | Arne Elofsson (Stockholm University) +1 | 标准 · 1263 次 | 论文摘要：“Here, we demonstrate this by presenting TargetP 2.0, a novel state-of-the-art method to identify N-terminal sorting signals, which direct proteins to the secretory pathway, mitochondria, and chloroplasts or other plastids.” |
| [DeepTMHMM](https://dtu.biolib.com/DeepTMHMM) | 默认拓扑（DeepTMHMM 或 TMbed） | 跨膜拓扑结构预测工具（预印本）。 | [bioRxiv (Cold Spring Harbor Laboratory) 2022](https://doi.org/10.1101/2022.04.08.487609) | Ole Winther (University of Copenhagen) | 标准 · 1984 次 | 作者摘要原句：“We introduce DeepTMHMM, a deep learning protein language model-based algorithm that can detect and predict the topology of both alpha helical and beta barrels proteins with unprecedented accuracy.” |
| [TMbed](https://github.com/BernhoferM/TMbed) | 默认拓扑（DeepTMHMM 或 TMbed） | 基于 ProtT5 嵌入预测跨膜螺旋、β-桶和信号肽；在全蛋白组规模下运行很快。 | [BMC Bioinformatics 2022](https://doi.org/10.1186/s12859-022-04873-x) | Michael Bernhofer (Technical University of Munich) | 成熟 · 122 次 | 作者摘要原句：“TMbed completes predictions for entire proteomes within hours on a single consumer-grade desktop machine at performance levels similar or better than methods, which are using evolutionary information from multiple sequence alignments (MSAs) of protein …”；GitHub 最后提交 2026-02 |
| [ApoplastP](https://apoplastp.csiro.au/) | 备选 | 预测植物蛋白或效应蛋白是否定位于质外体；构建分泌组时可与 SignalP 互补。 | [New Phytologist 2017](https://doi.org/10.1111/nph.14946) | Jana Sperschneider (Commonwealth Scientific and Industrial Research Organisation) | 成熟 · 225 次 | 作者摘要原句：“ApoplastP predicts apoplastic localization in effectors with a sensitivity of 75% and a false positive rate of 5%, improving the accuracy of cysteine-rich classifiers by > 13%.” |
| [SUBA3](https://suba.live/) | 备选 | 整合实验与预测的拟南芥亚细胞定位数据库；用于核对植物定位预测。 | [Nucleic Acids Research 2012](https://doi.org/10.1093/nar/gks1151) | A. Harvey Millar (The University of Western Australia) | 成熟 · 318 次 | 无摘要或仓库说明可引；见原文 |