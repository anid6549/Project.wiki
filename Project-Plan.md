# Project plan for Genome Analysis

## **Objective**
This project is based on the study _Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”_ conducted by Thrash et. al., (2017). The objective of this project is to gain practical experience and knowledge of various bioinformatics methods, including data preprocessing, metagenome assembly, quality control, read trimming and phylogenetic analysis. Additionally, the project aims to provide insight into the structure of bioinformatic pipeline through re-analysis and re-evaluation of biological findings from the referenced study. 

The aim of the study was to analyse microbial genomes using metagenomic sequencing data obtained from hypoxic regions, commonly referred to as “dead zones”, in the Gulf of Mexico. In addition, the primary goal was to examine microbial diversity, genome structures and key metabolic functions, with a special focus on nitrogen and sulfur cycling. 


## **Goals**
* To regenerate microbial genomes from metagenomic sequencing data.
* To perform a comparison of microbial community composition between different oxygen conditions.
* To identify genes mostly associated with either hypoxic or oxic condition.
* To investigate metabolic pathways that may be interesting for hypoxic adaptation. 

OBS! Specify the sites included (take a look at the metadata) and which is the hypoxic or oxic site (they have names with a letter and a number when you look at the metadata file).

## **Type of sample**
The samples in the study, used for the project analysis, is water samples collected from six different sites in the Gulf of Mexico (Trash et. al, 2017). In this project however, not all data will be used for re-analysis. Specifically, this project solely focuses on the stations D1 and D3, while the original dataset consisted of xx.  Furthermore, the samples correspond to the different oxygen conditions to assess microbial adaptation. In addition, the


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

2. Metagenome Assembly
   * Assembly of reads into longer contiguous sequences (contigs) using Megahit.
   * The assembly aims to reconstruct microbial genomes from metagenomic data.

3. Check Assembly Statistics (QUAST)

4. Binning
   * Genome binning is performed in order to group contigs into individual microbial genomes using Metabat.

5. Quality Assessment
   * CheckM will be used to assess genome completeness and contamination.

6. Taxonomic Classification
   * Assigning genomes to taxonomic units, identify and classify microbial species (GTDB-Tk).

7. Functional Analysis
   * Gene annotation to determine metabolic pathways (Prokka, EggNOG, KEGG Mapper).

8. Expression Analysis (BWA, HTSeq)

9. Interpretation & Validation
   * Performed to compare findings with the results of the existing article.

GitHub will be used for version control, analyses and documentation. In addition, Uppmax will be used for high-performance computation for data processing.


### **_Input/Output Data_**

Table 1: Input vs output data

| Process | Input Data | Output Data | 
| ------- | ---------- | ----------- | 
| Quality control (FASTQC) | Raw sequencing reads (FASTQ) | Quality reports
| Read Trimming (Trimmomatic) | Raw sequencing reads (FASTQ) | Trimmed, high-quality reads (FASTQ)
| Trimmed, high-quality reads (FASTQ) | Trimmed reads (FASTQ) | Contigs/scaffolds (FASTA)
| Binning (metabat) | Contigs (FASTA) | Genome bins (FASTA)
| Quality Assessment (CheckM) | Genome bins (FASTA) | Completeness and contamination stats

***



## **Milestones & Timeline**

Table 2: Time management plan

| Day | Hours | Process | Status | Data Type | Software | Estimated Time|
| --- | ----- | ------- | ------ | --------- | -------- | ------------- |
| 28/3 | 2 | Seminar (compulsory) | Completed | - | - | 2h
| 1/4 | 4 | GitHub session | Completed | - | GitHub |
| 3/4 | 4 | Project plan | Completed | - | GitHub |
| 7/4 | 4 | Extra session | Pending | | |
| 10/4 | 4 | Metagenome assembly (compulsory) | Pending | Input: Illumina, Output: MAGs | Megahit | 6h
| 22/4 | 4 | Quality control | Pending | Input: MAGs | QUAST | 1h
| 25/4 | 4 | Metagenome binning (compulsory) | Pending | Input: MAGs, Output: binned genomes | Metabat | 1h
| 28/4 | 4 | Bin quality evaluation & annotation | Pending |  | QC: CheckM, Annotation: Prokka | 2h + 1h
| 2/5 | 4 | RNA trimming & mapping | Pending | Untrimmed RNA | Trimming: Trimmomatic, Mapping: BWA | 2h
| 9/5 | 4 | RNA mapping (compulsory) | Pending | Trimmed RNA | BWA | 4-6h
| 14/5 | 4 | Activity analysis | Pending | Input: mapped RNA & binned genomes | HtSeq | 1h
| 15/5 | 4 | Extra session | Pending |  | |
| 20/5 | 4 | DE analysis & phylogeny (compulsory) | Pending | MAGs | GTDB-Tk | 1h
| 23/5 | 4 | Wiki completed | Pending | - | GitHub | 
| 28/5 | 8 | Project presentation | Pending | - | Powerpoint | 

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


