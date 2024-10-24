Welcome to the nf-ducken wiki!

# Introduction

`nf-ducken` is a workflow for end-to-end amplicon processing for meta-analyses.

This amplicon sequencing pipeline integrates the microbiome bioinformatics platform QIIME 2 [(Bolyen et al., 2019)](https://doi.org/10.1038/s41587-019-0209-9) and the workflow manager Nextflow [(Di Tommaso et al., 2017)](https://doi.org/10.1038/nbt.3820). The aim is to establish a computational pipeline to perform necessary analysis, and also adhere to principles of good data engineering practices by being:

* scalable, to many hundreds to thousands of samples
* reproducible, keeping record of software versions and environments
* automated, to minimize manual interaction and human error, and
* standardized, in order that multiple datasets may be analyzed through a uniform workflow

# Summary

A Nextflow pipeline enabling high-throughput, parallelized meta-analysis of marker gene data.

No more need to manually launch one analysis step after another. With `nf-ducken`, execute a single workflow that will take you through all necessary pre-processing steps:

1. Data import: Import local FASTQ files (`qiime tools import`) or download from the SRA (`q2-fondue`)
2. Optional adapter trimming: `q2-cutadapt`
3. Initial quality control and denoising: `q2-dada2`
4. Optional closed-reference OTU clustering: `q2-vsearch`
5. Taxonomy classification: `q2-feature-classifier`
6. Collapse to taxon of interest: `q2-taxa`

These are illustrated in the flowchart below:

![workflow_no_code_or_obj](https://github.com/user-attachments/assets/d1d09a2e-a8ec-431d-b2d6-4b9a5aee180c)

# Quick Start

## Setup

## Inputs

## Outputs

# Credits

## Authors



## References

1. [Bolyen et al., 2019](https://doi.org/10.1038/s41587-019-0209-9), _Nature Biotechnology:_ Reproducible, interactive, scalable and extensible microbiome data science using QIIME 2
2. [Di Tommaso et al., 2017](https://doi.org/10.1038/nbt.3820), _Nature Biotechnology:_ Nextflow enables reproducible computational workflows