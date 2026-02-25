Environmental and Clinical Metagenomics Pipeline (Nanopore-based)
Overview

This repository describes a reproducible bioinformatics workflow for long-read metagenomic data (Oxford Nanopore), including:

Raw read quality control

Adapter trimming and filtering

De novo assembly (metaFlye)

Assembly quality assessment

Taxonomic profiling (microbiome)

Antimicrobial resistance gene detection (resistome)

Taxonomic origin assignment of AMR-containing contigs

All analyses were performed using the Galaxy public server (v25.0.3):
https://usegalaxy.org/

1. Input Data

Raw sequencing data: FASTQ files (Oxford Nanopore long reads)

2. Quality Control
2.1 Raw Read Metrics

Tools:

NanoPlot v1.28.2

Falco v1.2.4

Metrics evaluated:

Number of reads

Total bases

N50

Phred quality score distribution

3. Adapter Trimming and Filtering
3.1 Adapter/Barcode Removal

Tool: Porechop v0.2.4

3.2 Quality and Length Filtering

Tool: Filtlong v0.3.1

Parameters:

Minimum length: 1000 bp

Minimum quality threshold: Q10

Retained best 90% reads (10% filtering)

4. De Novo Assembly
4.1 Assembly

Tool: Flye v2.9.6

Mode: metaFlye

Parameters: default for long reads

Output:

Assembled contigs (FASTA)

5. Assembly Quality Assessment

Tool: MetaQUAST v5.3.0

Metrics evaluated:

Number of contigs ≥ 500 bp

N50

L50

Total assembly length

GC content (%)

Number of Ns

6. Microbiome Analysis (Taxonomic Classification)
6.1 Taxonomic Classification

Tools:

Kraken v1.3.1

Kraken2 v2.1.3

Kraken-report v1.3.1

KrakenTools v1.2.1

Database:

GTDB v220 (Bacteria and Archaea)

Prebuilt RefSeq indexes

Version: 2024-11-09

Downloaded: 2025-02-12

6.2 Visualization

Pavian v1.0

Input files:

.report

.txt

7. Resistome Analysis (AMR Genes)
7.1 AMR Gene Detection

Tools and Databases:

ResFinder v4.7.2

CARD (latest available version at analysis time)

ABRicate v1.0.1

Database used with ABRicate:

NCBI-BARRGD (Bacterial Antimicrobial Resistance Reference Gene Database)

8. Taxonomic Origin of AMR-Containing Contigs

To determine the taxonomic origin of contigs carrying antimicrobial resistance genes:

BLASTn search

Database: NCBI nucleotide database (nt)

9. Pipeline Summary (Workflow)

FASTQ → NanoPlot / Falco

Porechop → Adapter removal

Filtlong → Quality filtering

Flye (metaFlye) → Assembly

MetaQUAST → Assembly metrics

Kraken2 (GTDB v220) → Taxonomic classification

Pavian → Visualization

ResFinder / CARD / ABRicate → AMR detection

BLASTn (nt) → Taxonomic confirmation of AMR contigs

10. Reproducibility Notes

All analyses performed on Galaxy public server (v25.0.3)

Tool versions explicitly specified

Database versions recorded where applicable
