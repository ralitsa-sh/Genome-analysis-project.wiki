## 1. Reads quality control (FastQC)

### tool used
### what it checks
### main result (quality, adapters, duplication)
### interpretation:

data quality acceptable?
any issues?

## 2. Preprocessing (Trimmomatic)
what was removed
why trimming is needed
effect on data

👉 key message:

improved quality, removed adapters/low-quality bases

🟦 3. Genome assembly (Canu)
assembly created from reads
mention contigs/scaffolds (if you have stats)

👉 result:

genome assembled successfully (or fragmented etc.)
🟦 4. Assembly evaluation (QUAST)
N50, genome size, contig number

👉 interpretation:

good assembly vs fragmented assembly
🟦 5. Annotation (Prokka)
genes predicted
functional annotation

👉 result:

number of CDS, rRNA, tRNA
🟦 6. Homology search (BLASTn)
what was compared
what matches found
🟦 7. Mapping (BWA + SAMtools)
reads aligned to reference
mapping rate

👉 key interpretation:

good alignment = good assembly/reference match
🟦 8. Expression (HTSeq + DESeq2)
counts
differential expression

👉 interpretation:

up/down regulated genes
🟦 9. Visualization (IGV)
confirm mapping visually
inspect coverage, variants
🟦 10. Extra analyses
Plasmids (BLAST)
presence/absence
Antibiotic resistance (ResFinder)
resistance genes detected or not