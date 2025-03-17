# Upstream pipeline workflow (HPC)

This documentation describes the **OrganellarMetagenomics** pipeline, a comprehensive workflow for extracting and assembling organellar genomes from metagenomic data. Designed for high-performance computing environments, the pipeline efficiently processes environmental DNA samples to recover complete chloroplast genomes and can be applied to all microbial eukaryotes, with examples focused on diatom species.
The pipeline runs on the Vlaams Supercomputer Center (VSC-HPC) (https://www.vscentrum.be/) and leverages Slurm job arrays for parallel processing of multiple samples, maximizing computational efficiency.

The OrganellarMetagenomics workflow consists of six main phases representing the upstream analyses performed on HPC infrastructure. Additional downstream analyses (annotation, comparative genomics, phylogenetic analysis) are performed on local computers and are not covered in this section.

1. **Environment Preparation**: Setting up directories and sample information
2. **Data Retrieval**: Downloading eDNA metagenomic data from public repositories
3. **Read Processing**: Quality control and trimming of raw sequencing reads
4. **Assembly**: Using GetOrganelle for targeted assembly of plastomes
5. **Optimizing Assembly**: Refining assembly parameters for improved results
6. **Quality Assessment**: Validating assemblies through mapping and variant calling


The data processing will be structured as follows: 

```
OrganellarMetagenomics/
├── 1_RawData/                  # Downloaded FASTQ files
├── 2_TrimmedData/              # Trimmed FASTQ files
├── 3_Assembly/                 # GetOrganelle assembly outputs
│   ├── AveRiv/                 # Ave River dataset (default parameters)
│   ├── AveRiv_R40_WS60/        # Optimized parameters
│   ├── ...
│   ├── LakeMen/                # Lake Mendota dataset
│   └── ResCRep/                # Římov Reservoir dataset
├── 4_QualityAssembly/          # Quality assessment outputs
│   ├── AveRiv/                 # Quality assessment for Ave River assemblies
│   ├── LakeMen/                # Quality assessment for Lake Mendota assemblies
│   └── ResCRep/                # Quality assessment for Římov Reservoir assemblies
├── customDB/                   # Custom reference databases
└── scripts/                    # Pipeline scripts
```

## 1. Environment Preparation

**Step 1**: Initial Setup

```
# Clone the repository
git clone https://github.com/GeertsManon/organellarMetagenomics.git
cd organellarMetagenomics
```

**Step 2**: Configuring Job Accounting

‼️ Proper accounting is essential for job allocation and billing on shared computing resources. The account string `l_fishgenomics_at_kul` should be changed to match your specific project allocation in all script headers. This ensures that computational resources used by your jobs are correctly allocated to your research group account.

```
# In all .slurm scripts, change:
#SBATCH --account=l_fishgenomics_at_kul  # Replace with your project ID
```

**Step 3**: Sample Information

The metagenomic sequencing data used in this study was retrieved from the NCBI Sequence Read Archive (SRA). These datasets represent different freshwater environments with varying diatom abundances:

* AveRiv (Ave River, Portugal) – Non-bloom freshwater samples, lower diatom abundance
* LakeMen (Lake Mendota, USA) – Algal bloom sample, high diatom abundance
* ResCRep (Římov Reservoir, Czech Republic) – Algal bloom sample, high diatom abundance

A `datasets.txt` file is included in the GitHub repository for reproducibility purposes. This file contains the mapping between sample IDs, SRA accessions, and dataset groups:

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

‼️ Important notes about the `datasets.txt` file:

* It is essential for all job array operations
* Scripts (`downloadData-A.slurm`, `downloadData-B.slurm`, `trimReads.slurm`) rely on this specific structure
* Do not change the file name or column format
* You can modify the values to analyze different datasets as needed

###  Utilizing Job Arrays for Parallel Processing

Slurm job arrays allow for the simultaneous execution of the same script across multiple samples. Instead of manually submitting separate jobs for each dataset, one command runs all jobs in parallel, reducing submission time and improving computational efficiency.

* Each dataset has an index number (ID) in the `datasets.txt` file
* The `--array=1-16` flag in Slurm executes the script separately for each dataset
* The script reads the corresponding SRA ID from datasets using its job index

Example of how each script accesses the appropriate sample:
```
# Inside each Slurm script
CONFIG=datasets.txt
SRR=$(awk -v ID=$SLURM_ARRAY_TASK_ID '$1==ID {print $2}' $CONFIG)
```
This approach allows you to process all 16 datasets in parallel, significantly reducing the total processing time.

## 2. Data retrieval

This section details the process of retrieving metagenomic data from public repositories and preparing it for assembly.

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
15 | SRR10955151 | 173,484,662 | 173,484,662
16 | ERR9631049 | 90,137,454 | 90,137,454

When these two values match for all datasets, it confirms complete and successful data retrieval with no loss of sequence information. This verification step is critical to ensure the integrity of input data before proceeding to quality control and assembly steps.

## 3. Read processing

This step is automatically triggered by the previous script, but can also be run manually:
```
# Only run this if step 2 didn't trigger it automatically
sbatch --array=1-16 scripts/trimReads.slurm
```

The `trimReads.slurm` script performs:

1. Pre-trimming Quality Assessment (`FastQC` v0.11.8)
2. Read Trimming & Filtering (`Trimmomatic` v0.39)
- Adapter Removal: The `ILLUMINACLIP:adapters:2:30:10` parameter identifies and removes adapter sequences that could interfere with downstream analyses. This setting allows for two mismatches in the seed, requires a minimum alignment score of 30 for palindrome matching, and a minimum score of 10 for simple adapter matching.
- Quality Trimming: A 4-base sliding window scans each read and trims when the average Phred quality score drops below 20 (`SLIDINGWINDOW:4:20`). This approach ensures that low-quality portions of reads are removed while preserving high-quality regions.
- Length Filtering: After quality trimming, reads shorter than 50 base pairs are discarded (`MINLEN:50`). This step ensures that only sufficiently long, high-quality reads are retained for assembly and analysis.
3. Post-trimming Quality Assessment (`FastQC` v0.11.8)

After the trimming process is complete, you can view detailed results for each sample by examining the results.log file using `cat 2_TrimmedData/results.log | sort -k1 -n`:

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

Only paired-end reads will be used for assembly. The resulting AveRiv paired-end reads (7 samples × 2 sequencing runs × 2 paired-end files) are concatenated into two final files (R1 and R2), as no significant differences in species composition between the seven replicates were previously found [(Curto et al., 2024)]. The other files are just renamed for clarity:
```
cat 2_TrimmedData/*ERR7*R1_paired*gz > 2_TrimmedData/AveRiv_R1_paired.fastq.gz
cat 2_TrimmedData/*ERR7*R2_paired*gz > 2_TrimmedData/AveRiv_R2_paired.fastq.gz

mv 2_TrimmedData/15_SRR10955151_R1_paired.fastq.gz 2_TrimmedData/LakeMen_R1_paired.fastq.gz
mv 2_TrimmedData/15_SRR10955151_R2_paired.fastq.gz 2_TrimmedData/LakeMen_R2_paired.fastq.gz

mv 2_TrimmedData/16_ERR9631049_R1_paired.fastq.gz 2_TrimmedData/ResCRep_R1_paired.fastq.gz
mv 2_TrimmedData/16_ERR9631049_R2_paired.fastq.gz 2_TrimmedData/ResCRep_R2_paired.fastq.gz

```

## 4. Assembly

This section covers the process of assembling chloroplast genomes from trimmed metagenomic data using GetOrganelle.
Assembly jobs are submitted for each dataset individually using the dataset (Averiv, LakeMen and ResCRep) name as an environment variable:

```
sbatch --export=SAMPLE=AveRiv scripts/assembleReads.slurm
sbatch --export=SAMPLE=ResCRep scripts/assembleReads.slurm
sbatch --export=SAMPLE=LakeMen scripts/assembleReads.slurm
```

Parameter explanations:

* Extended k-mer range (`-k 21,33,55,77,99,127`): Crucial for capturing both small-scale variations and larger repetitive regions in organellar genomes. Standard assemblers typically use smaller k-mer ranges. This extended range is particularly important in our pipeline as we work with both 150bp (LakeMen, ResCRep) and 250bp (AveRiv) read lengths, requiring different optimal k-mer sizes.
* Increased extension rounds (`-R 40`): Allows more iterative refinement cycles (4× the default), which is essential for recovering complete plastomes from metagenomic data where target DNA may be sparse. In environmental samples, organellar DNA can be rare, requiring additional extension rounds to complete the assembly.
* Non-embryophyte target (`-F other_pt`): Specifically targets diatom and algal plastomes rather than plant plastomes, improving the specificity of read recruitment. This database-driven approach helps filter out non-target sequences from the complex metagenomic mixture.

After successful completion, each assembly job produces the following directory structure:

## 5. Optimizing Assembly Parameters
For datasets with low target abundance or high complexity (like the AveRiv sample), the default assembly parameters may not yield complete organellar genomes. This section describes how to optimize the assembly process by creating and using a custom reference database.

### Step 1: Creating a custom reference database

When initial assemblies produce fragmented results, a custom database of closely related species can significantly improve assembly outcomes.

* Search the NCBI Nucleotide database for plastomes of species related to your target: `Cyclotella AND complete AND genome`. Then filter the results by selecting "Plastid" in the source database filter.
* Select the relevant reference sequences and download them in two formats: 
  -  One multi-FASTA file
  -  One multi-GenBank file 
* Store them in a directory `customDB`
```
customDB/
├── Cyclotella-n8.fasta
└── Cyclotella-n8.gb

0 directories, 2 files
```
* Use the `customDB.sh` script to build the database: 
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

### Step 2: Testing different parameters
* `--reduce-reads-for-coverage inf` and `--max-reads inf`: These parameters control read usage during assembly. Setting both to inf (infinity) ensures GetOrganelle uses all available reads matching the target organelle pattern. Without these settings, the program would automatically subsample reads once a certain coverage depth is reached. For assembly of organaller genomes from metagenomic datasets, which may have complex structures or uneven coverage, using all available reads helps ensure complete and accurate assembly.
* `-w WS`: Word size determines the k-mer size used for targeting reads during the initial mapping phase, before _de novo_ assembly begins. A smaller word size (e.g., 60) creates a more sensitive search that captures more potential organellar reads, including those with higher divergence from the reference. This increases sensitivity but may include more non-target reads. Larger word sizes (e.g., 160) create more stringent matching criteria, resulting in fewer but higher-confidence reads for assembly. The parameter sweep from 60 to 160 helps identify the optimal balance between sensitivity and specificity for diatom chloroplast genomes.
* `-s $SEED --genes $LABEL`: These parameters point to custom diatom reference databases. The seed database (`Cylotella-n8.seed.fasta`) provides reference sequences for initial read mapping, helping identify chloroplast-derived reads. The label database (`Cylotella-n8.label.fasta`) contains annotated genes that help identify functional regions and validate contigs. Using these custom diatom databases instead of default plant databases is essential for successful assembly when initial assembly showed fragmentation.


```
sbatch --export=SAMPLE=AveRiv,WS=60 scripts/finetuneAssembly.slurm
sbatch --export=SAMPLE=AveRiv,WS=80 scripts/finetuneAssembly.slurm
sbatch --export=SAMPLE=AveRiv,WS=100 scripts/finetuneAssembly.slurm
sbatch --export=SAMPLE=AveRiv,WS=120 scripts/finetuneAssembly.slurm
sbatch --export=SAMPLE=AveRiv,WS=140 scripts/finetuneAssembly.slurm
sbatch --export=SAMPLE=AveRiv,WS=160 scripts/finetuneAssembly.slurm
```

## 5. Manual Disentanglement

After running GetOrganelle, each assembly directory will contain several files:
```
extended_K127.assembly_graph.fastg
extended_K127.assembly_graph.fastg.extend-other_pt.csv
extended_K127.assembly_graph.fastg.extend-other_pt.fastg
get_org.log.txt
other_pt.K127.complete.graph1.1.path_sequence.fasta
other_pt.K127.complete.graph1.2.path_sequence.fasta
other_pt.K127.complete.graph1.selected_graph.gfa
```

Rather than relying on the automatically outputted scaffolds (`other_pt.K127.complete.graph1.2.path_sequence.fasta`), manual disentanglement of the raw assembly graph (`extended_K127.assembly_graph.fastg`) was performed.

Before proceeding to quality assessment, manually construct a scaffold from the assembly graph following the typical chloroplast genome structure:

* First LSC (Large Single Copy)
* Then IRa (Inverted Repeat a)
* Then SSC (Small Single Copy)
* Then IRb (Inverted Repeat b)

This will be explained in detail in other sections. 

Save the manually constructed scaffold as `4_QualityAssembly/$SAMPLE/$SAMPLE.fasta`

## 6. Quality Assessment


