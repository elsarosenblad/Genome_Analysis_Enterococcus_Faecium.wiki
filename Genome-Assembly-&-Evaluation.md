This section involves genome assembly of Pacbio reads using Canu and also genome assembly using Nanopore and Illumina reads using SPAdes. The Illumina reads where trimmed using Trimmomatic and the quality were checked using FastQC before and after trimming. Evaluation of the assemblies where performed using Quast and MUMerplots.  

### Pacbio assembly with Canu
Canu was used to assemble the Enterococcus faecium genome long Pacbio reads were used. Canu was used to assemble the reads with the following commands:

`INPUT_READS=./data/rawdata/pacbio/*.fastq.gz`
`OUTPUT_DIR=./analyses/genome_assembly_output`
`GENOME_SIZE=3m`

`canu \`
 `-p genome_assembly \`
 `-d "$OUTPUT_DIR" \`
 `genomeSize=$GENOME_SIZE \`
 `useGrid=false \`
 `-pacbio-raw $INPUT_READS`

This was run using 4 cores. The assembled output are contigs in FASTA format.

### Illumina Reads Quality Control & Preprocessing
The goal was to determine the quality of the Illumina reads, perform trimming using Trimmomatic if needed, and evaluate the quality again after trimming. The Illumina dataset consists of two FASTQ files; one containing forward reads and the other containing reverse reads. This dataset is generated from paired-end sequencing. When evaluating the quality the two files reports where the result

<img width="400" alt="Screenshot 2025-05-05 at 12 20 18" src="https://github.com/user-attachments/assets/54f6a436-5937-46b1-a3ec-83718512c18b" />
<img width="400" alt="Screenshot 2025-05-05 at 12 20 56" src="https://github.com/user-attachments/assets/e8bc35e2-556a-42d7-994f-2e4c5028244d" />

Figure 1: The per base sequence quality report from FastQC for the forward and reverse reads respectivley.  



### Hybrid Assembly with SPAdes (Illumina + Nanopore)

### Assembly Evaluation 
