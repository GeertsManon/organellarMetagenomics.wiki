This section describes the **OrganellarMetagenomics** pipeline workflow, from data retrieval to quality assessment. The pipeline runs on the Vlaams Supercomputer Center (VSC-HPC) and utilizes Slurm job arrays to process multiple samples in parallel efficiently.

1. Data Retrieval from NCBI SRA

(Runs on Supercomputer – VSC-HPC)

### Dataset Information

The metagenomic sequencing data used in this study was retrieved from the NCBI Sequence Read Archive (SRA). These datasets represent different freshwater environments, with varying diatom abundances:
* AveRiv (Ave River, Portugal) – Non-bloom freshwater samples, lower diatom abundance
* LakeMen (Lake Mendota, USA) – Algal bloom sample, high diatom abundance
* ResCRep (Římov Reservoir, Czech Republic) – Algal bloom sample, high diatom abundance

The dataset information is stored in a sample metadata file (samples), which links SRA Run IDs to their respective BioSample IDs and dataset origin:

ID	Run Accession	BioSample ID	Dataset
1	ERR7929439	SAMEA12185346	AveRiv
2	ERR7929537	SAMEA12185346	AveRiv
3	ERR7929557	SAMEA12185347	AveRiv
4	ERR7929451	SAMEA12185347	AveRiv
5	ERR7929462	SAMEA12185348	AveRiv
6	ERR7929570	SAMEA12185348	AveRiv
7	ERR7929651	SAMEA12185349	AveRiv
8	ERR7929524	SAMEA12185349	AveRiv
9	ERR7929542	SAMEA12185350	AveRiv
10	ERR7929654	SAMEA12185350	AveRiv
11	ERR7929666	SAMEA12185351	AveRiv
12	ERR7929552	SAMEA12185351	AveRiv
13	ERR7929567	SAMEA12185352	AveRiv
14	ERR7929671	SAMEA12185352	AveRiv
15	SRR10955151	SAMN12795923	LakeMen
16	ERR9631049	SAMEA14109794	ResCRep

Each Run Accession (SRA ID) represents an individual sequencing run, and multiple runs may belong to the same BioSample.

### Using Job Arrays for Parallel Processing

_What are Job Arrays?_
Slurm job arrays allow for the simultaneous execution of the same script across multiple samples. Instead of manually submitting separate jobs for each dataset, one command runs all jobs in parallel, reducing submission time and improving computational efficiency.

How Job Arrays Work
* Each dataset has an index number (ID) in the samples file.
* The --array=1-16 flag in Slurm executes the script separately for each dataset.
* The script reads the corresponding SRA ID from samples using its job index.

Once the job array is set up, raw sequencing reads are downloaded using SRA-Toolkit v3.0.5.

Executing the Download Script

To download sequencing reads:
`sbatch --array=1-16 scripts/downloadData-A.slurm
sbatch --array=1-16 scripts/downloadData-B.slurm`