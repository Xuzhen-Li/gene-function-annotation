# Appendix A. Glossary

Genome functional annotation spans sequence feature prediction, ontological classification, homology inference, and enrichment testing, so a single report routinely combines abbreviations drawn from distinct databases and tools. This appendix compiles the recurring terms used across the book alongside their definitions and primary sources, covering proteome completeness checks, manually curated reference sets, functional ontologies and pathway identifiers, evidence codes, domain signatures and signal peptides, plant immune receptors, and cross-genome orthology grouping. Each resource defines its boundaries differently. When interpreting annotation outputs, check both the source database and the evidence level so manually curated records remain distinct from automated predictions.

| Term | Meaning | Source |
|---|---|---|
| BUSCO (protein mode) | Completeness check of a proteome against conserved single-copy orthologs of a lineage. | [doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199) |
| ECO | Evidence and Conclusion Ontology: terms for the type of evidence behind an annotation. | [doi:10.1093/nar/gkab1025](https://doi.org/10.1093/nar/gkab1025) |
| Enrichment | A test of whether a gene list carries a label more often than a background set. | [doi:10.1186/gb-2010-11-2-r14](https://doi.org/10.1186/gb-2010-11-2-r14) |
| GO | Gene Ontology: a resource describing gene functions, updated regularly. | [doi:10.1093/nar/gkaf1292](https://doi.org/10.1093/nar/gkaf1292) |
| GO-CAM | GO Causal Activity Models: GO annotations linked into models of pathways. | [doi:10.1093/nar/gkaf1292](https://doi.org/10.1093/nar/gkaf1292) |
| IEA | Inferred from electronic annotation: the evidence code for machine predictions. | `README.md (Cross-cutting pitfalls)` |
| InterPro signature | A predictive model (HMM, pattern) from a member database that defines a family, domain or site. | [doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082) |
| KO | KEGG Ortholog: a generic gene identifier that links genes to pathway maps. | [doi:10.1093/nar/gkae909](https://doi.org/10.1093/nar/gkae909) |
| MapMan bin | A category in the MapMan4 plant protein classification. | [doi:10.1016/j.molp.2019.01.003](https://doi.org/10.1016/j.molp.2019.01.003) |
| NLR | Nucleotide-binding and leucine-rich repeat immune receptor proteins of plants. | [doi:10.1104/pp.19.01273](https://doi.org/10.1104/pp.19.01273) |
| Orthogroup | A group of genes across the compared genomes inferred by OrthoFinder; frame F7 annotates one representative per orthogroup. | `docs/SCENARIOS_FUNCTIONAL.md (frame F7)` |
| Signal peptide | A short N-terminal sequence that controls protein secretion and translocation. | [doi:10.1038/s41587-021-01156-3](https://doi.org/10.1038/s41587-021-01156-3) |
| Swiss-Prot | The manually curated part of UniProtKB. | [doi:10.1371/journal.pcbi.1000605](https://doi.org/10.1371/journal.pcbi.1000605) |

Several entries in the table above depend on accurate evolutionary classification. BUSCO (protein mode) measures proteome completeness against conserved single-copy orthologs of a lineage, KO links genes to pathway maps through orthology, and an orthogroup is a set of homologous genes inferred across compared genomes by OrthoFinder, where frame F7 annotates one representative per orthogroup. Interpreting these outputs requires distinguishing orthologs, paralogs, and analogs. Their evolutionary histories differ. Orthologs descend from a common ancestral gene and diverge at speciation events, making them the usual basis for cross-species functional transfer. Paralogs arise through gene duplication, after which duplicate copies frequently diverge in function or persist with partial redundancy. Analogs share no common ancestor and acquire similar functions independently, so sequence-homology searches cannot detect them. The figure below distinguishes these three relationships through gene duplication, speciation, and independent evolution.

![Orthologs, paralogs and analogs](../../figures/external/SCH_GFA_02_ortholog_paralog_analog.png)

*Figure. Orthologs, paralogs and analogs, separated by gene duplication and speciation events. Image: “Ortholog paralog analog examples.svg” by Thomas Shafee, CC BY 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Ortholog_paralog_analog_examples.svg).*