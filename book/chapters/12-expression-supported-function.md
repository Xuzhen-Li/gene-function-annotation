# Chapter 12. Expression-supported function

*This chapter reproduces [README section 11](../../README.md#section-11): the section notes, the full tool table with paper, lab, tier and evaluation, and the benchmark notes. Links point back into the repository.*

Expression or co-expression used to support a function hypothesis, not as experimental GO.

**Needs:** RNA-seq (preferably from the same genotype) if using expression to support a function claim. [Data needs by scenario](../../README.md#data-needs)

**Clusters:**
- *Expression atlases* (complementary): Grapevine Expression Atlas, Expression Atlas (2024), scPlantDB. Show where and when a grape gene is expressed.
- *Network building* (alternatives): WGCNA, hdWGCNA, GENIE3. Use WGCNA for bulk data, hdWGCNA for single-cell data, and GENIE3 for TF-to-target links.
- *Co-expression portals* (complementary): ATTED-II v11, CoNekT. Provide quick guilt-by-association checks without building a network.

![Expression Atlas heatmap](../../figures/external/expressionatlas2026_fig1_gtex_heatmap.jpg)

*Figure. Expression Atlas heatmap of the most specific GTEx v8 marker genes across 40 human tissues. From Madrigal et al. 2026, Nucleic Acids Research, Fig. 1, [doi:10.1093/nar/gkaf1238](https://doi.org/10.1093/nar/gkaf1238), CC BY 4.0, unchanged.*


![Wild strawberry expression atlas](../../figures/external/GFA_12_S03_strawberry_atlas2026_fig2_expression_heatmap.jpg)

*Figure. Wild strawberry (Fragaria vesca) expression atlas: heatmaps of tissue-specific and housekeeping genes across tissues and developmental stages, with the tissue-specificity index (Tau) by gene category and by main tissue. From Odagiri et al. 2026, PeerJ, Fig. 2, [doi:10.7717/peerj.20740](https://doi.org/10.7717/peerj.20740), CC BY 4.0, unchanged.*

| Tool | Role | What it does / when to use | Paper | Lab (corresponding author, institution) | Tier · citations | Evaluation (source) |
|---|---|---|---|---|---|---|
| Grapevine Expression Atlas | resource | Organ/stage expression atlas of V. vinifera Corvina. | [The Plant Cell 2012](https://doi.org/10.1105/tpc.112.100230) | Mario Pezzotti (University of Verona) | established · 461 | Paper: “We developed a genome-wide transcriptomic atlas of grapevine (Vitis vinifera) based on 54 samples representing green and woody tissues and organs at different developmental stages as well as specialized tissues such as pollen and senescent leaves.” |
| [ATTED-II v11](https://atted.jp/) | resource | Plant gene coexpression database. | [Plant and Cell Physiology 2022](https://doi.org/10.1093/pcp/pcac041) | Takeshi Obayashi (Tohoku University) | established · 141 | Authors: “We believe that with these improvements, ATTED-II is more valuable and powerful for supporting interspecies comparative studies and integrated analyses using heterogeneous data.” |
| [scPlantDB](https://biobigdata.nju.edu.cn/scplantdb/) | resource | Plant single-cell atlas: cell types and markers. | [Nucleic Acids Research 2023](https://doi.org/10.1093/nar/gkad706) | Dijun Chen (State Key Laboratory of Pharmaceutical Biotechnology) | newer · 99 | Paper: “In this study, we present a systematic approach to construct a plant single-cell database, scPlantDB, which is publicly available at https://biobigdata.nju.edu.cn/scplantdb.” |
| [hdWGCNA](https://github.com/smorabit/hdWGCNA) | alternative | Co-expression networks in single-cell/spatial data. | [Cell Reports Methods 2023](https://doi.org/10.1016/j.crmeth.2023.100498) | Vivek Swarup (University of California, Irvine) | standard · 1047 | Authors: “We showcase hdWGCNA using data from autism spectrum disorder and Alzheimer's disease brain samples, identifying disease-relevant co-expression network modules. hdWGCNA is directly compatible with Seurat, a widely used R package for single-cell and spatial …”; GitHub last push 2026-06 |
| [CoNekT](https://conekt.sbs.ntu.edu.sg) | alternative | Co-expression network toolkit/framework for plants. | [Nucleic Acids Research 2018](https://doi.org/10.1101/255075) | Sebastian Proost (Max Planck Institute of Molecular Plant Physiology) +1 | established · 128 | Paper: “Here, we present CoNekT (Co-expression Network Toolkit), an open source web server, that contains user-friendly tools and interactive visualizations for comparative analyses of gene expression data and co-expression networks.” |
| [WGCNA](https://cran.r-project.org/package=WGCNA) | alternative | Builds weighted gene co-expression modules from bulk RNA-seq; serves as the bulk counterpart to hdWGCNA for guilt-by-association inference. | [BMC Bioinformatics 2008](https://doi.org/10.1186/1471-2105-9-559) | Steve Horvath (University of California, Los Angeles) | standard · 31417 | no abstract or repo text available; see paper |
| [GENIE3](https://github.com/aertslab/GENIE3) | alternative | Infers transcription-factor-to-target links from expression data using tree ensembles; pairs well with iTAK/PlantTFDB TF lists. | [PLoS ONE 2010](https://doi.org/10.1371/journal.pone.0012776) | Vân Anh Huynh‐Thu (University of Liège) | standard · 2449 | Authors: “It doesn't make any assumption about the nature of gene regulation, can deal with combinatorial and non-linear interactions, produces directed GRNs, and is fast and scalable.”; GitHub last push 2022-04 |
| [Expression Atlas (2024)](https://www.ebi.ac.uk/gxa/) | resource | EMBL-EBI resource for baseline and differential expression across bulk and single-cell datasets, including plant experiments. | [Nucleic Acids Research 2023](https://doi.org/10.1093/nar/gkad1021) | Irene Papatheodorou (European Bioinformatics Institute) | newer · 60 | no abstract or repo text available; see paper |
| [GRNBoost2 / Arboreto](https://github.com/aertslab/arboreto) | alternative | Scalable GENIE3-style gene regulatory network inference. | [Bioinformatics 2018](https://doi.org/10.1093/bioinformatics/bty916) | Stein Aerts (VIB-KU Leuven Center for Brain & Disease Research) | standard · 745 | Authors: “Arboreto includes both GRNBoost2 and an improved implementation of GENIE3, as a user-friendly open source Python package.”; GitHub last push 2024-04 |
