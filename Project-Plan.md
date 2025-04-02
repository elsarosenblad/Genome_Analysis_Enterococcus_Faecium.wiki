# Project Plan
This is the project plan for the project in the course Genome Analysis 1MB462. The aim of the project is to reproduce the results in the article "RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum" by Zhang et al. published 2017.   
## Overview 
Text ?
### Goals
* Assembly the reference genome of the Enterococcus faecium using Pacbio long reads combined with Illumina short reads and Nanopore long reads.
* Successfully evaluate the assembly by using both Quast and MUMmerplots.
* Annotate the assembled genome using Prokka. 
* Using ACT to visually analyze and inspect annotations. another visualisation tool especially designed
for displaying pairwise comparisons between
* Preprocess and quality check the reads using Trimmomatic and FASTQC.
* Mapp the reads against reference genome and use differential expression identifying expression changes under different conditions and therefore genes that is necessary for Enterococcus faecium surviving.



### Type of sample
The WGS data were obtained from the vancomycin resistant Enterococcus faecium strain E745. The WGS data consists of long reads from both PacBio and Nanopore platforms and Illumina short reads. Two types of RNA-seq data was also used. RNA was extracted from E. faecium E745 cultures grown under two conditions; rich medium (BHI) and human serum. The purpose of this is to capture the organism’s transcriptional response under different environmental conditions. Transposon mutant library was created and used for Tn-seq to identify genes essential for the bacteria growth in human serum.

### Type of data
The data is divided in three categories.

**RNA-Seq Data**
The transcriptomic data is generated using Illumina, resulting in short read data and it is paired‐end sequences. This data will be used to see which genes are up-regulated and down regulated. 

**Tn-Seq Data**
The transposon sequencing is also done with Illumina and generates short read data. The data is single-end sequences and is in FASTAQ format. This data will be used to figure out the transposon insertions sites in the DNA of the bacteria. 

**Whole Genome Data**
Whole Genome Data is obtained by combining short read Illumina data and PacBio long read data. This data is used to get a reference genome. 


## Analyses and Software 


## Time Frame
<img width="959" alt="Screenshot 2025-04-02 at 10 15 05" src="https://github.com/user-attachments/assets/fc183563-c111-47c1-80ea-d9f7a73b1a7b" />


## Data Management Plan
The directory will contain many subdirectoires to organize the subdirectories. The main directory is called "(Genome_Analysis_Enterococcus_Faecium)". The main folder will contain two subdirectories; code and data. The directory code will contain all scrips used in the project. This directory will initially not contain any subdirectories but will potentially be added if needed to maintain organization. 
The subdirectory "data" will in turn contain subdirectories:
* rawdata - that in turn contains subdirectories of all the raw data. All raw files will be accessed using soft links.
* metadata - containing information about the data.
* Preproccessed - that contains all data that has been processed. This directory will also contain necessary subdirectories.
* Assembly - containing the data from the assembly step. 

This is an initial plan of structure and will be updated if/when needed. 
