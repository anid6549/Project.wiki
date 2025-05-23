# Project Report

## 1. Introduction & information
   * All information about the samples and more details regarding material/methods of the original study are available under "Project Plan".
   * For details on commands, scripts, and additional figures, please see the "Code" section.
   * To allow a direct comparison in the end of the project, both samples were processed independently throughout the entire workflow.

This project aims to replicate and extend the findings of the study _Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”_ conducted by Thrash et al. (2017). The original study utilized metagenomic and metatranscriptomic analyses to determine the metabolic functions of uncultivated bacterioplankton in hypoxic regions in the Northern Gulf of Mexico. This was done by using metagenomic sequencing data, obtained from "dead zones", areas that have seasonal or persistent low dissolved oxygen (DO) levels (known as hypoxic regions). Hypoxia is defined as DO concentration below 2.0 mg·liter⁻¹ or 62.5 µmol·kg⁻¹. 

By analyzing DNA as well as RNA raw sequencing data the study could provide insights into the genes present and active in the microbial communities. Furthermore, the samples correspond to the different oxygen conditions to assess microbial adaptation. DNA sequences are available under the accession numbers SAMN05791315 (station D1) and SAMN05791317 (station D3), while RNA sequences can be found under SAMN05791321 (station D1) and SAMN05791323 (station D3), avaiblable at NCBI. The two environmental sites used for this project are location D1 (oxic site, with a DO concentration of 4.12 mg·liter⁻¹) and location D3 (hypoxic site, with a DO concentration of 0.4 mg·liter⁻¹).

## 2. Preprocessing


### Quality control of DNA & RNA
Initial quality assessment is essential for ensuring data reliability. FastQC was employed for evaluation of both the DNA and RNA raw sequencing reads before continuing with further analysis. FastQC produces a detailed report of sequence quality metrics, including per-base sequence quality, sequence duplication levels, GC content, and adapter contamination. High-quality reads that have minimal contamination and low duplication is essential for accurate genome assembly and annotation. 

DNA Reads: FastQC analysis of DNA reads from stations D1 and D3 showed an indication of high-quality sequences with minimal adapter contamination and.

In Figure 1 below, the overall quality of the DNA raw sequencing reads are illustrated. The plot shows the quality scores across all bases in the reads, where higher scores indicate better quality. The example for FastQC below displays that most bases have high-quality scores throughout the length of the reads, confirming that the raw sequencing data has a good quality and is suitable for further analysis.


![fastqc_per_base_sequence_quality_plot](https://github.com/user-attachments/assets/f91aee1e-765a-4d97-b798-18740b60419b)

Figure 1: Illustration of FastQC "Quality per-base scores" for all DNA reads (pre-trimmed), including forward as well as reverse for both sites (SRR4342129 and SRR4342133).


![Untrimmed_RNA_fastqc_per_base_sequence_quality_plot](https://github.com/user-attachments/assets/5fed3b86-b179-4301-8a9d-991fe3de9f05)

Figure 2: Illustration of FastQC "Quality per-base scores" for all untrimmed RNA reads, including forward as well as reverse for both sites.

Figure 2 above shows the results for the RNA untrimmed raw sequencing data, illustrating that the untrimmed RNA reads revealed low quality scores at the end of the sequences. Furthermore, the FastQC report detected adapter contamination and a high level of duplicated reads. Despite these metrics, the amount of ambiguous bases (N-content) was minimal. Overall, the data quality was insufficient for direct use and trimming the reads was essential before continuing with further analysis.

### Read Trimming
The raw data of this project consisted of untrimmed RNA as well as trimmed DNA. To enhance the quality of RNA reads, read trimming was done by using Trimmomatic. This step removed low-quality bases and adapter sequences which resulted in a higher the accuracy of the alignment. 

### Quality Control After Trimming
Post-trimming, another quality control was performed for the trimmed RNA raw data using FastQC. This was done to confirm the enhancement in read quality after trimming. 

As can be seen in Figure 3 below, the trimming process was successful with consistent high per-base scores since the low-quality bases and adapter sequences were removed. For comparison, see Figure 2 above. More specifically, the adapter content ranged from between 35-20 % for the untrimmed RNA, while for the trimmed RNA reads no adapter contamination >0.1 % could be found. In addition, the N-content were still minimal and the number of duplicated sequences decreased. Now, having high-quality cleaned RNA and DNA raw sequencing reads, the next step in the pipeline could be started.


![Trimmed_RNA_fastqc_per_base_sequence_quality_plot](https://github.com/user-attachments/assets/8b579e45-aa2e-4745-9fdf-c9b9a80be8f9)

Figure 3: Figure 2: Illustration of FastQC "Quality per-base scores" for all trimmed RNA reads, including forward as well as reverse for both sites.


## 3. Metagenome Assembly
High-quality short sequencing DNA reads from the preprocessing step (see above) were assembled into longer contiguous sequences (contigs) using MEGAHIT, a de novo assembler used for metagenomic data. The assembler was run with the following settings: k-mer sizes ranging from 21 to 81, stepping by 20 (--k-min 21 --k-max 81 --k-step 20). Using several k-mer sizes in MEGAHIT helps balance between sensitivity (detecting rare sequences) and specificity (reducing misassemblies). Since the DNA reads were mostly 101 base pairs long, a minimum k-mer of 21 was chosen to maintain sensitivity, especially for detecting species present in low amounts. The maximum k-mer size of 81 was selected to enhance the total accuracy of the assembly and also to handle repetitive sequences better. Using steps of 20 means MEGAHIT tries k-mers of 21, 41, 61, and 81. By doing this, it can find a good balance between accuracy and how much computer power is needed. Smaller steps would mean more precision, however it will take much longer time to run.

This step goal reconstructed longer genomic sequences from short-reads (from Illumina), thus facilitating the finding of microbial genomes in the samples. This metagenome assembly with Megahit generates a file (final.contigs.fa) as the main result, consisting of all the assembled contigs in FASTA format. 


## 4. Quality Control of Assembly
After the metagenome assembly, a quality check was performed using QUAST (Quality Assessment Tool for Genome Assemblies). The output html report of QUAST will provide quality metrics for each sample, see Table 1 and 2 below. 

The most relevant metrics provided were the total number of contigs, indicating how fragmented the assembly is where a higher number usually means more fragmentation. Moreover, the number of contigs that are at least 1000 base pairs long were given, filtering out tiny, irrelevant contigs. In addition, a metric providing the total length (>= 1000 bp), showing the combined length of all contigs with at least 1000 base pairs and thus will represent the usuable part of the assemble. 

The metric N50 shows how well the genome have been assembled by indicating the length of the shortest contig at 50 % of the total assembly length. A higher N50 indicates a better assembly quality with longer and more continuous contigs. L50 on the other hand, represents the smallest number of contigs whose combined length makes up at least 50 % of the total assembly. A lower L50 value means fewer and longer contigs are needed to reach half of the assembly, which is another indicator of a more contiguous and better assembly.  

The last metric that is stated in the tables below represents the number of ambiguous bases (N’s) per 100.000 base pairs, where high values would indicate poor sequence resolution (gaps). However, for both samples this value was zero, see Table 1 and 2 below.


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

Moreover, the high L50 value shows that 41 212 contigs (for location D1) are needed to cover 50 % of the genome, indicating that the sample is highly fragmented. Common causes of the low N50 and high L50 include poor sequencing quality, insufficient sequencing depth or the presence of microbial communities that are very complex or diverse and therefore difficult to assemble. This could possibly have affected the quality of the binning and the proceeding steps in the pipeline, such as functional annotation and taxonomic classification, leading to reduced accuracy and completeness later on.


## 5. Binning
After metagenome assembly, the output typically consists in thousands of contigs (short fragmented DNA sequences) that are not yet linked to any organism. With binning, the assembled contigs are grouped into bins using MetaBAT (v2.12.1), where each bin ideally represents a single microbial genome. However, before starting the binning step and running MetaBAT, a depth file is generated using jgi_summarize_bam_contig_depths. This file contains coverage information derived from the BAM files produced during read mapping.  MetaBAT (Metagenome Binning with Abundance and Tetranucleotide frequencies) is a tool that uses a combination of composition (tetranucleotide frequencies) and coverage (depth of sequencing reads mapped to each contig), making it easier to more accurately group contigs into bins.

The final output from MetaBAT is a set of metagenome-assembled genomes (MAGs). Each MAG is represented as a collection of contigs that are predicted to belong to the same microbial genome. 

## 6. Quality Control of Bins
After the binning step, it is important to assess the quality of the resulting metagenome-assembled genomes (MAGs) to ensure reliability for the proceeding steps. Quality control of the bins was performed using CheckM, a tool that evaluates genome completeness and contamination for each bin. Completeness (%) indicates how complete the reconstructed genome is, evaluated based on the presence of marker genes. High completeness suggests that most of the genome have been successfully recovered, which is essential for performing for example taxonomic classification later on. Contamination (%) estimates the proportion of genes in the bin that likely originate from other organisms. Low contamination is crucial for ensuring that the genome bins represent single and distinct organisms without mixing from other species.

Tables 3 and 4 bewlow give a summary of the completeness and contamination scores for bins from the two samples. The results indicate that a majority of the bins meet the quality criteria, although some bins showed elevated contamination or lower completeness.

 

Table 3: Metrics for CheckM quality control for location D1.

| Bin    | Marker Lineage      |   # Genomes |   # Markers |   # Marker Sets |   0 |   1 |   2 |   3 |   4 |   5+ |   Completeness (%) |   Contamination (%) |   Genome Size (bp) |   # Contigs |   N50 (contigs) |   GC Content (%) |
|:-------|:--------------------|------------:|------------:|----------------:|----:|----:|----:|----:|----:|-----:|-------------------:|--------------------:|-------------------:|------------:|----------------:|-----------------:|
| bin.14 | k__Bacteria         |        5449 |         104 |              58 |  84 |  20 |   0 |   0 |   0 |    0 |              25.63 |                0    |             832997 |         234 |            3559 |            53.77 |
| bin.11 | k__Archaea          |         207 |         145 |             103 |  42 |  62 |  29 |  11 |   0 |    1 |              66.5  |               37.13 |            1616839 |         325 |            5206 |            34.3  |
| bin.12 | k__Bacteria         |        5449 |         104 |              58 |  16 |  57 |  30 |   1 |   0 |    0 |              75    |               23.61 |            3155907 |         678 |            4742 |            62.87 |
| bin.10 | k__Bacteria         |        2993 |         147 |              91 |  27 | 120 |   0 |   0 |   0 |    0 |              77.11 |                0    |            1387460 |         177 |           10376 |            41.94 |
| bin.18 | root                |        5656 |          56 |              24 |   0 |   0 |   0 |   0 |   0 |   56 |             100    |              951.66 |           15994122 |        3688 |            4270 |            35.12 |
| bin.15 | p__Proteobacteria   |        1495 |         261 |             164 |  84 | 121 |  33 |  19 |   4 |    0 |              69.36 |               34.15 |            2464245 |         641 |            3778 |            56.47 |
| bin.21 | k__Archaea          |         207 |         149 |             107 | 137 |  12 |   0 |   0 |   0 |    0 |               8.88 |                0    |             217142 |          59 |            3774 |            50.27 |
| bin.2  | p__Euryarchaeota    |         148 |         188 |             125 |  43 | 145 |   0 |   0 |   0 |    0 |              70.8  |                0    |            1393263 |          70 |           29613 |            54.31 |
| bin.22 | k__Bacteria         |        2258 |         190 |             119 | 165 |  25 |   0 |   0 |   0 |    0 |               5.77 |                0    |             249374 |          73 |            3336 |            46.58 |
| bin.19 | o__Actinomycetales  |         488 |         310 |             185 |  69 | 238 |   3 |   0 |   0 |    0 |              77.16 |                0.77 |            1763865 |         287 |            7388 |            61.53 |
| bin.13 | k__Bacteria         |        2921 |         142 |              87 |  39 | 100 |   3 |   0 |   0 |    0 |              69.43 |                0.75 |            2700377 |         566 |            4932 |            61.71 |
| bin.20 | k__Bacteria         |         901 |         171 |             117 |  15 | 153 |   3 |   0 |   0 |    0 |              88.03 |                2.14 |            1770332 |         201 |           12841 |            44.69 |
| bin.5  | root                |        5656 |          56 |              24 |  56 |   0 |   0 |   0 |   0 |    0 |               0    |                0    |             694793 |         194 |            3529 |            57.39 |
| bin.16 | k__Bacteria         |        2921 |         140 |              85 |  60 |  80 |   0 |   0 |   0 |    0 |              51.46 |                0    |            2810267 |         624 |            4648 |            51.66 |
| bin.1  | k__Bacteria         |        2921 |         140 |              85 |  38 |  96 |   6 |   0 |   0 |    0 |              67.12 |                5.99 |            2947891 |         617 |            5046 |            48.69 |
| bin.7  | p__Euryarchaeota    |         148 |         188 |             125 | 131 |  54 |   3 |   0 |   0 |    0 |              32.53 |                2.4  |             482266 |         115 |            4400 |            51.03 |
| bin.3  | k__Bacteria         |         901 |         171 |             117 |  11 | 154 |   6 |   0 |   0 |    0 |              91.45 |                4.27 |            2356063 |         176 |           22206 |            52.92 |
| bin.6  | k__Archaea          |         207 |         149 |             107 |  12 |  26 |  46 |  37 |  20 |    8 |              90.97 |              149.37 |            4532402 |         945 |            4924 |            44.32 |
| bin.24 | k__Bacteria         |        2921 |         142 |              87 |  58 |  84 |   0 |   0 |   0 |    0 |              51.82 |                0    |            1713632 |         388 |            4581 |            48    |
| bin.9  | p__Euryarchaeota    |         148 |         188 |             125 |  58 |  69 |  58 |   3 |   0 |    0 |              68.92 |               35.72 |            2429219 |         496 |            5246 |            54.92 |
| bin.4  | k__Bacteria         |        2921 |         142 |              87 |  34 | 107 |   1 |   0 |   0 |    0 |              72.23 |                1.15 |            2730579 |         523 |            5723 |            68.21 |
| bin.23 | f__Rhodobacteraceae |          84 |         568 |             330 | 123 | 432 |  13 |   0 |   0 |    0 |              75.66 |                2.35 |            2239916 |         437 |            5602 |            51.36 |
| bin.8  | p__Cyanobacteria    |         129 |         472 |             368 | 152 | 314 |   6 |   0 |   0 |    0 |              68.93 |                1.36 |            1473721 |         243 |            7177 |            62.06 |
| bin.17 | k__Bacteria         |        2921 |         146 |              90 |  39 | 105 |   2 |   0 |   0 |    0 |              67.59 |                1.67 |            5477957 |         997 |            5911 |            55.51 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                


Table 4: Metrics for CheckM quality control for location D3.

| Bin    | Marker Lineage         |   # Genomes |   # Markers |   # Marker Sets |   0 |   1 |   2 |   3 |   4 |   5+ |   Completeness (%) |   Contamination (%) |   Genome Size (bp) |   # Contigs |   N50 (contigs) |   GC Content (%) |
|:-------|:-----------------------|------------:|------------:|----------------:|----:|----:|----:|----:|----:|-----:|-------------------:|--------------------:|-------------------:|------------:|----------------:|-----------------:|
| bin.1  | root                   |        5656 |          56 |              24 |  56 |   0 |   0 |   0 |   0 |    0 |               0    |                0    |             309683 |          43 |            8882 |            59.64 |
| bin.14 | k__Bacteria            |        5449 |         104 |              58 |  81 |  23 |   0 |   0 |   0 |    0 |              27.77 |                0    |             488667 |         139 |            3416 |            45.56 |
| bin.16 | k__Bacteria            |        5449 |         103 |              57 |  63 |  35 |   5 |   0 |   0 |    0 |              37.72 |                3.99 |            2514227 |         618 |            3945 |            61.17 |
| bin.11 | k__Bacteria            |        5449 |         104 |              58 |   3 |  82 |  19 |   0 |   0 |    0 |              94.83 |                9.48 |            3044792 |         212 |           23925 |            45.4  |
| bin.15 | k__Bacteria            |         901 |         171 |             117 |  99 |  61 |   8 |   3 |   0 |    0 |              48.46 |               10.4  |            1892383 |         453 |            4119 |            67.71 |
| bin.13 | p__Actinobacteria      |         732 |         199 |             116 |  78 | 118 |   3 |   0 |   0 |    0 |              52.86 |                1.36 |            1007819 |         240 |            4308 |            71.35 |
| bin.17 | k__Bacteria            |        5449 |         104 |              58 |   2 |  28 |  69 |   4 |   0 |    1 |              96.55 |               90.91 |            4663610 |         600 |            9944 |            43.72 |
| bin.21 | k__Bacteria            |        5449 |         104 |              58 |   5 |  43 |  42 |  14 |   0 |    0 |              93.1  |               47.26 |            2614129 |         396 |            7712 |            40.89 |
| bin.2  | k__Bacteria            |        2993 |         147 |              91 |  31 | 116 |   0 |   0 |   0 |    0 |              94.51 |                0    |            1724274 |          21 |          186912 |            40.93 |
| bin.22 | k__Bacteria            |        5449 |         104 |              58 |  32 |  49 |  21 |   2 |   0 |    0 |              68.42 |               16.3  |            2273643 |         546 |            4275 |            54.88 |
| bin.20 | o__Actinomycetales     |         488 |         310 |             185 |  90 | 217 |   3 |   0 |   0 |    0 |              68.47 |                0.99 |            1771755 |         318 |            6160 |            61.33 |
| bin.18 | k__Bacteria            |        5449 |         104 |              58 |   0 |   4 |  13 |   9 |  32 |   46 |             100    |              317.15 |            7510386 |        1634 |            4620 |            33.55 |
| bin.19 | p__Bacteroidetes       |         350 |         316 |             210 |  54 | 252 |   9 |   1 |   0 |    0 |              81.81 |                1.78 |            2574395 |         399 |            7893 |            42.15 |
| bin.10 | f__Rhodobacteraceae    |          84 |         568 |             330 | 145 | 405 |  17 |   1 |   0 |    0 |              72.08 |                2.92 |            2134926 |         416 |            5502 |            51.3  |
| bin.23 | o__Actinomycetales     |         562 |         286 |             170 | 166 | 113 |   7 |   0 |   0 |    0 |              30.82 |                1.06 |             882863 |         183 |            5100 |            61.87 |
| bin.12 | k__Archaea             |         207 |         145 |             103 |  48 |  63 |  22 |   9 |   3 |    0 |              69.82 |               35.44 |            2845487 |         672 |            4178 |            31.97 |
| bin.29 | p__Euryarchaeota       |         148 |         188 |             125 |  25 | 161 |   2 |   0 |   0 |    0 |              82    |                1.6  |            1547385 |          72 |           36277 |            53.83 |
| bin.26 | k__Bacteria            |         901 |         171 |             117 |  32 | 123 |  16 |   0 |   0 |    0 |              87.16 |               10.21 |            2720065 |         260 |           17935 |            63.27 |
| bin.27 | k__Bacteria            |        2993 |         147 |              91 |  11 | 136 |   0 |   0 |   0 |    0 |              94.41 |                0    |            2632006 |          72 |           66967 |            48.73 |
| bin.30 | p__Euryarchaeota       |         148 |         188 |             125 |  71 |  98 |  18 |   1 |   0 |    0 |              55.59 |               12.53 |            1400068 |         305 |            4626 |            44.53 |
| bin.28 | k__Bacteria            |        5449 |         104 |              58 |   1 |  15 |  12 |  27 |  38 |   11 |              98.28 |              178.28 |            5933522 |        1123 |            5637 |            56.4  |
| bin.3  | k__Bacteria            |         924 |         151 |             101 |  66 |  84 |   1 |   0 |   0 |    0 |              63.65 |                0.99 |            1369621 |         317 |            4452 |            52.07 |
| bin.7  | k__Bacteria            |        5449 |         104 |              58 |  78 |  22 |   4 |   0 |   0 |    0 |              40.52 |                6.9  |            1035690 |         207 |            5542 |            39.18 |
| bin.5  | p__Euryarchaeota       |         148 |         188 |             125 |  47 | 140 |   1 |   0 |   0 |    0 |              73.05 |                0.8  |            1756019 |         161 |           15343 |            62.28 |
| bin.6  | k__Bacteria            |         901 |         171 |             117 |  81 |  89 |   1 |   0 |   0 |    0 |              52.14 |                0.85 |             983323 |          94 |           18568 |            52.68 |
| bin.9  | k__Bacteria            |        2258 |         190 |             119 | 117 |  71 |   2 |   0 |   0 |    0 |              35.42 |                0.11 |            1045195 |         276 |            3693 |            48.13 |
| bin.8  | k__Bacteria            |         901 |         171 |             117 |  74 |  76 |  21 |   0 |   0 |    0 |              56.63 |                7.74 |            1091968 |         263 |            4093 |            44.8  |
| bin.24 | c__Gammaproteobacteria |         119 |         544 |             284 | 115 | 419 |  10 |   0 |   0 |    0 |              83.58 |                2.73 |            2888374 |         161 |           29137 |            57.35 |
| bin.25 | c__Gammaproteobacteria |         112 |         577 |             287 |  56 | 511 |  10 |   0 |   0 |    0 |              98.42 |                1.06 |            2549971 |          55 |           81166 |            60.64 |
| bin.4  | k__Bacteria            |        2921 |         142 |              87 |   5 | 136 |   1 |   0 |   0 |    0 |              96.48 |                0.1  |            3667400 |         299 |           16647 |            68.14 |


For further analysis, all bins from the binning step above were utilized. Looking back this was not a good choice. By looking at Table 4, above, it could be determined that bin 2, 4 and 25 did have a completeness value f of between 95-98 % as well as as a contamination value ranging from 0-1 %. 

However, other bins such as bin 21 had a completeness of about 97 % while having a contamination value of 91 %. A high contamination value indicates that many duplicated marker genes also are present, thus more than expected for a single genome. Moreover, these bins likely contain sequences from multiple organisms. Therefore, these bins should not have been used in the proceeding steps of the pipeline. 



## 7. Annotation
Gene annotation was then performed to determine metabolic pathways using Prokka, which identifies and annotates genes from the assembled genomes. This step predicts for instance coding sequences (CDSs), transfer RNAs (tRNA) and ribosomal RNAs (rRNA). The number and distribution of these features were quantified for each bin and are represented in Table 5 and 6 below, corresponding to samples from location D1 and D3, respectively. The output resulted in GFF files for each bin, which contained detailed information about gene positions and functions, as well as the corresponding FASTA files.  

Most bins contained a large number of CDSs. The tRNAs were also consistent with expected values, indicating relatively complete annotations. However, rRNAs and tmRNAs were detected less frequently, due to incomplete or fragmented assemblies. Moreover, comparing bins between the two sampling locations it showed that bins from location D3 had a higher number of CDSs and that larger genome sized than those from D1, meaning that these bins might have more complete or gene-rich genomes. However, following quality control of the bins, bins exhibiting low completeness or high contamination or both should have been excluded. Thus, only high-quality bins should have been used for further analysis, as this selection directly influences the accuracy and reliability of the project results.

The summary tables below show the number of contigs, bases and coding sequences (CDS) as well as rRNA, tRNA, tmRNA content for each bin. As could be seen in Table 5 and 6 below, the annotations indicate that both samples have a diverse set of functional genes. More specifically, the bins for location D3 tend to have a little higher GC content.

Table 5: Summary of annotation results using Prokka for all bins for location D1.

| Bin    |   Contigs |    Bases |   CDS |   rRNA |   tRNA |   tmRNA |
|:-------|----------:|---------:|------:|-------:|-------:|--------:|
| bin.1  |       617 |  2947891 |  2246 |      1 |     13 |       1 |
| bin.10 |       177 |  1387460 |  1250 |      1 |     24 |       1 |
| bin.11 |       325 |  1616839 |  1971 |      1 |     16 |       0 |
| bin.12 |       678 |  3155907 |  3207 |      0 |     23 |       1 |
| bin.13 |       566 |  2700377 |  2468 |      0 |     33 |       0 |
| bin.14 |       234 |   832997 |   831 |      0 |      8 |       0 |
| bin.15 |       641 |  2464245 |  2517 |      0 |     10 |       0 |
| bin.16 |       624 |  2810267 |  2182 |      0 |     18 |       0 |
| bin.17 |       997 |  5477957 |  4466 |      0 |     31 |       0 |
| bin.18 |      3688 | 15994122 | 15741 |      2 |    235 |       7 |
| bin.19 |       287 |  1763865 |  1728 |      0 |     33 |       1 |
| bin.2  |        70 |  1393263 |  1168 |      1 |     40 |       0 |
| bin.20 |       201 |  1770332 |  1716 |      0 |     29 |       0 |
| bin.21 |        59 |   217142 |   208 |      0 |      3 |       0 |
| bin.22 |        73 |   249374 |   230 |      0 |      1 |       0 |
| bin.23 |       437 |  2239916 |  2120 |      0 |     16 |       1 |
| bin.24 |       388 |  1713632 |  1339 |      0 |     16 |       0 |
| bin.3  |       176 |  2356063 |  2292 |      1 |     37 |       1 |
| bin.4  |       523 |  2730579 |  2205 |      0 |     34 |       0 |
| bin.5  |       194 |   694793 |   601 |      0 |      2 |       0 |
| bin.6  |       945 |  4532402 |  3855 |      1 |     57 |       0 |
| bin.7  |       115 |   482266 |   431 |      0 |      6 |       0 |
| bin.8  |       243 |  1473721 |  1814 |      0 |     29 |       1 |
| bin.9  |       496 |  2429219 |  2347 |      0 |     42 |       0 |



Table 6: Summary of annotation results using Prokka for all bins for location D3.

| Bin    |   Contigs |   Bases |   CDS |   rRNA |   tRNA |   tmRNA |
|:-------|----------:|--------:|------:|-------:|-------:|--------:|
| bin.1  |        43 |  309683 |   311 |      0 |      2 |       1 |
| bin.10 |       416 | 2134926 |  2050 |      0 |     12 |       1 |
| bin.11 |       212 | 3044792 |  2800 |      1 |     41 |       0 |
| bin.12 |       672 | 2845487 |  3379 |      1 |     34 |       0 |
| bin.13 |       240 | 1007819 |  1135 |      1 |     29 |       0 |
| bin.14 |       139 |  488667 |   412 |      0 |      3 |       0 |
| bin.15 |       453 | 1892383 |  1989 |      1 |     16 |       0 |
| bin.16 |       618 | 2514227 |  2277 |      0 |     19 |       0 |
| bin.17 |       600 | 4663610 |  4477 |      2 |     41 |       2 |
| bin.18 |      1634 | 7510386 |  7444 |      1 |    109 |       2 |
| bin.19 |       399 | 2574395 |  2221 |      2 |     25 |       0 |
| bin.2  |        21 | 1724274 |  1534 |      1 |     43 |       2 |
| bin.20 |       318 | 1771755 |  1718 |      0 |     25 |       0 |
| bin.21 |       396 | 2614129 |  2370 |      1 |     32 |       0 |
| bin.22 |       546 | 2273643 |  2335 |      0 |     19 |       1 |
| bin.23 |       183 |  882863 |   918 |      0 |     14 |       0 |
| bin.24 |       161 | 2888374 |  2629 |      1 |     31 |       1 |
| bin.25 |        55 | 2549971 |  2473 |      1 |     37 |       1 |
| bin.26 |       260 | 2720065 |  2714 |      1 |     37 |       0 |
| bin.27 |        72 | 2632006 |  2277 |      1 |     41 |       1 |
| bin.28 |      1123 | 5933522 |  5984 |      0 |     55 |       0 |
| bin.29 |        72 | 1547385 |  1315 |      2 |     43 |       0 |
| bin.3  |       317 | 1369621 |  1224 |      0 |     19 |       0 |
| bin.30 |       305 | 1400068 |  1123 |      1 |     18 |       0 |
| bin.4  |       299 | 3667400 |  2842 |      0 |     47 |       1 |
| bin.5  |       161 | 1756019 |  1502 |      1 |     34 |       0 |
| bin.6  |        94 |  983323 |  1053 |      1 |     39 |       0 |
| bin.7  |       207 | 1035690 |   989 |      0 |      9 |       0 |
| bin.8  |       263 | 1091968 |  1082 |      1 |     13 |       1 |
| bin.9  |       276 | 1045195 |  1006 |      0 |      3 |       0 |



## 8. Phylogenetics (Taxonomic ID)
To determine the taxonomic identity of the assembled genome bins GTDB-Tk was used, a tool designed to classifiy genomes based on the Genome Taxonomy Database (GTDB). GTDB-Tk works by identifying a set of conserved marker genes for each genome bin. These genes are then aligned and combined to place each bin into a reference phylogenetic tree built from thousands of known genomes. Once positioned in the tree, each bin is then compared to nearby genomes using the following two metrics:
   * Average Nucleotide Identity (ANI): This metric measures the percentage of shared DNA sequence between the bin and its closest known genome, where a ≥95-96% ANI score in general indicates that the two genomes is associated with the same species. 
   * Alignment Fraction (AF): The alignment fraction a number referring to how much of the genome aligns to the reference.

Based on these comparisons, bins are either matched to known species or flagged as potentially novel if no close match is found. GTDB-Tk assigns taxonomic labels: domain (d_), phylum (p_), class (c_), order (o_), family (f_), genus (g_) and species (s_), where possible. If the genome is too different from known references, the classification could stop at a higher taxonomic level or be labeled as novel.

The output of this step is a taxonomy context for each MAG, see table 7 and 8 below. 


Table 7: Taxonomic placement for each bin for location D1

| Bin    | Domain                | Phylum               | Class                  | Order               | Family                | Genus          | Species                    |
|:-------|:----------------------|:---------------------|:-----------------------|:--------------------|:----------------------|:---------------|:---------------------------|
| bin.1  | d__Bacteria           | p__Planctomycetota   | c__Planctomycetia      | o__Pirellulales     | f__Pirellulaceae      | g__UBA721      | s__UBA721 sp002701385      |
| bin.10 | d__Bacteria           | p__Marinisomatota    | c__Marinisomatia       | o__Marinisomatales  | f__TCS55              | g__TCS55       | s__TCS55 sp001577025       |
| bin.12 | d__Bacteria           | p__Actinomycetota    | c__Actinomycetes       | o__S36-B12          | f__S36-B12            | g__S36-B12     | s__                        |
| bin.13 | d__Bacteria           | p__Planctomycetota   | c__Planctomycetia      | o__Pirellulales     | f__UBA1268            | g__UBA1268     | s__UBA1268 sp009922585     |
| bin.14 | d__Bacteria           | p__Verrucomicrobiota | c__Verrucomicrobiae    | o__Limisphaerales   | f__AAA164-E04         | g__UBA7971     | s__UBA7971 sp002686885     |
| bin.15 | d__Bacteria           | p__Pseudomonadota    | c__Gammaproteobacteria | o__Arenicellales    | f__UBA868             | g__UBA868      | s__                        |
| bin.16 | d__Bacteria           | p__Planctomycetota   | c__Planctomycetia      | o__Pirellulales     | f__Pirellulaceae      | g__            | s__                        |
| bin.17 | d__Bacteria           | p__Planctomycetota   | c__Planctomycetia      | o__Planctomycetales | f__Planctomycetaceae  | g__Fuerstiella | s__Fuerstiella sp913031625 |
| bin.19 | d__Bacteria           | p__Actinomycetota    | c__Actinomycetes       | o__S36-B12          | f__GCA-2699445        | g__GCA-2699445 | s__                        |
| bin.20 | d__Bacteria           | p__Actinomycetota    | c__Acidimicrobiia      | o__Acidimicrobiales | f__UBA8592            | g__UBA8592     | s__UBA8592 sp002380145     |
| bin.22 | d__Bacteria           | p__SAR324            | c__SAR324              | o__SAR324           | f__NAC60-12           | g__UBA1014     | s__UBA1014 sp001469005     |
| bin.23 | d__Bacteria           | p__Pseudomonadota    | c__Alphaproteobacteria | o__Rhodobacterales  | f__Rhodobacteraceae   | g__CABZJG01    | s__CABZJG01 sp902525995    |
| bin.24 | d__Bacteria           | p__Planctomycetota   | c__Planctomycetia      | o__Pirellulales     | f__UBA1268            | g__UBA1268     | s__UBA1268 sp002694955     |
| bin.3  | d__Bacteria           | p__Actinomycetota    | c__Acidimicrobiia      | o__Acidimicrobiales | f__Poriferisodaliceae | g__UBA6944     | s__UBA6944 sp002296525     |
| bin.4  | d__Bacteria           | p__Planctomycetota   | c__Planctomycetia      | o__Pirellulales     | f__UBA1268            | g__QWPN01      | s__QWPN01 sp027592945      |
| bin.5  | Unclassified Bacteria |                      |                        |                     |                       |                |                            |
| bin.8  | d__Bacteria           | p__Cyanobacteriota   | c__Cyanobacteriia      | o__PCC-6307         | f__Cyanobiaceae       | g__RCC307      | s__RCC307 sp000063525      |



Table 8: Taxonomic placement for each bin for location D3

| Bin    | Domain                | Phylum             | Class                  | Order               | Family                | Genus              | Species                      |
|:-------|:----------------------|:-------------------|:-----------------------|:--------------------|:----------------------|:-------------------|:-----------------------------|
| bin.1  | Unclassified Bacteria |                    |                        |                     |                       |                    |                              |
| bin.10 | d__Bacteria           | p__Pseudomonadota  | c__Alphaproteobacteria | o__Rhodobacterales  | f__Rhodobacteraceae   | g__CABZJG01        | s__CABZJG01 sp902525995      |
| bin.11 | d__Bacteria           | p__Nitrospinota    | c__Nitrospinia         | o__Nitrospinales    | f__VA-1               | g__Nitrohelix      | s__                          |
| bin.13 | d__Bacteria           | p__Actinomycetota  | c__Thermoleophilia     | o__Miltoncostaeales | f__Miltoncostaeaceae  | g__SYFI01          | s__                          |
| bin.14 | d__Bacteria           | p__Bacteroidota    | c__Bacteroidia         | o__Flavobacteriales | f__Flavobacteriaceae  | g__Lutibacter      | s__Lutibacter sp030748365    |
| bin.15 | d__Bacteria           | p__Actinomycetota  | c__Acidimicrobiia      | o__Acidimicrobiales | f__Ilumatobacteraceae | g__Ilumatobacter_A | s__                          |
| bin.16 | d__Bacteria           | p__Planctomycetota | c__Planctomycetia      | o__Pirellulales     | f__UBA1268            | g__UBA1268         | s__UBA1268 sp009922585       |
| bin.17 | d__Bacteria           | p__Nitrospinota    | c__Nitrospinia         | o__Nitrospinales    | f__VA-1               | g__UBA8687         | s__UBA8687 sp009873655       |
| bin.18 | Unclassified Bacteria |                    |                        |                     |                       |                    |                              |
| bin.19 | d__Bacteria           | p__Bacteroidota    | c__Bacteroidia         | o__NS11-12g         | f__UBA9320            | g__                | s__                          |
| bin.2  | d__Bacteria           | p__Marinisomatota  | c__Marinisomatia       | o__Marinisomatales  | f__TCS55              | g__UBA2126         | s__                          |
| bin.20 | d__Bacteria           | p__Actinomycetota  | c__Actinomycetes       | o__S36-B12          | f__GCA-2699445        | g__GCA-2699445     | s__                          |
| bin.21 | d__Bacteria           | p__Marinisomatota  | c__Marinisomatia       | o__Marinisomatales  | f__TCS55              | g__TCS55           | s__TCS55 sp001577025         |
| bin.22 | d__Bacteria           | p__Pseudomonadota  | c__Alphaproteobacteria | o__Rhodobacterales  | f__Rhodobacteraceae   | g__JASMHC01        | s__                          |
| bin.23 | d__Bacteria           | p__Actinomycetota  | c__Actinomycetes       | o__S36-B12          | f__S36-B12            | g__S36-B12         | s__S36-B12 sp010029945       |
| bin.24 | d__Bacteria           | p__Pseudomonadota  | c__Gammaproteobacteria | o__Woeseiales       | f__Woeseiaceae        | g__SZUA-117        | s__                          |
| bin.25 | d__Bacteria           | p__Pseudomonadota  | c__Gammaproteobacteria | o__Chromatiales     | f__Sedimenticolaceae  | g__VMDJ01          | s__                          |
| bin.26 | d__Bacteria           | p__Actinomycetota  | c__Acidimicrobiia      | o__Acidimicrobiales | f__Ilumatobacteraceae | g__Ilumatobacter_A | s__                          |
| bin.27 | d__Bacteria           | p__Marinisomatota  | c__UBA8477             | o__UBA8477          | f__JABMPR01           | g__JABMPR01        | s__                          |
| bin.28 | d__Bacteria           | p__Pseudomonadota  | c__Gammaproteobacteria | o__Arenicellales    | f__UBA868             | g__UBA868          | s__UBA868 sp010025385        |
| bin.3  | d__Bacteria           | p__Chloroflexota   | c__Dehalococcoidia     | o__UBA1151          | f__UBA1328            | g__UBA1328         | s__UBA1328 sp002306815       |
| bin.4  | d__Bacteria           | p__Planctomycetota | c__Planctomycetia      | o__Pirellulales     | f__UBA1268            | g__QWPN01          | s__QWPN01 sp027592945        |
| bin.6  | d__Bacteria           | p__Patescibacteria | c__ABY1                | o__SG8-24           | f__GWF2-40-263        | g__JABMNZ01        | s__                          |
| bin.7  | d__Bacteria           | p__Pseudomonadota  | c__Gammaproteobacteria | o__UBA11654         | f__UBA11654           | g__UBA11654        | s__UBA11654 sp029979325      |
| bin.8  | d__Bacteria           | p__Actinomycetota  | c__Acidimicrobiia      | o__Acidimicrobiales | f__UBA8592            | g__UBA8592         | s__UBA8592 sp002380145       |
| bin.9  | d__Bacteria           | p__SAR324          | c__SAR324              | o__SAR324           | f__NAC60-12           | g__JCVI-SCAAA005   | s__JCVI-SCAAA005 sp913056375 |



## 9. RNA Mapping
In this step, RNA sequencing reads were aligned to the assembled DNA contigs using BWA (version 0.7.17). The goal was to identify which parts of the assembled genome are being transcribed by mapping the RNA reads back to it. By doing this, it will reveal which genes where expressed and to what extent, which is essential for analyzing gene expression in next step (see below). The result of this mapping step is a set of BAM-files, one for each genome bin, containing the aligned RNA reads. All bins from the binning step above was used for the analysis.

## 10. Expression Analysis
The final step of this project was to perform an activity analysis of the different bins to quantify gene expression levels between the two environmental locations. This was done with HTSeq which uses the aligned RNA reads (with BAM format) from the mapping step as well as the gene annotation files (GFF files) generated with Prokka. HTseq then counts the number of reads mapped to each specific gene, for every bin and the two different sites. In addition, the analysis also provided information such as "_not_aligned" (showing the number of reads that did not align to the genome at all) or "_too_low_aQual" (the number of reads that had too low quality alignment to be counted).

The output from this step will result in count tables in form of txt-files for each bin, showing the gene-ID and the count number. For illustration, a Python script was created with the aim to plot the 10 genes with highest count value for all bins, and for each sample. This resulted in the two different gene expression plots, see below:

![SRR4342137_top10_genes_by_bin](https://github.com/user-attachments/assets/bb76e36e-efd2-4e09-b073-873c5c3a339e)

Figure 4: Plot illustrating 10 genes with highest count value for all bins for location D1 (SRR4342137)

The bar plot above, see Figure 4, represents the top 10 genes with highest read counts across different bins for sample SRR4342137 in location D1. Each bar represents a specific gene found in a particular bin, and the height of the bar corresponds to the number of reads aligned to that gene. This figure helps highlight which genes are most actively transcribed in the D1 location sample and from which bin (a representation of microbial genomes) they come from.

![SRR4342139_top10_genes_by_bin](https://github.com/user-attachments/assets/0186407b-df22-46bd-8e51-8e11644339a2)


Figure 5: Plot illustrating 10 genes with highest count value for all bins for location D3 (SRR4342139)

Similar to Figure 4 above, the plot in Figure 5 shows the top 10 most expressed genes in the SRR4342139 sample from location D3. 

## 11. Results & Discussion
Note, some results might already have been discussed in the methods above.


### Genome Quality & Assembly
The quality control steps performed using CheckM (see Table 3 and 4 above) demonstrated that many bins from both samples, SRR4342129 (D1) and SRR4342133 (D3) had high completeness values (average 70-85 %), but with varying contamination values. Notably, several bins exhibited high completeness (>90%) and low contamination (<5%), indicating reliable genome reconstructions. However, some bins had higher contamination levels, which suggests that parts of the genome may come from different organisms. 


### Annotation
Annotation of genome bins with Prokka allowed detailed insight into the gene content (Tables 5 and 6), such as what kind of gene each bin had. Both samples had similar types of genes, including coding sequences (CDS), rRNA, and tRNA genes. However, bins from D3 had a slightly higher number of genes on average. This could mean that microbes in D3 are more flexible or do more things. In addition, the functions found in the genomes match the taxonomic classifications, thus giving an idea of what kinds of biological processes are occuring in each sample.


### Taxonomic Classification
Using GTDB-Tk the genomes were classified to see what organisms they belonged to. Bins from D1 mostly came from the groups Euryarchaeota and Proteobacteria, while D3 had more Thaumarchaeota and Bacteroidota (see Tables 7 and 8 above). This indicates that the microbial communities in D1 and D3 are different, probably because the environments they were taken from are also different.

Moreover, many of the bins were classified down to the genus or species level, which could facilitate the understanding of possible functions and roles in the environment.

### Gene Expression Analysis
The HTSeq count data revealed clear differences in the expression profiles across the bins for both samples (see Figure 4 and 5 above). By selecting the 10 top most expressed genes per bin (thus highest count), a summary plot was generated for each location D1 and D2 to visualize and compare gene expression between these two. For example, in location D1, many highly expressed genes were related to methane processing, which matches the presence of Euryarchaeota.

Moreover, the gene IDs in the top 10 most expressed genes differ between the two samples, indicating that different functional genes are being actively transcribed. Notably, D3 expressed higher expression counts across several bins, which might suggest a greater microbial activity at this site. For example, looking at "bin 11" in Figure 4 and 5 in the section "Expression Analysis" above, it could be seen that the read counts differ drastically. For the first gene from the left the read count is almost the same for location D1 and D3, however in location D1 the following genes almost have no read counts (see Figure 4) compared to location D3 which have far more (see Figure 5). Since different bins dominate for each sample, it likely means that the microbial populations at location D1 and D3 are not the same. This could be due to differences in environmental conditions, for instance nutrient availability, oxygen levels (oxic vs hypoxic) or contaminants. 

In addition, due to the varying gene expression patterns it could mean that microbes in D1 and D3 respectively are having different biological roles. For instance, D1 might have a larger amount of genes involved in energy production, while D3 might show more genes related to stress response or nitrogen cycling.

## 12. Conclusion
In this project, we studied the microbial communities from two different environments by assembling and analyzing their DNA and RNA. By doing this we were able to:
   * Reconstruct complete and high-quality microbial genomes.
   * Identify the types of organisms in each sample.
   * Understand the possible functions of these organisms.
   * See which genes are most active in each environment.

In addition, the key steps in the bioinformatics pipeline used in the study by Thrash et al. (2017) were successfully replicated. This included quality control, assembly, binning, annotation, taxonomic classification, and transcriptomic analysis. This hands-on experience provided valuable insights into how metagenomic and metatranscriptomic data can be processed and interpreted.

Clear differences were found between the two samples, both regarding which microbes were present and which functions were most active. For instance, the dominant bins and expressed genes varied between location D1 and D3, which might suggest that each environment supports distinct microbial communities and activities. This could potentially be due to differences in factors such as nutrient levels, oxygen availability, or other site-specific conditions. 

Overall, the project demonstrated how the analysis of DNA and RNA data can give a better insight of which microbes are present and what functions they have in their environment.


