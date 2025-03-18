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

The script generates numerous output files for each identity threshold in the `4_QualityAssembly/<SAMPLE>/` directory:

* FASTA files: The [manually disentangled](https://github.com/GeertsManon/organellarMetagenomics/wiki/C:-Manual-Disentanglement-of-Chloroplast-Genomes-from-Metagenomic-Data-in-Bandage) genome (`<SAMPLE>_plastome.fasta`) and its index (`.fai`)
* BAM files: Mapped reads (`.bam`) and their indices (`.bam.bai`) for each identity threshold
* VCF files: Variant calls in both raw (`.vcf.gz`) and filtered (`.filtered.vcf.gz`) formats
* Depth files: Per-base coverage information (`_depth.txt`)
* SMALT index files: Assembly indices (`.sma`, `.smi`) used for mapping
* Summary log: Logged results (`results.log`)

Some of these files can be visualized in genome browsers like IGV (Integrative Genomics Viewer). Specifically, you can load the `.fasta`, `.fasta.fai`, `.bam`, `.bam.bai`, and `.filtered.vcf.gz` files into IGV for interactive exploration of coverage patterns and variants at different identity thresholds.

The result log file can be accessed by: 
```
4_QualityAssembly/ResCRep/results.log | sort -k1 -n
```
| SAMPLE  | ID | N_READS   | N_READS_UNMAPPED | N_READS_MAPPED | MEAN    | MEDIAN | SD      | BREADTH | HET  | HOM |
|---------|-----|-----------|------------------|----------------|---------|--------|---------|---------|------|-----|
| ResCRep | 80  | 80980528  | 80577878         | 402650         | 455.758 | 409    | 178.581 | 100.00  | 2125 | 0   |
| ResCRep | 85  | 80980528  | 80611759         | 368769         | 418.421 | 396    | 128.13  | 100.00  | 1695 | 0   |
| ResCRep | 90  | 80980528  | 80647522         | 333006         | 378.435 | 374    | 71.3351 | 100.00  | 975  | 0   |
| ResCRep | 95  | 80980528  | 80685091         | 295437         | 336.117 | 335    | 50.3735 | 100.00  | 90   | 0   |
| ResCRep | 96  | 80980528  | 80697909         | 282619         | 321.548 | 320    | 46.5579 | 100.00  | 38   | 0   |
| ResCRep | 97  | 80980528  | 80704579         | 275949         | 314.154 | 313    | 44.7404 | 99.00   | 27   | 0   |
| ResCRep | 98  | 80980528  | 80716614         | 263914         | 300.58  | 299    | 42.6152 | 100.00  | 21   | 0   |
| ResCRep | 99  | 80980528  | 80725810         | 254718         | 290.573 | 289    | 41.0033 | 100.00  | 16   | 0   |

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

Next, we visualize coverage, SNPs, and GC content to identify potential assembly issues further. The pipeline generates circular plots using the R package `circlize` v0.4.16, providing an intuitive view of problematic regions. To create these visualizations, use the R script provided in the repository (scripts/visualize_assembly_quality.R). This script should be run locally in `RStudio` after transferring the necessary files from your HPC environment (`_filtered.vcf.gz` and `.depth.txt` files). Before execution, modify the file paths in the script to match your local directory structure. Since this visualization step is not automated within the SLURM workflow, it requires manual intervention and customization to your specific setup.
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

# Example Case Study: ResCRep Quality Assessment

The ResCRep dataset showcases how quality assessment can validate our disentanglement approach while revealing the presence of multiple related species. The circular plot for ResCRep highlights several important findings.

## Mapping Characteristics:

* At lower identity thresholds (80-90%), plotted as light blue lines, a higher proportion of non-target reads mapped throughout the entire plastome, indicating the presence of another closely related diatom species
* At 99% identity threshold (darker blue in the coverage track), the coverage profile became remarkably uniform, confirming the successful isolation of the dominant species through our assembly and manual disentanglement process
* Moderate abundance compared to other samples, with a median depth of 289X and 0.315% of total reads mapping to the assembly

## Variant Analysis:

* No homozygous SNPs were detected at high identity thresholds, validating that our consensus sequence accurately represents the predominant genome
* At 99% identity threshold, 19 heterozygous SNPs were observed
* Allelic depth analysis revealed intriguing patterns, with most heterozygous SNPs showing a ~75/25 ratio, while others displayed a ~50/50 distribution
* This variation (average ratio 73.09/26.91, SD = 12.58) suggests a mixture of at least three haplotypes, with one dominant haplotype
* The scattered distribution of SNPs without clustering indicates these represent genuine genetic variation rather than assembly artifacts
<img width="660" alt="image" src="https://github.com/user-attachments/assets/5fff309e-80f8-478b-a2cd-6e424b8318fc" />

This case study demonstrates that despite the complexity of the ResCRep sample containing multiple related diatom species, our approach successfully isolated and accurately reconstructed the dominant plastome. The quality assessment provides strong evidence that manual disentanglement guided by sequencing depth can produce high-quality organellar genomes from metagenomic data.

# References

[Danecek, P., Bonfield, J. K., Liddle, J., Marshall, J., Ohan, V., Pollard, M. O., Whitwham, A., Keane, T., McCarthy, S. A., Davies, R. M., & Li, H. (2021). Twelve years of SAMtools and BCFtools. GigaScience, 10(2). https://doi.org/](http://paperpile.com/b/ZK73Sv/VFk6)[10.1093/gigascience/giab008](http://dx.doi.org/10.1093/gigascience/giab008)

[Gu, Z., Gu, L., Eils, R., Schlesner, M., & Brors, B. (2014). circlize implements and enhances circular visualization in R. Bioinformatics (Oxford, England), 30(19), 2811–2812.](http://paperpile.com/b/ZK73Sv/YmPF)

