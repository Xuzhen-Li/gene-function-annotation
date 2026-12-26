# Chapter 1. Concepts and principles

## 1.1 What functional annotation produces

Structural annotation defines where genes sit on a chromosome and how their exons splice, yet coordinates alone say nothing about what the encoded proteins do in the cell. Functional annotation supplies that missing layer. Starting from the protein set of a structure release, it attaches standardized biological labels: readable names, Gene Ontology (GO) terms, KEGG orthologs and pathways, protein domains and families, and optional plant classes such as MapMan bins, NLR, or transcription-factor families (see README, Overview).

The input and output boundaries of this stage stay narrow by design. The workflow takes `proteins.faa`, containing one representative sequence per gene, and produces a unified table named `merged_function_table.tsv` (see README, Data needed alongside the proteins). Gene finding and GFF editing happen strictly in gene-structure-annotation; this workflow leaves gene coordinates untouched.

![Frederick Sanger](../../figures/external/P_sanger_nlm.jpg)

*Figure. Frederick Sanger, who developed protein and DNA sequencing. Image: “Frederick Sanger2.jpg” by Unknown author, U.S. National Library of Medicine, public domain, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Frederick_Sanger2.jpg).*

![Christiane Nüsslein-Volhard](../../figures/external/P_nussleinvolhard_2018.jpg)

*Figure. Christiane Nüsslein-Volhard, whose genetic screens in a model organism shaped how genes are studied. Image: “Presidential Lecture Series2- Dr. Christiane Nüsslein-Volhard (44327292594).jpg” by OIST, CC BY 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Presidential_Lecture_Series2-_Dr._Christiane_Nüsslein-Volhard_(44327292594).jpg).*

## 1.2 Three ways to infer function

Experimentally characterizing every protein in a newly sequenced genome is out of reach, so computational pipelines rely on three complementary lines of evolutionary inference. The most direct route measures sequence similarity against manually curated proteins. A fast aligner searches the proteome against a curated reference set such as Swiss-Prot; the DIAMOND v2 authors report completing tree-of-life scale searches in hours while matching the sensitivity of BLASTP ([doi:10.1038/s41592-021-01101-x](https://doi.org/10.1038/s41592-021-01101-x)). Alignment speed means little without trustworthy targets, so the underlying database matters just as much. UniProtKB adds functional data through manual curation of the primary literature and is moving to limit its sequences to high-quality, non-redundant reference proteomes ([doi:10.1093/nar/gkae1010](https://doi.org/10.1093/nar/gkae1010)).

Full-length similarity often fades across deep evolutionary splits even when catalytic residues or structural modules remain intact. A second route addresses that gap through sequence signatures and conserved domains. InterPro integrates signatures from several member databases to classify proteins into families, predict domains and sites, and map those matches onto GO terms ([doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082)); InterProScan executes these signatures locally across large numbers of sequences ([doi:10.1093/bioinformatics/btu031](https://doi.org/10.1093/bioinformatics/btu031)). A third route transfers labels through orthology to avoid conflating conserved single-copy genes with diverged paralogs. Using precomputed orthology assignments, eggNOG-mapper transfers functional annotations across species ([doi:10.1093/molbev/msab293](https://doi.org/10.1093/molbev/msab293)), drawing on the eggNOG 6.0 database covering 12,535 reference species ([doi:10.1093/nar/gkac1022](https://doi.org/10.1093/nar/gkac1022)).

Newer approaches extend annotation past conventional sequence homology by incorporating protein language models and 3D structure. Applied to about 1,000 animal proteomes, FANTASIA predicted functions for up to 50 percent of proteins left unannotated by homology methods ([doi:10.1038/s42003-025-08651-2](https://doi.org/10.1038/s42003-025-08651-2)). Structural search has scaled just as rapidly. AlphaFold DB holds over 214 million predicted structures ([doi:10.1093/nar/gkad1011](https://doi.org/10.1093/nar/gkad1011)), and Foldseek queries structural databases four to five orders of magnitude faster than older structural aligners, bringing proteome-wide 3D comparison into routine use ([doi:10.1038/s41587-023-01773-0](https://doi.org/10.1038/s41587-023-01773-0)).

![Three F1 evidence lines merged into one row](../../docs/figures/guide/function_evidence_merge_v2.png)

*Figure. How the three F1 evidence lines for one protein become one row of `merged_function_table.tsv`: each GO term keeps the source that gave it, and machine predictions stay IEA. Values are the simulated test row FAKE_g0001 in `testdata/function_aggregate/expected/merged_function_table.tsv`, not a real gene; schematic drawn for this repository.*

![DNA to protein or ncRNA](../../figures/external/SCH_GSA_08_dna_to_protein_or_ncrna.png)

*Figure. DNA is transcribed to mRNA and translated to protein, or transcribed to a non-coding RNA; both routes give a functional product. Image: “DNA to protein or ncRNA.svg” by Thomas Shafee, CC BY 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DNA_to_protein_or_ncRNA.svg).*

## 1.3 Vocabularies and evidence

Free-text descriptions cannot be queried reliably across genomes or fed directly into statistical tests, so functional annotation depends on controlled vocabularies and explicit provenance tracking. GO provides a standard resource describing the functions of genes and undergoes regular updates ([doi:10.1093/nar/gkaf1292](https://doi.org/10.1093/nar/gkaf1292)). Because biochemical activity, pathway membership, and physical location are distinct questions, community benchmarks assess GO predictions separately for molecular function, biological process, and cellular component ([doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)). Every term also needs a record of how it was inferred. The Evidence and Conclusion Ontology records the type of evidence behind each annotation so that provenance can be tracked ([doi:10.1093/nar/gkab1025](https://doi.org/10.1093/nar/gkab1025)). Following this rule, machine-predicted GO and EC assignments in this repository always stay IEA (inferred from electronic annotation) (see README, Cross-cutting pitfalls).

![Gene Ontology DAG hierarchies and true-path propagation](../../figures/external/GFA_01_S05_go_dag_three_ontologies_true_path.png)

*Figure: Directed acyclic graph (DAG) organization of the three independent Gene Ontology hierarchies (Molecular Function, Biological Process, and Cellular Component). Child terms can link to multiple parents through is_a and part_of relations, and any leaf annotation propagates upward to all ancestor terms under the true-path rule. Schematic drawn for this book.*

Pathway reconstruction and clade-specific biology require additional classification schemes. Within KEGG, each KEGG Ortholog (KO) is a generic gene identifier, and pathway maps organize these KO nodes into networks ([doi:10.1093/nar/gkae909](https://doi.org/10.1093/nar/gkae909)). To assign these identifiers automatically, KofamKOALA matches proteins against profile HMMs evaluated with precomputed adaptive score thresholds ([doi:10.1093/bioinformatics/btz859](https://doi.org/10.1093/bioinformatics/btz859)). For plant genomes, MapMan4 offers a dedicated protein classification framework paired with the Mercator tool for automated annotation ([doi:10.1016/j.molp.2019.01.003](https://doi.org/10.1016/j.molp.2019.01.003)).

![InterPro coverage of UniProtKB](../../figures/external/interpro2025_fig1_uniprotkb_coverage.jpg)

*Figure. InterPro coverage of UniProtKB sequences over time and of amino acid residues by category. From Blum et al. 2025, Nucleic Acids Research, Fig. 1, [doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082), CC BY 4.0, unchanged.*

## 1.4 Why errors matter

Automated errors rarely remain isolated in a single genome; once a mislabeled protein enters a public archive, homology transfer propagates that mistake into every downstream project that queries it. A study of 37 enzyme families found average misannotation levels of 5 to 63 percent in GenBank NR, TrEMBL, and KEGG, compared with close to 0 percent in manually curated Swiss-Prot, mostly from overprediction of molecular function ([doi:10.1371/journal.pcbi.1000605](https://doi.org/10.1371/journal.pcbi.1000605)). Blind community evaluations point to similar limits. In the CAFA3 assessment, predictions of molecular function and biological process had only slightly improved, while cellular component prediction had not ([doi:10.1186/s13059-019-1835-8](https://doi.org/10.1186/s13059-019-1835-8)). Accuracy also drops down the ontology hierarchy, because very specific GO terms are harder to predict than general ones ([doi:10.1101/gr.280816.125](https://doi.org/10.1101/gr.280816.125)). For these reasons, this repository keeps predicted labels explicitly marked as predictions and records exact database versions in METHODS.

## 1.5 Structure comes first

Function labels inherit every error embedded in the underlying gene models. Truncated reading frames, fused loci, or missing exons distort downstream searches long before any functional tool runs. Supplying different annotation sources for the same genomes gives markedly different orthology results ([doi:10.1093/bioinformatics/btaf365](https://doi.org/10.1093/bioinformatics/btaf365)). This repository therefore enforces a strict quality gate at step F0 with a protein BUSCO check. When a proteome fails that check, the workflow sends it back to structure annotation instead of attempting to fix broken gene models here (see `examples/plant_sim/01_vitis_s1_s7/plan.md` and README, Data needed).

## 1.6 Orthology across genomes

Comparing functional repertoires across species requires separating orthologs formed by speciation from paralogs generated by gene duplication. Every orthology inference method trades precision against recall; the Quest for Orthologs service benchmarked 15 methods on 20 benchmarks and mapped out those competing trade-offs ([doi:10.1038/nmeth.3830](https://doi.org/10.1038/nmeth.3830)). Inference tools continue to gain accuracy as clustering and tree-based algorithms mature, with OrthoFinder 3 reporting a 7 percent relative increase in orthogroup accuracy over its previous version ([doi:10.1101/2025.07.15.664860](https://doi.org/10.1101/2025.07.15.664860)). Across a genome panel, running full annotation pipelines on every individual gene duplicates effort across closely related copies. This repository handles panel scale under frame F7 by annotating orthogroup representatives instead of each gene separately (see README, Cross-cutting pitfalls).

![Orthologs, paralogs and analogs](../../figures/external/SCH_GFA_02_ortholog_paralog_analog.png)

*Figure. Orthologs, paralogs and analogs, separated by gene duplication and speciation events. Image: “Ortholog paralog analog examples.svg” by Thomas Shafee, CC BY 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Ortholog_paralog_analog_examples.svg).*

## 1.7 Targeting and topology

A protein's biological role depends as much on its cellular destination and membrane architecture as on its catalytic domains. Dedicated sequence-based predictors read those sorting cues directly from the amino acid sequence. At the N-terminus, SignalP 6.0 detects all five signal peptide types ([doi:10.1038/s41587-021-01156-3](https://doi.org/10.1038/s41587-021-01156-3)), while TargetP 2.0 identifies N-terminal signals directing proteins to the secretory pathway, mitochondria, and chloroplasts ([doi:10.26508/lsa.201900429](https://doi.org/10.26508/lsa.201900429)). Across the full sequence, DeepLoc 2.1 predicts subcellular location and membrane protein type ([doi:10.1093/nar/gkae237](https://doi.org/10.1093/nar/gkae237)), whereas DeepTMHMM predicts the topology of alpha-helical and beta-barrel transmembrane proteins ([doi:10.1101/2022.04.08.487609](https://doi.org/10.1101/2022.04.08.487609)).

## 1.8 Enrichment

Once functional annotations are assembled, downstream analyses routinely turn to enrichment tests to ask whether a target gene list carries specific labels more often than a background set. Applying these tests carelessly introduces predictable statistical artifacts. On RNA-seq data, standard methods are biased because long and highly expressed transcripts are detected more often ([doi:10.1186/gb-2010-11-2-r14](https://doi.org/10.1186/gb-2010-11-2-r14)). Even after statistical testing, long lists of significant GO terms contain heavy overlap across parent and child categories and benefit from summarization by semantic similarity ([doi:10.1371/journal.pone.0021800](https://doi.org/10.1371/journal.pone.0021800)). Finally, the statistical universe matters: the background should always be the full release gene set (see README, Data needed).