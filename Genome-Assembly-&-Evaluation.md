This section involves genome assembly of Pacbio reads using Canu and also genome assembly using Nanopore and Illumina reads using SPAdes. The Illumina reads were trimmed using Trimmomatic and the quality were checked using FastQC before and after trimming. Evaluation of the assemblies were performed using Quast and MUMerplots.  

### Pacbio assembly with Canu
Canu was used to assemble the Enterococcus faecium genome long Pacbio reads were used. Canu was used to assemble the reads with the following commands:

<pre>
INPUT_READS=./data/rawdata/pacbio/*.fastq.gz
OUTPUT_DIR=./analyses/genome_assembly_output
GENOME_SIZE=3m

canu \
 -p genome_assembly \
 -d "$OUTPUT_DIR" \
 genomeSize=$GENOME_SIZE \
 useGrid=false \
 -pacbio-raw $INPUT_READS
</pre>

This was run using 4 cores. The assembled output are contigs in FASTA format.

### Illumina Reads Quality Control & Preprocessing
The goal was to determine the quality of the Illumina reads, perform trimming using Trimmomatic if needed, and evaluate the quality again after trimming. The Illumina dataset consists of two FASTQ files; one containing forward reads and the other containing reverse reads. This dataset is generated from paired-end sequencing.

<img width="400" alt="Screenshot 2025-05-05 at 12 20 18" src="https://github.com/user-attachments/assets/54f6a436-5937-46b1-a3ec-83718512c18b" />
<img width="400" alt="Screenshot 2025-05-05 at 12 20 56" src="https://github.com/user-attachments/assets/e8bc35e2-556a-42d7-994f-2e4c5028244d" />

Figure 1 A-B: The per base sequence quality report from FastQC for the forward(A) and reverse (B) reads respectivley.  

When evaluating the quality reports from the two files, the decision was made to trim the reads. This decision was based on Figure 1B, where some of the bases showed low quality. However, both files passed the per-base sequence test, and they passed all other quality checks as well.

After trimming the FastQC was performed again. Now both the files showed waring on "Sequence length distribution test". 

### Hybrid Assembly with SPAdes (Illumina + Nanopore)
A hybrid assembly was created as an extra analysis task using the program SPAdes. This was done using Nanopore reads combined with the trimmed Illumina reads. 

<pre>
ILLUMINA_R1=./analyses/02_preprocessing/illumina_trimmed/E745-1_trimmed_1_paired.fq.gz
ILLUMINA_R2=./analyses/02_preprocessing/illumina_trimmed/E745-1_trimmed_2_paired.fq.gz
NANOPORE_READS=./data/rawdata/nanopore/E745_all.fasta.gz

OUTDIR=./analyses/03_spades_assembly
mkdir -p $OUTDIR

spades.py \
  --pe1-1 $ILLUMINA_R1 \
  --pe1-2 $ILLUMINA_R2 \
  --nanopore $NANOPORE_READS \
  -k 77 \
  --only-assembler \
  -t 1 \
  -m 64 \
  -o $OUTDIR
</pre>

### Assembly Evaluation 
QUAST was used to evaluate the two assemblies and compare them to each other. The following report was received using QUAST:

<img width="287" alt="Screenshot 2025-05-05 at 13 07 15" src="https://github.com/user-attachments/assets/f2012b24-2964-4f46-b0c9-2b64d27dcf7a" />

Figure 2: The first page from the report produced using QUAST to compare and evaluate the two assemblies; Canu and SPAdes. 

From this report the Canu assembly has fewer contigs and higher N50, which indicates a more contiguous assembly. It also shows a L50 of 1 which indicates that one contig also represents at least 50% of the assembly. The assembly from SPAdes that contained both Illumina and Nanopore is more fragmented. This could be the result from overtrimming the Illumina reads. The Canu assembly was of higher quality and was therefore used in all subsequent steps.