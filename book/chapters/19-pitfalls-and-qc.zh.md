# 第 19 章 常见问题与质控

功能注释位于基因组分析链条的末端，上游序列质量、数据库版本和统计假设的任何偏差都会在结果中累积放大。质控须贯穿全流程。本章先界定本仓库的职责边界与内部编号体系，再回顾文献中反复出现的注释误区，最后给出可供逐项核验的质控清单。

## 19.1 仓库已列出的问题

主页“蛋白之外还需要的数据”一节和 `docs/EVALUATION.md` 集中记录了本仓库使用过程中最易混淆的规则。本流程不找基因、不做 soft-mask、不建 TE 库，也不改 GFF，这些工作分别属于 gene-structure-annotation 或 TE-Lib。结构术语同样需要区分。Foldseek、DeepFRI 和 AlphaFold DB 中提到的 structure 均指蛋白三维结构，与基因组上的基因结构无关。

阅读 METHODS 文档时，四套外观相近的编号必须逐一分清：框架编号包括 F1、F2、F3 与 F5；脚本文件名独立于框架层级，例如 `F2_eggnog.sh` 实际是 F1 框架里的一步；工具卡记作 F1a、F1b 与 F1c；质量门槛则编为 Gate-F1 至 F7。执行默认 F1 流程时，InterProScan 的计算开销往往偏高，整体运行很慢。在验收层面，F-L1 代表验收标准，与截止时间无关。可选植物加件（F4、F6、F8、F9）本身也不会提高等级。

进入结果汇总阶段，合并产物固定为 `merged_function_table.tsv`，机器预测产生的 GO 和 EC 注释均须保持 IEA，避免与人工校对结果混杂。若启用 F7 框架，注释对象仅限直系同源组代表序列，不逐一处理每个基因。下游富集分析必须明确背景。常规做法是直接采用完整的发布基因集。

## 19.2 文献中的问题

在酶超家族的功能注释中，过度预测是最普遍的失误，典型表现为依据弱匹配强行转移具体分子功能。已有基准研究表明，人工校对的 Swiss-Prot 错误接近 0%，而 NR、TrEMBL 和 KEGG 的平均错误率为 5% 至 63%（[doi:10.1371/journal.pcbi.1000605](https://doi.org/10.1371/journal.pcbi.1000605)）。合并比对结果时，应优先采纳校对过的匹配，并保留证据代码。细胞组分预测同样存在明显短板。CAFA3 评测显示细胞组分预测没有进步（[doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)），任何定位结论都应交由专门的定位工具（SignalP、TargetP、DeepLoc）得出。此外，GO 条目的特异性不平衡，宽泛条目远比具体条目容易预测，导致具体条目整体偏少（[doi:10.1101/gr.280816.125](https://doi.org/10.1101/gr.280816.125)）。

![Error propagation in functional annotation and QC checkpoints](../../figures/external/GFA_19_S02_error_propagation_qc_checkpoints.png)

*图：功能注释中的错误传播链与关键质控拦截点。上游基因结构错误（如融合或截短模型）或公共数据库遗留误注经自动化同源传递（IEA）在多物种间放大，最终导致下游富集分析出现假阳性；需在上游模型核查、证据代码与结构域覆盖度过滤以及富集基因抽查三处设卡拦截。示意图，为本仓库绘制。*

在 RNA-seq 富集分析中，长基因和高表达基因更容易被判为差异表达，分析时必须对此进行校正（[doi:10.1186/gb-2010-11-2-r14](https://doi.org/10.1186/gb-2010-11-2-r14)）。富集结果还需要处理列表冗余。面对几百个彼此重叠的 GO 条目，应当先做归纳精简，避免原样罗列全部重叠条目（[doi:10.1371/journal.pone.0021800](https://doi.org/10.1371/journal.pone.0021800)）。

不同注释来源推导出的直系同源结果明显不同（[doi:10.1093/bioinformatics/btaf365](https://doi.org/10.1093/bioinformatics/btaf365)），上游结构注释的质量会直接牵动后续比较分析。分析记录必须写明结构发布标签。当输入蛋白组存在不完整、错误序列、片段化或融合等缺陷时，需要在注释前进行系统评估，下图展示了 OMArk 在模拟缺陷蛋白组上的评估结果及其与 BUSCO 在完整度上的对照。

![OMArk on simulated proteomes](../../figures/external/omark2024_fig3_simulated_proteomes.jpg)

*图：在模拟了不完整、错误序列、片段化和融合的蛋白组上，OMArk 的评估结果，完整度部分与 BUSCO 对照。引自 Nevers et al. 2025，《Nature Biotechnology》，图 3，[doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w)，CC BY 4.0，未作修改。*

## 19.3 质控清单

下表按分析流程汇总了六项质控检查，覆盖输入蛋白组完整度与一致性、合并表完整性、版本记录、证据代码及富集背景，同时列明对应工具、出问题的表现与出处。运行结束后应逐项对照核验。

| 检查 | 工具 | 出问题的表现 | 出处 |
|---|---|---|---|
| 输入蛋白组完整度（F0） | BUSCO 蛋白模式 | 完整度低：退回结构注释 | [doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199) |
| 输入一致性（可选） | OMArk | 大量不一致或污染蛋白 | [doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w) |
| 合并完整性 | `pipeline/F_merge_tables.py` | 行数与蛋白数差距大；丢弃未记录 | `examples/plant_sim/01_vitis_s1_s7/plan.md` |
| 版本 | METHODS | 数据库与比对器版本缺失或不匹配 | 主页“所需数据” |
| 证据代码 | 合并表 | 预测 GO 未标 IEA | [doi:10.1093/nar/gkab1025](https://doi.org/10.1093/nar/gkab1025)；主页 |
| 富集背景 | clusterProfiler 或 GOseq | 用子集作背景未说明；未处理长度偏差 | [doi:10.1186/gb-2010-11-2-r14](https://doi.org/10.1186/gb-2010-11-2-r14) |

质控通过后即进入验收判定。完整的验收等级和门槛见 [`docs/EVALUATION.md`](../../docs/EVALUATION.md) 和 [`docs/EVALUATION_CHECKLIST.md`](../../docs/EVALUATION_CHECKLIST.md)。