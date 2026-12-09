# The Metagenome of Black Band Disease

This repository documents the assembly, binning and functional analysis of a nanopore metagenome from black band disease (BBD) on the coral *Acropora hyacinthus*. The analysis was completed for Workshop 4 of the MB5370 Marine Genomics module at James Cook University.

The workflow used Flye for metagenome assembly, MetaBAT 2 for binning, CheckM for bin quality assessment, GTDB-Tk for taxonomic classification, Prokka for gene annotation and MinPath for metabolic pathway inference. The assembly contained 7,980 contigs, with a total length of 66.57 Mb and an N50 of 12,994 bp. MetaBAT 2 generated 70 bins. The most complete bin, metabat.44, had 97.56% completeness and was classified as *Roseofilum reptotaenium_A* (Cyanobacteria). Its functional annotation identified photosynthesis-related genes, and MinPath identified the photosynthesis light reactions pathway and several sulfur-related pathways.

## Analysis

The following links provide the knitted results for each stage of the analysis.

1. [Assembly](01_assembly.md)
2. [Binning](02_binning.md)
3. [Bin quality](03_bin_quality.md)
4. [Taxonomy](04_taxonomy.md)
5. [Gene annotation](05_gene_annotation.md)
6. [Metabolic pathways](06_metabolic_pathways.md)

## Repository layout

Each step has a numbered RMarkdown file at the top of the repository and a folder where its commands are run.

| Step | Notes | Folder | Tool |
| --- | --- | --- | --- |
| Assembly | `01_assembly.Rmd` | `flye/` | Flye |
| Binning | `02_binning.Rmd` | `metabat/` | MetaBAT 2 |
| Bin quality | `03_bin_quality.Rmd` | `checkm/` | CheckM |
| Taxonomy | `04_taxonomy.Rmd` | `gtdbtk/` | GTDB-Tk |
| Gene annotation | `05_gene_annotation.Rmd` | `prokka/` | Prokka |
| Metabolic pathways | `06_metabolic_pathways.Rmd` | `minpath/` | MinPath |

`index.Rmd` combines all six analysis steps into one web page. Knitting this file produces `index.html`, which contains the complete analysis.
