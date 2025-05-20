### Reads preprocessing: trimming + quality check (before and after)
This initiating step of the project aimed to xx. Firstly, a quality control was performed to check the raw sequencing reads of both the DNA and RNA using FastQC. 

The next step was to do a read trimming with the goal to get trimmed RNA data. The raw data consisted of untrimmed RNA and trimmed DNA, thus the RNA was trimmed using Trimmomatic. In addition, another quality control was then completed for the RNA after read trimming using FASTQC.

### Metagenome assembly
This step was performed to assemble DNA reads into longer contiguous sequences, contigs, using Megahit. The goal of this assembly was to reconstruct microbial genomes from metagenomic data" 

### Quality control of assembly
After the metagenome assembly, a quality check was done by using QUAST.

### Binning
Genome binning was to group the contigs "into individual microbial genomes" by using Metabat.

### Quality control of bins
After performing the binning step, a quality assessment was performed in order to verify the quality of the bins and the genome completeness as well as contamination.

### Functional annotation
Gene annotation was then performed to determine metabolic pathways using Prokka. The output resulted in 

### Basic phylogenetic placement of bins (Taxonomic ID)
The next step was to assign genomes to taxonomic units and to identify and classify microbial species using GTDB-Tk.

### Mapping
From the functional annotation (described above) using Prokka. of the RNA raw data, the DNA was mapped to the RNA using BWA. The output resulted in BAM-files that could be used for the later.

### Activity analysis of different bins
Lastly, the final step of the project was to perform an activity analysis of the different bins using the software HTseq. The aim was to compare. In order to do this, to count the number of reads mapped to each specific gene in each bin and for the two different sites. 

Furthermore, the analysis also showed the number of unmapped reads, reads with too low alignment quality and reads that did not overlap to a specific feature (CDS in this case) for example. In addition, based on this analysis a comparison between the two environmental sites (SRR4342137 and SRR4342139) could be done to see the differences.



TO INCLUDE IN THE REPORT:
- describe the problem (the article)
- explain why you did each step
- comment on my results and show some results by plots (to make it more interesting)
- remember it is about biology, especially the differences between the two sites (oxotic and ), not need for introduction etc