# Chapter 11. Non-coding RNA function resources

*This chapter reproduces [README section 10](../../README.md#section-10): the section notes, the full tool table with paper, lab, tier and evaluation, and the benchmark notes. Links point back into the repository.*

Resources for non-coding RNA function. These usually need transcriptome or known ncRNA loci, not the protein table alone.

**Needs:** transcriptome or known ncRNA loci — not the protein table alone. Gene finders and TE libraries stay in the structure / TE-Lib repos. [Data needs by scenario](../../README.md#data-needs)

**Clusters:**
- *miRNA references* (complementary): miRBase, PmiREN 2.0, sRNAanno. Name miRNAs against miRBase and PmiREN; use sRNAanno for phasiRNA loci.
- *Targets* (in order): psRNATarget (2017 release) or psRobot, TarDB. Predict with psRNATarget or psRobot, then check degradome support in TarDB.
- *lncRNA and circRNA catalogues* (complementary): PLncDB V2.0, GreeNC 2.0, CANTATAdb 3.0, PlantCircRNA, ncPlantDB. Use for lookups only; they do not assign function on their own.

![iwa-miRNA report pages](../../figures/external/iwamirna2022_fig3_summary_report.jpg)

*Figure. iwa-miRNA summary page and the report page for ath-MIR156b. From Zhang et al. 2022, Genomics, Proteomics & Bioinformatics, Fig. 3, [doi:10.1016/j.gpb.2021.02.010](https://doi.org/10.1016/j.gpb.2021.02.010), CC BY 4.0, unchanged.*

![microRNA biogenesis](../../figures/external/SCH_GFA_01_mirna_biogenesis.png)

*Figure. How microRNAs are made and how they act on target mRNAs. Image: “MiRNA.svg” by Kelvinsong, CC BY 3.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:MiRNA.svg).*

![Types of long non-coding RNA](../../figures/external/SCH_GSA_07_lncrna_types.jpg)

*Figure. Types of long non-coding RNA by position: intergenic, intronic, sense, antisense and bidirectional. Image: “Types of long-noncoding.jpg” by Juliane C. R. Fernandes et al., 2019, CC BY 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Types_of_long-noncoding.jpg).*

![Rfam taxonomic distribution](../../figures/external/rfam15_fig1_taxonomic_distribution.jpg)

*Figure. Taxonomic distribution of cellular organisms in Rfamseq 15. From Ontiveros-Palacios et al. 2025, Nucleic Acids Research, Fig. 1, [doi:10.1093/nar/gkae1023](https://doi.org/10.1093/nar/gkae1023), CC BY 4.0, unchanged.*

![DNA to protein or ncRNA](../../figures/external/SCH_GSA_08_dna_to_protein_or_ncrna.png)

*Figure. DNA is transcribed to mRNA and translated to protein, or transcribed to a non-coding RNA; both routes give a functional product. Image: “DNA to protein or ncRNA.svg” by Thomas Shafee, CC BY 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DNA_to_protein_or_ncRNA.svg).*


| Tool | Role | What it does / when to use | Paper | Lab (corresponding author, institution) | Tier · citations | Evaluation (source) |
|---|---|---|---|---|---|---|
| [miRBase](https://www.mirbase.org/) | resource | Reference microRNA sequence and nomenclature database. | [Nucleic Acids Research 2018](https://doi.org/10.1093/nar/gky1141) | Sam Griffiths‐Jones (University of Manchester) | standard · 5364 | Authors: “We describe improvements to the database and website to provide more information about the quality of microRNA gene annotations, and the cellular functions of their products.” |
| [psRobot](http://omicslab.genetics.ac.cn/psRobot/) | alternative | Plant small-RNA meta-analysis and target prediction. | [Nucleic Acids Research 2012](https://doi.org/10.1093/nar/gks554) | Meng Wang (Chinese Academy of Sciences) +1 | standard · 660 | no abstract or repo text available; see paper |
| [ncPlantDB](https://bis.zju.edu.cn/ncPlantDB) | resource | Plant ncRNAs with potential ncRNA-encoded peptides and cell-type interactions (43 species). | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae1017) | Ming Chen (Zhejiang University) | newer · 16 | Paper: “To address this gap, we present ncPlantDB (https://bis.zju.edu.cn/ncPlantDB), a comprehensive database integrating ncRNA and ncPEP data across 43 plant species. ncPlantDB encompasses 353 140 ncRNAs, 3799 ncPEPs and 4 647 071 interactions, sourced from …” |
| [PLncDB V2.0](https://www.tobaccodb.org/plncdb/) | resource | Plant lncRNA encyclopedia. | [Nucleic Acids Research 2020](https://doi.org/10.1093/nar/gkaa910) | Peijian Cao (China Tobacco) | established · 188 | no abstract or repo text available; see paper |
| [GreeNC 2.0](http://greenc.sequentiabiotech.com) | resource | Plant lncRNA catalog. | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab1014) | Riccardo Aiese Cigliano | niche · 82 | Paper: “Here we present our most recent update where 16 species have been updated, while 78 species have been added, resulting in the annotation of more than 495 000 lncRNAs.” |
| [CANTATAdb 3.0](http://cantata.amu.edu.pl) | resource | Updated plant lncRNA repository. | [Plant and Cell Physiology 2024](https://doi.org/10.1093/pcp/pcae081) | Michał Wojciech Szcześniak (Adam Mickiewicz University in Poznań) | newer · 20 | no abstract or repo text available; see paper |
| [PlantCircRNA](https://plant.deepbiology.cn/PlantCircRNA/) | resource | Plant circular RNA database. | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae709) | Xiaoyong Sun (Shandong Agricultural University) | newer · 15 | Paper: “We developed PlantCircRNA (https://plant.deepbiology.cn/PlantCircRNA/) to fill this gap.” |
| [psRNATarget (2017 release)](https://www.zhaolab.org/psRNATarget/) | alternative | Plant small-RNA target prediction server. | [Nucleic Acids Research 2018](https://doi.org/10.1093/nar/gky316) | Patrick Xuechun Zhao (Noble Research Institute) | standard · 1644 | Authors: “This update enhances its analytical performance by developing a new scoring schema that is capable of discovering miRNA-mRNA interactions at higher 'recall rates' without significantly increasing total prediction output.” |
| [PmiREN 2.0](https://pmiren.com) | resource | Plant miRNA encyclopedia. | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab811) | Lei Li (Peking University) +1 | established · 129 | Paper: “Here we report the update of PmiREN2.0 (https://pmiren.com/) with an addition of 19 363 miRNA entries from 91 plants, doubling the amount of data in the original version.” |
| [sRNAanno](http://www.plantsrnas.org/) | resource | Uniformly annotated plant small-RNA loci (miRNA, phasiRNA, hc-siRNA) across many species, including grape. | [Horticulture Research 2021](https://doi.org/10.1038/s41438-021-00480-8) | Rui Xia (South China Agricultural University) | established · 159 | no abstract or repo text available; see paper |
| [TarDB](http://www.biosequencing.cn/TarDB/) | resource | Database of plant miRNA targets supported by degradome data, plus miRNA-triggered phasiRNAs; serves as a check on psRNATarget predictions. | [BMC Genomics 2021](https://doi.org/10.1186/s12864-021-07680-5) | Xuan Ma (Tianjin Normal University) | niche · 69 | Paper: “Here, we report TarDB, an online database that collects three categories of relatively high-confidence plant miRNA targets: (i) cross-species conserved miRNA targets; (ii) degradome/PARE (Parallel Analysis of RNA Ends) sequencing supported miRNA targets; …” |
