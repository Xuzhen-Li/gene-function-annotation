# 第 20 章 实例：葡萄蛋白走 F1 框架加 F8 加件

本章依据 [`examples/plant_sim/01_vitis_s1_s7/plan.md`](../../examples/plant_sim/01_vitis_s1_s7/plan.md) 的教学计划，逐步演练葡萄蛋白的功能注释流程。输入蛋白取自模拟的葡萄结构发布版（Vitis_sim.v0.1，自报结构等级 L1）。本例重在梳理决策顺序。所用数据仅作教学演示，不对应真实数字。

## 20.1 框架选择

本次演练以 F1 框架作为主干流程，组合运行 DIAMOND、eggNOG-mapper 和 InterProScan 三个工具，并将目标等级设为 F-L1。流程同时搭配 F8 加件，用于处理 NLR 候选。该加件属于可选配置。是否运行 F8，不构成达成 F-L1 等级的门槛。

![Grapevine](../../figures/external/P_vitis_airen_vine.jpg)

*图：葡萄（Vitis vinifera ‘Airén’）植株，本书的教学实例物种。图片：[Airén vine.jpg](https://commons.wikimedia.org/wiki/File:Airén_vine.jpg)，BodegasAmbite，公有领域，来自 Wikimedia Commons。*

## 20.2 各阶段

整个演练共分七个阶段，各步之间有清晰的递进与门槛关系。流程从 F0 蛋白检查起步。若 BUSCO 蛋白模式的评估结果很差，应直接退回结构注释，暂停后续功能分析。通过前置检查后，流程运行 F1 框架下的 F1a、F1b 和 F1c 三个子阶段，分别依托相似性比对、直系同源转移和特征签名识别收集功能证据，再汇总为每个基因一行的合并表。随后可按需执行 F8 阶段筛选 NLR 候选，最后进入发布阶段生成发布目录，并对照 `docs/EVALUATION.md` 核验 F-L0 和 F-L1 门槛。下表列出各阶段的工具、产出与设计依据。

| 序号 | 阶段 | 工具 | 产出 | 为什么 |
|---|---|---|---|---|
| 1 | F0 蛋白检查 | BUSCO 蛋白模式 | 带谱系的 BUSCO 汇总 | 结果很差就退回结构注释（[doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199)） |
| 2 | F1a 相似性 | DIAMOND 比 Swiss-Prot | `function/diamond/` | 校对库匹配给出的名称错误率最低（[doi:10.1371/journal.pcbi.1000605](https://doi.org/10.1371/journal.pcbi.1000605)） |
| 3 | F1b 直系同源 | eggNOG-mapper，EGGNOG_TAX_SCOPE 设为所属类群 | `function/emapper/` | 通过直系同源转移 GO、KEGG 和 COG（[doi:10.1093/molbev/msab293](https://doi.org/10.1093/molbev/msab293)） |
| 4 | F1c 特征签名 | InterProScan | `function/interpro/` | 结构域、位点和成员数据库签名（[doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)） |
| 5 | 合并 | `pipeline/F_merge_tables.py` | `merged_function_table.tsv` | 每个基因一行；行数接近蛋白数 |
| 6 | F8 NLR 初筛 | InterProScan 过滤，可选 HRP | `nlr_candidates.tsv` | 抗病基因窗口的候选；用 `pipeline/F8b_nlr_to_families.py` 转换后可回馈结构叠加层 S7 |
| 7 | 发布 | `pipeline/F_release.sh` | `function/release/<TAG>/` | 门槛 F-L0 和 F-L1 见 `docs/EVALUATION.md` |

## 20.3 要点

F1 之所以被定为默认框架，在于它组合的三个工具能够给出三种相互独立的功能证据。具体执行时，脚本名与框架名各自独立。以 `F2_eggnog.sh` 为例，该脚本指代 F1 框架的第 2 步，与快速框架 F2 属于两套编号，调用与排错时应注意区分。

对于 F8 模块的输出，同样需要把握其边界。该阶段产出的只是一份候选列表，不能直接等同于人工校对的 NLR 集。这些候选可回到结构注释环节继续校对。除本章的葡萄实例外，另外两个教学例子见 `examples/plant_sim/02_oryza_s1/` 和 `examples/plant_sim/03_solanum_s11/`，可供读者对照演练。