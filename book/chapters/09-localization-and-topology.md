# Chapter 9. Localization and topology

*This chapter reproduces [README section 8](../../README.md#section-8): the section notes, the full tool table with paper, lab, tier and evaluation, and the benchmark notes. Links point back into the repository.*

Signal peptides, topology and subcellular localization (F1+ add-ons).

**Needs:** usually only the proteins (SignalP, TargetP and similar). Keep these as F1+ add-on columns, not as a second master table. [Data needs by scenario](../../README.md#data-needs)

**Clusters:**
- *Signal peptide and topology* (complementary): SignalP 6.0, DeepTMHMM or TMbed or TMHMM 2.0 or Phobius. SignalP 6.0 for signal peptides plus one topology tool: DeepTMHMM or TMbed by default, TMHMM 2.0 only to reproduce older tables. Phobius and TMbed also call signal peptides.
- *Organelle targeting* (alternatives): TargetP 2.0, LOCALIZER, DeepLoc 2.1, WoLF PSORT. Use TargetP 2.0 for plastid and mitochondrial targeting, and DeepLoc 2.1 for multi-compartment calls.
- *Plant secretome* (in order): SignalP 6.0, ApoplastP. After SignalP, ApoplastP separates apoplastic proteins.

![Secretory pathway organelles](../../figures/external/SCH_GFA_06_secretory_pathway_organelles.png)

*Figure. Organelles of the secretory pathway, the route behind many subcellular localization predictions. Image: “Organelles of the Secretory Pathway.png” by Holly Fischer, University of Michigan, CC BY 3.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Organelles_of_the_Secretory_Pathway.png).*

![Signal peptide types](../../figures/external/GFA_09_S04_signalp6_five_signal_peptide_types_fig1.jpg)

*Figure. Region structure of the five signal peptide types distinguished by SignalP 6.0. From Teufel et al. 2022, Nature Biotechnology, Fig. 1, [doi:10.1038/s41587-021-01156-3](https://doi.org/10.1038/s41587-021-01156-3), CC BY 4.0, unchanged.*

![Transmembrane topology](../../figures/external/GFA_09_S04_transmembrane_topology_tmem141.png)

*Figure. Predicted transmembrane topology of TMEM141, with inside and outside orientation. Image: “TMEM141 Transmembrane Diagram.png” by Doodlendoodle21, CC0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:TMEM141_Transmembrane_Diagram.png).*

![SignalP 6.0 performance](../../figures/external/signalp6_fig2_performance.jpg)

*Figure. SignalP 6.0 versus SignalP 5.0 for signal peptide detection and cleavage-site prediction. From Teufel et al. 2022, Nature Biotechnology, Fig. 2, [doi:10.1038/s41587-021-01156-3](https://doi.org/10.1038/s41587-021-01156-3), CC BY 4.0, unchanged.*

![TargetP 2.0 ROC curves](../../figures/external/targetp2_fig3_roc.jpg)

*Figure. ROC curves for identifying signal peptides and mitochondrial, chloroplast and luminal transit peptides with TargetP 2.0 and other methods. From Almagro Armenteros et al. 2019, Life Science Alliance, Fig. 3, [doi:10.26508/lsa.201900429](https://doi.org/10.26508/lsa.201900429), CC BY 4.0, unchanged.*


| Tool | Role | What it does / when to use | Paper | Lab (corresponding author, institution) | Tier · citations | Evaluation (source) |
|---|---|---|---|---|---|---|
| [SignalP 6.0](https://services.healthtech.dtu.dk/services/SignalP-6.0/) | default (signal peptides) | Signal peptide prediction (all five types) with protein language model. | [Nature Biotechnology 2022](https://doi.org/10.1038/s41587-021-01156-3) | Henrik Nielsen (Technical University of Denmark) | standard · 3441 | Paper: “We introduce SignalP 6.0, a machine learning model that detects all five SP types and is applicable to metagenomic data.” |
| [TMHMM 2.0](https://services.healthtech.dtu.dk/services/TMHMM-2.0/) | alternative | Transmembrane helix prediction (HMM). | [Journal of Molecular Biology 2001](https://doi.org/10.1006/jmbi.2000.4315) | Anders Krogh (Technical University of Denmark) | standard · 14533 | no abstract or repo text available; see paper |
| [Phobius](https://phobius.sbc.su.se/) | alternative | Combined transmembrane topology and signal peptide predictor. | [Journal of Molecular Biology 2004](https://doi.org/10.1016/j.jmb.2004.03.016) | Erik L. L. Sonnhammer (Karolinska Institutet) | standard · 2783 | no abstract or repo text available; see paper |
| [WoLF PSORT](https://wolfpsort.hgc.jp/) | alternative | Subcellular localization prediction with a plant model. | [Nucleic Acids Research 2007](https://doi.org/10.1093/nar/gkm259) | Kenta Nakai (Korea Center for Disease Control and Prevention) | standard · 4718 | no abstract or repo text available; see paper |
| [LOCALIZER](https://localizer.csiro.au/) | alternative | Predicts chloroplast, mitochondrial and nuclear localization of plant and effector proteins. | [Scientific Reports 2017](https://doi.org/10.1038/srep44598) | Jana Sperschneider (Commonwealth Scientific and Industrial Research Organisation) | standard · 521 | Authors: “LOCALIZER shows greater prediction accuracy for chloroplast and mitochondrial targeting compared to other methods for 652 plant proteins.” |
| [DeepLoc 2.1](https://services.healthtech.dtu.dk/services/DeepLoc-2.1/) | alternative | Subcellular localization + membrane protein type from PLMs. | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae237) | Henrik Nielsen (Technical University of Denmark) | established · 290 | Authors: “Notably, DeepLoc 2.1 outperforms existing models, with the larger ProtT5 model exhibiting a marginal advantage over the ESM-1B model.” |
| [TargetP 2.0](https://services.healthtech.dtu.dk/services/TargetP-2.0/) | alternative | N-terminal targeting peptides (signal, mitochondrial, chloroplast, thylakoid). | [Life Science Alliance 2019](https://doi.org/10.26508/lsa.201900429) | Arne Elofsson (Stockholm University) +1 | standard · 1263 | Paper: “Here, we demonstrate this by presenting TargetP 2.0, a novel state-of-the-art method to identify N-terminal sorting signals, which direct proteins to the secretory pathway, mitochondria, and chloroplasts or other plastids.” |
| [DeepTMHMM](https://dtu.biolib.com/DeepTMHMM) | default topology (DeepTMHMM or TMbed) | Transmembrane topology prediction (preprint). | [bioRxiv (Cold Spring Harbor Laboratory) 2022](https://doi.org/10.1101/2022.04.08.487609) | Ole Winther (University of Copenhagen) | standard · 1984 | Authors: “We introduce DeepTMHMM, a deep learning protein language model-based algorithm that can detect and predict the topology of both alpha helical and beta barrels proteins with unprecedented accuracy.” |
| [TMbed](https://github.com/BernhoferM/TMbed) | default topology (DeepTMHMM or TMbed) | Predicts transmembrane helices, beta-barrels and signal peptides from ProtT5 embeddings; fast across whole proteomes. | [BMC Bioinformatics 2022](https://doi.org/10.1186/s12859-022-04873-x) | Michael Bernhofer (Technical University of Munich) | established · 122 | Authors: “TMbed completes predictions for entire proteomes within hours on a single consumer-grade desktop machine at performance levels similar or better than methods, which are using evolutionary information from multiple sequence alignments (MSAs) of protein …”; GitHub last push 2026-02 |
| [ApoplastP](https://apoplastp.csiro.au/) | alternative | Predicts whether a plant or effector protein localises to the apoplast; complements SignalP when defining a secretome. | [New Phytologist 2017](https://doi.org/10.1111/nph.14946) | Jana Sperschneider (Commonwealth Scientific and Industrial Research Organisation) | established · 225 | Authors: “ApoplastP predicts apoplastic localization in effectors with a sensitivity of 75% and a false positive rate of 5%, improving the accuracy of cysteine-rich classifiers by > 13%.” |
| [SUBA3](https://suba.live/) | alternative | Arabidopsis subcellular location database combining experiments and predictors; use to check plant localization calls. | [Nucleic Acids Research 2012](https://doi.org/10.1093/nar/gks1151) | A. Harvey Millar (The University of Western Australia) | established · 318 | no abstract or repo text available; see paper |
