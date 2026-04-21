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