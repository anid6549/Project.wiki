# Project plan for Genome Analysis

## **Objective**
The aim with the project is to study the analysis of microbial genomes using metagenomic sequencing data collected from hypoxic zones, commonly known as “dead zones”, in the Gulf of Mexico. The primary objective is to examine microbial diversity, genome structures and key metabolic functions, with a special focus on nitrogen and sulfur cycling.


## **Goals**
* To regenerate microbial genomes from metagenomic sequencing data.
* To perform a comparison of microbial community composition between different oxygen conditions.
* To identify genes mostly associated with either hypoxic or oxic condition.
* To investigate metabolic pathways that may be interesting for hypoxic adaptation. 

OBS! Specify the sites included (take a look at the metadata) and which is the hypoxic or oxic site (they have names with a letter and a number when you look at the metadata file).

## **Type of sample**
Sample used for the project analysis will be water samples from different sites in the Gulf of Mexico. Furthermore, the samples correspond to the different oxygen conditions to assess microbial adaptation.


## **Type of data**
* Whole metagenomic sequencing data (short-read from Illumina).
* Metadata


**_In more detail:_**
* Raw sequencing data (FASTQ format)
* Assembled contigs (FASTA format)
* Annotation files with taxonomic and functional information.


***


## **Methods & Workflow**

### **_Steps & software_**

1. Preprocessing
   * Quality control: raw sequencing reads will be assessed using FastQC
   * Read Trimming: low-quality bases and adapter sequences will be removed using Trimmomatic.

2. Check Assembly Statistics (QUAST)

2. Metagenome Assembly
   * Assembly of reads into longer contiguous sequences (contigs) using Megahit.
   * The assembly aims to reconstruct microbial genomes from metagenomic data.

3. Binning
   * Genome binning is performed in order to group contigs into individual microbial genomes using Metabat.

4. Quality Assessment
   * CheckM will be used to assess genome completeness and contamination.

5. Taxonomic Classification
   * Assigning genomes to taxonomic units, identify and classify microbial species (GTDB-Tk).

6. Functional Analysis??
   * Gene annotation to determine metabolic pathways (Prokka, EggNOG, KEGG Mapper).

7. Expression Analysis (BWA, HTSeq)

7. Interpretation & Validation
   * Performed to compare findings with the results of the existing article.

GitHub will be used for version control, analyses and documentation. In addition, Uppmax will be used for high-performance computation for data processing.


### **_Input/Output Data_**

| Process | Input Data | Output Data | 
| ------- | ---------- | ----------- | 
| Quality control (FASTQC) | Raw sequencing reads (FASTQ) | Quality reports
| Read Trimming (Trimmomatic) | Raw sequencing reads (FASTQ) | Trimmed, high-quality reads (FASTQ)
| Trimmed, high-quality reads (FASTQ) | Trimmed reads (FASTQ) | Contigs/scaffolds (FASTA)
| Binning (metabat) | Contigs (FASTA) | Genome bins (FASTA)
| Quality Assessment (CheckM) | Genome bins (FASTA) | Completeness and contamination stats

***



## **Milestones & Timeline**

| Day | Hours | Process | Status | Data Type | Software | Estimated Time|
| --- | ----- | ------- | ------ | --------- | -------- | ------------- |
| 1 | 0.5 | Quality control | Pending | Raw sequencing data | FastQC | 1 hour
| 1 | 1 | Read trimming | Pending | Raw sequencing data | Trimmomatic | 2 hours
| 2 | 6 | Metagenome assembly | Pending | Trimmed reads | Megahit | 8 hours
| 3 | 0.5 | Binning | Pending | Contigs | Megabat | 1 hour
| 3 | 2 | Assembly evaluation | Pending | Genome bins | CheckM | 3 hours

### **_Plan for long running times_**
* Metagenome assembly and binning are very computationally intensive, therefore these will run over weekends or overnight.
* Data storage and memory usage will be checked regularly to avoid crashes.


***


## **Data Management Plan**

### **_Storage_**
Raw data and files are going to be stored on Uppmax with a solid directory organization.

### **_Backup_**
Critical files will be backed up regularly.

### _**Version control**_
GitHub will be used to track scripts, analyses and documentation.


***


## **Metadata**
The metadata required for this project will be the following: sample collection location, read length, oxygen concentration, sequence platform and temperature. Moreover, the purpose of metadata is to utilize for comparison of samples and evaluation of microbial adaptations.


