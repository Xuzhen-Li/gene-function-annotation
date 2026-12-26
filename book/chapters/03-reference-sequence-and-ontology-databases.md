# Chapter 3. Reference sequence and ontology databases

*This chapter reproduces [README section 2](../../README.md#section-2): the section notes, the full tool table with paper, lab, tier and evaluation, and the benchmark notes. Links point back into the repository.*

Reference sequence and ontology databases that the search and naming steps need.

**Needs:** the database files themselves (UniProt, GO, eggNOG, InterPro member data, and so on), with versions. These are not computed from the proteins alone. [Data needs by scenario](../../README.md#data-needs)

**Clusters:**
- *Sequence targets* (complementary): UniRef, UniProt 2025, TAIR, Ensembl Plants, Carbon Annotation Database (CADB). Swiss-Prot is the F1 DIAMOND target; UniRef for wider coverage; TAIR and Swiss-Prot for curated names.
- *Signatures and families* (complementary): Pfam (2025), InterPro 2025, eggNOG 6. Pfam and InterPro power InterProScan; eggNOG 6 powers eggNOG-mapper.
- *Ontologies, reactions and networks* (complementary): Gene Ontology knowledgebase (2026), Rhea, STRING (2025). Pin the GO release; use Rhea for exact reactions and STRING for network context.

![InterPro coverage of UniProtKB](../../figures/external/interpro2025_fig1_uniprotkb_coverage.jpg)

*Figure. InterPro coverage of UniProtKB sequences over time and of amino acid residues by category. From Blum et al. 2025, Nucleic Acids Research, Fig. 1, [doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082), CC BY 4.0, unchanged.*

![InterPro AI-generated entry](../../figures/external/interpro2025_fig2_ai_entry_example.jpg)

*Figure. An InterPro entry generated automatically from AI annotations and later reviewed by a curator. From Blum et al. 2025, Nucleic Acids Research, Fig. 2, [doi:10.1093/nar/gkae1082](https://doi.org/10.1093/nar/gkae1082), CC BY 4.0, unchanged.*

![eggNOG functional group F-scores](../../figures/external/eggnogv7_fig2_functional_og_fscores.jpg)

*Figure. F-score distribution of functional orthologous groups in eggNOG v6 and v7. From Hernández-Plaza et al. 2026, Nucleic Acids Research, Fig. 2, [doi:10.1093/nar/gkaf1249](https://doi.org/10.1093/nar/gkaf1249), CC BY 4.0, unchanged.*

![Alex Bateman](../../figures/external/P_alexbateman_ismb2013.jpg)

*Figure. Alex Bateman, who leads Pfam and Rfam at EMBL-EBI. Image: “Alex Bateman ISMBECCB 2013.jpg” by ismb, CC BY 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Alex_Bateman_ISMBECCB_2013.jpg).*

![David Lipman](../../figures/external/P_lipman_2013.jpg)

*Figure. David Lipman, a co-author of BLAST and former director of NCBI. Image: “Paul Ginsparg and David Lipman (cropped).jpg” by Brian Glanz / Open Science Federation, CC BY 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Paul_Ginsparg_and_David_Lipman_(cropped).jpg).*


![Peer Bork](../../figures/external/P_peerbork_commons_2013.jpg)

*Figure. Peer Bork, who leads the development of eggNOG and STRING. Image: “Peer Bork.jpg” by Konrad Foerstner, CC BY 3.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Peer_Bork.jpg).*

| Tool | Role | What it does / when to use | Paper | Lab (corresponding author, institution) | Tier · citations | Evaluation (source) |
|---|---|---|---|---|---|---|
| [UniRef](https://www.uniprot.org/help/uniref) | resource | Clustered UniProt sets (UniRef100/90/50). | [Bioinformatics 2014](https://doi.org/10.1093/bioinformatics/btu739) | Hongzhan Huang (European Bioinformatics Institute) | standard · 2209 | Authors: “Non-redundancy and intra-cluster homogeneity in UniRef were recently improved by adding a sequence length overlap threshold.” |
| [Pfam (2025)](https://www.ebi.ac.uk/interpro/entry/pfam/) | resource | Protein family HMM library now hosted in InterPro; the 2025 paper covers AI-assisted family building. Earlier paper: Pfam 2021 (doi:10.1093/nar/gkaa913). | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae997) | Typhaine Paysan‐Lafosse (European Bioinformatics Institute) | standard · 537 | no abstract or repo text available; see paper |
| [TAIR](https://www.arabidopsis.org/) | resource | The Arabidopsis Information Resource: curated Arabidopsis gene function and nomenclature. | [genesis 2015](https://doi.org/10.1002/dvg.22877) | Tanya Berardini (Phoenix Bioinformatics) | standard · 1358 | no abstract or repo text available; see paper |
| [eggNOG 6](http://eggnog6.embl.de/) | resource | Hierarchical orthology database behind eggNOG-mapper. | [Nucleic Acids Research 2022](https://doi.org/10.1093/nar/gkac1022) | Peer Bork (Yonsei University) +2 | established · 383 | Paper: “Here, we present a major update of the database and website (version 6.0), which increases the number of covered organisms to 12 535 reference species, expands functional annotations, and implements new functionality.” |
| [UniProt 2025](https://www.uniprot.org) | resource | Swiss-Prot/TrEMBL reference; cite the current NAR update for METHODS. | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae1010) | Jian Zhang | standard · 3617 | Paper: “In this publication, we describe ongoing changes to our production pipeline to limit the sequences available in UniProtKB to high-quality, non-redundant reference proteomes.” |
| [Carbon Annotation Database (CADB)](https://huggingface.co/blog/HuggingFaceBio/carbon-annotator-genbank-genome-annotation) | resource | Predicted protein-coding loci and proteins for ~48k GenBank eukaryote assemblies (Carbon-A). | [bioRxiv (Cold Spring Harbor Laboratory) 2026](https://doi.org/10.64898/2026.10.20.760448) | Qiuyi Li (Beijing Academy of Artificial Intelligence) | newer · 0 | Authors: “Across 42 benchmark genomes, Carbon-A achieves the highest overall nucleotide-, exon-, and gene-level F1 scores among the evaluated models.” |
| [Gene Ontology knowledgebase (2026)](https://geneontology.org) | resource | Current GO release paper (NAR, issue 2026; a correction notice exists, doi 10.1093/nar/gkag678). | [Nucleic Acids Research 2025](https://doi.org/10.1093/nar/gkaf1292) | Monte Westerfield | established · 461 | Authors: “The GO knowledgebase is regularly updated and improved.” |
| [Ensembl Plants](https://plants.ensembl.org) | resource | Plant genomes with gene trees and projected annotation. | no paper | — | no paper | no abstract or repo text available; see paper |
| [InterPro 2025](https://www.ebi.ac.uk/interpro/) | resource | Integrated signature database behind InterProScan; the 2025 release adds AI-curated Pfam families and structure-based views. | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae1082) | Matthias Blum (European Bioinformatics Institute) | standard · 1464 | Paper: “In this publication, we report on the status of InterPro (version 101.0), detailing new developments in the database, associated web interface and software.” |
| [Rhea](https://www.rhea-db.org/) | resource | Expert-curated biochemical reaction database used by UniProt for enzyme annotation; links EC numbers to exact reactions. | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab1016) | Parit Bansal (SIB Swiss Institute of Bioinformatics) +2 | established · 319 | Paper: “In this paper, we describe a number of key developments in Rhea since our last report in the database issue of Nucleic Acids Research in 2019.” |
| [STRING (2025)](https://string-db.org/) | resource | Protein association networks across thousands of genomes, including Vitis; supports network-based function inference and enrichment. | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae1113) | Peer Bork (Max Delbrück Center) +2 | standard · 1138 | Authors: “The resource now also offers improved annotations of clustered networks and provides users with downloadable network embeddings, which facilitate the use of STRING networks in machine learning and allow cross-species transfer of protein information.” |
