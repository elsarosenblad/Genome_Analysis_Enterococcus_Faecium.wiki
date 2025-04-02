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
Need meta data?

### Type of data
The data is divided in two categories; Genomic data and transcriptomic data.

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
The directory will contain many subdirecotires to organize the subdirectories. The main folder is called "(Genome_Analysis_Enterococcus_Faecium)"

