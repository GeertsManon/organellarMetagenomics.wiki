# Overview

The OrganellarMetagenomics pipeline's upstream workflow focuses on the initial data acquisition and processing steps. More specifically, yhis part of the pipeline handles data retrieval, quality control, and assembly of organellar genomes from metagenomic datasets using high-performance computing (HPC) infrastructure. These upstream steps are computationally intensive and form the foundation for all subsequent analyses. The workflow is designed explicitly for the [Vlaams Supercomputer Center (VSC-HPC)](https://www.vscentrum.be/) but can be adapted to other HPC environments with Slurm job scheduling.

# Upstream Pipeline Components

The OrganellarMetagenomics workflow comprises four main phases representing the upstream analyses performed on HPC infrastructure:

1. **Data Retrieval**: Downloading eDNA metagenomic data from public repositories
2. **Read Processing**: Quality control and trimming of raw sequencing reads
3. **Assembly**: Using GetOrganelle for targeted assembly of plastomes
4. **Optimizing Assembly**: Refining assembly parameters for improved assemblies

Once these upstream steps are completed, the resulting assembly graphs and contigs can be used for [manual disentanglement](https://github.com/GeertsManon/organellarMetagenomics/wiki/C:-Manual-Disentanglement-of-Chloroplast-Genomes-from-Metagenomic-Data-in-Bandage), [quality assessment](https://github.com/GeertsManon/organellarMetagenomics/wiki/D:-Quality-Assessment-of-Assembled-Organellar-Genomes), annotation, and phylogenetic analyses in downstream processes.

# Directory Structure

The directory will be structured as follows: 

```
organellarMetagenomics/
├── 1_RawData/                  # Downloaded FASTQ files
├── 2_TrimmedData/              # Trimmed FASTQ files
├── 3_Assembly/                 # GetOrganelle assembly outputs
│   ├── AveRiv/                 # Ave River dataset (default parameters)
│   ├── AveRiv_R40_DBn8_WS60/   # Optimized parameters
│   ├── ...
│   ├── LakeMen/                # Lake Mendota dataset
│   └── ResCRep/                # Římov Reservoir dataset
├── 4_QualityAssembly/          # Quality assessment outputs
│   ├── AveRiv/                 # Quality assessment for Ave River assemblies
│   ├── LakeMen/                # Quality assessment for Lake Mendota assemblies
│   └── ResCRep/                # Quality assessment for Římov Reservoir assemblies
├── customDB/                   # Custom reference databases
└── scripts/                    # Pipeline scripts
└── datasets.txt                # Configuration file for job array submissions containing metadata 
└── adapters.fasta              # Adapter sequences used for trimming
└── exampleFiles                # Files of AveRiv, LakeMen and ResCRep used in the paper
```

## 2. Data retrieval

This section details the process of acquiring metagenomic data from public repositories.

**Step 1**: Data retrieval
The pipeline uses `SRA-Toolkit` v3.0.5 to download metagenomic datasets from NCBI's Sequence Read Archive.

```
sbatch --array=1-16 scripts/downloadData-A.slurm
```
This command launches the `downloadData-A.slurm` script for each sample, which:

1. Retrieves the SRA ID for the current job from the `datasets.txt` file
2. Uses `prefetch` to download the SRA file for that accession
3. Automatically launches `downloadData-B.slurm` upon completion

**Step 2**: Convert SRA to FASTQ format
This step is automatically triggered by the previous script, but can also be run manually:
```
# Only run this if step 1 didn't trigger it automatically
sbatch --array=1-16 scripts/downloadData-B.slurm
```

The `downloadData-B.slurm` script performs the following operations:

1. Uses `fasterq-dump` to convert SRA files to paired-end FASTQ format
2. Compresses the resulting FASTQ files using gzip
3. Cleans up temporary files
4. Automatically triggers the read trimming step using `trimReads.slurm`

**Step 3**: Verifying Data Completeness
After download completion, the pipeline generates a log file (`1_RawData/results.log`) documenting the download status of each dataset.
To view the log sorted by sample ID:
```
cat 1_RawData/results.log | sort -k1 -n
```
The log contains the following information:
* `SLURM_ARRAY_TASK_ID`: The job array index corresponding to each sample
* `SRR`: The SRA accession identifier
* `READS_READ`: Number of reads processed from the source data
* `READS_WRITTEN`: Number of reads successfully written to FASTQ files

SLURM_ARRAY_TASK_ID | SRR | READS_READ | READS_WRITTEN
-- | -- | -- | --
1 | ERR7929439 | 1,762,268 | 1,762,268
2 | ERR7929537 | 7,641,896 | 7,641,896
3 | ERR7929557 | 6,353,052 | 6,353,052
4 | ERR7929451 | 3,064,208 | 3,064,208
5 | ERR7929462 | 3,897,996 | 3,897,996
6 | ERR7929570 | 5,420,638 | 5,420,638
7 | ERR7929651 | 3,418,600 | 3,418,600
8 | ERR7929524 | 5,110,022 | 5,110,022
9 | ERR7929542 | 6,385,492 | 6,385,492
10 | ERR7929654 | 2,156,428 | 2,156,428
11 | ERR7929666 | 6,150,308 | 6,150,308
12 | ERR7929552 | 3,253,874 | 3,253,874
13 | ERR7929567 | 6,486,334 | 6,486,334
14 | ERR7929671 | 1,937,040 | 1,937,040
15 | SRR10955151 | 173,484,662 | 173,484,662
16 | ERR9631049 | 90,137,454 | 90,137,454

> ⚠️ Important: When these two values match for all datasets, it confirms complete and successful data retrieval with no loss of sequence information. This verification step is critical to ensure the integrity of input data before proceeding to quality control and assembly steps.

## 3. Read processing

In this phase, the pipeline performs quality control and trimming raw sequencing reads to remove adapters, low-quality bases, and short fragments.
This step is automatically triggered by the previous script, but can also be run manually:
```
# Only run this if step 2 didn't trigger it automatically
sbatch --array=1-16 scripts/trimReads.slurm
```

The `trimReads.slurm` script executes a three-stage process:

1. Pre-trimming quality assessment using `FastQC` v0.11.8
2. Quality trimming and adapter removal using `Trimmomatic` v0.39
- Adapter Removal: The `ILLUMINACLIP:adapters.fasta:2:30:10` parameter identifies and removes adapter sequences that could interfere with downstream analyses. This setting allows for two seed mismatches, requiring a minimum alignment score of 30 for palindrome matching and a minimum score of 10 for simple adapter matching. If necessary, you can easily add adapter sequences to the `adapters.fasta` file.
- Quality Trimming: A 4-base sliding window scans each read and trims when the average Phred quality score drops below 20 (`SLIDINGWINDOW:4:20`). This approach ensures that low-quality portions of reads are removed while preserving high-quality regions.
- Length Filtering: After quality trimming, reads shorter than 50 base pairs are discarded (`MINLEN:50`). This step ensures that only sufficiently long, high-quality reads are retained for assembly and analysis.
3. Post-trimming quality assessment using `FastQC` v0.11.8

After completion, examine the detailed results for each sample:
```
cat 2_TrimmedData/results.log | sort -k1 -n
```
This provides a comprehensive summary table:
| SLURM_ARRAY_TASK_ID | INPUT_PAIRS | BOTH_SURVIVING | FORWARD_ONLY | REVERSE_ONLY | DROPPED |
|---------------------|-------------|----------------|--------------|--------------|---------|
| 1                   | 881134      | 444536         | 393749       | 8083         | 34766   |
| 2                   | 3820948     | 1914088        | 1725961      | 30472        | 150427  |
| 3                   | 3176526     | 1506642        | 1514590      | 23852        | 131442  |
| 4                   | 1532104     | 734066         | 721189       | 13129        | 63720   |
| 5                   | 1948998     | 1008932        | 844417       | 21284        | 74365   |
| 6                   | 2710319     | 1388571        | 1191053      | 27034        | 103661  |
| 7                   | 1709300     | 782203         | 848827       | 11865        | 66405   |
| 8                   | 2555011     | 1188451        | 1247179      | 19805        | 99576   |
| 9                   | 3192746     | 1607277        | 1433979      | 29073        | 122417  |
| 10                  | 1078214     | 537697         | 490934       | 8676         | 40907   |
| 11                  | 3075154     | 1428085        | 1506159      | 18074        | 122836  |
| 12                  | 1626937     | 765970         | 785093       | 11199        | 64675   |
| 13                  | 3243167     | 1418968        | 1666824      | 21265        | 136110  |
| 14                  | 968520      | 416362         | 506351       | 5511         | 40296   |
| 15                  | 86742331    | 80281183       | 3884548      | 1365215      | 1211385 |
| 16                  | 45068727    | 40490264       | 2784019      | 864772       | 929672  |

* `SLURM_ARRAY_TASK_ID`: The job array index corresponding to each sample
* `INPUT_PAIRS`: Total number of input read pairs before trimming
* `BOTH_SURVIVING`: Number of read pairs where both forward and reverse reads passed quality filtering
* `FORWARD_ONLY`: Number of read pairs where only the forward read passed quality filtering
* `REVERSE_ONLY`: Number of read pairs where only the reverse read passed quality filtering
* `DROPPED`: Number of read pairs completely discarded because neither read passed quality filtering

> ⚠️ Note: Only paired-end reads where both mates survive (`BOTH_SURVIVING`) will be used for assembly.

For the AveRiv dataset, which consists of multiple samples from the exact location, concatenate all filtered reads into combined files:

```
# Combine Ave River samples
cat 2_TrimmedData/*ERR7*R1_paired*gz > 2_TrimmedData/AveRiv_R1_paired.fastq.gz
cat 2_TrimmedData/*ERR7*R2_paired*gz > 2_TrimmedData/AveRiv_R2_paired.fastq.gz

# Rename Lake Mendota sample for consistency
mv 2_TrimmedData/15_SRR10955151_R1_paired.fastq.gz 2_TrimmedData/LakeMen_R1_paired.fastq.gz
mv 2_TrimmedData/15_SRR10955151_R2_paired.fastq.gz 2_TrimmedData/LakeMen_R2_paired.fastq.gz

# Rename Římov Reservoir sample for consistency
mv 2_TrimmedData/16_ERR9631049_R1_paired.fastq.gz 2_TrimmedData/ResCRep_R1_paired.fastq.gz
mv 2_TrimmedData/16_ERR9631049_R2_paired.fastq.gz 2_TrimmedData/ResCRep_R2_paired.fastq.gz

```
> 📝 Note: Ave River samples are combined because previous research [(Curto et al., 2024)](https://doi.org/10.1101/2024.12.17.628643) found no significant differences in species composition between the replicates.

## 4. Assembly

This section covers the process of assembling chloroplast genomes from the trimmed metagenomic data using GetOrganelle, the final step in the upstream workflow.
Submit assembly jobs for each dataset using the dataset name as an environment variable:

```
sbatch --export=SAMPLE=AveRiv scripts/assembleReads.slurm
sbatch --export=SAMPLE=ResCRep scripts/assembleReads.slurm
sbatch --export=SAMPLE=LakeMen scripts/assembleReads.slurm
```

The `assembleReads.slurm` script uses `GetOrganelle` v1.7.7.0 with the following key parameters:

Parameter explanations:

Parameter | Value | Explanation
-- | -- | --
-k | 21,33,55,77,99,127 | Extended k-mer range for capturing both small-scale variations and larger repetitive regions. Critical for datasets with different read lengths (150bp for LakeMen/ResCRep, 250bp for AveRiv).
-R | 40 | Increased extension rounds (4× the default) to allow more iterative refinement cycles, essential for recovering complete plastomes from complex metagenomic data.
-F | other_pt | Targets non-embryophyte (diatom/algal) plastomes specifically, improving the accuracy of read recruitment from metagenomic mixtures.

After running GetOrganelle, each assembly directory will contain several important files:

```
3_Assembly/SAMPLE/
├── extended_K127.assembly_graph.fastg                       # Raw assembly graph
├── extended_K127.assembly_graph.fastg.extend-other_pt.csv   # Extension details
├── extended_K127.assembly_graph.fastg.extend-other_pt.fastg # Extended graph
├── get_org.log.txt                                          # Detailed log file
├── other_pt.K127.complete.graph1.1.path_sequence.fasta      # Final output (haplotype 1)
├── other_pt.K127.complete.graph1.2.path_sequence.fasta      # Final output (haplotype 2)
└── other_pt.K127.complete.graph1.selected_graph.gfa         # GFA format graph
```
The key file for manual disentanglement is `extended_K127.assembly_graph.fastg`, which contains the raw assembly graph structure.
> ⚠️ Important: For challenging datasets like AveRiv and ResCRep, the automatically generated output file (`other_pt.K127.complete.graph1.path_sequence.fasta`) may be fragmented or incomplete. In such cases, manual disentanglement of the assembly graph is necessary, as described in the [manual disentanglement wiki](https://github.com/GeertsManon/organellarMetagenomics/wiki/C:-Manual-Disentanglement-of-Chloroplast-Genomes-from-Metagenomic-Data-in-Bandage).

## 5. Optimizing Assembly Parameters
For datasets with low target abundance or high complexity (like AveRiv), the default assembly parameters may not yield complete organellar genomes. This section describes how to optimize the assembly process for challenging datasets.

### **Step 1**: Creating a custom reference database

When initial assemblies produce fragmented results, a custom database of closely related species can significantly improve assembly outcomes.

1. Search NCBI Nucleotide database for related plastomes, eg `Cyclotella AND complete AND genome`
2. Filter results by selecting "Plastid" or "Mitochondrion" in the source database filter
3. Download sequences in two formats:
   -   Multi-FASTA file (for sequence content)
   -   Multi-GenBank file (for annotations)
4. Store them in the customDB directory:
```
customDB/
├── Cyclotella-n8.fasta
└── Cyclotella-n8.gb

0 directories, 2 files
```
5. Use the `customDB.sh` script to build the database: 
```
chmod +x scripts/customDB.sh
./scripts/customDB.sh customDB/Cyclotella-n8.gb customDB/Cyclotella-n8.fasta
```

```
customDB/
├── Cyclotella-n8_CDS
│   ├── gene
│   ├── intergene
│   │   └── intergene.fasta
│   └── statistics.txt
├── Cyclotella-n8.gb
├── Cyclotella-n8.label.fasta
└── Cyclotella-n8.seed.fasta

3 directories, 5 files
```

### **Step 2**: Testing different word sizes

Testing different word sizes can help identify the optimal assembly parameters for challenging datasets:
```
sbatch --export=SAMPLE=AveRiv,WS=60 scripts/finetuneAssembly.slurm
sbatch --export=SAMPLE=AveRiv,WS=80 scripts/finetuneAssembly.slurm
sbatch --export=SAMPLE=AveRiv,WS=100 scripts/finetuneAssembly.slurm
sbatch --export=SAMPLE=AveRiv,WS=120 scripts/finetuneAssembly.slurm
sbatch --export=SAMPLE=AveRiv,WS=140 scripts/finetuneAssembly.slurm
sbatch --export=SAMPLE=AveRiv,WS=160 scripts/finetuneAssembly.slurm
```

The `finetuneAssembly.slurm` script uses the following advanced parameters:

| Parameter | Value | Explanation |
| --- | --- | --- |
| `--reduce-reads-for-coverage` | `inf` | Disables automatic read subsampling, ensuring all reads matching target patterns are used. Essential for metagenomic data with target coverage is low. |
| `--max-reads` | `inf` | Removes the limit on total read usage, allowing all available reads to contribute to the assembly. |
| `-w` | `60-160` (in increments of 20) | Word size for initial read mapping. Smaller values (60) increase sensitivity for divergent reads; larger values (160) increase specificity. Testing multiple values helps find the optimal balance. |
| `-s $SEED` | Points to `Cyclotella-n8.seed.fasta` | Custom reference sequences for initial read mapping, specifically tailored to diatom plastomes. |
| `--genes $LABEL` | Points to `Cyclotella-n8.label.fasta` | Annotated genes that help identify functional regions and validate contigs. |





