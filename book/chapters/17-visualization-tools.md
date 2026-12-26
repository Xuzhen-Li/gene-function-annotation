# Chapter 17. Visualization tools

Functional annotation pipelines output dense tab-delimited tables, gene models, and ontology lists that are difficult to audit line by line. Visual inspection exposes annotation errors quickly. This chapter builds on [README section Visualization tools](../../README.md#visualization), gathering tools used to inspect gene models and prepare publication figures across five analytical scales: domain and motif diagrams, GO and enrichment plots, pathway maps, biological networks, and 3D structure viewers. Each section pairs explanatory context with the full repository tool table, covering original papers, corresponding laboratories, adoption tiers with citation counts, source-backed evaluations, and benchmark notes, with links pointing back into the repository.

Two table conventions deserve attention before selecting a tool. Entries labeled `general-purpose` come from broader bioinformatics plotting or structural biology workflows and are not limited to functional annotation. Several tools already covered in earlier type-specific sections, including section 6 and section 14, appear again here with explicit pointers so plotting options can be compared in one place; these repeated entries are not counted twice in the overall catalog.

<a id="viz-1"></a>
## Domain and motif diagrams

Linear domain diagrams place conserved motifs, repeat units, and functional domains along a shared sequence coordinate axis, making them practical for inspecting single genes or comparing paralogs within a gene family. Interactive editing and scripted rendering fit different stages of a project. IBS 2.0 handles both protein and nucleotide sequence layouts in a graphical interface, suiting small sets of candidate loci where spacing, labels, and color palettes require manual adjustment. When an analysis runs inside R and the target proteins already carry UniProt annotations, drawProteins pulls UniProt feature records directly to draw reproducible domain-architecture figures within a Bioconductor workflow.

| Tool | Role | What it does / when to use | Paper | Lab (corresponding author, institution) | Tier · citations | Evaluation (source) |
|---|---|---|---|---|---|---|
| [IBS 2.0](https://ibs.renlab.org/) | alternative, general-purpose | Draws protein domain and motif diagrams for figures. | [Nucleic Acids Research 2022](https://doi.org/10.1093/nar/gkac373) | Jian Min Ren (Sun Yat-sen University) | established · 279 | Paper: “Here, we present a professional tool called IBS 2.0 for illustrating the organization of both protein and nucleotide sequences.” |
| [drawProteins](https://bioconductor.org/packages/drawProteins/) | alternative | R/Bioconductor domain-architecture diagrams from UniProt features. | [F1000Research 2018](https://doi.org/10.12688/f1000research.14541.1) | Paul Brennan (Cardiff University) | niche · 66 | no abstract or repo text available; see paper |

The linear map of human calretinin (UniProt P22676) below shows how this layout works in practice. Six EF-hand domains sit proportionally along the polypeptide backbone, making repeat boundaries and inter-domain distances immediately readable when checking domain gain or loss across homologs.

![Protein domain map](../../figures/external/GFA_17_S02_uniprot_calretinin_domain_map.png)

*Figure. Linear domain map of human calretinin (UniProt P22676), showing six EF-hand domains. Image: “UniProt-P22676 - Calretinin - protein domain map.svg” by Unknown author, data from UniProtKB/Swiss-Prot, public domain, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:UniProt-P22676_-_Calretinin_-_protein_domain_map.svg).*

<a id="viz-2"></a>
## GO and enrichment plots

Gene Ontology organizes biological terms into a directed acyclic graph in which parent and child nodes share large numbers of genes. Genome-wide or differential-expression enrichment tests therefore often return hundreds of overlapping terms. Plotting enrichment output has two separate goals: encoding statistical significance, gene ratios, and expression direction in compact figures, and collapsing semantic redundancy before drawing summaries.

In R workflows, clusterProfiler 4.0 computes enrichment directly from custom TERM2GENE tables built out of `merged_function_table.tsv`, which makes it practical for non-model genomes that lack prebuilt annotation packages. Its companion package enrichplot converts those result objects into dot plots, bar plots, gene-concept networks (`cnet`), and enrichment maps (`emap`); both repositories remain actively maintained, with GitHub commits recorded in November 2026. When enrichment statistics need to be paired with fold-change values in chord or circle layouts, GOplot extends ggplot2 for that purpose, though its repository has seen no updates since December 2016 and warrants compatibility checks under current R versions.

Long lists of enriched GO terms usually require semantic condensation before they become legible. Three tools cross-referenced from section 14 approach this step differently. Revigo collapses redundant GO lists by semantic similarity and displays representative terms through multidimensional scaling scatterplots, graphs, or treemaps. Inside R, simplifyEnrichment clusters the semantic similarity matrix directly and labels each cluster with a keyword word cloud. ClueGO takes a network route inside Cytoscape, organizing enriched GO terms and pathways into grouped functional networks.

| Tool | Role | What it does / when to use | Paper | Lab (corresponding author, institution) | Tier · citations | Evaluation (source) |
|---|---|---|---|---|---|---|
| [enrichplot](https://github.com/YuLab-SMU/enrichplot) | alternative | Dot, bar, cnet and emap plots for clusterProfiler results (no separate paper). | no paper | — | no paper | Repo description: “Visualization of Functional Enrichment Result”; GitHub last push 2026-11 |
| [GOplot](https://github.com/wencke/wencke.github.io) | alternative | R package combining enrichment results with expression (chord, circle plots). | [Bioinformatics 2015](https://doi.org/10.1093/bioinformatics/btv300) | Fátima Sánchez‐Cabo (Spanish National Centre for Cardiovascular Research) +1 | standard · 2053 | Paper: “Here we present an R package called GOplot, based on ggplot2, for enhanced graphical representation.”; GitHub last push 2016-12 |
| [Revigo](http://revigo.irb.hr/) | alternative | Summarises long lists of enriched GO terms into non-redundant groups by semantic similarity. (see section 14) | [PLoS ONE 2011](https://doi.org/10.1371/journal.pone.0021800) | Fran Supek (Universitat Pompeu Fabra) | standard · 7068 | Authors: “Furthermore, REVIGO visualizes this non-redundant GO term set in multiple ways to assist in interpretation: multidimensional scaling and graph-based visualizations accurately render the subdivisions and the semantic relationships in the data, while treemaps …” |
| [simplifyEnrichment](https://github.com/jokergoo/simplifyEnrichment) | alternative | Clusters enriched GO terms by semantic similarity and displays word-cloud summaries for each cluster. (see section 14) | [Genomics Proteomics & Bioinformatics 2022](https://doi.org/10.1016/j.gpb.2022.04.008) | Zuguang Gu (National Center for Tumor Diseases) +1 | established · 348 | GitHub last push 2026-01 |
| [clusterProfiler 4.0](https://github.com/YuLab-SMU/clusterProfiler) | alternative | R enrichment with custom TERM2GENE from merged_function_table.tsv. (see section 14) | [The Innovation 2021](https://doi.org/10.1016/j.xinn.2021.100141) | Xiaochen Bo (Beijing Radiation Center) +1 | standard · 17017 | Paper: “To meet these requirements, we present here an updated version of our popular Bioconductor package, clusterProfiler 4.0.”; GitHub last push 2026-11 |
| [ClueGO](https://apps.cytoscape.org/apps/cluego) | alternative | Cytoscape app that groups enriched GO terms and pathways into networks. (see section 14) | [Bioinformatics 2009](https://doi.org/10.1093/bioinformatics/btp101) | Jérôme Galon (Inserm) | standard · 6926 | Authors: “We have developed ClueGO, an easy to use Cytoscape plug-in that strongly improves biological interpretation of large lists of genes.” |

In the REVIGO scatterplot reproduced below, non-redundant representative GO terms are positioned in two dimensions according to semantic similarity. Spatial proximity reflects functional relatedness, letting readers scan broad biological themes without sorting through dozens of nested child terms.

![REVIGO scatterplot](../../figures/external/revigo2011_fig2_scatterplot.jpg)

*Figure. The REVIGO scatterplot view of non-redundant GO terms, placed by semantic similarity. From Supek et al. 2011, PLoS ONE, Fig. 2, [doi:10.1371/journal.pone.0021800](https://doi.org/10.1371/journal.pone.0021800), CC BY 4.0, unchanged.*

<a id="viz-3"></a>
## Pathway maps

Enrichment plots summarize statistical over-representation across functional categories, whereas pathway maps project gene identifiers, ortholog assignments, or quantitative measurements directly onto biochemical reaction topology. Tool selection depends on spatial scale and taxonomic focus. When KO lists have been generated through KOALA or related annotation workflows from section 6, KEGG Mapper projects those identifiers online onto KEGG metabolic pathways, BRITE hierarchies, and functional modules. For programmatic rendering in R, Pathview paints continuous gene expression or compound measurements directly onto individual KEGG pathway diagrams.

Single-pathway views become restrictive when comparing global metabolic capacity across genomes or environmental samples. Whole-metabolism overview maps fill that gap. iPath3.0 offers interactive metabolic overviews in which KO or EC collections can be colored across the full network to inspect pathway completeness. Plant genomics introduces an additional consideration because general metabolic databases under-represent plant-specific secondary metabolism and hormone pathways; MapMan (viewer) pairs with Mercator4 functional bins to paint plant omics datasets onto dedicated plant pathway diagrams.

| Tool | Role | What it does / when to use | Paper | Lab (corresponding author, institution) | Tier · citations | Evaluation (source) |
|---|---|---|---|---|---|---|
| [Pathview](https://bioconductor.org/packages/pathview/) | alternative | Paints gene or compound data onto KEGG pathway maps. | [Bioinformatics 2013](https://doi.org/10.1093/bioinformatics/btt285) | Weijun Luo (University of North Carolina at Charlotte) | standard · 2671 | no abstract or repo text available; see paper |
| [iPath3.0](https://pathways.embl.de/) | alternative | Interactive overview maps of metabolism for coloring KO/EC sets. | [Nucleic Acids Research 2018](https://doi.org/10.1093/nar/gky299) | Peer Bork (Max Delbrück Center) +1 | established · 343 | no abstract or repo text available; see paper |
| [MapMan (viewer)](https://mapman.gabipd.org/) | alternative | Paints plant omics data onto MapMan pathway diagrams; pairs with Mercator4 bins. | [The Plant Journal 2004](https://doi.org/10.1111/j.1365-313X.2004.02016.x) | Mark Stitt (Max Planck Society) | standard · 3804 | no abstract or repo text available; see paper |
| [KEGG Mapper](https://www.kegg.jp/kegg/mapper/) | alternative | Maps KO lists onto KEGG pathways, BRITE and modules. (see section 6) | [Protein Science 2019](https://doi.org/10.1002/pro.3711) | Minoru I. Kanehisa (Kyoto University Institute for Chemical Research) | standard · 1339 | Paper: “Here we report a new version of KEGG Mapper, a suite of KEGG mapping tools available at the KEGG website (https://www.kegg.jp/ or https://www.genome.jp/kegg/), together with the KOALA family tools for automatic assignment of KO (KEGG Orthology) identifiers …” |

Pathway visualization tools rest on curated reference databases maintained over decades. The two researchers pictured below led the development of KEGG, eggNOG, and STRING, the reference resources behind tools such as KEGG Mapper and iPath3.0.

![Minoru Kanehisa](../../figures/external/P_minorukanehisa_pcbi2013.jpg)

*Figure. Minoru Kanehisa, who developed the KEGG database. Image credit: Minoru Kanehisa. From Fogg and Kovats 2013, PLoS Computational Biology, Image 3, [doi:10.1371/journal.pcbi.1003199](https://doi.org/10.1371/journal.pcbi.1003199), CC BY 4.0.*

![Peer Bork](../../figures/external/P_peerbork_commons_2013.jpg)

*Figure. Peer Bork, who leads the development of eggNOG and STRING. Image: “Peer Bork.jpg” by Konrad Foerstner, CC BY 3.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Peer_Bork.jpg).*

<a id="viz-4"></a>
## Networks

Many functional relationships extend beyond fixed biochemical pathways, including gene co-expression modules, protein-protein interactions, and gene-sharing patterns across enriched categories. Network graphs handle these structures flexibly. Nodes represent genes, proteins, or functional terms, while edges encode correlation strength, physical binding, or shared gene membership; node size, shape, and color can display statistical metrics simultaneously. Cytoscape is the standard general-purpose desktop platform for biological network layout and styling, backed by an extensive collection of apps. ClueGO, cross-referenced from section 14, runs inside Cytoscape to assemble enriched GO terms and pathways into grouped functional networks that expose cross-pathway connections.

| Tool | Role | What it does / when to use | Paper | Lab (corresponding author, institution) | Tier · citations | Evaluation (source) |
|---|---|---|---|---|---|---|
| [Cytoscape](https://cytoscape.org/) | alternative, general-purpose | Network visualization platform for co-expression, PPI and enrichment maps. | [Genome Research 2003](https://doi.org/10.1101/gr.1239303) | Trey Ideker (University of California San Diego) | standard · 57947 | no abstract or repo text available; see paper |
| [ClueGO](https://apps.cytoscape.org/apps/cluego) | alternative | Cytoscape app that groups enriched GO terms and pathways into networks. (see section 14) | [Bioinformatics 2009](https://doi.org/10.1093/bioinformatics/btp101) | Jérôme Galon (Inserm) | standard · 6926 | Authors: “We have developed ClueGO, an easy to use Cytoscape plug-in that strongly improves biological interpretation of large lists of genes.” |

The yeast network below illustrates how Cytoscape organizes dense interaction data. Topological layout and attribute coloring separate tightly connected clusters and high-degree hub nodes from surrounding edges, aiding candidate prioritization.

![Cytoscape network](../../figures/external/GFA_17_S03_cytoscape_yeast_network_visualization.png)

*Figure. A yeast network visualized in Cytoscape. Image: “Cytoscape network visualization1.png” by Keiono, CC BY 3.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Cytoscape_network_visualization1.png).*

<a id="viz-5"></a>
## 3D structure viewers

As predicted protein models enter standard annotation workflows, one-dimensional sequence similarity is no longer sufficient to evaluate remote homologs or lineage-specific genes. Three-dimensional inspection provides a direct structural check. When examining predicted structures, analysts color models by per-residue confidence (pLDDT) to separate folded globular domains from disordered regions, then superpose candidate models onto experimentally solved structures to compare active-site geometry and conserved binding pockets.

Both tools listed below are general-purpose 3D viewers suited to different working environments. UCSF ChimeraX runs as a desktop application with high-performance graphics and deep analysis routines, making it a strong choice for local pLDDT coloring, structural superposition, and publication rendering. Mol* Viewer operates directly inside a web browser with no local installation and powers the built-in molecular views of RCSB PDB and the AlphaFold DB, fitting rapid online inspection and web-based sharing.

| Tool | Role | What it does / when to use | Paper | Lab (corresponding author, institution) | Tier · citations | Evaluation (source) |
|---|---|---|---|---|---|---|
| [UCSF ChimeraX](https://www.cgl.ucsf.edu/chimerax/) | alternative, general-purpose | Desktop 3D structure viewer for predicted models (pLDDT coloring, superposition). | [Protein Science 2020](https://doi.org/10.1002/pro.3943) | Thomas E. Ferrin (University of California, San Francisco) | standard · 10274 | Authors: “ChimeraX brings (a) significant performance and graphics enhancements; (b) new implementations of Chimera's most highly used tools, many with further improvements; (c) several entirely new analysis features; (d) support for new areas such as virtual reality, …” |
| [Mol* Viewer](https://molstar.org/) | alternative, general-purpose | Web 3D structure viewer used by RCSB PDB and the AlphaFold DB. | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab314) | Alexander Rose (San Diego Supercomputer Center) | standard · 1333 | no abstract or repo text available; see paper |