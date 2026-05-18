## **Aim of the Project**

This project is based on the study:

**“RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum”**

This project aims to characterize the genome and transcriptional responses of Enterococcus faecium E745 through a combination of genome assembly, annotation, and RNA-seq analysis.

This will be achieved by:

* performing quality control of raw sequencing reads using FastQC to assess read quality, adapter content, and overall sequencing performance,
* preprocessing reads with Trimmomatic to remove adapters and low-quality bases,
* assembling the genome using Canu to generate a de novo genome assembly,
* evaluating assembly quality and contiguity using QUAST,
* annotating genomic features such as coding sequences, rRNA, and tRNA using Prokka,
* performing sequence similarity searches using BLASTn to compare assembled contigs with reference genomes and identify homologous regions,
* mapping RNA-seq reads to the assembled genome using BWA,
* processing and manipulating alignment files using SAMtools for sorting, indexing, and quality filtering,
* quantifying gene expression levels using HTSeq based on mapped read counts,
* and performing differential gene expression analysis using DESeq2 to identify genes that are differentially expressed under different growth conditions,
* visualizing genomic regions, read alignments, and expression patterns using IGV and Artemis (ATC) for manual inspection and interpretation.

In addition to the core analyses, further investigations will be conducted:

* Plasmid identification and characterization: detection of plasmid-derived contigs within the assembly, followed by analysis of their gene content to identify mobile genetic elements potentially involved in adaptation, virulence, or horizontal gene transfer.
* Antibiotic resistance gene screening: computational identification of known resistance genes within the genome to assess the antimicrobial resistance potential and clinical relevance of E. faecium E745.