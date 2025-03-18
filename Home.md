# Overview

**OrganellarMetagenomics** is a bioinformatics pipeline designed for targeted assembly of organellar genomes (plastomes, mitogenomes) from metagenomic data (short reads). This approach enhances genome recovery from environmental DNA (eDNA) samples by leveraging assembly graphs, providing higher taxonomic resolution than traditional methods.

# Key Features
* Targeted-associated _de novo_ assembly using GetOrganelle of organellar genomes from metagenomic datasets
* Manual graph disentanglement to improve assembly completeness
* Taxonomic validation through sequence similarity, gene order conservation, and phylogenetic analysis
* Optimized for low-abundance species in complex eDNA samples

# Applications
* Mining existing eDNA datasets for overlooked taxonomic diversity
* Reconstructing complete organellar genomes from mixed-species samples
* Improving taxonomic resolution in microbial and algal community analyses
* Complementing reference databases for underrepresented taxa, creating a positive feedback loop where each newly recovered genome enhances future recovery efforts

# Documentation
The following wiki pages provide detailed information on installing and using the OrganellarMetagenomics pipeline:

* [A: Installation & Dependencies](https://github.com/GeertsManon/organellarMetagenomics/wiki/A:-Installation-&-Dependencies) - Setup instructions and software requirements
* [B: Upstream Pipeline Workflow using HPC](https://github.com/GeertsManon/organellarMetagenomics/wiki/B:-Upstream-pipeline-workflow-using-HPC) - Running the pipeline on high-performance computing environments
* [C: Manual Disentanglement of Chloroplast Genomes](https://github.com/GeertsManon/organellarMetagenomics/wiki/C:-Manual-Disentanglement-of-Chloroplast-Genomes-from-Metagenomic-Data-in-Bandage) - Step-by-step guide for manual curation of assembly graphs
* [D: Quality Assessment of Assembled Organellar Genomes](https://github.com/GeertsManon/organellarMetagenomics/wiki/D:-Quality-Assessment-of-Assembled-Organellar-Genomes) - Validation and quality control of assemblies