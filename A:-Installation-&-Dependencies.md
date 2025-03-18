# System Requirements

The **OrganellarMetagenomics** pipeline is designed to run on high-performance computing (HPC) clusters and has been tested on the Vlaams Supercomputer Center (VSC-HPC, Leuven, Belgium). The pipeline is Slurm-based, meaning job submission and resource management are handled via Slurm scripts.

The workflow is split between HPC environment (for computationally intensive steps) and local environment (for visualization and downstream analyses):

1. HPC Environment: Data acquisition, quality control, assembly, and read mapping
2. Local Environment: Assembly visualization, manual disentanglement, annotation, and phylogenetic analyses

# Supercomputer (VSC-HPC) Tools

All core bioinformatics tools required for data retrieval, quality control, assembly, and read mapping are preinstalled on VSC. If running on another HPC system, ensure the following dependencies are available:

| Tool | Version | Purpose |
|------|---------|---------|
| SRA-Toolkit | v3.0.5 | Download raw sequencing data from NCBI SRA |
| FastQC | v0.11.8 | Quality control of sequencing data |
| Trimmomatic | v0.39 | Quality trimming and adapter removal |
| GetOrganelle | v1.7.7.0 | Targeted de novo assembly of organellar genomes |
| SPAdes | v3.15.5 | Assembly engine integrated with GetOrganelle |
| Bowtie2 | v2.4.5 | Read alignment for targeted genome recovery |
| BLAST+ | v2.14.0 | Sequence similarity searches |
| SMALT | v0.7.6 | Read mapping for quality assessment |
| SAMtools | v1.13 | Manipulation of alignment files |
| BCFtools | v1.13 | Variant calling for assembly validation |

# Local Software

| Tool | Version | Purpose |
|------|---------|---------|
| Bandage | v0.8.1 | Assembly graph visualization and manual disentanglement |
| Geneious Prime | Latest | Genome analysis platform with plugins: |
| └─ MAFFT | v1.5.0 | Multiple sequence alignment |
| └─ RAxML-NG | v4.0 | Maximum-likelihood phylogenetic analysis |
| └─ MAUVE | v1.1.3 | Whole-plastome alignment and synteny analysis |
| R | v4.4.1 | Statistical computing environment |
| └─ circlize | v0.4.16 | Circular genome visualization in R and R Studio |

# Web-Based Tools

* [CHLOROBOX GeSeq](https://chlorobox.mpimp-golm.mpg.de/geseq.html) – Plastome annotation 
* [CHLOROBOX OrganellarGenomeDRAW (OGDRAW)](https://chlorobox.mpimp-golm.mpg.de/OGDraw.html) – Genome visualization 

# Installation Steps

## **Step 1**: Initial Setup

```
# Clone the repository
git clone https://github.com/GeertsManon/organellarMetagenomics.git
cd organellarMetagenomics
```

## **Step 2**: Configuring Job Accounting

‼️ Proper accounting is essential for job allocation and billing on shared computing resources. The account string `l_fishgenomics_at_kul` should be changed to match your specific project allocation in all script headers. This ensures that computational resources used by your jobs are correctly allocated to your research group account.

```
# In all .slurm scripts, change:
#SBATCH --account=l_fishgenomics_at_kul  # Replace with your project ID
```

## **Step 3**: Dataset Configuration

A `datasets.txt` file is included in the repository that maps dataset IDs to SRA accessions and dataset groups. This file is critical for job array operations and is used by most scripts. The file format is tab-delimited with columns for:

* `ID`: Sequential number for each dataset
* `SRR`: SRA Run Accession number
* `BioSample`: BioSample accession
* `Dataset`: Group identifier (e.g., AveRiv, LakeMen, ResCRep)

###  Example datasets

The metagenomic sequencing data used in this study was retrieved from the NCBI Sequence Read Archive (SRA). These datasets represent different freshwater environments with varying diatom abundances:

* AveRiv (Ave River, Portugal): Non-bloom freshwater samples with lower diatom abundance
* LakeMen (Lake Mendota, USA): Algal bloom sample with high diatom abundance
* ResCRep (Římov Reservoir, Czech Republic): Algal bloom sample with high diatom abundance

| ID  | SRR | BioSample  | Dataset  |
|---- |------------- |------------- |--------- |
| 1   | ERR7929439  | SAMEA12185346 | AveRiv   |
| 2   | ERR7929537  | SAMEA12185346 | AveRiv   |
| 3   | ERR7929557  | SAMEA12185347 | AveRiv   |
| 4   | ERR7929451  | SAMEA12185347 | AveRiv   |
| 5   | ERR7929462  | SAMEA12185348 | AveRiv   |
| 6   | ERR7929570  | SAMEA12185348 | AveRiv   |
| 7   | ERR7929651  | SAMEA12185349 | AveRiv   |
| 8   | ERR7929524  | SAMEA12185349 | AveRiv   |
| 9   | ERR7929542  | SAMEA12185350 | AveRiv   |
| 10  | ERR7929654  | SAMEA12185350 | AveRiv   |
| 11  | ERR7929666  | SAMEA12185351 | AveRiv   |
| 12  | ERR7929552  | SAMEA12185351 | AveRiv   |
| 13  | ERR7929567  | SAMEA12185352 | AveRiv   |
| 14  | ERR7929671  | SAMEA12185352 | AveRiv   |
| 15  | SRR10955151 | SAMN12795923  | LakeMen  |
| 16  | ERR9631049  | SAMEA14109794 | ResCRep  |

Each Run Accession (SRA ID) represents an individual sequencing run, and multiple runs may belong to the same BioSample.

##  Parallel Processing with Job Arrays

Slurm job arrays allow for the simultaneous execution of the same script across multiple samples. Instead of manually submitting separate jobs for each dataset, one command runs all jobs in parallel, reducing submission time and improving computational efficiency.

* Each dataset has an index number (ID) in the `datasets.txt` file
* The `--array=1-16` flag in Slurm executes the script separately for each dataset
* The script reads the corresponding SRA ID from datasets using its job index

Example of how each script accesses the appropriate dataset:
```
# Inside each Slurm script
CONFIG=datasets.txt
SRR=$(awk -v ID=$SLURM_ARRAY_TASK_ID '$1==ID {print $2}' $CONFIG)
```
This approach allows you to process all 16 datasets in parallel, significantly reducing the total processing time.

# References

For detailed information about the tools used in this pipeline, please refer to the following publications:

[Bolger, A. M., Lohse, M., & Usadel, B. (2014). Trimmomatic: a flexible trimmer for Illumina sequence data. Bioinformatics , 30(15), 2114–2120.](http://paperpile.com/b/ZK73Sv/xGbL)

[Camacho, C., Coulouris, G., Avagyan, V., Ma, N., Papadopoulos, J., Bealer, K., & Madden, T. L. (2009). BLAST+: architecture and applications. BMC Bioinformatics, 10, 421.](http://paperpile.com/b/ZK73Sv/Sfzp)

[Danecek, P., Bonfield, J. K., Liddle, J., Marshall, J., Ohan, V., Pollard, M. O., Whitwham, A., Keane, T., McCarthy, S. A., Davies, R. M., & Li, H. (2021). Twelve years of SAMtools and BCFtools. GigaScience, 10(2). https://doi.org/](http://paperpile.com/b/ZK73Sv/VFk6)[10.1093/gigascience/giab008](http://dx.doi.org/10.1093/gigascience/giab008)

[Greiner, S., Lehwark, P., & Bock, R. (2019). OrganellarGenomeDRAW (OGDRAW) version 1.3.1: expanded toolkit for the graphical visualization of organellar genomes. Nucleic Acids Research, 47(W1), W59–W64.](http://paperpile.com/b/ZK73Sv/Rrcm)

[Gu, Z., Gu, L., Eils, R., Schlesner, M., & Brors, B. (2014). circlize implements and enhances circular visualization in R. Bioinformatics (Oxford, England), 30(19), 2811–2812.](http://paperpile.com/b/ZK73Sv/YmPF)

[Jin, J.-J., Yu, W.-B., Yang, J.-B., Song, Y., dePamphilis, C. W., Yi, T.-S., & Li, D.-Z. (2020). GetOrganelle: a fast and versatile toolkit for accurate de novo assembly of organelle genomes. Genome Biology, 21(1), 241.](http://paperpile.com/b/ZK73Sv/yLv9)

[Katoh, K., & Standley, D. M. (2013). MAFFT multiple sequence alignment software version 7: improvements in performance and usability. Molecular Biology and Evolution, 30(4), 772–780.](http://paperpile.com/b/ZK73Sv/IltI)

[Prjibelski, A., Antipov, D., Meleshko, D., Lapidus, A., & Korobeynikov, A. (2020). Using SPAdes de novo assembler. Current Protocols in Bioinformatics / Editoral Board, Andreas D. Baxevanis ... [et Al.], 70(1), e102.](http://paperpile.com/b/ZK73Sv/IN4a)

[Tillich, M., Lehwark, P., Pellizzer, T., Ulbricht-Jones, E. S., Fischer, A., Bock, R., & Greiner, S. (2017). GeSeq - versatile and accurate annotation of organelle genomes. Nucleic Acids Research, 45(W1), W6–W11.](http://paperpile.com/b/ZK73Sv/hzTP)

[Wick, R. R., Schultz, M. B., Zobel, J., & Holt, K. E. (2015). Bandage: interactive visualization of de novo genome assemblies. Bioinformatics , 31(20), 3350–3352.](http://paperpile.com/b/ZK73Sv/m0xv)