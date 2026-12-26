# Preface

This book is a companion study guide for the functional annotation of plant proteomes, written alongside the gene-function-annotation repository. Following the workflow from start to finish, it explains what each step does, why it is needed, which tools exist for it, and how to judge the output. The runnable frames (F1, F2, F3, F5, F7), add-ons, and acceptance levels remain governed by the repository itself, as specified in [`README.md`](../../README.md), [`docs/ROADMAP.md`](../../docs/ROADMAP.md), and [`docs/EVALUATION.md`](../../docs/EVALUATION.md). The book leaves the default frame unchanged.

![Functional annotation route](../../docs/figures/guide/function_route_map_v2.png)

*Figure. The functional annotation route of this repository: F0 protein QC, frame F1 (DIAMOND against Swiss-Prot, eggNOG-mapper, InterProScan), merge into `merged_function_table.tsv`, function QC and release. Optional add-ons (F4, F6, F8, F9) join at merge; the other frames (F2, F3, F5) and the F7 panel entry also rejoin at merge. Schematic drawn for this repository from `docs/ROADMAP.md` and README; editable SVG: [`function_route_map_v2.svg`](../../docs/figures/guide/function_route_map_v2.svg).*

## How to read it

The book opens with conceptual foundations. Chapter 1 introduces the three ways protein function is inferred, reviews the vocabularies (GO, KEGG, MapMan) and evidence codes, and explains why annotation errors spread. Chapters 2 to 16 track the type sections of the README catalog, one chapter per section. Each follows a consistent structure: it begins with the corresponding section notes from the README, lists every tool with its paper, lab, tier, and a short evaluation, and closes with the benchmark evidence for that step.

The final four chapters move from individual steps to the complete workflow. Chapter 17 covers visualization, Chapter 18 explains how to choose a frame and add-ons, and Chapter 19 collects common pitfalls and quality checks. Chapter 20 applies the full sequence to the grapevine teaching example in `examples/plant_sim/01_vitis_s1_s7/`. Appendix A provides a glossary for quick reference.

![Grapevine](../../figures/external/P_vitis_airen_vine.jpg)

*Figure. A grapevine (Vitis vinifera ‘Airén’), the example species of this book. Image: “Airén vine.jpg” by BodegasAmbite, public domain, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Airén_vine.jpg).*

## Sources and how claims are marked

Every statement in the book cites either a paper by DOI or a file in this repository. Any quotation marked “Authors:” reflects a claim made by the tool authors in their own abstract and does not constitute an independent result. Independent evidence comes from community assessments such as CAFA3 ([doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)) and Quest for Orthologs ([doi:10.1038/nmeth.3830](https://doi.org/10.1038/nmeth.3830)). Tool tiers and citation counts were retrieved from OpenAlex on 2026-11-25. A high citation count signals broad adoption; it does not mean a tool is the most accurate. More detailed Chinese teaching notes on the repository workflow are available in [`docs/zh/`](../../docs/zh/README.md).