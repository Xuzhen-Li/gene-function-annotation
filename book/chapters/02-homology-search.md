# Chapter 2. Homology search

*This chapter reproduces [README section 1](../../README.md#section-1): the section notes, the full tool table with paper, lab, tier and evaluation, and the benchmark notes. Links point back into the repository.*

Sequence similarity engines used in the frame F1 homology-search step.

**Needs:** a local DIAMOND (or BLAST) database, typically Swiss-Prot or a documented equivalent, with the version recorded in METHODS. [Data needs by scenario](../../README.md#data-needs)

![DIAMOND speed and sensitivity](../../docs/figures/guide/published/diamond_2021_fig1.png)

*Figure. Speed-up over BLASTP against alignment sensitivity for DIAMOND, MMseqs2 and other search modes (a), and coverage of protein families against errors per query (b). Reproduced without changes from Buchfink B, Reuter K and Drost H-G (2021), Sensitive protein alignments at tree-of-life scale using DIAMOND, Nature Methods 18:366-368, Fig. 1, doi:10.1038/s41592-021-01101-x, PMC8026399, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).*

**Clusters:**
- *Fast pairwise search* (alternatives): DIAMOND (v2), MMseqs2, BLAST+. DIAMOND is the F1 default; use MMseqs2 (CPU or GPU) for clustering and very large sets, and BLAST+ for small reference checks.
- *Profile search* (complementary): HMMER 3, HH-suite3. Use HMMER for Pfam-style HMMs and HH-suite3 for profile-profile hits on difficult cases.
- *Language-model remote homology* (alternatives): PLMSearch, pLM-BLAST, Dense Homolog Retriever (DHR). Use only for proteins without hits after DIAMOND and HMMER; report them as a separate evidence class.

![Multiple sequence alignment](../../figures/external/SCH_GFA_03_multiple_sequence_alignment_histone.png)

*Figure. A multiple sequence alignment of mammalian histones, with conserved residues marked. Image: “Histone Alignment.png” by Thomas Shafee, CC BY 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Histone_Alignment.png).*

![MMseqs2-GPU runtimes](../../figures/external/mmseqs2gpu2025_fig2_runtimes.jpg)

*Figure. Runtimes of MMseqs2-GPU homology search compared with BLAST, JackHMMER and CPU modes. From Kallenborn et al. 2025, Nature Methods, Fig. 2, [doi:10.1038/s41592-025-02819-8](https://doi.org/10.1038/s41592-025-02819-8), CC BY 4.0, unchanged.*

![David Lipman](../../figures/external/P_lipman_2013.jpg)

*Figure. David Lipman, a co-author of BLAST and former director of NCBI. Image: “Paul Ginsparg and David Lipman (cropped).jpg” by Brian Glanz / Open Science Federation, CC BY 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Paul_Ginsparg_and_David_Lipman_(cropped).jpg).*

![Des Higgins](../../figures/external/P_deshiggins_ismb2015.jpg)

*Figure. Des Higgins, author of the Clustal multiple sequence alignment programs. Image: “Des Higgins ISMB 2015.jpg” by ismb, CC BY 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Des_Higgins_ISMB_2015.jpg).*

![Gene Myers](../../figures/external/P_genemyers_ismb2014.jpg)

*Figure. Gene Myers, who worked on sequence alignment and genome assembly algorithms. Image: “Gene Myers ISMB 2014.jpg” by ismb, CC BY 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Gene_Myers_ISMB_2014.jpg).*


| Tool | Role | What it does / when to use | Paper | Lab (corresponding author, institution) | Tier · citations | Evaluation (source) |
|---|---|---|---|---|---|---|
| [BLAST+](https://blast.ncbi.nlm.nih.gov/) | alternative | NCBI BLAST command-line suite (blastp, makeblastdb). | [BMC Bioinformatics 2009](https://doi.org/10.1186/1471-2105-10-421) | Thomas Madden (National Institutes of Health) | standard · 25016 | no abstract or repo text available; see paper |
| [DIAMOND (v2)](https://github.com/bbuchfink/diamond) | default (F1) | Fast protein aligner with BLAST-like sensitivity modes (--ultra-sensitive). | [Nature Methods 2021](https://doi.org/10.1038/s41592-021-01101-x) | Hajk‐Georg Drost (Max Planck Institute for Developmental Biology) | standard · 5873 | Authors: “Here, we introduce an improved version of DIAMOND that greatly exceeds previous search performances and harnesses supercomputing to perform tree-of-life scale protein alignments in hours, while matching the sensitivity of the gold standard BLASTP.”; GitHub last push 2026-11 |
| [MMseqs2](https://github.com/soedinglab/MMseqs2) | alternative | Fast, sensitive protein search and clustering. The GPU-accelerated release (MMseqs2-GPU, doi:10.1038/s41592-025-02819-8) uses the same codebase and also accelerates ColabFold MSAs. | [Nature Biotechnology 2017](https://doi.org/10.1038/nbt.3988) | Johannes Söding (Max Planck Institute for Biophysical Chemistry) | standard · 5716 | GitHub last push 2026-11 |
| [HMMER 3](https://github.com/EddyRivasLab/hmmer) | alternative | Profile HMM search (hmmscan, hmmsearch, jackhmmer). | [PLoS Computational Biology 2011](https://doi.org/10.1371/journal.pcbi.1002195) | Sean R. Eddy (Howard Hughes Medical Institute) | standard · 7895 | Authors: “HMMER3 is substantially more sensitive and 100- to 1000-fold faster than HMMER2.”; GitHub last push 2026-10 |
| [HH-suite3](https://github.com/soedinglab/hh-suite) | alternative | HMM-HMM comparison for remote homology (HHblits, HHsearch). | [BMC Bioinformatics 2019](https://doi.org/10.1186/s12859-019-3019-7) | Johannes Söding (Max Planck Institute for Biophysical Chemistry) | standard · 1253 | GitHub last push 2026-10 |
| [PLMSearch](https://github.com/maovshao/PLMSearch) | alternative | Detects remote homologs by comparing protein language-model embeddings; recovers low-identity hits missed by BLAST and DIAMOND. | [Nature Communications 2024](https://doi.org/10.1038/s41467-024-46808-5) | Jianyi Yang (Shandong University) +1 | established · 125 | Authors: “Extensive experimental results show that PLMSearch can search millions of query-target protein pairs in seconds like MMseqs2 while increasing the sensitivity by more than threefold, and is comparable to state-of-the-art structure search methods.”; GitHub last push 2025-09 |
| [pLM-BLAST](https://github.com/labstructbioinf/pLM-BLAST) | alternative | Performs local alignment of per-residue language-model embeddings to detect distant homology and identify matching regions. | [Bioinformatics 2023](https://doi.org/10.1093/bioinformatics/btad579) | Stanisław Dunin-Horkawicz (Max Planck Institute for Biology) | newer · 96 | Authors: “Our benchmarks reveal that pLM-BLAST maintains a level of accuracy on par with HHsearch for both highly similar sequences (with >50% identity) and markedly divergent sequences (with <30% identity), while being significantly faster.”; GitHub last push 2026-10 |
| [Dense Homolog Retriever (DHR)](https://github.com/ml4bio/Dense-Homolog-Retrieval) | alternative | Fast, sensitive remote-homolog search based on dense retrieval; also builds MSAs for structure prediction. | [Nature Biotechnology 2024](https://doi.org/10.1038/s41587-024-02353-6) | Siqi Sun (Fudan University) +2 | newer · 58 | Authors: “Here, we offer an ultrafast, highly sensitive method, dense homolog retriever (DHR), for detecting homologs on the basis of a protein language model and dense retrieval techniques.”; GitHub last push 2026-06 |
