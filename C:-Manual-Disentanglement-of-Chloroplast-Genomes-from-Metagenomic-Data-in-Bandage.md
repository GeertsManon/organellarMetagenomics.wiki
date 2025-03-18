# Introduction
This guide demonstrates how to reconstruct complete chloroplast genomes from metagenomic assembly graphs manually. While automated tools like `GetOrganelle` provide excellent starting points for organellar genome assembly, manual curation is often necessary to accurately resolve complex structures and recover complete plastomes from environmental samples.

Chloroplast genomes typically exhibit a characteristic quadripartite structure consisting of four distinct regions:

* Large Single Copy (LSC) region: Appears as a large loop in the assembly graph
* Small Single Copy (SSC) region: Appears as a smaller loop in the assembly graph
* Two Inverted Repeat (IRa and IRb) regions: Appear as nodes that connect the two loops

This structure is critical for accurate genome reconstruction and must be preserved during the manual disentanglement process.

Our methodology follows a systematic four-step approach:

1. Identify target contigs: Use BLAST to distinguish organellar contigs from non-target contigs
2. Filter by sequencing depth: Prioritize contigs with similar sequencing depths that likely originate from the same genome
3. Merge contigs into scaffolds: Connect filtered contigs to form longer, continuous sequences
4. Reconstruct the quadripartite structure: Duplicate IR regions to represent the chloroplast genome structure properly

# Prerequisites
Before beginning manual disentanglement, ensure you have the following tools installed:

* [Bandage](https://rrwick.github.io/Bandage/): For visualization and manipulation of assembly graphs
* [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi): For identifying target contigs within the assembly
* [GetOrganelle](https://github.com/Kinggerm/GetOrganelle): For initial assembly and automated scaffold generation
* [Geneious Prime](https://www.geneious.com/): For assembling fragmented scaffolds by mapping to a close relative

Below are step-by-step guides for each dataset, progressing from simpler (LakeMen) to more complex (AveRiv) cases.

# Case Study 1: LakeMen Dataset (High Abundance, Low Complexity)

The LakeMen dataset contains a high abundance of a single, genetically distinct diatom species. This resulted in a straightforward assembly with a clear quadripartite structure (LSC, SSC, IRa, IRb). No manual filtering by depth was required as GetOrganelle automatically produced a complete assembly. The graph was unambiguous after BLAST identification, with all four regions directly connected without alternative paths.

## **Step 1**: Load the assembly graph

1. Open Bandage 
2. Load the `extended_K127.assembly_graph.fastg` file from your assembly directory
3. Click "Draw graph" to visualize the assembly
![image](https://github.com/user-attachments/assets/8cb93b34-440b-4520-996d-8957e9b014e2)

## **Step 2**: Identify target contigs 

1. Create a BLAST database from all contigs in the assembly 
   -   Click on "Create/view BLAST search"
   -   Click "Build database"
2. Load reference sequences: use the automatically outputted scaffolds by GetOrganelle (`other_pt.K127.complete.graph1.1.path_sequence.fasta`) 
3. Run the BLAST search:
   -   Click on "Run BLAST search"
   -   Examine the results to identify potential plastome contigs 
4. Visualize results: 
   -   Select "Color hits" to highlight matching contigs
   -   High-scoring matches will be colored, indicating likely plastome contigs
![image](https://github.com/user-attachments/assets/9b85f676-f56e-4c4a-9828-5e50a4f30422)

> Note: For the LakeMen dataset, additional filtering by depth was unnecessary as the graph was unambiguous after BLAST identification. The quadripartite structure was already clearly defined, and all four regions (LSC, IRa, SSC, IRb) were directly connected without any ambiguous nodes or alternative paths, making the reconstruction straightforward.

## **Step 3**: Isolate target contigs

1. Select the contigs identified by BLAST:
   -   Click on each highlighted contig to select it
   -   Copy-paste the corresponding node numbers (eg. 9775822, 9779640, 9789496) 
2. Create a filtered graph:
   -   In the "Scope" tab, select "Around nodes"
   -   Enter the comma-separated list of target node numbers
   -   Click "Draw graph"
3. Save the filtered graph:
   -   Go to "File" → "Save visible graph"
   -   Select GFA format (e.g., `LakeMen_filtered.gfa`)
<img width="1302" alt="image" src="https://github.com/user-attachments/assets/1294c10c-7a8e-47ec-b6e2-773b00238d93" />

## **Step 4**: Refine filtered graph

1. Load the filtered graph:
   -   Load the `LakeMen_filtered.gfa` file
   -   Click "Draw graph"
2. Modify display settings:
   -   In the "Graph display" tab, select "Double" style instead of "Single"
   -   In the "Color" tab, select "Color by depth" to visualize coverage differences
<img width="1302" alt="image" src="https://github.com/user-attachments/assets/3f9b0e91-3dd7-4891-beeb-daf4a61cfe47" />

3. Remove doubled contigs from single-copy regions:
   -   Select redundant contigs in the LSC and SSC regions
   -   Press 'Delete' key to remove them
   -   This ensures each region appears exactly once in the final assembly
<img width="1302" alt="image" src="https://github.com/user-attachments/assets/b710c369-0841-462b-b554-9e54fe02c168" />
> ‼️ Important: The resulting structure should clearly show the quadripartite arrangement: a large loop (LSC), a smaller loop (SSC), and two connecting nodes (IRa and IRb).

## **Step 5**: Save entire structure to FASTA format

1. Prepare to specify the exact path:
   -   Click on "Output" → "Specify exact path for copy/save"
   -   Select "Circular path" to indicate the genome's circular nature
2. Define the sequence order:
   -   Start with the LSC region node (e.g., 9775822-)
   -   Follow with IRa, SSC, and IRb nodes in that order
   -   Separate node numbers with commas
3. Validate and save:
   -   Click the green checkmark to validate the path
   -   Click "Save path sequence"
   -   Save as `LakeMen_plastome.fasta`
<img width="1302" alt="image" src="https://github.com/user-attachments/assets/c742d13e-c75e-406a-b66a-e747e2e571d8" />
The resulting FASTA file contains the complete chloroplast genome in the correct order: LSC-IRa-SSC-IRb.

# Case Study 2: ResCRep Dataset (Multiple Related Species)

The ResCRep dataset contains multiple closely related diatom species in the same sample. The assembly graph showed two distinct plastome structures from at least two related diatom species. Manual filtering based on sequencing depth was necessary and successfully isolated the dominant species' plastome. Additional node merging was required to complete the quadripartite structure. Differential species abundance allowed recovery of one complete plastome.

## **Step 1**: Load the assembly graph

1. Open Bandage 
2. Load the `extended_K127.assembly_graph.fastg` file from your assembly directory
3. Click "Draw graph" to visualize the assembly
![image](https://github.com/user-attachments/assets/98efef7f-8a50-4e42-bfab-1b2a806ea60b)

## **Step 2**: Identify target contigs by BLAST 

1. Create a BLAST database from all contigs in the assembly 
   -   Click on "Create/view BLAST search"
   -   Click "Build database"
2. Load reference sequences: use the automatically outputted scaffolds by GetOrganelle (`other_pt.K127.complete.graph1.1.path_sequence.fasta`) 
3. Run the BLAST search:
   -   Click on "Run BLAST search"
   -   Examine the results to identify potential plastome contigs 
4. Visualize results: 
   -   Color contigs by BLAST hit
   -   Note that multiple structures appear to match, indicating multiple related species
![image](https://github.com/user-attachments/assets/80e93418-81de-4e3d-ac96-0c25648a4bf4)

## **Step 3**: Filter based on depth 

1. Adjust depth filters to focus on the dominant species:
   -   Redraw the assembly graph using a minimum depth threshold of 12
   -   This helps distinguish between closely related species based on abundance
![image](https://github.com/user-attachments/assets/89d216ca-ab48-4a52-8ab1-792591e157a4)
2. Select target structures:
   -   Focus on the quadripartite structure with the highest sequencing depth
   -   Select all nodes (approximately 31) corresponding to this structure
   -   Copy the node numbers
3. Create a filtered graph:
   -   In "Scope" tab, select "Around nodes"
   -   Paste the selected node numbers
   -   Click "Draw graph"
4. Save filtered graph:
   -   Save the visible graph as `ResCRep_filtered.gfa`

<img width="1288" alt="image" src="https://github.com/user-attachments/assets/67573b77-1cdc-4ed8-a57e-8d64a0d8722a" />

## **Step 4**: Refine filtered graph

1. Load the filtered graph:
   -   Load ResCRep_filtered.gfa
   -   Draw graph with "Double" style
2. Visualize depth patterns:
   -   Color contigs by depth to confirm consistent coverage
   -   Verify all contigs have similar depth, indicating single-species origin
<img width="876" alt="image" src="https://github.com/user-attachments/assets/1a0cd743-0655-4299-a68d-be95e279fa63" />

3. Merge contigs:
   -   Select all nodes
   -   Click on "Edit" → "Merge all possible nodes"
   -   This connects overlapping contigs into longer scaffolds
<img width="876" alt="image" src="https://github.com/user-attachments/assets/57628be1-1625-4216-a0f9-892e1e9b2b82" />

4. Remove doubled contigs:
   -   Delete redundant contigs from single-copy regions
   -   Ensure the quadripartite structure is preserved
<img width="876" alt="image" src="https://github.com/user-attachments/assets/45b9c760-ac63-44d5-832e-8134b5760ae3" />

## **Step 5**: Save entire structure to FASTA format

1. Prepare to specify the exact path:
   -   Click on "Output" → "Specify exact path for copy/save"
   -   Select "Circular path" to indicate the genome's circular nature
2. Define the sequence order:
   -   Start with the LSC region node (e.g., 9775822-)
   -   Follow with IRa, SSC, and IRb nodes in that order
   -   Separate node numbers with commas
3. Validate and save:
   -   Click the green checkmark to validate the path
   -   Click "Save path sequence"
   -   Save as `ResCRep_plastome.fasta`
<img width="876" alt="image" src="https://github.com/user-attachments/assets/4e500cab-5a32-4410-b5df-c4713d92a5df" />

# Case Study 3: AveRiv Dataset (Low Abundance, High Complexity)

The AveRiv dataset represents the most challenging scenario, characterized by:
* Low diatom abundance
* Taxonomically distinct groups (_Cyclotella_ and _Cryptomonas_) sharing conserved ribosomal regions
* Fragmentation at GC-rich regions and in the LSC region
* Bacterial interference
* Similar relative abundances of co-occurring taxa

This case study focuses on the assembly graph generated with a word size of 60, which produced the highest contig connectivity.

## **Step 1**: Load the assembly graph

1. Open Bandage 
2. Load the `extended_K127.assembly_graph.fastg` file from your assembly directory
3. Click "Draw graph" to visualize the assembly
<img width="1136" alt="image" src="https://github.com/user-attachments/assets/bb572ee1-86aa-4c34-a322-c78d9b731061" />

## **Step 2**: Identify target contigs 

1. Create a BLAST database:
   -   Click on "Create/view BLAST search"
   -   Click "Build database"
2. Load custom reference database:
   -   Instead of using GetOrganelle's scaffolds, use the custom database of _Cyclotella_ sequences (`customDB/Cyclotella-n8.seed.fasta`)
   -   This provides better specificity for diatom plastome identification
3. Run BLAST search:
   -   Click on "Run BLAST search"
4. Visualize results:
   -   Color contigs by BLAST hit
   -   Identify potential plastome contigs across the complex graph
<img width="1136" alt="image" src="https://github.com/user-attachments/assets/63474a5f-5414-4bbb-8521-dac593291eb5" />
5. Create preliminary filtered graph:
   -   Draw graph around BLAST hits
   -   Save visible graph as `AveRiv_filtered-BLAST.gfa`
<img width="1204" alt="image" src="https://github.com/user-attachments/assets/0001b7b9-2ee8-4bdb-85a2-2b2dee672064" />

## **Step 3**: Filter based on depth 

1. Load the previously filtered graph:
   -   Open `AveRiv_filtered-BLAST.gfa`
2. Apply depth threshold:
   -   Draw the assembly graph with a minimum depth of 30
   -   This removes low-coverage contigs likely from other organisms
<img width="1204" alt="image" src="https://github.com/user-attachments/assets/8210bd0f-1266-4a4c-bc18-062f98ece611" />

3. Select major structures:
   -   Focus on the 5 nodes corresponding to the two major structural components
   -   Copy these node numbers
4. Further refine the graph:
   -   Draw graph around selected nodes
   -   Save as `AveRiv_filtered.gfa`
<img width="1294" alt="image" src="https://github.com/user-attachments/assets/63df37ec-56f7-4546-9a73-c48d86a6bf82" />

## **Step 4**: Refine filtered graph

1. Visualize the filtered graph:
   -   Load `AveRiv_filtered.gfa`
   -   Draw with "Double" style
   -   Color by depth
<img width="1294" alt="image" src="https://github.com/user-attachments/assets/e4c92e47-cf86-4c09-b384-6a9b39998fec" />

2. Merge nodes:
   -   Select all nodes
   -   Click "Edit" → "Merge all possible nodes"
   -   This connects overlapping contigs
<img width="1294" alt="image" src="https://github.com/user-attachments/assets/fdb6253d-2d7e-4bc7-b64d-c4f5262a3abf" />

3. Remove doubled contigs:
   -   Delete redundant contigs from single-copy regions
   -   The quadripartite structure should now be visible, though still fragmented
<img width="1294" alt="image" src="https://github.com/user-attachments/assets/26f1dcc0-5c35-4d25-a2bb-809cb5257080" />

> Note: Unlike the previous datasets, the AveRiv assembly remains fragmented even after careful filtering and merging. This requires a reference-guided approach to complete the assembly.

## **Step 5**: Save scaffolds to FASTA format

1. Prepare to save individual scaffolds:
   -   Click on "Output" → "Specify exact path for copy/save"
   -   _**Do not**_ select "Circular path" (since we're working with fragments)
2. Save each scaffold separately:
   -   Select nodes corresponding to scaffold 1 (part of LSC and IR)
   -   Separate node numbers with commas
   -   Click the green checkmark to validate
<img width="1294" alt="image" src="https://github.com/user-attachments/assets/443da15b-b7c7-4986-9e05-a81771d07800" />

3. Repeat for the other scaffolds:
   -   Identify and select the nodes for each remaining scaffold
   -   Save each as a separate FASTA file (e.g., `AveRiv_scaffold2.fasta`, `AveRiv_scaffold3.fasta`)
4. Reference-guided assembly:
   -   Import all scaffolds into Geneious Prime
   -   Map them to _Cyclotella atomus_ reference plastome
   -   Generate a consensus sequence from the mapped scaffolds
<img width="1243" alt="image" src="https://github.com/user-attachments/assets/514062f7-d9b3-414e-920a-213760cc134e" />

# Troubleshooting and Tips
## Common Challenges and Solutions

1. Multiple plastome structures or ambiguous paths in the graph:
   -   Filter by sequencing depth to isolate the most abundant species
   -   Examine depth patterns - contigs from the same genome should have similar coverage
   -   Focus on one structure at a time
   -   Use custom reference databases for more specific BLAST matches

2. Fragmentation:
   -   Use reference-guided assembly to bridge these gaps
   -   Try assemblies with different word sizes to find better connectivity
   -   Look for alternative paths that might connect fragments

3. Bacterial interference:
   -   Apply more stringent depth filters (bacteria often have different coverage)
   -   Use specific BLAST searches to identify and remove bacterial contigs
   -   Consider filtering the raw reads before assembly

# Best Practices

* Document your process: Take screenshots and notes at each step to help reproduce your work
* Save intermediate files: Keep filtered graphs and scaffolds so you can revisit earlier steps if needed
* Validate results: After assembly, map reads back to the final genome to check coverage and identify potential misassemblies
* Compare with references: Align your completed genome with related species to verify gene order and structure