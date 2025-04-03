# Project plan for Genome Analysis

## **Objective**
The aim with the project is to study the analysis of microbial genomes using metagenomic sequencing data collected from hypoxic zones, commonly known as “dead zones”, in the Gulf of Mexico. The primary objective is to examine microbial diversity, genome structures and key metabolic functions, with a special focus on nitrogen and sulfur cycling.


## **Goals**
* To regenerate microbial genomes from metagenomic sequencing data.
* To perform a comparison of microbial community composition between different oxygen conditions.
* To execute a classification of microbial taxa as well as their functional roles in nutrient cycling.
* To investigate metabolic pathways that may be interesting for hypoxic adaptation. 


## **Type of sample**
Sample used for the project analysis will be water samples from different sites in the Gulf of Mexico. Furthermore, the samples correspond to the different oxygen conditions to assess microbial adaptation.


## **Type of data**
* Whole metagenomic sequencing data (short-read and long-read sequencing).
* Environmental data (including oxygen levels, temperature and nutrient concentration).


**_In more detail:_**
* Raw sequencing data (FASTQ format)
* Assembled contigs (FASTA format)
* Annotation files with taxonomic and functional information.


***


## **Methods & Workflow**

### **_Steps & software_**

* Data Acquisition: download raw sequencing data. 

* Preprocessing: perform read quality control and trimming (FastQC and Trimmomatic).

* Metagenome Assembly: assembly of reads into contigs (SPAdes, Megahit).

* Binning: cluster contigs into genome bins (Metabat, CONCOCT, MaxBin).

* Quality Assessment: evaluation of genome completeness (CheckM).

* Taxonomic Classification: assigning genomes to taxonomic units, identify and classify microbial species (GTDB-Tk, Kraken2).

* Functional Analysis: determine metabolic pathways (Prokka, EggNOG, KEGG Mapper).

* Interpretation & Validation: comparing findings with the results of the existing article.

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


