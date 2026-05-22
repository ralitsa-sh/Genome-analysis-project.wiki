## 4. Plasmid identification 

### 1. Based on your BLAST results, how many total plasmids did you identify in your E. faecium (canu) assembly? Assemblers sometimes break a single true plasmid into multiple smaller contigs. Did you find evidence of a single plasmid being fragmented across multiple contigs in your assembly? If yes: Choose one specific case study. State the exact tig numbers involved, and explain the analyses that you performed to prove these separate contigs actually belong to the same plasmid. Provide screenshots of your results to support your explanation. 



---

### 2. Based on your (canu) assembly output, which specific contigs did you identify as circular plasmids? Please list their exact tig numbers and provide a screenshot of your terminal showing the circularity evidence. 

---

### 3. Select one of the circular contigs that you identified as a plasmid in Q2a. Run a BLAST search against Enterococcus faecium using the sequence from that specific contig. In your top 10 hits, is the E745 strain present? Provide a screenshot of your BLAST results showing the top hits and clearly state which tig number you chose to search. 

---

### 4. Looking at the E745 strain hit from the BLAST search you just performed, what is the exact Accession Number and the Percentage Identity? Provide a screenshot that displays both of these values for your specific hit. 

---

## 6. Evaluating antibiotic resistance potential 

### 1. How many antibiotics is the strain predicted to be resistant to? And sensitive? 
The strain is predicted to be resistant to 13 antibiotics. These include aminoglycosides (gentamicin, tobramycin, dibekacin, sisomicin, netilmicin), macrolides and streptogramins (erythromycin, telithromycin, quinupristin, pristinamycin IA, virginiamycin S), and glycopeptides (vancomycin and teicoplanin).

The strain is predicted to be sensitive to all antibiotics for which no resistance genes were detected in the database. This includes most beta-lactams, tetracyclines, fluoroquinolones, oxazolidinones, phenicols, rifampicin, trimethoprim, sulfonamides, colistin, and fosfomycin, among others. In total, more than 50 antibiotics/classes were reported as having no detected resistance determinants.

---

### 2. Which mutation in the gene gyrA confers resistance to nalidixic acid and ciprofloxacin? And in the gene parC?
In the gene gyrA, resistance to nalidixic acid and ciprofloxacin is mainly caused by point mutations in the quinolone resistance-determining region (QRDR), especially at amino acid positions Serine 83 and Aspartate 87. Common substitutions include Ser83→Leu and Asp87→Asn/Gly, which reduce binding of fluoroquinolones to DNA gyrase.

In the gene parC, resistance is mainly associated with mutations at Serine 80 and Glutamate 84, such as Ser80→Ile and Glu84→Lys. These mutations affect topoisomerase IV and contribute to increased fluoroquinolone resistance, often in combination with gyrA mutations leading to higher-level resistance.

---
 
### 3. Which mapping method uses ResFinder? 
ResFinder uses sequence similarity mapping, specifically alignment of genomic sequences against a curated database of known antimicrobial resistance genes. The method is based on nucleotide sequence alignment (BLAST-like approach), where the input genome is compared to reference resistance genes using defined identity and coverage thresholds to identify matches.

---

### 4. Why is it important to evaluate the antibiotic resistance potential of a bacterial 
strain?
Evaluating the antibiotic resistance potential of a bacterial strain is important because it helps predict which antibiotics are likely to be effective or ineffective for treatment. This is crucial for guiding appropriate clinical therapy and avoiding the use of ineffective drugs.

It is also important for public health and infection control, as the detection of resistant strains, such as those carrying vancomycin resistance genes, can indicate the presence of high-risk pathogens and help prevent hospital outbreaks.

Additionally, antibiotic resistance profiling contributes to the understanding of multidrug resistance patterns, supports epidemiological surveillance of resistance gene spread, and provides insights into the genetic mechanisms underlying resistance.

---