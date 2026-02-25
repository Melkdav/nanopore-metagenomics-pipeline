#  Environmental and Clinical Metagenomics Pipeline  
### Long-read (Oxford Nanopore) Workflow for Microbiome and Resistome Analysis  

---

##  Overview

This repository describes a reproducible bioinformatics workflow for long-read metagenomic sequencing data generated using **Oxford Nanopore Technologies (ONT)**.

All analyses were performed using the **Galaxy public server (v25.0.3)**  
🔗 https://usegalaxy.org/

The pipeline includes:

- Raw read quality control  
- Adapter trimming and read filtering  
- De novo metagenomic assembly  
- Assembly quality assessment  
- Taxonomic classification (microbiome profiling)  
- Antimicrobial resistance gene detection (resistome)  
- Taxonomic origin confirmation of AMR-containing contigs  

---

#  1. Input Data

- Raw sequencing files: **FASTQ (Nanopore long reads)**

---

#  2. Quality Control

## 2.1 Raw Read Assessment

Tools used:

- **NanoPlot v1.28.2**
- **Falco v1.2.4**

Metrics evaluated:

- Number of reads  
- Total bases  
- N50  
- Phred quality score distribution  

---

#  3. Adapter Removal and Filtering

## 3.1 Adapter/Barcode Trimming

- **Porechop v0.2.4**

## 3.2 Quality and Length Filtering

- **Filtlong v0.3.1**

Parameters applied:

- Minimum read length: **1000 bp**
- Quality threshold: **Q10**
- Removal of lowest 10% reads

---

#  4. De Novo Assembly

- **Flye v2.9.6**
- Mode: **metaFlye**
- Parameters: default for long reads

Output:
- Assembled contigs (FASTA format)

---

#  5. Assembly Quality Assessment

- **MetaQUAST v5.3.0**

Metrics evaluated:

- Number of contigs ≥ 500 bp  
- N50  
- L50  
- Total assembly length  
- GC content (%)  
- Number of Ns  

---

#  6. Microbiome Analysis (Taxonomic Classification)

## 6.1 Classification Tools

- **Kraken v1.3.1**
- **Kraken2 v2.1.3**
- **Kraken-report v1.3.1**
- **KrakenTools v1.2.1**

### Database

- **GTDB v220 (Bacteria and Archaea)**
- Prebuilt RefSeq indexes  
- Version: 2024-11-09  
- Downloaded: 2025-02-12  

## 6.2 Visualization

- **Pavian v1.0**

Input files:
- `.report`
- `.txt`

---

#  7. Resistome Analysis (Antimicrobial Resistance Genes)

## 7.1 AMR Gene Detection

Tools and Databases:

- **ResFinder v4.7.2**
- **CARD (Comprehensive Antibiotic Resistance Database)**
- **ABRicate v1.0.1**

Database used with ABRicate:

- **NCBI-BARRGD (Bacterial Antimicrobial Resistance Reference Gene Database)**

---

#  8. Taxonomic Origin of AMR-Containing Contigs

To determine the taxonomic origin of contigs carrying antimicrobial resistance genes:

- **BLASTn**
- Database: **NCBI nucleotide database (nt)**

---

#  Pipeline Summary

1. FASTQ → NanoPlot / Falco  
2. Porechop → Adapter removal  
3. Filtlong → Quality filtering  
4. Flye (metaFlye) → Assembly  
5. MetaQUAST → Assembly evaluation  
6. Kraken2 (GTDB v220) → Taxonomic profiling  
7. Pavian → Visualization  
8. ResFinder / CARD / ABRicate → AMR detection  
9. BLASTn (nt) → Taxonomic confirmation  

---

#  Reproducibility Notes

- All analyses performed on **Galaxy public server (v25.0.3)**
- Tool versions explicitly specified
- Database versions recorded when available

---

# References
DE COSTER, Wouter et al. NanoPack: visualizing and processing long-read sequencing data. Bioinformatics, v. 34, n. 15, p. 2666-2669, 2018.
DE SENA BRANDINE, Guilherme; SMITH, Andrew D. Falco: high-speed FastQC emulation for quality control of sequencing data. F1000Research, v. 8, p. 1874, 2021.
WICK R. R. 2017. Porechop: adapter trimmer for Oxford Nanopore reads. Disponível em <https://github.com/rrwick/Porechop/>. Acesso em: 01 out. 2025.
WICK, R. R. 2018. Filtlong. Disponível em: <https://github. com/rrwick>. Acesso em: 01 out. 2025.
KOLMOGOROV, Mikhail et al. metaFlye: scalable long-read metagenome assembly using repeat graphs. Nature methods, v. 17, n. 11, p. 1103-1110, 2020.
MIKHEENKO, A; SAVELIEV, V; GUREVICH, A. MetaQUAST: avaliação de conjuntos de metagenoma, Bioinformática (2016) 32 (7): 1088-1090. doi: 10.1093/bioinformatics/btv697
WOOD, Derrick E.; SALZBERG, Steven L. Kraken: ultrafast metagenomic sequence classification using exact alignments. Genome biology, v. 15, n. 3, p. R46, 2014.
LU, Jennifer et al. Metagenome analysis using the Kraken software suite. Nature protocols, v. 17, n. 12, p. 2815-2839, 2022.
BREITWIESER, Florian P.; SALZBERG, Steven L. Pavian: interactive analysis of metagenomics data for microbiome studies and pathogen identification. Bioinformatics, v. 36, n. 4, p. 1303-1304, 2020.
BORTOLAIA, Valeria et al. ResFinder 4.0 for predictions of phenotypes from genotypes. Journal of Antimicrobial Chemotherapy, v. 75, n. 12, p. 3491-3500, 2020.
CAMACHO, C. et al. BLAST+: architecture and applications BMC. Bioinformatics 10: 421 doi: 10.1186. 2009.
ALCOCK, Brian P. et al. CARD 2023: expanded curation, support for machine learning, and resistome prediction at the Comprehensive Antibiotic Resistance Database. Nucleic acids research, v. 51, n. D1, p. D690-D699, 2023.
SEEMANN, T. 2016. ABRicate: mass screening of contigs for antiobiotic resistance genes. Disponível em <https://github.com/tseemann/abricate>. Acesso em: 01 out. 2025.


## 📬 Contact

For questions or collaboration opportunities, please open an issue in this repository.
