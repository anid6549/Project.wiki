# Project plan for Genome Analysis

## **Objective**
This project is based on the study _Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”_ conducted by Thrash et. al., (2017). The objective of this bioinformatics project is to gain practical experience and knowledge of various bioinformatics methods such as data preprocessing, metagenome assembly, quality control, read trimming, binning and phylogenetic analysis. Additionally, the project aims to provide insight into the structure of bioinformatic pipeline through re-analysis and re-evaluation of biological findings from the referenced study. 

The aim of the study (stated above) was to analyse microbial genomes in marine regions in the Northern Gulf of Mexico. This was done by using metagenomic sequencing data, obtained from "dead zones", areas that have seasonal or persistent low dissolved oxygen (DO) levels (known as hypoxic regions). Hypoxia is defined as DO concentration below 2.0 mg·liter⁻¹ or 62.5 µmol·kg⁻¹. In addition, the goal was to investigate microbial diversity, genome structures and metabolic functions, with a particular focus on nitrogen and sulfur cycling. Lastly, the primary objective of study was to identify genes mostly associated with either hypoxic or oxic condition (more regarding this in the section "Type of sample" below).


## **Goals**
* To regenerate microbial genomes from metagenomic sequencing data.
* To perform a comparison of microbial community composition between different oxygen conditions.
* To identify genes mostly associated with either hypoxic or oxic condition.
* To investigate metabolic pathways that may be interesting for hypoxic adaptation. 


## **Type of sample**
Seawater samples were collected from six different sites in the Gulf of Mexico (Trash et. al, 2017) between Atchafalaya Bay and Terrebonne Bay, four from low oxygen (hypoxic) and two from normal oxygen (oxic) sites. This designated area underwent seasonal hypoxia in 2013 and then the DO concentrations in this region differed from between 2.2 to 132 µmol·kg⁻¹. The site depth ranged from 8 to 30 meters and the hypoxic (≤2 mg·liter⁻¹ or 62.5 µmol·kg⁻¹) were found at D2, D3, E2A and E4. Originally the data set included samples from the bottom waters at the specified locations D1, D2, D3, E2, E2A and E4. However, in this project solely the locations D1 and D3 were selected to utilize for re-analysis. 

At each site, 10 liter of water were filtered to collect microbes, preserved in a solution and frozen until DNA and RNA were extracted. The genetic material was purified, checked for quality, and prepared for sequencing. Both DNA and RNA were extracted separetely from these samples. The extracted nucleic acids were sequenced using Illumina HiSeq 2000 platform, generating 100 base pair paired-end reads.

Separate sequencing of the DNA and RNA generated 100 base pair reads, which are publicly accessible in the NCBI SRA repository. DNA sequences are available under the accession numbers SAMN05791315 (station D1) and SAMN05791317 (station D3), while RNA sequences can be found under SAMN05791321 (station D1) and SAMN05791323 (station D3).

Furthermore, the samples correspond to the different oxygen conditions to assess microbial adaptation. The first DNA sample "SRR4342129" correspond to "SAMN05791315" (oxic site, with a DO concentration of 4.12 mg·liter⁻¹), available  NCBI, and the second DNA sample "SRR4342133" refer to "SAMN05791317" (hypoxic site, with a DO level of 0.4 mg·liter⁻¹). To perform an expression analysis, RNA samples were also collected, "SRR4342137" for location D1 and "SRR4342139" for location D3.


## **Type of data**
* Whole metagenomic sequencing data (short-read from Illumina).
* Metadata (NCBI)


**_In more detail:_**
* Raw sequencing data (FASTQ format)
* Assembled contigs (FASTA format)
* Annotation files with taxonomic and functional information.


***


## **Methods & Workflow**

For more details about this section, see the page for "Project Report".

### **_Pipeline & softwares_**

1. Preprocessing
   * Quality control 1: DNA and RNA raw sequencing reads will be assessed using FastQC.
   * Read Trimming: only for RNA raw data (DNA is already trimmed). Low-quality bases and adapter sequences will be removed using Trimmomatic.
   * Quality control 2: The trimmed RNA reads will now be quality controlled again with FASTQC.

2. Metagenome Assembly
   * Assembly of reads into longer contiguous sequences (contigs) using Megahit.
   * The assembly aims to reconstruct microbial genomes from metagenomic data.

3. Check Assembly Statistics (QUAST)
   * After metagenome assembly QUAST is used to confirm assembly quality.

4. Binning
   * Genome binning is performed in order to group contigs into individual microbial genomes using Metabat.

5. Quality Assessment
   * CheckM will then be used to assess genome completeness and contamination.

6. Functional Analysis
   * Gene annotation to determine metabolic pathways (Prokka).

7. Taxonomic Classification
   * Assigning genomes to taxonomic units, identify and classify microbial species (GTDB-Tk).

8. RNA Mapping (BWA)
   * RNA sequencing reads is aligned to the assembled DNA contigs using BWA.
   * The output of this step will result in BAM files, to then be used for HTseq.

9. Activity analysis of bins (HTSeq)
   * The aim is to count the number of reads mapped to each specific gene using HTSeq.
   * This results in a txt-file for each bin, with the count number and gene-ID. 

10. Interpretation & Validation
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
| 7/4 | 4 | Extra session | Completed | | |
| 10/4 | 4 | Metagenome assembly (compulsory) | Pending | Input: Illumina, Output: MAGs | Megahit | 6h
| 22/4 | 4 | Quality control | Completed | Input: MAGs | QUAST | 1h
| 25/4 | 4 | Metagenome binning (compulsory) | Completed | Input: MAGs, Output: binned genomes | Metabat | 1h
| 28/4 | 4 | Bin quality evaluation & annotation | Completed |  | QC: CheckM, Annotation: Prokka | 2h + 1h
| 2/5 | 4 | RNA trimming & mapping | Completed | Untrimmed RNA | Trimming: Trimmomatic, Mapping: BWA | 2h
| 9/5 | 4 | RNA mapping (compulsory) | Completed | Trimmed RNA | BWA | 4-6h
| 14/5 | 4 | Activity analysis | Completed | Input: mapped RNA & binned genomes | HtSeq | 1h
| 15/5 | 4 | Extra session | Completed |  | |
| 20/5 | 4 | DE analysis & phylogeny (compulsory) | Completed | MAGs | GTDB-Tk | 1h
| 23/5 | 4 | Wiki completed | Completed | - | GitHub | 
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


