# Manual Disentanglement of Chloroplast Genomes from Metagenomic Data
This wiki describes manually reconstructing complete chloroplast genomes from metagenomic assembly graphs. While automated tools like GetOrganelle provide excellent starting points, manual curation is often necessary to accurately reconstruct the quadripartite structure typical of chloroplast genomes.

Chloroplast genomes typically consist of four main regions reflected as a quadripartite structure in the assembly graph:

* Large Single Copy (LSC) region -- reflected by a large loop
* Small Single Copy (SSC) region -- reflected by a smaller loop
* Two Inverted Repeat (IRa and IRb) regions -- reflected by nodes connecting the two loops

The manual disentanglement process follows a systematic four-step approach:

1. **Identify target contigs**: Distinguish organellar contigs from non-target contigs using BLAST
2. **Filter by sequencing depth**: Prioritize contigs with similar sequencing depths
3. **Merge contigs into scaffolds**: Connect filtered contigs to form longer scaffolds
4. **Reconstruct quadripartite structure**: Duplicate IR regions to represent the chloroplast genome properly


Tool Requirements:

* `Bandage`: For visualization and manipulation of assembly graphs (https://rrwick.github.io/Bandage/)
* `BLAST`: For identifying target contigs within the assembly
* `GetOrganelle`: For initial assembly and automated scaffold generation (https://github.com/Kinggerm/GetOrganelle)
* `Geneious Prime`: For assembling fragmented scaffolds by mapping to close relative

Below are step-by-step guides for each dataset, progressing from simpler (LakeMen) to more complex (AveRiv) cases.

# LakeMen Dataset Disentanglement

The LakeMen dataset contains a high abundance of a single, genetically distinct diatom species. This resulted in a straightforward assembly with a clear quadripartite structure (LSC, SSC, IRa, IRb). No manual filtering by depth was required as GetOrganelle automatically produced a complete assembly. The graph was unambiguous after BLAST identification, with all four regions directly connected without any alternative paths.

## **Step 1**: Load the assembly graph

1. Open Bandage 
2. Load the `extended_K127.assembly_graph.fastg` file from your assembly directory
3. Click "Draw graph" to visualize the assembly
![image](https://github.com/user-attachments/assets/8cb93b34-440b-4520-996d-8957e9b014e2)

## **Step 2**: Identify target contigs 

1. Create a BLAST database from all contigs in the assembly graph by clicking on "Create/view BLAST search", then "Build database"
2. Load automatically outputted scaffolds by GetOrganelle (`other_pt.K127.complete.graph1.1.path_sequence.fasta`) to BLAST against all contigs in the graph
3. Click on "Run BLAST search" 
4. Color contigs by BLAST hit (high-scoring matches will be highlighted)
![image](https://github.com/user-attachments/assets/9b85f676-f56e-4c4a-9828-5e50a4f30422)

Note: For the LakeMen dataset, additional filtering by depth was unnecessary as the graph was unambiguous after BLAST identification. The quadripartite structure was already clearly defined, and all four regions (LSC, IRa, SSC, IRb) were directly connected without any ambiguous nodes or alternative paths, making the reconstruction straightforward.

## **Step 3**: Isolate target contigs

1. Select the contigs that were identified as target contig 
2. Copy-paste the corresponding node numbers (eg. 9775822, 9779640, 9789496) 
3. Draw graph around selected nodes 
4. Save visible graph to GFA format (eg. `LakeMen_filtered.gfa`)
<img width="1302" alt="image" src="https://github.com/user-attachments/assets/1294c10c-7a8e-47ec-b6e2-773b00238d93" />

## **Step 4**: Refine filtered graph

1. Load the filtered graph (`LakeMen_filtered.gfa`) from your assembly directory
2. Click "Draw graph" to visualize the assembly. This time, draw the contigs in double style (instead of single)
3. Color contigs by depth
<img width="1302" alt="image" src="https://github.com/user-attachments/assets/3f9b0e91-3dd7-4891-beeb-daf4a61cfe47" />

4. Remove a doubled contig from the single-copy regions
<img width="1302" alt="image" src="https://github.com/user-attachments/assets/b710c369-0841-462b-b554-9e54fe02c168" />
This structure reflects a characteristic quadripartite structure of diatom plastomes, which consists of an unduplicated large loop reflecting the Large Single Copy (LSC) region, a Small Single Copy (SSC) region, and two nodes connecting the loops (IRa and IRb). 


## **Step 5**: Save entire structure to FASTA format

1. Click on "Output" and "Specify exact path for copy/save"
2. Click on "Circular path"
3. Select the node corresponding to the LSC (large loop) (e.g., 9775822-) and copy-paste it into the box
4. Do the same for the three other features in the following order: IRa, SSC, and IRb. Separate the node numbers with a comma.
5. Click the green checkmark to validate the path 
5. Click "Save path sequence" and save as `LakeMen_plastome.fasta`
6. This FASTA file contains the complete chloroplast genome in the correct order: LSC-IRa-SSC-IRb
<img width="1302" alt="image" src="https://github.com/user-attachments/assets/c742d13e-c75e-406a-b66a-e747e2e571d8" />

# ResCRep Dataset Disentanglement

The ResCRep dataset contains multiple closely related diatom species in the same sample. The assembly graph showed two distinct plastome structures from at least two related diatom species. Manual filtering based on sequencing depth was necessary and successfully isolated the dominant species' plastome. Additional node merging was required to complete the quadripartite structure. Differential species abundance allowed recovery of one complete plastome.

## **Step 1**: Load the assembly graph

1. Open Bandage 
2. Load the `extended_K127.assembly_graph.fastg` file from your assembly directory
3. Click "Draw graph" to visualize the assembly
![image](https://github.com/user-attachments/assets/98efef7f-8a50-4e42-bfab-1b2a806ea60b)

## **Step 2**: Identify target contigs by BLAST 

1. Create a BLAST database from all contigs in the assembly graph by clicking on "Create/view BLAST search", then "Build database"
2. Load automatically outputted scaffolds by GetOrganelle (`other_pt.K127.complete.graph1.1.path_sequence.fasta`) to BLAST against all contigs in the graph
3. Click on "Run BLAST search" 
4. Color contigs by BLAST hit (high-scoring matches will be highlighted)
![image](https://github.com/user-attachments/assets/80e93418-81de-4e3d-ac96-0c25648a4bf4)

## **Step 3**: Filter based on depth 

We will focus on the quadripartite structure that shows the highest depth. 
1. Redraw the assembly graph, this time showing contigs with a minimum depth of 12
![image](https://github.com/user-attachments/assets/89d216ca-ab48-4a52-8ab1-792591e157a4)
2. Select all nodes (n = 31) corresponding to the intact quadripartite structure (the bottom one in this case)
3. Copy-paste the corresponding node numbers
4. Draw graph around selected nodes 
5. Save visible graph to GFA format (eg. `ResCRep_filtered.gfa`)
<img width="1288" alt="image" src="https://github.com/user-attachments/assets/67573b77-1cdc-4ed8-a57e-8d64a0d8722a" />

## **Step 4**: Refine filtered graph

1. Load the filtered graph (`ResCRep_filtered.gfa`) from your assembly directory
2. Click "Draw graph" to visualize the assembly. This time, draw the contigs in double style (instead of single)
3. Color contigs by depth
<img width="876" alt="image" src="https://github.com/user-attachments/assets/1a0cd743-0655-4299-a68d-be95e279fa63" />

4. Select all nodes
5. Click on "Edit" and "Merge all possible nodes" 
<img width="876" alt="image" src="https://github.com/user-attachments/assets/57628be1-1625-4216-a0f9-892e1e9b2b82" />

6. Remove a doubled contig from the single-copy regions
<img width="876" alt="image" src="https://github.com/user-attachments/assets/45b9c760-ac63-44d5-832e-8134b5760ae3" />

This structure reflects a characteristic quadripartite structure of diatom plastomes, which consists of an unduplicated large loop reflecting the Large Single Copy (LSC) region, a Small Single Copy (SSC) region, and two nodes connecting the loops (IRa and IRb). 

## **Step 5**: Save entire structure to FASTA format

1. Click on "Output" and "Specify exact path for copy/save"
2. Click on "Circular path"
3. Select the node corresponding to the LSC (large loop) and copy-paste it into the box
4. Do the same for the three other features in the following order: IRa, SSC, and IRb. Separate the node numbers with a comma.
5. Click the green checkmark to validate the path 
5. Click "Save path sequence" and save as `ResCRep_plastome.fasta`
6. This FASTA file contains the complete chloroplast genome in the correct order: LSC-IRa-SSC-IRb
<img width="876" alt="image" src="https://github.com/user-attachments/assets/4e500cab-5a32-4410-b5df-c4713d92a5df" />

# AveRiv Dataset Disentanglement

The AveRiv dataset presented significant challenges due to low diatom abundance combined with taxonomically distinct groups (Cyclotella and Cryptomonas) sharing conserved ribosomal regions. The assembly was fragmented at GC-rich ribosomal gene regions and in the LSC region. This dataset required a reference-guided approach using a closely related plastome (Cyclotella atomus) to reconstruct the complete plastome from three fragmented scaffolds. The assembly complexity was further increased by bacterial interference and the similar relative abundances of co-occurring taxonomic groups.
We will only focus on the assembly graph generated with a Word Size of 60, as this generated the best results. 

## **Step 1**: Load the assembly graph

1. Open Bandage (https://rrwick.github.io/Bandage/)
2. Load the `extended_K127.assembly_graph.fastg` file from your assembly directory
3. Click "Draw graph" to visualize the assembly
<img width="1136" alt="image" src="https://github.com/user-attachments/assets/bb572ee1-86aa-4c34-a322-c78d9b731061" />

## **Step 2**: Identify target contigs 

1. Create a BLAST database from all contigs in the assembly graph by clicking on "Create/view BLAST search", then "Build database"
2. Load the custom database comprising eight _Cyclotella_ sequences (`customDB/Cyclotella-n8.seed.fasta`) to BLAST against all contigs in the graph
3. Click on "Run BLAST search"
4. Color contigs by BLAST hit (high-scoring matches will be highlighted)
<img width="1136" alt="image" src="https://github.com/user-attachments/assets/63474a5f-5414-4bbb-8521-dac593291eb5" />
5. Draw contigs around BLAST hit
6. Save visible graph to GFA format (eg. `AveRiv_filtered-BLAST.gfa`)
<img width="1204" alt="image" src="https://github.com/user-attachments/assets/0001b7b9-2ee8-4bdb-85a2-2b2dee672064" />

## **Step 3**: Filter based on depth 

1. Load the filtered graph (`AveRiv_filtered-BLAST.gfa`) from your assembly directory
2. Draw the assembly graph, this time showing contigs with a minimum depth of 30
3. Perform 1-6 from "identify target contigs"
<img width="1204" alt="image" src="https://github.com/user-attachments/assets/8210bd0f-1266-4a4c-bc18-062f98ece611" />

4. Select all nodes (n = 5) corresponding to the two major structures
5. Copy-paste the corresponding node numbers 
6. Draw graph around selected nodes 
7. Save visible graph to GFA format (eg. `AveRiv_filtered-BLAST.gfa`)
<img width="1294" alt="image" src="https://github.com/user-attachments/assets/63df37ec-56f7-4546-9a73-c48d86a6bf82" />

## **Step 4**: Refine filtered graph

1. Load the filtered graph (`AveRiv_filtered.gfa`) from your assembly directory
2. Click "Draw graph" to visualize the assembly. This time, draw the contigs in double style (instead of single)
3. Color contigs by depth
<img width="1294" alt="image" src="https://github.com/user-attachments/assets/e4c92e47-cf86-4c09-b384-6a9b39998fec" />

4. Select all nodes
5. Click on "Edit" and "Merge all possible nodes" 
<img width="1294" alt="image" src="https://github.com/user-attachments/assets/fdb6253d-2d7e-4bc7-b64d-c4f5262a3abf" />

6. Remove a doubled contig from the single-copy regions
<img width="1294" alt="image" src="https://github.com/user-attachments/assets/26f1dcc0-5c35-4d25-a2bb-809cb5257080" />

This structure reflects a characteristic quadripartite structure of diatom plastomes, which consists of an unduplicated large loop reflecting the Large Single Copy (LSC) region, a Small Single Copy (SSC) region, and two nodes connecting the loops (IRa and IRb). This quadripartite structure is fragmented in the IR regions and in the LSC region. 

## **Step 5**: Save entire structure to FASTA format

1. Click on "Output" and "Specify exact path for copy/save"
2. Do not click on "Circular path"
3. Select the nodes corresponding to the LSC (large loop) and part of the IR (scaffold 1) and copy-paste it into the box. Separate the node numbers with a comma.
4. Click the green checkmark to validate the path 
<img width="1294" alt="image" src="https://github.com/user-attachments/assets/443da15b-b7c7-4986-9e05-a81771d07800" />

5. Click "Save path sequence" and save as `AveRiv_scaffold1.fasta`
6. Repeat for the two other scaffolds. 
7. Map the three scaffolds to _Cyclotella atomus_ in Geneious Prime and take the consensus
<img width="1243" alt="image" src="https://github.com/user-attachments/assets/514062f7-d9b3-414e-920a-213760cc134e" />
