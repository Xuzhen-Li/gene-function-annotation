# Chapter 20. Worked example: grapevine proteins through frame F1 and add-on F8

This chapter follows the teaching plan in [`examples/plant_sim/01_vitis_s1_s7/plan.md`](../../examples/plant_sim/01_vitis_s1_s7/plan.md) to trace a full functional annotation run on grapevine proteins. The input proteins come from a simulated grapevine structure release (Vitis_sim.v0.1, self-declared structure grade L1). The exercise focuses on the order of decisions. Because the dataset is simulated, the outputs demonstrate workflow logic and do not represent real numbers.

## 20.1 The chooser decision

For this run, the flow tool selects frame F1 as the primary pipeline, combining DIAMOND, eggNOG-mapper, and InterProScan toward a target grade of F-L1. It pairs that core pipeline with add-on F8 to screen for NLR candidates. Add-ons remain optional. They are not F-L1 gates, so omitting F8 leaves grade eligibility unchanged.

![Grapevine](../../figures/external/P_vitis_airen_vine.jpg)

*Figure. A grapevine (Vitis vinifera ‘Airén’), the example species of this book. Image: “Airén vine.jpg” by BodegasAmbite, public domain, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Airén_vine.jpg).*

## 20.2 The stages

The workflow proceeds through seven ordered stages governed by clear checkpoints. Execution opens with F0 protein sanity, running BUSCO in protein mode on the input sequences; a catastrophic result stops downstream annotation and sends the dataset back to structure. After the protein set clears that check, frame F1 collects evidence across three tracks (F1a similarity, F1b orthology, and F1c signatures) and merges them into a single table with one row per gene. When enabled, stage F8 filters candidate NLR loci for disease-gene windows, and the final release stage packages the finished files against the F-L0 and F-L1 gates specified in `docs/EVALUATION.md`. The table below lists the tools, outputs, and rationale for each stage.

| No. | Stage | Tools | Output | Why |
|---|---|---|---|---|
| 1 | F0 protein sanity | BUSCO protein mode | BUSCO summary with lineage | A catastrophic result goes back to structure ([doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199)) |
| 2 | F1a similarity | DIAMOND against Swiss-Prot | `function/diamond/` | Curated hits give names with the lowest error rate ([doi:10.1371/journal.pcbi.1000605](https://doi.org/10.1371/journal.pcbi.1000605)) |
| 3 | F1b orthology | eggNOG-mapper with EGGNOG_TAX_SCOPE set to the clade | `function/emapper/` | GO, KEGG and COG transfer through orthology ([doi:10.1093/molbev/msab293](https://doi.org/10.1093/molbev/msab293)) |
| 4 | F1c signatures | InterProScan | `function/interpro/` | Domains, sites and member-database signatures ([doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)) |
| 5 | Merge | `pipeline/F_merge_tables.py` | `merged_function_table.tsv` | One row per gene; row count close to the protein count |
| 6 | F8 NLR screen | InterProScan filter, optional HRP | `nlr_candidates.tsv` | Candidates for disease-gene windows; convert with `pipeline/F8b_nlr_to_families.py` to feed structure overlay S7 |
| 7 | Release | `pipeline/F_release.sh` | `function/release/<TAG>/` | Gates F-L0 and F-L1 in `docs/EVALUATION.md` |

## 20.3 What to take away

Frame F1 is the default choice because its three tools supply three independent lines of evidence. In practice, script names and frame names follow separate numbering schemes. Specifically, `F2_eggnog.sh` runs step 2 of frame F1, whereas the fast frame F2 is a separate workflow.

The output of add-on F8 carries a clear interpretive boundary. That stage produces a candidate list, distinct from a curated NLR set, and its entries can loop back into structure curation. Two more examples are located in `examples/plant_sim/02_oryza_s1/` and `examples/plant_sim/03_solanum_s11/`.