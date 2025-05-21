### Reads preprocessing: trimming & quality control 
1. In this initiating step, a quality control was performed using FastQC. This was done for both the DNA and RNA raw sequencing reads to ensure high quality reads before continuing with further analysis. The FastQC completes a set of analyses and from the output reports we could identify possible issues on the raw sequencing data, such as sequence duplication levels and per base/sequence GC content. An example of one output from the FastQC can be seen below, illustrating the quality scores against all bases, representing high-quality raw sequencing data.

![Skärmavbild 2025-05-21 kl  16 51 17](https://github.com/user-attachments/assets/24f6167b-0882-4d65-bc03-93867adba7bf)

2. The raw data of this project consisted of untrimmed RNA as well as trimmed DNA. Therefore, the next step was to trim the RNA using Trimmomatic with the goal to remove low-quality bases from the reads to enhance the accuracy of the alignment. 

3. After this, another quality control check was completed for the trimmed RNA raw data using FastQC. Now, having high-quality cleaned RNA and DNA raw sequencing reads we could proceed to the next step.

### Metagenome assembly
This step was performed to assemble DNA reads into longer contiguous sequences (contigs) using Megahit. The goal of this assembly was to reconstruct microbial genomes from metagenomic data". This assembly with Megahit generates a contig file (final.contigs.fa) as the main result. 

### Quality control of assembly
After the metagenome assembly, a quality check was done by using QUAST (Quality Assessment Tool for Genome Assemblies). This report will provide quality metrics such as the number of contigs (how fragmented the assembly is), total length (bp, sum of the length of all contigs) and **N50. This last metric is a statistic used to assess the quality of the genome assembly, thus a higher N50 indicates a better quality of the assembly with longer and more continuous contigs.

### Binning
From the metagenome assembly we get thousand of contigs (fragmented DNA sequences), but the issue is that these are not assigned to any organism yet. Therefore, the assembled contigs were now grouped into bins, where each bin represents one assumed genome. This was done by using MetaBAT. The outcome of the binning step is the produce of metagenome-assembled genomes (MAGs).

### Quality control of bins
After the binning step, a quality assessment was performed using CheckM. This will verify the quality of the bins by estimating completeness and contamination for each bin. The metric completeness (%) indicates how much of the genome is recovered, evaluated based on the presence of marker genes and contamination (%) reflects the extent of unwanted DNA from other organisms or strains that exists in the bin.

### Annotation
Gene annotation was then performed to determine metabolic pathways using Prokka, which identifies and annotates genes from the assembled genomes. This step predicts for instance coding sequences (CDSs), transfer RNAs (tRNA) and ribosomal RNAs (rRNA). The output resulted in GFF files for each bin, which contained detailed information about gene positions and functions, as well as the corresponding FASTA files.  

### Basic phylogenetic placement of bins (Taxonomic ID)
The next step was to assign genomes to taxonomic units and to identify and classify microbial species using GTDB-Tk. This software classifies genomes based on the Genome Taxonomy Database. The output of this step is a taxonomy context for each MAG with the following features; domain (d_), phylum (p_), class (c_), order (o_), family (f_), genus (g_) and species (s_). Moreover, the metrics "ANI" (Average Nucleotide Identity) and "alignment fraction" was provided. ANI calculates the genetic similarity between two microbial genomes, where a ≥95-96% ANI score in general indicates that the two genomes is associated with the same species. The alignment fraction a number referring to how much of the genome aligns to the reference.

### Mapping
In this step, RNA sequencing reads were aligned to the assembled DNA contigs using BWA. The goal was to identify which parts of the assembled genome are being transcribed by mapping the RNA reads back to it. By doing this, it will reveal which genes where expressed and to what extent, which is essential for analyzing gene expression in next step (see below). The result of this mapping step is a set of BAM-files, one for each genome bin, containing the aligned RNA reads. All bins from the binning step above was used for the analysis.

### Activity analysis of different bins
Lastly, the final step of the project was to complete an activity analysis of the different bins to quantify gene expression levels between the two environmental locations. This was done with HTSeq which uses the aligned RNA reads (with BAM format) from mapping step as well as gene annotation files (GFF files). Then HTseq counts the number of reads mapped to each specific gene for every bin and the two different sites. 

The output from this step will result in count tables in form of txt-files for each bin, showing the gene-ID and the count number. In addition, the analysis also provided information such as "_not_aligned" (showing the number of reads that did not align to the genome at all) or "_too_low_aQual" (the number of reads that had too low quality alignment to be counted).

Moreover, based on this analysis a comparison between the two environmental sites (SRR4342137 and SRR4342139) could be done to investigate their differences.



TO INCLUDE IN THE REPORT:
- describe the problem (the article)
- explain why you did each step
- comment on my results and show some results by plots (to make it more interesting)
- remember it is about biology, especially the differences between the two sites (oxotic and ), not need for introduction etc