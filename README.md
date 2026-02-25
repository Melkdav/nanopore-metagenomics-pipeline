# 🧬 Environmental and Clinical Metagenomics Pipeline  
### Long-read (Oxford Nanopore) Workflow for Microbiome and Resistome Analysis  

---

## 📖 Overview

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

# 📂 1. Input Data

- Raw sequencing files: **FASTQ (Nanopore long reads)**

---

# 🔍 2. Quality Control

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

# ✂ 3. Adapter Removal and Filtering

## 3.1 Adapter/Barcode Trimming

- **Porechop v0.2.4**

## 3.2 Quality and Length Filtering

- **Filtlong v0.3.1**

Parameters applied:

- Minimum read length: **1000 bp**
- Quality threshold: **Q10**
- Removal of lowest 10% reads

---

# 🧩 4. De Novo Assembly

- **Flye v2.9.6**
- Mode: **metaFlye**
- Parameters: default for long reads

Output:
- Assembled contigs (FASTA format)

---

# 📊 5. Assembly Quality Assessment

- **MetaQUAST v5.3.0**

Metrics evaluated:

- Number of contigs ≥ 500 bp  
- N50  
- L50  
- Total assembly length  
- GC content (%)  
- Number of Ns  

---

# 🦠 6. Microbiome Analysis (Taxonomic Classification)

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

# 🧪 7. Resistome Analysis (Antimicrobial Resistance Genes)

## 7.1 AMR Gene Detection

Tools and Databases:

- **ResFinder v4.7.2**
- **CARD (Comprehensive Antibiotic Resistance Database)**
- **ABRicate v1.0.1**

Database used with ABRicate:

- **NCBI-BARRGD (Bacterial Antimicrobial Resistance Reference Gene Database)**

---

# 🔬 8. Taxonomic Origin of AMR-Containing Contigs

To determine the taxonomic origin of contigs carrying antimicrobial resistance genes:

- **BLASTn**
- Database: **NCBI nucleotide database (nt)**

---

# 🔁 Pipeline Summary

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

# 📌 Reproducibility Notes

- All analyses performed on **Galaxy public server (v25.0.3)**
- Tool versions explicitly specified
- Database versions recorded when available

---

## 📬 Contact

For questions or collaboration opportunities, please open an issue in this repository.
