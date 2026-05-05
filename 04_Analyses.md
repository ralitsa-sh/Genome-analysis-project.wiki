## 1. Canu genome assembly

I wrote a batch script to assemble the PacBio reads using Canu.

### Script location:
code/2_canu_assembly.sh

### Parameters:
- genomeSize = 3m
- maxThreads = 4
- maxMemory = 16
- useGrid = false

### Input data:
PacBio reads from SRA (6 FASTQ.gz files)

### Goal:
Assemble Enterococcus faecium genome and plasmids.


## 2. Prokka genome annotation

I wrote a batch script to annotate the assembled genome using Prokka after completing the Canu assembly.

### Script location:
code/4_prokka_annotation.sh

### Input data:
Assembled genome from Canu:
efaecium.contigs.fasta

### Key parameters:

--kingdom Bacteria → bacterial gene models

--outdir annotation_prokka/prokka_results → output directory for all annotation files

--prefix genome_annotation → naming prefix for output files

--locustag GENOME → gene identifier prefix

### Goal:

To annotate the assembled Enterococcus faecium genome by identifying:

protein-coding genes (CDS)

rRNA and tRNA genes

functional gene predictions

genomic features in standard formats (GFF3, GenBank, FASTA)

### Output files include:

.gff → genome annotation file (used for visualization and downstream analysis)

.faa → predicted protein sequences

.ffn → nucleotide sequences of coding genes

.tsv → tabular gene annotation summary

.gbk → GenBank-formatted annotation file

### Purpose in the pipeline:

This step converts the raw genome assembly into a functionally annotated genome, which is then used for downstream analysis such as:

read mapping and coverage per gene

functional gene interpretation

comparative genomics

detection of biologically relevant features (e.g. resistance or metabolic genes)