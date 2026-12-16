# genome-assemblies
Bash workflow for cleaning, assembling and identifying bacterial pathogens from 5 clinical samples, using Illumina short reads and Nanopore long reads.

## Overview
This project identified the bacteria associated with infection in five clinical human samples using de novo genome assembly. 
It was completed for the Unix and Analysis of Large Genomic Data module of my MSc Bioinformatics at QMUL. 

## Data
- Five clinical samples (A to E) from patients with bacterial infections
- Illumina paired-end short reads for all samples
- Nanopore long reads for samples A, C and E

## Workflow 
- FastQC reports on all raw samples to check read quality
- Trimmed reads to removed adapters and low-quality bases using Trimmomatic
- Removed human reads by mapping to human reference genome with Bowtie2
- Assembled genomes with SPAdes (hybrid for A, C and E; Illumina-only for B and D)
- Assessed assembly quality with QUAST
- Identified organisms with BLAST
- Mapped assemblies to NCBI reference genomes with minimap2

## Results
NCBI BLAST (nucleotide) was used for organism identification, using individual contigs from final assemblies as the input.
Sample A: Rickettsia prowazekii str. Chernikova (epidemic typhus, a rickettsial disease)
Sample B: Rickettsia prowazekii str. Chernikova (epidemic typhus, a rickettsial disease)
Sample C: Borreliella burgdorferi (Lyme disease) 
Sample D: Tropheryma whipplei str. Twist (Whipple’s disease)
Sample E: Neorickettsia sennetsu str. Miyayama (Sennetsu fever)

Note: Sample C also contained sequences matching to Rickettsia prowazekii, which was treated as likely contamination.

## Skills 
- Genome assembly: de novo assembly, hybrid assembly (Illumina and Nanopore), SPAdes
- Quality Control: FastQC, read trimming, human read removal with Bowtie2, QUAST
- Organism identification: BLAST, mapping to reference genomes with minimap2
- Data types: short-read, long-read, FASTQ, FASTA
- Programming: Unix/Bash, conda, Git/Github

## Grade 
- 76% (Distinction) 
