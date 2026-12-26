# Chapter 19. Pitfalls and quality control

Functional annotation sits at the downstream end of a genome analysis pipeline, where upstream sequence defects, mismatched database releases, and flawed statistical assumptions compound into misleading biological claims. Quality control belongs at every stage. This chapter first clarifies the scope boundaries and internal identifiers used in this repository, then reviews recurring errors documented in the literature, and concludes with a six-point verification checklist.

## 19.1 Pitfalls the repository already names

The most common misreadings of this repository are documented in the README section Data needed alongside the proteins and in `docs/EVALUATION.md`. Scope comes first. No gene finding, soft-masking, TE library construction, or GFF editing takes place here; those upstream tasks belong to gene-structure-annotation or TE-Lib. Separating those roles also resolves a frequent naming ambiguity. Whenever Foldseek, DeepFRI, or AlphaFold DB refer to structure, the term denotes protein 3D structure and has no connection to genomic gene structure.

Reading METHODS requires keeping four ID sets strictly distinct: frames (F1, F2, F3, F5), script files, tool cards (F1a, F1b, F1c), and gates (Gate-F1 to F7). Script names do not map one-to-one onto frame labels; `F2_eggnog.sh`, for instance, runs as a step inside frame F1. InterProScan is part of default F1, though it runs slowly. At review time, F-L1 is an acceptance bar, not a deadline, and optional plant add-ons (F4, F6, F8, F9) do not raise the grade by themselves.

Three further rules govern output consolidation and downstream analysis. The merge product is `merged_function_table.tsv`, and all machine-predicted GO and EC terms in it must stay marked IEA so automated inferences remain distinguishable from curated entries. When frame F7 is used, annotation targets orthogroup representatives, not each gene. Downstream enrichment analysis likewise requires a defined background, normally the full release gene set.

## 19.2 Pitfalls from the literature

Overprediction is the primary hazard in automated functional transfer. Across enzyme superfamilies, transferring a specific molecular function from a weak hit represents the most common error type: curated Swiss-Prot records showed near 0 percent errors, whereas NR, TrEMBL, and KEGG averaged 5 to 63 percent ([doi:10.1371/journal.pcbi.1000605](https://doi.org/10.1371/journal.pcbi.1000605)). Analysts should therefore prefer curated hits and keep evidence codes intact throughout merging. General-purpose predictors also struggle with subcellular localization. The CAFA3 benchmark recorded no improvement in cellular component predictions ([doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)), meaning location claims should rely on dedicated targeting tools such as SignalP, TargetP, and DeepLoc. In addition, GO term specificity is imbalanced, leaving general terms far easier to predict than specific ones and making granular functional assignments comparatively scarce ([doi:10.1101/gr.280816.125](https://doi.org/10.1101/gr.280816.125)).

![Error propagation in functional annotation and QC checkpoints](../../figures/external/GFA_19_S02_error_propagation_qc_checkpoints.png)

*Figure: Error propagation chain in functional annotation and key QC checkpoints. Upstream structural errors or legacy database misannotations amplify across genomes through uncurated automated homology transfer (IEA) and distort downstream enrichment, requiring interception via model auditing, evidence-code and domain-coverage filtering, and manual inspection of driving genes. Schematic drawn for this book.*

Statistical bias and ontology redundancy create separate problems at the enrichment stage. In RNA-seq analyses, long and highly expressed genes are detected as differentially expressed more often, so downstream enrichment tests must correct for this bias ([doi:10.1186/gb-2010-11-2-r14](https://doi.org/10.1186/gb-2010-11-2-r14)). Raw enrichment outputs also tend to accumulate redundant GO terms across hierarchical levels. Results should be summarized instead of reporting hundreds of overlapping terms ([doi:10.1371/journal.pone.0021800](https://doi.org/10.1371/journal.pone.0021800)).

Upstream structural annotation also shapes downstream comparative inferences. Orthology results differ markedly between annotation sources ([doi:10.1093/bioinformatics/btaf365](https://doi.org/10.1093/bioinformatics/btaf365)), which makes recording the exact structure release tag mandatory for reproducibility. When an input proteome contains incomplete models, erroneous sequences, fragments, or gene fusions, those defects carry straight into functional assignment and should be audited up front. The figure below shows how OMArk evaluates simulated proteome defects alongside BUSCO completeness benchmarks.

![OMArk on simulated proteomes](../../figures/external/omark2024_fig3_simulated_proteomes.jpg)

*Figure. OMArk results on proteomes with simulated incompleteness, erroneous sequences, fragmentation and fusions, compared with BUSCO for completeness. From Nevers et al. 2025, Nature Biotechnology, Fig. 3, [doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w), CC BY 4.0, unchanged.*

## 19.3 A quality-control checklist

The checklist below organizes six routine verification steps across the workflow, from input proteome screening and table merging to version tracking, evidence codes, and enrichment backgrounds. Each row pairs a check with its tool, failure signature, and primary reference.

| Check | Tool | What a problem looks like | Source |
|---|---|---|---|
| Input proteome completeness (F0) | BUSCO protein mode | Low completeness: return to structure | [doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199) |
| Input consistency (optional) | OMArk | Many inconsistent or contaminant proteins | [doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w) |
| Merge completeness | `pipeline/F_merge_tables.py` | Row count far from the protein count; undocumented drops | `examples/plant_sim/01_vitis_s1_s7/plan.md` |
| Versions | METHODS | Database and mapper versions missing or mismatched | README, Data needed |
| Evidence codes | merged table | Predicted GO not marked IEA | [doi:10.1093/nar/gkab1025](https://doi.org/10.1093/nar/gkab1025); README |
| Enrichment background | clusterProfiler or GOseq | Subset background without a note; length bias untreated | [doi:10.1186/gb-2010-11-2-r14](https://doi.org/10.1186/gb-2010-11-2-r14) |

Once these checks pass, final grading proceeds against the repository acceptance framework. Full definitions of acceptance levels and gates appear in [`docs/EVALUATION.md`](../../docs/EVALUATION.md) and [`docs/EVALUATION_CHECKLIST.md`](../../docs/EVALUATION_CHECKLIST.md).