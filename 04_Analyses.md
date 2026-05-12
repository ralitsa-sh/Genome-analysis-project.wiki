## 1. Reads preprocessing: RNA-seq trimming + quality check (before and after) 

### Tool used: FastQC
### What it checks:
FastQC evaluates the quality of raw and processed sequencing reads. It reports several metrics including per-base sequence quality, GC content, sequence length distribution, presence of adapter contamination, duplication levels, and overrepresented sequences. 
### Main result (quality, adapters, duplication):
Before trimming, the reads showed decreased quality toward the ends of reads and signs of adapter contamination. After trimming with Trimmomatic, overall base quality improved, adapter sequences were removed or greatly reduced, and sequence length distribution became more consistent. Some level of duplication remained, which is expected in RNA-seq data due to highly expressed genes.
### Interpretation:
After trimming the data quality is acceptable for downstream analysis (mapping and expression analysis).
Some residual duplication is present, which is typical for RNA-seq and not necessarily problematic.
Minor variation in read length remains after trimming, which is expected.
If any samples still show slightly lower quality tails, this is usually handled well by aligners like BWA.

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