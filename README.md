# SWYNEX-Data-Cleaning-and-Basic-Analysis
# SWYNEX Internship – Task 2: Data Cleaning and Basic Analysis

## 1. Project Overview

This project focuses on data cleaning and basic genomic analysis of *Escherichia coli* K-12 MG1655 using Python.

The genome sequence was obtained from the National Center for Biotechnology Information (NCBI). Basic sequence processing, nucleotide composition analysis, GC content calculation, and sequence quality checks were performed using Python in Google Colab.

## 2. Objective

- To obtain a biological dataset from a public database.
- To read and process a genomic FASTA file.
- To clean and prepare the DNA sequence for analysis.
- To calculate the total genome length.
- To determine the frequency of A, T, G, and C nucleotides.
- To calculate GC and AT content.
- To perform basic DNA sequence quality checks.
- To visualize nucleotide composition using a graph.

## 3. Dataset Information

| Parameter | Details |
|---|---|
| Organism | Escherichia coli |
| Strain | K-12 MG1655 |
| BioProject | PRJNA225 |
| RefSeq Assembly | GCF_000005845.2 |
| GenBank Assembly | GCA_000005845.2 |
| Genome Length | 4,641,652 bp |
| Assembly Level | Complete Genome |
| Database | NCBI |

### Dataset Source

- [NCBI BioProject](https://www.ncbi.nlm.nih.gov/bioproject/225)
- [NCBI Genome Assembly](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000005845.2/)

## 4. Tools and Technologies Used

- Python
- Google Colab
- Pandas
- Matplotlib
- FASTA file format
- NCBI Genome Database

## 5. Methodology

The following steps were performed:

1. Selected the *E. coli* K-12 MG1655 genome from NCBI.
2. Downloaded the genome sequence in FASTA format.
3. Uploaded the FASTA file into Google Colab.
4. Read the genome sequence using Python.
5. Removed the FASTA header and unnecessary line breaks.
6. Calculated the total genome length.
7. Counted A, T, G, and C nucleotides.
8. Calculated GC and AT percentages.
9. Generated a nucleotide composition graph.
10. Performed basic sequence quality checks.
11. Prepared a final summary table.

## 6. Results

### Genome Analysis

| Parameter | Result |
|---|---:|
| Total Genome Length | 4,641,652 bp |
| Adenine (A) | 1,142,742 |
| Thymine (T) | 1,141,382 |
| Guanine (G) | 1,177,437 |
| Cytosine (C) | 1,180,091 |
| GC Content | 50.79% |
| AT Content | 49.21% |

### Nucleotide Composition

| Nucleotide | Percentage |
|---|---:|
| A | 24.62% |
| T | 24.59% |
| G | 25.37% |
| C | 25.42% |

### Sequence Quality Check

| Parameter | Result |
|---|---|
| Valid DNA Bases | 4,641,652 |
| Ambiguous N Bases | 0 |
| Unexpected Characters | 0 |
| Sequence Status | CLEAN |

## 7. Graphical Representation

The nucleotide composition graph was generated using Matplotlib to visualize the number of adenine, thymine, guanine, and cytosine bases in the genome.

**Graph:** `nucleotide_composition.png`

## 8. Conclusion

The genomic dataset of *Escherichia coli* K-12 MG1655 was successfully processed and analysed using Python.

The total genome length was found to be 4,641,652 base pairs. The GC content was calculated as 50.79%, while the AT content was 49.21%.

The basic sequence quality checks identified no ambiguous bases or unexpected characters in the analysed FASTA sequence.

This project provided practical experience in biological data handling, DNA sequence processing, nucleotide composition analysis, and basic bioinformatics techniques.

## 9. Project Files

- `SWYNEX_Task2_Genome_Analysis.ipynb` – Python analysis notebook.
- `SWYNEX_Task2_Final_Summary.csv` – Final genome analysis summary.
- `nucleotide_composition.png` – Nucleotide composition graph.

## 10. Acknowledgement

I would like to thank **SWYNEX Technologies** for providing this internship opportunity and helping me gain practical knowledge in bioinformatics and genomic data analysis.

---

**Internship:** SWYNEX Technologies  
**Task:** Task 2 – Data Cleaning and Basic Analysis  
**Domain:** Bioinformatics
