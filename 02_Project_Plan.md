## **Aim of the Project**

This project is based on the study:

**“RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum”**

The aim of this project is to reconstruct and re-analyze the genome and transcriptomic data of Enterococcus faecium E745 in order to better understand the genetic and molecular mechanisms that enable its growth and survival in human serum.

This will be achieved by: 

* assembling and annotating the genome,
* analysing RNA-seq data under different growth conditions,
* and comparing genomic features with related strains.

In addition to the core analyses, the following extra analyses will be performed:

* Plasmid identification: Detection and characterization of plasmid-associated sequences within the genome assembly to identify mobile genetic elements that may contribute to adaptation and horizontal gene transfer.
* Antibiotic resistance potential assessment: Screening of genomic data for known antibiotic resistance genes in order to evaluate the resistance potential and clinical relevance of E. faecium E745.

### **Biological Questions to Be Addressed:**
Which genes are differentially expressed when E. faecium grows in human serum compared to rich medium (BHI)?

Which genes are essential for bacterial fitness and survival in human serum conditions?

Which metabolic and regulatory pathways are most important for adaptation to bloodstream-like environments?

Which genes or pathways may contribute to virulence and host adaptation during systemic infection?

## **Analyses and Softwares**
1. Reads quality control - **FastQC**
2. Reads preprocessing - **Trimmomatic**
3. Genome assembly - **Canu**
4. Assembly evaluation - **QUAST**
5. Annotation - **Prokka**
6. Homology search - **Blastn**
7. Mapping - **BWA**
8. Post-mapping analyses - **SAMtools**
9. Read counting - **HTSeq**
10. Expression analyses - **DESeq2**
11. Visualisation of the genomes - **IGV** anf **ATC**

**Extra analyses**

12. Plasmid identification - BLAST

13. Evaluate antibiotic resistance potential - ResFinder

### Workflow diagram

```mermaid
flowchart TD

PB[PacBio DNA reads] --> ASM[Genome assembly (Canu)]
ASM --> EVAL[Assembly evaluation (QUAST)]
EVAL --> ANN[Annotation (Prokka)]
ANN --> HOM[Homology search (BLASTn)]

RX[RNA-seq Illumina reads] --> QC1[FastQC]
QC1 --> TRIM[Trimmomatic]
TRIM --> QC2[FastQC]
QC2 --> MAP[Mapping (BWA)]

ANN --> MAP
MAP --> SAM[SAMtools processing]
SAM --> CNT[Read counting (HTSeq)]
CNT --> DE[Expression analysis (DESeq2)]

ANN --> VIS[Genome visualisation (IGV / ACT)]
MAP --> VIS

ASM --> PLASMID[Plasmid identification (BLAST)]
ANN --> RES[Antibiotic resistance (ResFinder)]
```

## **Time Bottlenecks in the Analysis Pipeline**
Several steps may represent time bottlenecks. The most computationally intensive step is genome assembly using Canu, which can take many hours. RNA assembly with Trinity is also time- and memory-intensive. Additionally, read mapping with BWA, followed by SAMtools and HTSeq, can be time-consuming, especially with multiple samples.

Overall, the main bottlenecks are genome assembly, RNA assembly, and repeated mapping steps, which require significant computational time.

## **Project Time Frame and Checkpoints**

The project will be carried out between 27/03 and 26/05, following the scheduled lab sessions. 


Phase 1: Preparation and Planning (27/03 – 10/04)
* Attend introductory seminars
* Set up GitHub repository
* Define project plan and analysis strategy

Phase 2: Genome Assembly (15/04 – 16/04)
* Perform DNA assembly using Canu
* Ensure assembly is completed during this period

Phase 3: Assembly Processing (21/04 – 24/04)
* Evaluate assembly quality (QUAST)

Phase 4: Annotation (28/04 – 05/05)
* Annotate genome using Prokka
* Begin interpretation of genomic features

Phase 5: RNA-seq Analysis (08/05 – 13/05)
* Perform read preprocessing (Trimmomatic)
* Map reads using BWA
* Conduct post-processing (SAMtools)
* Perform read counting (HTSeq)

Phase 6: Data Analysis (13/05 – 19/05)
* Perform differential expression analysis (DESeq2)
* Begin biological interpretation of results

Phase 7: Finalisation (22/05 – 26/05)
* Complete documentation (Wiki)
* Prepare final presentation

All computational analyses (assembly, mapping, counting) should be completed by mid-May (around 13/05). This allows sufficient time for data analysis, interpretation, and final reporting before the project deadline.

## **Data Types and Storage Requirements**

### Types of Data

This project involves handling both genomic and transcriptomic sequencing data derived from Enterococcus faecium.

**1. Genomic Data (Genome Assembly)**

This dataset is used for de novo genome assembly using PacBio long reads (Canu).

PacBio long-read sequencing data

Used as the primary input for genome assembly:

m131023_233432_42174_c100519312550000001823081209281335_s1_X0.1.subreads.fastq → 50.5 MB
m131023_233432_42174_c100519312550000001823081209281335_s1_X0.2.subreads.fastq → 58.3 MB
m131023_233432_42174_c100519312550000001823081209281335_s1_X0.3.subreads.fastq → 61.6 MB
m131024_200535_42174_c100563672550000001823084212221342_s1_p0.1.subreads.fastq → 102.6 MB
m131024_200535_42174_c100563672550000001823084212221342_s1_p0.2.subreads.fastq → 114.3 MB
m131024_200535_42174_c100563672550000001823084212221342_s1_p0.3.subreads.fastq → 100.4 MB

Total genomic data size: ~487.7 MB (~0.49 GB)

**2. Transcriptomic Data (RNA-seq)**

Used for gene expression and functional analysis.

RNA-seq – BHI condition

* Raw data (6 files): Total: ~11.5 GB

* Trimmed data (12 files): Total: ~7.2 GB

RNA-seq – Serum condition

* Raw data (6 files): Total: ~8.3 GB

* Trimmed data (12 files): Total: ~7.1 GB

## **Project Organization**

<img width="816" height="613" alt="image" src="https://github.com/user-attachments/assets/a06c1d46-641c-49ae-960f-fe4e74b17a0a" />




