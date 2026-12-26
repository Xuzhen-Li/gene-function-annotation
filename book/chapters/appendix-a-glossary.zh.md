# 附录 A 术语表

基因组功能注释涵盖序列特征预测、本体归类、同源推断与富集检验等环节，分析报告常并行出现来自不同数据库与工具体系的缩略语。本附录整理全书高频术语的定义与出处，覆盖完整度评估、人工校对参考库、本体与通路编号、证据代码、结构域与信号肽识别，以及植物免疫受体与跨基因组同源分组。不同体系对概念边界的界定各有侧重。解读注释输出时，应核对来源数据库与证据级别，分清人工校对记录与自动预测标签。

| 术语 | 含义 | 出处 |
|---|---|---|
| BUSCO (protein mode) | 用某谱系的保守单拷贝直系同源基因检查蛋白组完整度。 | [doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199) |
| ECO | 证据与结论本体：描述注释背后证据类型的术语。 | [doi:10.1093/nar/gkab1025](https://doi.org/10.1093/nar/gkab1025) |
| Enrichment | 检验一个基因列表是否比背景更常带某个标签。 | [doi:10.1186/gb-2010-11-2-r14](https://doi.org/10.1186/gb-2010-11-2-r14) |
| GO | 基因本体：描述基因功能的资源，定期更新。 | [doi:10.1093/nar/gkaf1292](https://doi.org/10.1093/nar/gkaf1292) |
| GO-CAM | GO 因果活动模型：把 GO 注释连成通路模型。 | [doi:10.1093/nar/gkaf1292](https://doi.org/10.1093/nar/gkaf1292) |
| IEA | 电子注释推断：机器预测使用的证据代码。 | `README.md (Cross-cutting pitfalls)` |
| InterPro signature | 成员数据库提供的预测模型（HMM、模式），定义家族、结构域或位点。 | [doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082) |
| KO | KEGG 直系同源编号：把基因连到通路图的通用标识。 | [doi:10.1093/nar/gkae909](https://doi.org/10.1093/nar/gkae909) |
| MapMan bin | MapMan4 植物蛋白分类中的一个类别。 | [doi:10.1016/j.molp.2019.01.003](https://doi.org/10.1016/j.molp.2019.01.003) |
| NLR | 含核苷酸结合位点和富亮氨酸重复的植物免疫受体蛋白。 | [doi:10.1104/pp.19.01273](https://doi.org/10.1104/pp.19.01273) |
| Orthogroup | OrthoFinder 在所比较基因组间推断出的一组基因；F7 框架对每个直系同源组注释一条代表序列。 | `docs/SCENARIOS_FUNCTIONAL.md (frame F7)` |
| Signal peptide | 控制蛋白分泌和转运的 N 端短序列。 | [doi:10.1038/s41587-021-01156-3](https://doi.org/10.1038/s41587-021-01156-3) |
| Swiss-Prot | UniProtKB 中人工校对的部分。 | [doi:10.1371/journal.pcbi.1000605](https://doi.org/10.1371/journal.pcbi.1000605) |

上表中的多项概念依赖准确的演化关系判别。BUSCO (protein mode) 依靠谱系保守的单拷贝直系同源基因衡量蛋白组完整度，KO 借助直系同源编号将基因连入通路图，Orthogroup 则是 OrthoFinder 在多基因组比较中推断出的同源基因集合，在 F7 框架下会对每个直系同源组注释一条代表序列。解析这类输出时，必须区分直系同源、旁系同源与异源同源。三者的演化成因并不相同。直系同源基因源于共同祖先，随物种形成事件分化，通常作为跨物种功能迁移的基准；旁系同源基因源于基因复制事件，复制拷贝之间容易出现功能分化或冗余；异源同源基因缺乏共同祖先，由独立演化形成相近功能，无法通过序列同源检索直接推断。下图以基因复制、物种形成和独立演化为线索，直观区分这三类关系。

![Orthologs, paralogs and analogs](../../figures/external/SCH_GFA_02_ortholog_paralog_analog.png)

*图：直系同源、旁系同源和异源同源，由基因复制和物种形成事件区分。图片：[Ortholog paralog analog examples.svg](https://commons.wikimedia.org/wiki/File:Ortholog_paralog_analog_examples.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*