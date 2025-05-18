### Reads preprocessing: trimming + quality check (before and after)
This initiating step of the project aimed to xx. Firstly, a quality control was performed to check the raw sequencing reads using FastQC. 

The next step was to do to read trimming with the goal to xx. The raw data consisted of untrimmed RNA and trimmed DNA, thus the RNA was trimmed using the software Trimmomatic.  

### Metagenome assembly
This step was executed in order to "reconstruct microbial genomes from metagenomic data." 

### Quality control of assembly
After the metagenome assembly, a quality check was performed using QUAST.

### Binning
Genome binning was to group the contigs "into individual microbial genomes" by using Metabat.

### Quality control of bins
After performing the binning step, a quality assessment was performed in order to verify the quality of the bins and 

### Basic phylogenetic placement of bins (Taxonomic ID)


### Functional annotation


### Activity analysis (expression level) of different bins
Lastly, the final step of the project was to analyse the activity of the different bins using the software HTseq. The aim was to count the number of reads mapped to each specific gene in each bin. Furthermore, the analysis also showed the number of unmapped reads, reads with too low alignment quality and reads that did not overlap to a specific feature (CDS in this case) for example.

TO INCLUDE IN THE REPORT:
- explain why you did each step
- comment on my results
- remember it is about biology, especially the differences between the two sites (oxotic and ), not need for introduction etc