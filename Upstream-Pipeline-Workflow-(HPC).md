# Upstream Pipeline Workflow (HPC)

This section describes the **OrganellarMetagenomics** pipeline workflow, from data retrieval to quality assessment. The pipeline runs on the Vlaams Supercomputer Center (VSC-HPC) (https://www.vscentrum.be/) and utilizes Slurm job arrays to process multiple samples in parallel efficiently.

The OrganellarMetagenomics pipeline consists of five main steps:

1. Environment Preparation - Setting up the environment and organizing sample information
2. Data Retrieval - Downloading eDNA metagenomic data from public repositories
3. Read Processing - Trimming and quality filtering of raw sequencing reads
4. Assembly - Using GetOrganelle for targeted assembly of plastomes
5. Analysis - Quality assessment by mapping and variant calling

Each step is implemented with efficient parallelization via Slurm job arrays, making it suitable for processing multiple datasets simultaneously in HPC environments.

The data processing will be structured as follows: 

```
OrganellarMetagenomics/
├── 1_RawData/                  # Downloaded FASTQ files
├── 2_TrimmedData/              # Trimmed FASTQ files
├── 3_Assembly/                 # GetOrganelle assembly outputs
├── 4_QualityAssembly/
└── scripts/                    # Pipeline scripts
    ├── downloadData-A.slurm
    ├── downloadData-B.slurm
    ├── trimReads.slurm
    ├── assembleReads.slurm
    └── qualityAssembly.slurm
```

## 1. Environment Preparation

**Step 1**: Create the project directory and download scripts

```bash
git clone https://github.com/GeertsManon/organellarMetagenomics.git
```

**Step 2**: Configure job accounting

‼️ Proper accounting is essential for job allocation and billing on shared computing resources. The account string `l_fishgenomics_at_kul` should be changed to match your specific project allocation in all script headers. This ensures that computational resources used by your jobs are correctly allocated to your research group account.

```
#SBATCH --account=l_fishgenomics_at_kul
```

**Step 3**: Create a _**samples**_ file for job array submissions

The metagenomic sequencing data used in this study was retrieved from the NCBI Sequence Read Archive (SRA). These datasets represent different freshwater environments with varying diatom abundances:
* AveRiv (Ave River, Portugal) – Non-bloom freshwater samples, lower diatom abundance
* LakeMen (Lake Mendota, USA) – Algal bloom sample, high diatom abundance
* ResCRep (Římov Reservoir, Czech Republic) – Algal bloom sample, high diatom abundance

Create a file called `samples` in the project root directory with the following content:

| ID  | Run Accession | BioSample ID  | Dataset  |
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

‼️ `downloadData-A.slurm`, `downloadData-B.slurm`, and `trimReads.slurm` scripts rely on this specific file name.

**Step 3**: Create the adapter sequences file

Create a file called `adapters.fasta` in the project root directory with the following content:
```
>PrefixPE/1
ACACTCTTTCCCTACACGACGCTCTTCCGATCT
>PrefixPE/2
GTGACTGGAGTTCAGACGTGTGCTCTTCCGATCT
>PE1
ACACTCTTTCCCTACACGACGCTCTTCCGATCT
>PE1_rc
AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT
>PE2
GTGACTGGAGTTCAGACGTGTGCTCTTCCGATCT
>PE2_rc
AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC
```

### Some info on job arrays for parallel processing

Slurm job arrays allow for the simultaneous execution of the same script across multiple samples. Instead of manually submitting separate jobs for each dataset, one command runs all jobs in parallel, reducing submission time and improving computational efficiency.

* Each dataset has an index number (ID) in the `samples` file
* The `--array=1-16` flag in Slurm executes the script separately for each dataset
* The script reads the corresponding SRA ID from samples using its job index

Example of how each script accesses the appropriate sample:
```
# Inside each Slurm script
CONFIG=samples
SRR=$(awk -v ID=$SLURM_ARRAY_TASK_ID '$1==ID {print $2}' $CONFIG)
```

This approach allows you to process all 16 datasets in parallel, significantly reducing the total processing time.

## 2. Data Retrieval and Trimming

This details the process of retrieving metagenomic data from public repositories and preparing it for assembly.

**Step 1**: Data Retrieval
The pipeline uses `SRA-Toolkit` v3.0.5 to download metagenomic datasets from NCBI's Sequence Read Archive.

```
sbatch --array=1-16 scripts/downloadData-A.slurm
```
This command launches the `downloadData-A.slurm` script for each sample, which:

1. Retrieves the SRA ID for the current job from the `samples` file
2. Uses `prefetch` to download the SRA file for that accession
3. Automatically launches `downloadData-B.slurm` upon completion

**Step 2**: Convert SRA to FASTQ format
This step is automatically triggered by the previous script, but can also be run manually:
```
# Only run this if step 1 didn't trigger it automatically
sbatch --array=1-16 scripts/downloadData-B.slurm
```

The `downloadData-B.slurm` script:

1. Uses `fasterq-dump` to convert SRA files to FASTQ format
2. Automatically launches `trimReads.slurm` for quality filtering

**Step 3**: Verify data completeness
Upon completion of data retrieval, the pipeline automatically generates a log file (`1_RawData/results.log`) that documents the download status of each dataset. This file can be accessed by `cat 1_RawData/results.log | sort -k1 -n` and contains four columns:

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
16 | ERR9631049 | 90,137,454 | 90,137,454

When these two values match for all samples, it confirms complete and successful data retrieval with no loss of sequence information. This verification step is critical to ensure the integrity of input data before proceeding to quality control and assembly steps.

## 3. Quality Control and Read Trimming

This step is automatically triggered by the previous script, but can also be run manually:
```
# Only run this if step 2 didn't trigger it automatically
sbatch --array=1-16 scripts/trimReads.slurm
```

The `trimReads.slurm` script performs:

1. Pre-trimming Quality Assessment (`FastQC` v0.11.8)
2. Read Trimming & Filtering (`Trimmomatic` v0.39)
   - Adapter removal using `ILLUMINACLIP:adapters:2:30:10`
   - Using a 4-base sliding window approach with `SLIDINGWINDOW:4:20`, quality trimming is performed by scanning the read and trimming it whenever the average Phred score falls below 20.
   - Short read removal using `MINLEN:50` 
3. Post-trimming Quality Assessment (`FastQC` v0.11.8)

Only paired-end reads will be used for assembly. The resulting AveRiv paired-end reads (7 samples × 2 sequencing runs × 2 paired-end files) are concatenated into two final files (R1 and R2), as no significant differences in species composition between the seven replicates were previously found [(Curto et al., 2024)]. The other files are just renamed for clarity: 
```
cat 2_TrimmedData/*ERR7*R1_paired* > 2_TrimmedData/AveRiv_R1_paired.fastq.gz
cat 2_TrimmedData/*ERR7*R2_paired* > 2_TrimmedData/AveRiv_R2_paired.fastq.gz

mv 2_TrimmedData/15_SRR10955151_R1_paired.fastq.gz > 2_TrimmedData/LakeMan_R1_paired.fastq.gz
mv 2_TrimmedData/15_SRR10955151_R2_paired.fastq.gz > 2_TrimmedData/LakeMan_R2_paired.fastq.gz

mv 2_TrimmedData/16_ERR9631049_R1_paired.fastq.gz > 2_TrimmedData/ResCRep_R1_paired.fastq.gz
mv 2_TrimmedData/16_ERR9631049_R2_paired.fastq.gz > 2_TrimmedData/ResCRep_R2_paired.fastq.gz

```