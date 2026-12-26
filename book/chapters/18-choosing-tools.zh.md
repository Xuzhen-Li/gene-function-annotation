# 第 18 章 怎么选框架和加件

功能注释应当先定框架，再选加件。按照本仓库主页“默认路线”与 [`docs/SCENARIOS_FUNCTIONAL.md`](../../docs/SCENARIOS_FUNCTIONAL.md) 的要求，每个发布版都须明确声明一套完整的注释框架，并将各类加件单独列出。核心框架决定全蛋白组的基础证据覆盖，加件则面向可读名称、通路绘图或特定家族分类，二者分开记录可以避免混淆注释等级。下表复述了不同场景下的框架与加件选择，并补齐了首选工具背后的文献证据及主要检查项。

| 情况 | 框架或加件 | 工具 | 理由（出处） | 主要检查 |
|---|---|---|---|---|
| 默认的论文发布 | F1 | DIAMOND 比 Swiss-Prot、eggNOG-mapper、InterProScan | 三条独立证据：校对库相似性（[doi:10.1038/s41592-021-01101-x](https://doi.org/10.1038/s41592-021-01101-x)）、直系同源转移（[doi:10.1093/molbev/msab293](https://doi.org/10.1093/molbev/msab293)）、特征签名（[doi:10.1093/bioinformatics/btu031](https://doi.org/10.1093/bioinformatics/btu031)） | 合并表行数接近蛋白数（`examples/plant_sim/01_vitis_s1_s7/plan.md`） |
| 快速初筛 | F2 | eggNOG-mapper，可选 KofamScan | eggNOG 6.0 覆盖 12,535 个参考物种（[doi:10.1093/nar/gkac1022](https://doi.org/10.1093/nar/gkac1022)）；Kofam 使用自适应阈值（[doi:10.1093/bioinformatics/btz859](https://doi.org/10.1093/bioinformatics/btz859)） | 不要把 F2 当作已跑过 InterProScan 来发布（主页“所需数据”） |
| 从头组装转录组的肽段 | F3 EnTAP 或 F5 Trinotate | EnTAP、Trinotate | EnTAP 为非模式真核生物的从头转录组设计（[doi:10.1111/1755-0998.13106](https://doi.org/10.1111/1755-0998.13106)） | 在 METHODS 中写明所用框架 |
| 多个基因组的面板 | F7 | OrthoFinder，再对代表序列跑 F1 | 标准化直系同源评测（[doi:10.1038/nmeth.3830](https://doi.org/10.1038/nmeth.3830)）；OrthoFinder 3 准确度提升（[doi:10.1101/2025.07.15.664860](https://doi.org/10.1101/2025.07.15.664860)） | 标签对应直系同源组代表序列，不是每个基因 |
| 需要可读名称 | F4 加件 | AHRD | 名称是展示层（主页“所需数据”） | 名称本身不提高等级 |
| 计划画 MapMan 图 | F6 加件 | Mercator4 | 植物蛋白分类框架（[doi:10.1016/j.molp.2019.01.003](https://doi.org/10.1016/j.molp.2019.01.003)） | 只有计划画 MapMan 图时才跑（`docs/MERCATOR_WHEN.md`） |
| 有抗病或 NLR 研究主线 | F8 加件 | InterProScan 过滤、NLR-Annotator、NLRtracker | NLR 表达低、家族内序列相似度高，难以注释，NLR-Annotator 为此而建（[doi:10.1104/pp.19.01273](https://doi.org/10.1104/pp.19.01273)）；NLRtracker 附带经实验验证的植物 NLR 参考集（[doi:10.1371/journal.pbio.3001124](https://doi.org/10.1371/journal.pbio.3001124)） | InterProScan 初筛不等于人工校对的 NLR 集 |
| 转录因子或激酶 | F9 加件 | iTAK | 植物转录因子和激酶分类（[doi:10.1016/j.molp.2016.09.014](https://doi.org/10.1016/j.molp.2016.09.014)） | 只在需要该家族时使用 |

框架与加件各有明确边界。常规论文发布以 F1 为基准，借助校对库相似性、直系同源转移与特征签名三条独立证据相互印证；若因时间受限先用 F2 初筛，针对从头组装转录组肽段选用 F3 EnTAP 或 F5 Trinotate，或在多基因组面板中经由 F7 仅对直系同源组代表序列跑 F1，均须如实说明框架与标签的对应范围。F4、F6、F8 与 F9 这类加件只应按研究需要附加，AHRD 生成的可读名称不提升注释等级，InterProScan 初筛结果也不能等同于人工校对的 NLR 集合。下图按数据与时间给出了选择路径。

![Which frame to use](../../docs/figures/guide/function_frame_decision_v2.png)

*图：按数据与时间选择框架，再只加论文需要的加件（与第 18 章表格及 `docs/ROADMAP.md` 一致）。示意图，为本仓库绘制；可编辑 SVG：[`function_frame_decision_v2.svg`](../../docs/figures/guide/function_frame_decision_v2.svg)。*

## 权威度怎么看

各表标注的权威度按论文被引规模与发表时间分为四档。被引 500 及以上为标准，100 至 499 为成熟，不足 100 且于 2023 年及以后发表为新近，不足 100 且发表更早则为小众。这一分级只衡量论文被引的广度。高被引不代表工具在你的蛋白组上更准，像 UniProt、InterPro、KEGG 和 Cytoscape 这类数据库与通用工具会从所有领域获得引用，其被引总量反映的是使用面，不能直接等同于具体蛋白组的注释精度。

判断准确度，更应看社区评测。CAFA3 的评测结果表明，最好的方法虽然明显优于基线，但整体仍有很大改进空间（[doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)）。下图绘出了目录条目的发表年份与被引数分布，读图时可将权威度作为使用广度的参考，准确度仍以独立评测为准。

![Publication year against citations](../../docs/figures/guide/function_catalog_year_citations_v2.png)

*图：184 条有论文的目录条目的发表年份与 OpenAlex 被引数；菱形为本仓库默认工具。数据库和通用工具会从各个领域获得引用；被引数不代表在你的蛋白组上的准确度。数据：`catalog/SOFTWARE_AUTHORITY.tsv`；脚本 `docs/figures/guide/src/make_catalog_charts.py`。*

## 加新工具前要问的问题

向流程中增补新工具，先要核查证据增量。引入前须判断它能否带来新的证据类型，在相似性、签名、直系同源、结构或语言模型之中补上空缺，还是仅仅重复 F1 已有的证据。其次要问它有没有独立评测。相比只有作者自评的结果，CAFA 与 Quest for Orthologs 这类社区独立评测更能支撑选型决策。

输出规范与数据合规同样需要把关。使用新工具前，必须先查明它的输出带什么证据代码，并依照主页“通用注意事项”的规定，让机器预测一律保持 IEA。发布前还须确认所依赖的数据库版本能否完整记录，以及对应许可是否允许再分发。主页中 KEGG 的再分发目前仍标为待确认，涉及这类许可尚未明晰的数据库时，公开发布前务必先行核实。