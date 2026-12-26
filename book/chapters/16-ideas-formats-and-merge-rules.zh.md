# 第 16 章 想法、格式与合并规则

本章整理功能注释流程中相关的思路、文件格式与总表合并规则，对应仓库内[主页第 15 节](../../README.zh.md#section-15)的文字说明、评测要点，以及附带论文、实验室、权威度与评价的完整工具表。不同思路依赖的输入数据各有差异，实际准备时可查阅[按场景列出的数据需求](../../README.zh.md#data-needs)。完成实测前，框架 F1 保持不变。无论上游采用何种证据组合，最终合并产物仍为 `merged_function_table.tsv`，每条合并记录均须保留给出 GO 词条的来源，并将机器预测统一标为 IEA。

![Three F1 evidence lines merged into one row](../../docs/figures/guide/function_evidence_merge_v2.png)

*图：一条蛋白的三条 F1 证据如何合成 `merged_function_table.tsv` 中的一行：每个 GO 词条都保留给出它的来源，机器预测一律标 IEA。数值取自 `testdata/function_aggregate/expected/merged_function_table.tsv` 中的模拟测试行 FAKE_g0001，不是真实基因；示意图，为本仓库绘制。*

功能注释若要支持溯源与复用，必须同时规范证据编码与文件格式。Evidence & Conclusion Ontology (ECO, 2022)、GO Annotation File (GAF 2.2) format 与 GO-CAM 在这一环节彼此互补。每条 GO 注释均须附带 ECO 证据代码，用以标明背后的证据类型并映射至 GO 证据体系。对外发布常规注释时，采用制表符分隔的 GAF 2.2 格式记录基因与 GO 的关联及证据代码。扁平表格难以表达因果关系。若涉及经人工审校的通路，尤其是经人工整理的葡萄通路，目标格式应转向 GO-CAM，将平铺的 GO 注释连接为结构化的因果活性模型。

坚持保留证据代码，是因为自动转移功能标签容易引入误标。针对错误成因与特异性控制，本章收录了三项互补的参考资料。Misannotation in enzyme superfamilies 量化了酶超家族中转移分子功能标签的错误率，阐明了转移标签出错的机理，并论证了保留证据代码与优先采用人工审校资源的必要性。CAFA lessons (idea) 汇集了 CAFA 社区评测的持续观察，指出对背景知识有限的蛋白做 GO 预测依然困难，机器学习给出的 GO 仅可作为电子注释证据（IEA）发布。条目特异性层级同样需要权衡。GO specificity balance (Genome Res 2026) 探讨了如何在序列语言模型预测中平衡 GO 条目特异度，为注释流程把握 GO 条目的特异性层级提供了依据。

除传统同源转移与序列模型外，近年还出现了用大语言模型代理辅助功能注释的新尝试，具体包括 GeneAgent、LLM-assisted Reactome annotation 与 Agentic AI for gene function across genomes 三种可替代方案。这些工作都试图通过外部核验或结构化约束降低模型幻觉：GeneAgent 结合领域数据库做基因集分析并支持自我核验，LLM-assisted Reactome annotation 利用 LLM/RAG 生成代谢通路注释草稿供审定员复核，Agentic AI for gene function across genomes 则由 GO 审定团队采用受控模式（schema）与校验器搭建跨基因组基因功能智能体工作流。这类方法目前仅处于方案阶段。实际使用时必须保留人工审核。下表汇集了上述九项条目的文献、实验室、权威度与评价详情，便于对照查阅。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [Evidence & Conclusion Ontology (ECO, 2022)](https://evidenceontology.org/) | 思路 | 描述注释背后证据类型的标准本体（可映射至 GO 证据代码）。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab1025) | Michelle Gwinn Giglio (University of Maryland, Baltimore) | 小众 · 62 次 | 论文摘要：“Here we report on recent updates to the ECO ontology itself as well as associated resources that are available through this project.” |
| [GO Annotation File (GAF 2.2) format](https://geneontology.org/docs/go-annotation-file-gaf-format-2.2/) | 思路 | 记录基因与 GO 关联及证据代码的标准制表符分隔格式（GAF 2.2）。 | 无文章 | — | 无论文 | 无摘要或仓库说明可引；见原文 |
| GO specificity balance (Genome Res 2026) | 思路 | 探讨如何在序列语言模型预测中平衡 GO 条目特异度的论文（Genome Res 2026）。 | [Genome Research 2026](https://doi.org/10.1101/gr.280816.125) | Bin Liu (Beijing Institute of Technology) | 较新 · 1 次 | 作者摘要原句：“Our model consistently outperforms state-of-the-art methods by 5%-15% across all specificity levels and on both a benchmark data set and an independent test set, demonstrating robust generalization.” |
| [CAFA lessons (idea)](https://biofunctionprediction.org/cafa/) | 思路 | 社区评测（CAFA）持续表明，对背景知识有限的蛋白做 GO 预测依然困难；机器学习给出的 GO 仅可作为电子注释证据（IEA）发布。 | 无文章 | — | 无论文 | 无摘要或仓库说明可引；见原文 |
| GeneAgent | 思路 | 结合领域数据库做基因集分析并支持自我核验的大语言模型智能体（LLM agent）。 | [Nature Methods 2025](https://doi.org/10.1038/s41592-025-02748-6) | Zhiyong Lu (National Institutes of Health) | 成熟 · 160 次 | 作者摘要原句：“Here we present GeneAgent, an LLM-based AI agent for gene-set analysis that reduces hallucinations by autonomously interacting with biological databases to verify its own output.” |
| LLM-assisted Reactome annotation | 思路 | 利用 LLM/RAG 生成代谢通路注释草稿供审定员复核的方法（预印本）。 | [bioRxiv (Cold Spring Harbor Laboratory) 2025](https://doi.org/10.64898/2025.12.20.695723) | Guanming Wu (Oregon Health & Science University) | 较新 · 4 次 | 论文摘要：“We developed an LLM workflow that can assist curators in adding new genes to existing pathways and refining the functional annotations of existing ones.” |
| Agentic AI for gene function across genomes | 思路 | GO 审定团队采用受控模式（schema）与校验器构建的跨基因组基因功能智能体工作流（Zenodo 记录）。 | [Zenodo (CERN European Organization for Nuclear Research) 2026](https://doi.org/10.5281/zenodo.18904049) | Chris Mungall (Lawrence Berkeley National Laboratory) | 较新 · 0 次 | 无摘要或仓库说明可引；见原文 |
| Misannotation in enzyme superfamilies | 思路 | 量化了酶超家族中转移分子功能标签的错误率；论证了保留证据代码并优先采用人工审校资源的必要性。 | [PLoS Computational Biology 2009](https://doi.org/10.1371/journal.pcbi.1000605) | Patricia Clement Babbitt (QB3) | 标准 · 842 次 | 无摘要或仓库说明可引；见原文 |
| [GO-CAM](https://geneontology.org/docs/gocam-overview/) | 思路 | 将 GO 注释连接为结构化的因果活性模型；对于经人工整理的葡萄通路，是超越扁平 GAF 表格的目标格式。 | [Nature Genetics 2019](https://doi.org/10.1038/s41588-019-0500-1) | Paul D. Thomas (University of Southern California) | 成熟 · 148 次 | 无摘要或仓库说明可引；见原文 |