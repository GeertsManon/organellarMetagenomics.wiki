High-quality organellar genome assemblies require validation through uniform sequencing depth across the genome and the absence of sequence variants, indicating that the assembled reads originate from the same species. This wiki page describes the quality assessment process used in the OrganellarMetagenomics pipeline. Our quality assessment approach combines read mapping, depth analysis, and variant calling to verify accuracy at both the assembly and manual disentanglement stages. The entire process is automated through a single script (`qualityAssembly.slurm`).

The quality assessment can be run with a single script for each sample:
```
sbatch --export=SAMPLE=AveRiv scripts/qualityAssembly.slurm
sbatch --export=SAMPLE=LakeMen scripts/qualityAssembly.slurm
sbatch --export=SAMPLE=ResCRep scripts/qualityAssembly.slurm
```

The `qualityAssembly.slurm` script automates the following processes:
1. **Read mapping**: maps reads to the assemblies using `SMALT` v0.7.6 (https://www.sanger.ac.uk/tool/smalt/) with multiple percent identity thresholds (80, 85, 90, 95-99). Parameters used:

   *   `index` command: indexes the assembly (10.000 - 200.000 bp) with a k-mer size of 13 (`-k 13`) and step size of 1 (`-s 1`)
   *   `map` command: exhaustive search (`-x`) where each mate in paired-end reads is mapped independently for optimal alignment
   *.  `map` command: mapping reads with a minimum percent identity (`-y`)

2. **Processing mapped reads**: converts, sorts, and analyzes mapped reads using `SAMtools` v1.13. Key operations:

   *   Converting SAM to BAM and sorting reads based on position
   *   Calculating per-site read depth for all positions, including zeros (`-a`)

3. **Variant calling**: generates genotype likelihoods and calls variants with specific filtering criteria. Parameters used:

   *  `mpileup` command: includes allelic depth (`-a INFO/AD`)
   *  `call` command: uses an alternative model for multiallelic calling (-m) and outputs only variant sites (`-v`)
   *  `view` command: filters with thresholds of depth ≥ 10 and quality ≥ 20
> ‼️ Note: these filter parameters should be adjusted after examining your specific dataset! The default thresholds are starting points only. Always check how your data looks before finalizing filter criteria, as appropriate thresholds may vary depending on sequencing depth, sample complexity, and assembly quality.

The script generates a log file and can be accessed by: 
```
4_QualityAssembly/AveRiv/results.log | sort -k1 -n
```
The file contains key metrics for each percent identity threshold:
SAMPLE | ID | N_READS  | N_READS_UNMAPPED | N_READS_MAPPED | MEAN | MEDIAN | BREADTH | HET | HOM
-------|-----|----------|-----------------|---------------|------|--------|---------|-----|-----
AveRiv | 80  | 30283696 | 30226720        | 56976         | 93   | -      | 100.00  | 603 | 28
AveRiv | 85  | 30283696 | 30231421        | 52275         | 91   | -      | 100.00  | 7   | 8
AveRiv | 90  | 30283696 | 30233782        | 49914         | 90   | -      | 99.00   | 3   | 0
AveRiv | 95  | 30283696 | 30234671        | 49025         | 89   | -      | 99.00   | 2   | 0
AveRiv | 96  | 30283696 | 30234754        | 48942         | 89   | -      | 99.00   | 2   | 0
AveRiv | 97  | 30283696 | 30234859        | 48837         | 89   | -      | 99.00   | 2   | 0
AveRiv | 98  | 30283696 | 30235144        | 48552         | 89   | -      | 99.00   | 0   | 0
AveRiv | 99  | 30283696 | 30236030        | 47666         | 88   | -      | 99.00   | 0   | 0

* `SAMPLE`: Sample name
* `ID`: Percent identity threshold
* `N_READS`: Total number of reads
* `N_READS_UNMAPPED`: Number of unmapped reads
* `N_READS_MAPPED`: Number of mapped reads
* `MEAN`: Mean sequencing depth
* `MEDIAN`: Median sequencing depth 
* `SD`: Standard deviation of sequencing depth 
* `BREADTH`: Percentage of assembly covered by at least one read
* `HET`: Number of heterozygous SNPs
* `HOM`: Number of homozygous SNPs

# Guidelines for Interpretation

* Optimal percent identity: Look for the threshold where HET and HOM SNPs are minimized while maintaining good coverage. In the example above, 98-99% identity gives the best results for AveRiv.
* Coverage breadth: Should be close to 100% for complete assemblies
* HET SNPs at lower percent identities (80-90%): Usually indicate the presence of multiple related species in the sample
* HET SNPs at higher percent identities (95-99%): Typically indicate mixed populations of the same species (strain variation)
* HOM SNPs: Homozygous variants may indicate technical misassemblies, especially when clustered in a small genomic window
* Mapped reads ratio: The proportion of reads that map to the assembly can indicate the abundance of the target organism in the sample

| Issue | Possible Indicator | Solution |
|-------|-------------------|----------|
| Mixed populations | High number of HET SNPs at higher identity thresholds (95-99%) | Use higher percent identity thresholds while monitoring coverage. Find an optimal balance between minimizing variants and maintaining high sequencing depth. |
| Multiple species | High number of HET SNPs at lower identity thresholds (80-90%) | Increase identity thresholds to isolate the target organism from related species in the metagenome. |
| Misassemblies | Persistent HOM SNPs across identity thresholds | Review assembly graph and disentanglement process. Check for incorrectly merged contigs or quadripartite structure errors. |
| Low organism abundance | Low percentage of mapped reads | No direct solution needed; this indicates the organism's relative abundance in the community. Document as assembly metadata. |
| Assembly gaps | Coverage breadth < 99% | Examine assembly graph for missing regions. May result from fragmented assemblies with reference-based gap filling. |

# Visualization

Next, we visualize coverage, SNPs, and GC content to identify potential assembly issues further. The pipeline generates circular plots using the R package `circlize` v0.4.16, providing an intuitive view of problematic regions. To create these visualizations, use the R script provided in the repository (scripts/visualize_assembly_quality.R). This script should be run locally in `RStudio` after transferring the necessary files from your HPC environment (`.vcf` and `.depth.txt` files). Before execution, modify the file paths in the script to match your local directory structure. Since this visualization step is not automated within the SLURM workflow, it requires manual intervention and customization to your specific setup.
The script calculates: 
* Per-site read depths (averaged over 5 bp windows)
* SNP positions (from filtered VCF files)
* GC content (calculated in 150 bp windows)

These visualizations allow you to:

* Identify regions with abnormally high or low coverage
* Spot clusters of SNPs that may indicate problematic regions
* Correlate coverage variations with GC content
* Detect potential assembly errors or regions of mixed populations

When reviewing the visualizations, look for:

* Even coverage: Uniform depth across the genome indicates good assembly quality
* Coverage drops: May correspond with GC-rich regions or assembly errors
* SNP clusters: Concentrated SNPs in specific regions may indicate problematic assembly
* Coverage spikes: Abnormally high coverage can indicate collapsed repeats or regions shared with other species
These patterns provide valuable diagnostic information about the assembly's accuracy and completeness, helping to validate your organellar genome reconstruction.

# References

[Danecek, P., Bonfield, J. K., Liddle, J., Marshall, J., Ohan, V., Pollard, M. O., Whitwham, A., Keane, T., McCarthy, S. A., Davies, R. M., & Li, H. (2021). Twelve years of SAMtools and BCFtools. GigaScience, 10(2). https://doi.org/](http://paperpile.com/b/ZK73Sv/VFk6)[10.1093/gigascience/giab008](http://dx.doi.org/10.1093/gigascience/giab008)

[Gu, Z., Gu, L., Eils, R., Schlesner, M., & Brors, B. (2014). circlize implements and enhances circular visualization in R. Bioinformatics (Oxford, England), 30(19), 2811–2812.](http://paperpile.com/b/ZK73Sv/YmPF)

