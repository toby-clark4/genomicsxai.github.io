---
post_id: "2026-018"
title: "Benchmarking context-aware seq2func models against fine-tuned sequence-only models"

# Optional: image filename "your-image.png" in the same folder

# Optional: a PDF version of the post, e.g. the paper or preprint it reports,
# in the same folder and under 5 MB. Readers get View PDF and Download PDF
# buttons, and Google Scholar and Zenodo get this PDF instead of a printout of
# the page. Its first page should show the same title and authors as below.
# pdf: "paper.pdf"

# Optional: Enable KaTeX for inline/block math (e.g. $10^{-K}$)
math: true

# Author(s): list of names (used for /authors/<slug>/)
authors: ["Toby Clark", "Nathan Skene"]

# Optional: full details for citation, display and JSON-LD
authors_display:
  - name: "Toby Clark"
    affiliation: "UK Dementia Research Institute at Imperial, Imperial College London"
    orcid: "0009-0006-7119-4094"
  - name: "Nathan Skene"
    affiliation: "UK Dementia Research Institute at Imperial"
    orcid: "0000-0002-6807-3180"

editor: "Editor Name"

# Set automatically by the submission form to the GitHub login of the original
# submitter. Used by the form to surface "Update one of my previous posts" for
# the same account on later revisions. Safe to omit when authoring manually.
# submitter_github: "your-github-login"

# Add any number of tags. They're searchable on the blog homepage. See https://genomicsxai.github.io/tags/ for examples.
tags: ["genomics", "Seq2func", "Context-Seq2func", "Fine-Tuning", "Benchmarking", "Gene-Regulation", "Chromatin-Accessibility", "Alphagenome", "Alphagenome-2", "Cerberus", "Bolero", "ChromBPNet"]
# Category determines which homepage pill filter the post appears under.
# Supported values: "Announcement", "Blog Post", "Tutorial", "Perspective", "Paper Reviews"
#   - "Announcement"  → appears under the Announcements pill (editorial/community announcements)
#   - "Blog Post"     → appears under the Blogs pill (default for most posts)
#   - "Tutorial"      → appears under the Tutorials pill (step-by-step technical guides)
#   - "Perspective"   → appears under the Perspectives pill (opinion pieces, commentary)
#   - "Paper Reviews" → appears under the Paper Reviews pill (summaries/critiques of a published paper)
# Note: the homepage pills filter by `categories` only, not by `scope`.
categories: ["Blog Post"]

# One or more: protocols, tutorials, negative-results, discussions, insights, ideas
scope: ["insights"]
# One or more: technical, general, new-to-field
audience: ["technical"]
labs: ["Skene Lab"]

status: "submitted"
revision: 1

date_submitted: 2026-02-19
date_accepted: 
date: 2026-02-19

doi: ""
zenodo_url: ""
revision_history:
  - version: 1
    date: 2026-02-19
    notes: "Initial submission"
    # Optional: version-specific DOI / Zenodo record link
    doi: ""
    zenodo_url: ""
---

{{< summary >}}

Include a high-level summary of your post here. Alternatively editors can write a summary of the post if requested.

{{< /summary >}}

---

## Introduction

Sequence-to-function (seq2func) models predict molecular readouts, such as gene expression, transcription factor binding and chromatin accessibility, from DNA sequence. Traditional seq2func models, of which [AlphaGenome](https://www.nature.com/articles/s41586-025-10014-0) is the current generalist state-of-the-art, predict a predefined set of outputs from sequence alone, enabling prediction of many cell type-specific measurements in parallel. AlphaGenome uses transformer attention within a U-Net architecture to integrate information across distant positions in the DNA sequence, but a recent model, [Cerberus](https://www.biorxiv.org/content/10.64898/2026.10.02.756377v1), instead uses bidirectional state-space blocks built upon Mamba-2, which scale more effectively with increasing sequence length than full attention. Sequence-only models are restricted to making predictions only in tracks they see in training (without further fine-tuning), with cellular context being implicit in each output track. 

Context-aware seq2func models instead condition their sequence predictions on molecular measurements, for example gene expression profiles, which describe a particular cell type or state. This means that cellular context is supplied as an input rather than fixed by the choice of output track. With the recent release of [Bolero](https://www.biorxiv.org/content/10.64898/2026.10.19.760026v1) and [AlphaGenome 2](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphagenome-2-deciphering-how-cells-read-dna-to-better-understand-disease/alphagenome-2.pdf), Google DeepMind's context-aware successor to AlphaGenome, these models have reached a scale comparable to that of sequence-only models. Although both classes of seq2func model are trained to predict molecular profiles, a particularly useful application is to predict the effects of genetic variants by comparing predictions for a variant's reference and alternate alleles. This is valuable because models can learn from molecular profiles mapped to the reference genome, whereas experimentally profiling the effects of every possible variant is not feasible at genome scale. Making *in silico* variant effect predictions can still require substantial GPU time, meaning that it is important to know for a given task, which model and scoring approach is likely to give the most accurate predictions.

Recent seq2func models have often been evaluated on their ability to predict the effects of expression quantitative trait loci (eQTLs), which are variants associated with differences in gene expression. Chromatin accessibility QTLs (caQTLs) offer a complementary benchmark, and are potentially easier predict from sequence as they are more driven by the local surrounding sequence rather than by distal enhancers, as shown by [Tu et al., 2026](https://www.biorxiv.org/content/10.64898/2026.02.01.702969v1). Accessibility is also a less direct readout of the conditioning data for context-aware models, which help describe the relevant cell state but do not measure accessibility itself. We therefore evaluate models on a microglial caQTL dataset from [Kosoy et al., 2022](https://www.nature.com/articles/s41588-022-01149-1), previously used to evaluate [ChromBPNet](https://www.biorxiv.org/content/10.1101/2024.12.25.630221v4), AlphaGenome and AlphaGenome 2. Furthermore, as AlphaGenome lacks a dedicated microglial chromatin accessibility track, we can ask how fine-tuning a sequence-only model to a new cellular context compares with conditioning a model on the same data at inference time. By running this benchmark on AlphaGenome 2, AlphaGenome, Bolero and Cerberus, as well as ChromBPNet to give a short-context baseline, we aim to find out the best way to make variant effect predictions for a dataset of interest, and explore how this is affected by test-time augmentation (TTA), distillation and ensembling.

## The benchmark

The microglial caQTL dataset on which we test our model is the filtered dataset collected in the from prefrontal cortex tissue from Kosoy et al. 2022, consisting of 877 unique lead caQTL variants which overlap open chromatin peaks in microglia.

For each variant, we scored models as follows:
 1. Predefine a set of 100 shifts for TTA, chosen with the same seed for each model within a $\pm$ 2048 bp window for the long-context models and $\pm$ 100 bp for ChromBPNet
 2. Build a two sequence windows of the model's standard context length (2,114 bp for ChromBPNet, 524 kb for Bolero, 786 kb for Cerberus, 1 Mb for AlphaGenome and AlphaGenome 2), centred on the variant, one with the variant's reference allele and the other with the alternate allele.
 3. Build sequence windows with each shift applied for each model, and additionally for the reverse complement of each window with each shift.
 4. Run the models on each sequence window, averaging forward and reverse complement predictions for each allele and shift. 
 5. Score each window using the recommended scorer for each model - for long-context models this is the $\log_2$ fold change in signal in a 512 bp window of the alternate allele sequence relative to the reference allele sequence i.e. $\log_{2}(\frac{\sum{\mathrm{ALT} + \epsilon}}{\sum{\mathrm{REF}+\epsilon}})$, where $\epsilon$ is a pseudocount to prevent division by zero. For ChromBPNet it is the $log_2$ fold change in predicted counts for alternate relative to the reference allele.
 6. Average scores across shifts, then average across the model ensemble when this is present.
 
This protocol essentially follows the that used originally in Pampari et al. 2024 (the ChromBPNet paper), testing models on the `var.isused` subset of their released `caqtls.microglia.benchmarking.all.tsv.gz` and aiming to evaluate each model using their recommended inference setups, with the previously explained TTAs applied. To distinguish causal caQTLs from lead caQTLs which are in linkage disequilibrium with a causal caQTL, we used published posterior inclusion probabilities (PIPs) from Kosoy et al. 2022, where PIPs indicate the probability a SNP is causal for the observed change in chromatin accessibility at a given peak. These were calculated by meta-analysis of human microglia with iPSC-derived marcophage data, and contained PIPs for 789 of our 877 benchmark variants.

We used the released ChromBPNet model trained on microglial chromatin accessibility data, evaluating on the provided 5-fold ensemble using the official [ChromBPNet implementation](https://github.com/kundajelab/chrombpnet). For Cerberus predictions we used the released models and code from Calico (see [baskerville](https://github.com/calico/baskerville)), using the microglial chromatin accessibility track provided by the Cis-element Atlas ([CATlas](https://www.catlas.org/catlas/), [Zhang et al. 2021](https://doi.org/10.1016/j.cell.2021.10.024), track ID kai182). We ran the benchmark in fp32 over its published 8-fold ensemble (variant scores averaged across its eight fold checkpoints, which have different regions of the genome held out). For Bolero, we used the released [Borzoi10M checkpoint](https://huggingface.co/arcinstitute/bolero-models), conditioned separately on six adult human dorsolateral prefrontal cortex (DLPFC) microglial pseudobulks (MGC_1, region A46) from [Li et al. 2023](https://doi.org/10.1126/science.adf7044). We ensembled across the six pseudobulks to reduce reliance on results from a single cell population. For the base AlphaGenome comparison, we used the all-folds distilled checkpoint, which was trained to reproduce the output of an ensemble of multiple folds, using released weights and code from the JAX-based [alphagenome_research](https://github.com/google-deepmind/alphagenome_research) repository. We used the best-performing base track for predicting microglia caQTL effect sizes, which was suppressor macrophage DNase (CL:0000862). As AlphaGenome 2 does not yet have released weights, we queried the [AlphaGenome API](https://deepmind.google.com/science/alphagenome/api), conditioning on the built-in DLPFC microglia dataset (UBERON:0009834_CL:0000129), collecting forward and reverse complement predictions for each variant, but without shifting due to the limited number of allowed API calls.

## AlphaGenome fine-tuning

We fine-tuned AlphaGenome in JAX using the [alphagenome-ft](https://github.com/genomicsxai/alphagenome_ft) package, adapting the distilled model to predict the previously mentioned CATlas microglial ATAC-seq track (kai182). We tested three different fine-tuning types: heads-only, fine-tuning using low-rank adaptation (LoRA) on the transformer backbone and full fine-tuning. All of these methods involve training a new position-wise linear head to predict the new track, but differ in how they deal with the rest of the model. In heads-only fine-tuning, the encoder, transformer backbone and decoder are frozen, with only the head being trainable. In LoRA, the model is also frozen except for the new head, but low-rank adapters are applied to the query, key, value and output projection in the transformer attention layers. This allows the transformer layers to be updated in a parameter-efficient way, enabling fitting to the new task without requiring training of the full model. 

For both heads-only and LoRA fine-tuning, we performed a hyperparameter sweep on batch size, weight decay and learning rate, as well as LoRA rank and scaling parameter ($\alpha$) for the LoRA experiments. Full fine-tuning trains the full model along with the head, so is the most compute-intensive option, and to avoid instability from jointly training a new head with the backbone, we initialised the head with different checkpoints from the heads-only fine-tuning run, using the best-performing model for the benchmark. All fine-tuning runs were performed on a single NVIDIA H200 GPU.



## Results

![Figure 1: Predicted vs measured microglial caQTL effect sizes across the models. AlphaGenome 2 achieves the best performance in both Pearson and Spearman correlations, followed by fine-tuned AlphaGenome, then Cerberus, with Bolero performing better than ChromBPNet but worse than the other models. Points are coloured by PIP, with variants with missing PIPs in pink. The grey dashed line is y=x, which would indicate the perfect prediction for each variant.](benchmarking_predicted_vs_experimental_effects.png "width=700")

| Model          | Pearson correlation | Spearman correlation |
|----------------|-------------|-----------------|
|ChromBPNet      |0.602        |0.635            |
|AlphaGenome     |             |                 |
|Cerberus        |0.649        |0.672            |
|Bolero          |0.619        |0.662            |
|AlphaGenome 2   |**0.663**    |**0.691**        |

AlphaGenome 2 performs the strongest, followed by fine-tuning AlphaGenome. Across all models, it seems like the main failure mode tends to be incorrectly predicting a given variant to have little to no effect, shown by the high density of points around y=0. However, this could be at least partly due to these SNPs not being causal, as many have low PIPs from fine-mapping. Restricting the benchmark to variants with PIP > 0.5 improves AlphaGenome 2 Pearson $r% from 0.66 to 0.80 (n=329), while using variants with PIP < 0.5 decreases it to 0.56 (n=456). 

### How does fine-tuning method affect performance?


### How much does TTA help?

![Figure 3: Pearson correlations for each model with different TTA applied. For models with tested ensembles, "mean" refers to the mean per model in the ensemble. TTA marginally improves correlations without ensembling for ChromBPNet, Bolero and Cerberus but has little effect when ensembling.](tta_pearsons.png)

| Model               | No TTA    | Shift     | RC      | Shift + RC |
|---------------------|-----------|-----------|---------|------------|
|ChromBPNet (mean)    |0.58/0.61  |0.58/0.61  |0.59/0.62|0.59/0.62   |
|ChromBPNet (ensemble)|0.60/0.63  |0.60/0.63  |0.60/0.63|0.60/0.63   |
|Cerberus (mean)      |0.63/0.66  |0.63/0.66  |0.63/0.66|0.64/0.66   |
|Cerberus (ensemble)  |0.65/0.67  |0.65/0.67  |0.65/0.67|0.65/0.67   | 
|Bolero (mean)        |0.60/0.66  |0.61/0.66  |0.61/0.66|0.62/0.66   |
|Bolero (ensemble)    |0.60/0.66  |0.61/0.66  |0.61/0.66|0.62/0.66   |
|AlphaGenome 2        |0.66/0.69  |N/A        |0.66/0.69|N/A         |

Contrary to previous work on enhancer gene linking in [Karollus et al. 2023](https://doi.org/10.1186/s13059-023-02899-9) and [Murphy and Koo 2026](https://genomicsxai.github.io/blogs/2026-007/), we found that test-time augmentation does not meaningfully improve performance for most models, especially when ensembling or using a distilled model. Only RC augmentation improves ChromBPNet (shift augmentation actually marginally decreased performance). For both Bolero and Cerberus, shifting and reverse complementation augmentation have a small effect, which appears to be roughly additive when combining the two. There is no improvement, however, with any of the ensembles except Bolero, which is not a true ensemble as it is across microglial pseudobulks, not model folds (all are based on Borzoi fold 0), which could be why it does not improve performance and is still sensitive to TTA.

In the distilled models, TTA has essentially no effect at all. This isn't too surprising - distilled models are trained to reproduce the outputs of the fold-specific teacher models, and have shifting and reverse complementation, as well as random mutations, applied during the distillation process. This likely makes their predictions more similar when TTA is applied, reducing the need for it in improving performance.

## Discussion

## Code and Data Links

[Source code for the benchmark](https://github.com/neurogenomics/caqtl_benchmarking)
[Microglial caQTL dataset](https://www.synapse.org/Synapse:syn64126776)
[Microglial/Macrophage meta-caQTL PIPs](https://www.synapse.org/Synapse:syn30310050.1)

## References

1. Avsec, Ž. et al. Advancing regulatory variant effect prediction with AlphaGenome. *Nature*, 649, 1206–1218 (2026). https://doi.org/10.1038/s41586-025-10014-0
2. Kelley, D.R., Yuan, H., Huang, X., Linder, J. Cerberus: bidirectional state space blocks improve accuracy and efficiency of regulatory sequence models. *bioRxiv* (2026). https://doi.org/10.64898/2026.10.02.756377
3. Liu, H. et al. Predicting cell-state-specific gene regulation from DNA across species. *bioRxiv* (2026). https://doi.org/10.64898/2026.10.19.760026
4. Gayoso A., Mottram, A., Karollus A. et al. AlphaGenome 2 predicts regulatory activity and variant effects across cell states. *Google DeepMind preprint* (2026). https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphagenome-2-deciphering-how-cells-read-dna-to-better-understand-disease/alphagenome-2.pdf
5. Tu, X. et al. A modality gap in personal-genome prediction by sequence-to-function models. *bioRxiv* (2026). https://doi.org/10.64898/2026.02.01.702969
6. Kosoy, R. et al. Genetics of the human microglia regulome refines Alzheimer's disease risk loci. *Nat. Genet.* **54**, 1145-1154 (2022). https://doi.org/10.1038/s41588-022-01149-1
7. Pampari, A. et al. ChromBPNet: bias factorized, base-resolution deep learning models of chromatin accessibility reveal cis-regulatory sequence syntax, transcription factor footprints and regulatory variants. *bioRxiv* (2024). https://doi.org/10.1101/2024.12.25.630221
8. Zhang, K. et al. A single-cell atlas of chromatin accessibility in the human genome. *Cell* **184**(24), 5985-6001.E19 (2021). https://doi.org/10.1016/j.cell.2021.10.024
9. Li, Y.E. et al. A comparative atlas of single-cell chromatin accessibility in the human brain. *Science*, **382**(6667), eadf7044 (2023). https://doi.org/10.1126/science.adf7044 
10. Karollus, A., Mauermeier, T., Gagneur, J. Current sequence-based models capture gene expression determinants in promoters but mostly ignore distal enhancers. Genome Biology, 24, 56 (2023). https://doi.org/10.1186/s13059-023-02899-9
11. Murphy, A., Koo, P.K. Benchmarking seq2func models on distal enhancer effects with CRISPRi screens. Genomics x AI Blog, 25 June 2026. https://genomicsxai.github.io/blogs/2026-007/. https://doi.org/10.5281/zenodo.24198935

```