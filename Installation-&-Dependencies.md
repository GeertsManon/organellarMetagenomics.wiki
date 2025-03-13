# System Requirements

The **OrganellarMetagenomics** pipeline is designed to run on high-performance computing (HPC) clusters and has been tested on the Vlaams Supercomputer Center (VSC-HPC, Leuven, Belgium). The pipeline is Slurm-based, meaning job submission and resource management are handled via Slurm scripts.

# Supercomputer (VSC-HPC) Tools

All core bioinformatics tools required for data retrieval, quality control, assembly, and read mapping are preinstalled on VSC. If running on another HPC system, ensure the following dependencies are available:

* SRA-Toolkit (v3.0.5) – Download raw sequencing data from NCBI SRA
* Trimmomatic (v0.39) – Quality trimming and adapter removal
* GetOrganelle (v1.7.7.0) – Targeted de novo assembly of organellar genomes
* SPAdes (v3.15.5) – Assembly engine integrated with GetOrganelle
* Bowtie2 (v2.4.5) – Read alignment for targeted genome recovery
* BLAST+ (v2.14.0) – Sequence similarity searches
* Bandage (v0.8.1) – Assembly graph visualization and manual disentanglement
* SMALT (v0.7.6) – Read mapping for quality assessment
* SAMtools (v1.13) – Manipulation of alignment files
* BCFtools (v1.13) – Variant calling for assembly validation
* FastQC (v0.11.8) – Quality control of sequencing data

From the assembly visualization and taxonomic identification steps onward, all analyses are performed locally on a personal computer or using web-based tools rather than on the supercomputer.

# Local Software

* Bandage (v0.8.1) – Assembly graph visualization and manual disentanglement
* Geneious Prime Plugins:
* MAFFT (v7.490) – Multiple sequence alignment
* RAxML-NG (v1.1.0) – Maximum-likelihood phylogenetic analysis
* MAUVE (v2.4.0) – Whole-plastome alignment and synteny analysis

Web-Based Tools
* GeSeq – Plastome annotation ([CHLOROBOX GeSeq](https://chlorobox.mpimp-golm.mpg.de/geseq.html))
* OrganellarGenomeDRAW (OGDRAW) – Genome visualization ([OGDRAW Webtool](https://chlorobox.mpimp-golm.mpg.de/OGDraw.html))

Local R Analysis
* R (v4.4.1) – Statistical analysis and visualization
* > circlize (v0.4.16) – Circular genome visualization
