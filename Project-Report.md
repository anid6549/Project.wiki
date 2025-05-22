# Project Report

## 0. Introduction
   * All information about the samples and more details regarding material/methods of the original study can be found under "Project Plan", see the section to the right.
   * For details commands, scripts, and additional figures, please see the code section.
   * For an accurate comparison in the end, both samples were separately.

This project aims to replicate and extend the findings of the study _Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”_ conducted by Thrash et al. (2017). The original study utilized metagenomic and metatranscriptomic analyses to determine the metabolic functions of uncultivated bacterioplankton in hypoxic regions in the Northern Gulf of Mexico. By analyzing DNA as well as RNA raw sequencing data the study could provide insights xx. 

Furthermore, the samples correspond to the different oxygen conditions to assess microbial adaptation. The two environmental sites used for this project are called "SRR4342129" corresponding to biosample "SAMN05791315" provided at NCBI (oxic site, with a DO level of 4.12 mg·liter⁻¹) and "SRR4342133" corresponding to biosample ""SAMN05791317" (hypoxic site, with a DO level of 0.4 mg·liter⁻¹).

## 1. Preprocessing

This intiating step was performed to ensure xx.

### 1.1 Quality control for DNA & RNA
Initial quality assessment is essential for ensuring data reliability. FastQC was employed for evaluation of both the DNA and RNA raw sequencing reads before continuing with further analysis. This tool completes several analyses and from the output reports we could identify possible issues on the raw sequencing data, such as sequence duplication levels and per base/sequence GC content. 

DNA Reads: FastQC analysis of DNA reads from stations D1 and D3 showed an indication of high-quality sequences with minimal adapter contamination and 

In Figure 1 below, xx. An example of one output from the FastQC can be seen below, illustrating the quality scores against all bases, representing high-quality raw sequencing data.


![fastqc_per_base_sequence_quality_plot](https://github.com/user-attachments/assets/f91aee1e-765a-4d97-b798-18740b60419b)

Figure 1: Illustration of FastQC "Quality per-base scores" for all DNA reads (pre-trimmed), including forward as well as reverse for both sites (SRR4342129 and SRR4342133).


![Untrimmed_RNA_fastqc_per_base_sequence_quality_plot](https://github.com/user-attachments/assets/5fed3b86-b179-4301-8a9d-991fe3de9f05)

Figure 2: Illustration of FastQC "Quality per-base scores" for all untrimmed RNA reads, including forward as well as reverse for both sites.


### 1.2 Read trimming
The raw data of this project consisted of untrimmed RNA as well as trimmed DNA. To enhance the quality of RNA reads, read trimming was done by using Trimmomatic. This step removed low-quality bases and adapter sequences which resulted in a higher the accuracy of the alignment. 

### 1.3. Quality control after trimming
Post-trimming, another quality control was performed for the trimmed RNA raw data using FastQC. This was done to confirm the enhancement in read quality after trimming. 

As can be seen in Figure 3 below, . For comparison, see Figure 2 above, it. More specifically, the adapter content ranged from between 35-20 % for the untrimmed RNA, while for the trimmed RNA reads no adapter contamination >0.1 % could be found. Now, having high-quality cleaned RNA and DNA raw sequencing reads we could proceed to the next step.


![Trimmed_RNA_fastqc_per_base_sequence_quality_plot](https://github.com/user-attachments/assets/8b579e45-aa2e-4745-9fdf-c9b9a80be8f9)

Figure 3: Figure 2: Illustration of FastQC "Quality per-base scores" for all trimmed RNA reads, including forward as well as reverse for both sites.


## 2. Metagenome assembly
High-quality DNA reads from the preprocessing step (see above) were assembled into longer contiguous sequences (contigs) using MEGAHIT, a de novo assembler used for metagenomic data. Since both samples were separetely, the m

This step goal reconstructed longer genomic sequences from short-reads (from Illumina), thus facilitating the finding of microbial genomes in the samples. This assembly with Megahit generates a contig file (final.contigs.fa) as the main result. 


## Quality control of assembly
After the metagenome assembly, a quality check was performed using QUAST (Quality Assessment Tool for Genome Assemblies). The output html report of QUAST will provide quality metrics for each sample, see table 1 and table 2 below. 

The most relevant metrics provided were the total number of contigs, indicating how fragmented the assembly is where a higher number usually means more fragmentation. Moreover, the number of contigs that are at least 1000 base pairs long were given, filtering out tiny, irrelevant contigs. In addition, a metric providing the total length (>= 1000 bp), showing the combined length of all contigs with at least 1000 base pairs and thus will represent the usuable part of the assemble. 

The metric N50 shows how , thus a higher N50 indicates a better quality of the assembly with longer and more continuous contigs. L50 on the other hand represents. 

The last metric that is stated in the tables below represents the number of ambiguous bases (N’s) per 100.000 base pairs, where high values would indicate poor sequence resolution (gaps).


Table 1: Metrics & corresponding value after quality control with QUAST for location D1


| Metric | Value |
| ------- | ---------- | 
| Total number of contigs | 196 704 | 
| Number of contigs (>= 1000 bp) | 62 870 | 
| Total length (>= 1000 bp) | 139 Mbp | 
| Largest contig | 111 957 bp | 
| N50 | 1296 bp | 
| L50 | 41 212 bp | 
| # N's per 100 kbp | 0 |


Table 2: Metrics & corresponding value after quality control with QUAST for location D3

| Metric | Value |
| ------- | ---------- | 
| Total number of contigs | 178 103 | 
| Number of contigs (>= 1000 bp) | 54 822 | 
| Total length (>= 1000 bp) | 136 Mbp | 
| Largest contig | 343 433 bp | 
| N50 | 1368 bp | 
| L50 | 31 985 bp | 
| # N's per 100 kbp | 0 |

As can be seen in Table 1 and 2 above, the metric N50 provides a low value and L50 a high value, for both samples. The low N50 value indicates that half of the assembly consist of contigs that are at most 1296 base pairs long (for location D1), which is relatively short, meaning there is no high number of long contiguous sequences. 

Moreover, the high L50 value shows that 41 212 contigs (for location D1) is essential for covering 50 % of the genome, meaning the sample is highly fragmented. Common causes of the low N50 and high L50 usually is xx. This could possibly have affected xx, leading to a great impact later in the pipeline.


## Binning
Metagenome assembly results in thousands of contigs (fragmented DNA sequences), however these are not assigned to any organism yet. With binning, the assembled contigs is grouped into bins using MetaBAT, where each bin represents an individual genome. The output of binning results in metagenome-assembled genomes (MAGs).

## Quality control of bins
After the binning step, a quality assessment was performed using CheckM. This will verify the quality of the bins by estimating completeness and contamination for each bin. The metric completeness (%) indicates how much of the genome is recovered, evaluated based on the presence of marker genes and contamination (%) reflects the extent of unwanted DNA from other organisms or strains that exists in the bin.

## Annotation
Gene annotation was then performed to determine metabolic pathways using Prokka, which identifies and annotates genes from the assembled genomes. This step predicts for instance coding sequences (CDSs), transfer RNAs (tRNA) and ribosomal RNAs (rRNA). The output resulted in GFF files for each bin, which contained detailed information about gene positions and functions, as well as the corresponding FASTA files.  

## Phylogenetics (Taxonomic ID)
The next step was to assign genomes to taxonomic units and to identify and classify microbial species using GTDB-Tk. This software classifies genomes based on the Genome Taxonomy Database. The output of this step is a taxonomy context for each MAG with the following features; domain (d_), phylum (p_), class (c_), order (o_), family (f_), genus (g_) and species (s_). 

Moreover, the metrics "ANI" (Average Nucleotide Identity) and "alignment fraction" was provided. ANI calculates the genetic similarity between two microbial genomes, where a ≥95-96% ANI score in general indicates that the two genomes is associated with the same species. The alignment fraction a number referring to how much of the genome aligns to the reference.

## RNA Mapping
In this step, RNA sequencing reads were aligned to the assembled DNA contigs using BWA. The goal was to identify which parts of the assembled genome are being transcribed by mapping the RNA reads back to it. By doing this, it will reveal which genes where expressed and to what extent, which is essential for analyzing gene expression in next step (see below). The result of this mapping step is a set of BAM-files, one for each genome bin, containing the aligned RNA reads. All bins from the binning step above was used for the analysis.

## Expression Analysis
The final step of this project was to perform an activity analysis of the different bins to quantify gene expression levels between the two environmental locations. This was done with HTSeq which uses the aligned RNA reads (with BAM format) from mapping step as well as gene annotation files (GFF files). HTseq then counts the number of reads mapped to each specific gene, for every bin and the two different sites. 

The output from this step will result in count tables in form of txt-files for each bin, showing the gene-ID and the count number. In addition, the analysis also provided information such as "_not_aligned" (showing the number of reads that did not align to the genome at all) or "_too_low_aQual" (the number of reads that had too low quality alignment to be counted).

Moreover, based on this analysis a comparison between the two environmental sites (oxic location D1 and hypoxic location D3) could be done to investigate their differences.

## Results & Discussion

## Conclusion
Through this project, the key aspects in the bioinformatics pipeline of the study by Thrash et al. (2017) were successfully replicated. This hands-on experience has enhanced the understanding of various bioinformatics methods and pipeline.

TO INCLUDE IN THE REPORT:
- describe the problem (the article)
- explain why you did each step
- comment on my results and show some results by plots (to make it more interesting)
- remember it is about biology, especially the differences between the two sites (oxotic and ), not need for introduction etc