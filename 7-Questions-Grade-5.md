## 4. Plasmid identification 

### 1. Based on your BLAST results, how many total plasmids did you identify in your E. faecium (canu) assembly? Assemblers sometimes break a single true plasmid into multiple smaller contigs. Did you find evidence of a single plasmid being fragmented across multiple contigs in your assembly? If yes: Choose one specific case study. State the exact tig numbers involved, and explain the analyses that you performed to prove these separate contigs actually belong to the same plasmid. Provide screenshots of your results to support your explanation. 

Based on the PlasmidFinder results, a total of three plasmid-associated replicon groups were identified in the *E. faecium* Canu assembly:

- Rep29-associated plasmid (tig00000009)
- Inc18-associated plasmid (tig00000005)
- RepA_N / repUS15-associated plasmid signals (tig00000002 and tig00000007)

Assemblers can sometimes split a single plasmid into multiple contigs due to repetitive regions or assembly complexity. Evidence of this was observed for the RepA_N / repUS15 plasmid signals.

In this case, plasmid-associated sequences were detected in both tig00000002 and tig00000007, suggesting that these contigs may originate from the same plasmid or closely related plasmid elements.

To investigate this, the relevant contigs were examined in the PlasmidFinder output and compared based on:
- shared plasmid replicon type
- sequence identity
- contig-level distribution of hits

The presence of the same plasmid-related signals across multiple contigs supports the hypothesis that this plasmid may be fragmented in the assembly.

<img width="1667" height="218" alt="image" src="https://github.com/user-attachments/assets/95763f09-19c6-432c-96ff-251aa5ad794c" />

---

### 2. Based on your (canu) assembly output, which specific contigs did you identify as circular plasmids? Please list their exact tig numbers and provide a screenshot of your terminal showing the circularity evidence. 

Based on the Canu assembly output, the following contigs were identified as circular plasmids:

- tig00000005 (Inc18 plasmid group)
- tig00000009 (Rep29 plasmid group)

Both contigs were annotated with `suggestCircular=yes`, indicating that the assembly graph supports a circular structure, consistent with complete plasmid sequences.

<img width="1667" height="218" alt="image" src="https://github.com/user-attachments/assets/39a4a853-f132-4609-9b21-a155eb28ecc2" />

---

### 3. Select one of the circular contigs that you identified as a plasmid in Q2a. Run a BLAST search against Enterococcus faecium using the sequence from that specific contig. In your top 10 hits, is the E745 strain present? Provide a screenshot of your BLAST results showing the top hits and clearly state which tig number you chose to search. 

One circular contig, tig00000005, was selected for BLASTn analysis against *Enterococcus faecium* sequences using the NCBI BLASTn web tool.

The top 10 BLAST hits were examined to determine whether the reference strain E745 was present among closely related sequences.

The E745 strain was the first one in the top 10 BLAST hits.

<img width="1590" height="912" alt="image" src="https://github.com/user-attachments/assets/50502103-b1e5-4610-8948-215e52a10a7c" />

---

### 4. Looking at the E745 strain hit from the BLAST search you just performed, what is the exact Accession Number and the Percentage Identity? Provide a screenshot that displays both of these values for your specific hit. 

From the BLAST results of tig00000005, the E745 strain hit was identified.

- Accession number: CP014531.1
- Percentage identity: 99.98%

<img width="1537" height="119" alt="Screenshot 2026-05-22 114527" src="https://github.com/user-attachments/assets/ab156217-ad8f-4545-86a4-b1cb10837449" />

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