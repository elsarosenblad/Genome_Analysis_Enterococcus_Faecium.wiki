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

<img width="400" alt="Screenshot 2025-05-05 at 12 18 51" src="https://github.com/user-attachments/assets/9ac9a9e6-b7e4-42c1-a15a-32370ed174c8" />
<img width="400" alt="Screenshot 2025-05-05 at 12 19 07" src="https://github.com/user-attachments/assets/c0ef91ab-60f4-4dcc-bd0b-e20e17b70d96" />

### Hybrid Assembly with SPAdes (Illumina + Nanopore)

### Assembly Evaluation 
