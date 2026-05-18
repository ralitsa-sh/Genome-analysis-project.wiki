
# 1. Genome assembly

## Tool used
Canu

## Description
Genome assembly was performed using long-read PacBio sequencing data. Canu corrected, trimmed, and assembled the reads into contiguous genomic sequences (contigs).

## Main result
The assembly produced multiple contigs representing the bacterial genome. The largest contig corresponded to the main chromosome, while several smaller contigs may represent plasmids or unresolved repetitive regions. The most important output file is efaecium.contigs.fasta, which contains the final assembled genome contigs used for downstream analyses.


## Assembly Statistics

Reads: 100,836

Total bases: 533,813,323 bp

Number of contigs: 8

Total assembly size: ~3,120,549 bp (3.12 Mb)

Largest contig: ~2,763,566 bp

Unassembled sequences: 33 (169,922 bp)

## Discussion

The assembled genome is highly consistent with the previously published closed genome of E. faecium E745, particularly the chromosome (~2.76 Mb), which closely matches the reported size of 2,765,010 bp (Zhang et al. BMC Genomics (2017)).
---

# 2. Assembly evaluation (QUAST)

## Tool used
QUAST

## Description
QUAST evaluated the genome assembly quality using the following metrics:
- Number of contigs
- Total assembly length
- Largest contig
- N50 value
- GC content

## Main result
The QUAST analysis shows a highly contiguous assembly dominated by a single chromosome-sized contig (~2.76 Mb), representing a near-complete genome of ~3.14 Mb, but with 9 contigs indicating that the genome is not fully closed and likely contains unresolved plasmid or repetitive regions.

## Assembly statistics

Number of contigs: 9

Total assembly length: 3,135,564 bp (~3.14 Mb)

N50: 2,763,566 bp

L50: 1

N90: 216,000 bp

GC content: 37.79%

Contigs ≥50 kb: 2

Contigs ≥25 kb: 4

Number of contigs ≥1 kb: 9

Number of contigs ≥10 kb: 9

Number of Ns: 0

## Discussion
The QUAST results indicate a highly contiguous but not fully closed genome assembly. There is a single dominant contig (~2.76 Mb) that likely represents the chromosome. The rest 8 contigs may be additional genomic elements, such as plasmids or unresolved regions. Although the genome was not completely closed, the assembly showed good continuity and limited fragmentation.

---

# 3. Annotation (Prokka)

## Tool used
Prokka

## Description
Prokka identified genomic features and assigned functional annotations to predicted genes.

## Main result
The annotation identified:
- Coding sequences (CDS)
- Ribosomal RNA genes (rRNA)
- Transfer RNA genes (tRNA)
- Additional functional genomic features

Functional annotations were assigned based on similarity to known bacterial genes and protein databases.

## Discussion
The annotation step successfully identified the major functional components of the genome, enabling downstream analyses of gene content and expression.

---
# 4. Reads preprocessing: RNA-seq trimming + quality check (before and after)

## Tool used
FastQC

## Description
FastQC evaluates the quality of raw and processed sequencing reads. It reports several metrics including:
- Per-base sequence quality
- GC content
- Sequence length distribution
- Adapter contamination
- Duplication levels
- Overrepresented sequences

## What was done
The raw Illumina reads were evaluated with FastQC before and after trimming.

## Main result
Before trimming, the reads already showed good quality only with a slight decrease toward the ends of the reads. However, there were signs of adapter contamination. After trimming with Trimmomatic, overall base quality improved slightly, adapter sequences were removed or greatly reduced, and sequence length distribution became more consistent. Some level of duplication remained, which is expected in RNA-seq data due to highly expressed genes.

## Interpretation
After trimming, the data quality was suitable for downstream analyses such as read mapping and differential gene expression analysis. Residual duplication is expected in RNA-seq datasets and does not necessarily indicate technical problems.

---

# 5. Preprocessing (Trimmomatic)

## Tool used
Trimmomatic

## What was removed
Trimmomatic removed:
- Adapter sequences introduced during library preparation
- Low-quality bases at the ends of reads
- Reads that became too short after trimming

## Why trimming is needed
Sequencing adapters and low-quality bases can interfere with accurate alignment and downstream analyses. Poor-quality regions increase the risk of incorrect mapping and false-positive results in expression analysis.

## Outcome
The preprocessing step improved read quality by removing adapters and low-quality bases, resulting in cleaner and more reliable sequencing data.

---

# 6. Mapping (BWA + SAMtools)

## Tools used
- BWA
- SAMtools

## What was done
Trimmed RNA-seq reads were aligned to the assembled genome using BWA-MEM. The resulting SAM files were converted into sorted and indexed BAM files using SAMtools.

## Main result
Most reads aligned successfully to the assembled genome, indicating good agreement between the RNA-seq data and the assembly.

## Interpretation
A high alignment rate suggests that the genome assembly is accurate and sufficiently complete for transcriptomic analyses. Successful mapping also indicates that preprocessing and trimming improved read quality effectively.

---

# 7. Expression analysis (HTSeq + DESeq2)

## Tools used
- HTSeq
- DESeq2

## What was done
HTSeq counted the number of reads mapped to each annotated gene. DESeq2 normalized the counts and identified genes showing significant differential expression between conditions.

## Main result
The analysis identified genes that were significantly upregulated or downregulated between experimental conditions.

## Interpretation
Differentially expressed genes may reflect biological responses to environmental or experimental conditions and provide insight into cellular pathways and regulatory mechanisms.

---

# 8. Visualization (IGV)

## Tool used
IGV (Integrative Genomics Viewer)

## What was done
Mapped reads and genomic annotations were visualized to inspect alignment quality, coverage distribution, and potential sequence variation.

## Main result
Read coverage was generally consistent across genomic regions, and mapped reads aligned correctly to annotated genes.

## Interpretation
Visual inspection confirmed successful alignment quality and supported the reliability of the mapping and expression analyses.

---

# 9. Homology search (BLASTn)

## Tool used
BLASTn

## What was compared
Genome sequences or selected genes were compared against reference nucleotide databases to identify homologous sequences.

## Main result
Several sequences showed high similarity to known bacterial genes and reference genomes, confirming the identity of the organism and supporting the quality of the assembly.

## Interpretation
The BLASTn analysis confirmed that the assembled sequences correspond to expected bacterial genomic regions and provided functional and taxonomic validation.

---

# 10. Extra analyses

## Plasmid identification

### Tool used
BLAST-based plasmid comparison

## Main result
Some contigs showed similarity to known plasmid sequences, suggesting the possible presence of plasmids in the bacterial isolate.

## Interpretation
The presence of plasmid-associated sequences may indicate mobile genetic elements contributing to adaptation or antibiotic resistance.

---

## Antibiotic resistance analysis

### Tool used
ResFinder

## Main result
Resistance-associated genes were screened against known antimicrobial resistance databases. Detected genes may confer resistance to specific antibiotic classes.

## Interpretation
The identification of resistance genes provides insight into the antimicrobial resistance profile of the isolate and may help explain phenotypic resistance patterns.