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

### Hybrid Assembly with SPAdes (Illumina + Nanopore)

### Assembly Evaluation 
