
[Sybil Genome analysis presentation.pptx](https://github.com/SybilHerreraFoessel/GenomeAnalysis/files/8760188/Sybil.Genome.analysis.presentation.pptx)


[Summary Sybil Herrera results lab wiki.docx](https://github.com/SybilHerreraFoessel/GenomeAnalysis/files/8732004/Summary.Sybil.Herrera.results.lab.wiki.docx)
## Project plan

### Student: Sybil Herrera Foessel

### Paper 1
Zhang, X., de Maat, V., Guzmán Prieto, A. M., Prajsnar, T. K., Bayjanov, J. R., de Been, M., Rogers, M., Bonten, M., Mesnage, S., Willems, R., & van Schaik, W. (2017). RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. BMC genomics, 18(1), 893. https://doi.org/10.1186/s12864-017-4299-9

Data:  Accession number PRJEB19025 at Sequence Read Archive (https://www.ncbi.nlm.nih.gov/sra/). Illumina and PacBio reads. 
Data on uppmax: /prj/genomeanalysis2022. 


### Aim of project
The objective of this study is to repeat some of the analyses that were made in the paper by Zhang et al., 20017. Enterococcus faecium is a nonsocomial pathogen that may cause bloodstream infections in immunosupressive patients in hospitals. In the study by Zhang et al., 2017, the genome of a vancomycin-resistant strain E745 was sequenced and compared to other strains of the same species. Genome annotation identified important functional and structural genes. Transcriptome analyses was performed also to compare the expression of genes (and adaptation) in two different treatments (rich medium BHI and human serum). This differential expression analysis enabled the identification of genes required for growth in human serum. Tn-seq was also used in the study to generate transposon mutant libraries and several genes identified that contributed to growth in the human serum.


### Sequence data

Three sequencing platforms were used in the study: Paired-end sequencing with Illumina with short 100 bp reads, long- read sequencing with PacBio and Nanopore (MinION system R7 flow cell chemistry). Nanopore sequence data was used for gap closing of plasmids. The genome assembly of reads into contigs was performed using BWA. Annotation was performed using prokka where functionally and structurally important genes were identified. Sequence homology with reference genome was conducted to investigate synteny.     


The analyses to perform are displayed below in Table 1 together with software, estimated time and input and output for each analysis. 

Table 1. Analysis to perform during the project. 

|Analysis	                |Software	    |Time	|Input	                    |Output|
|-------------------------------|-------------------|-----------|---------------------------|-------|
|DNA_Genome_assembly	        |Canu	            |4.5 h	|DNA_reads_PacBio	            |Contigs|
|Assembly_evaluation1	        |Quast	            |15 min	|assembled_contigs	    |Results|
|Assembly_evaluation2	        |MUMmerplot	    |5 min	|assembled_contigs	    |Results|
|Annotation	                |Prokka	            |5 min	|assembled_contigs	    |structural_functional_genes|
|Synteny_Homology_search_	|BLASTn	            |time_short	|assembled_contigs&referenceGenome_NCBI	|Alignment|
|Synteny_Homology_search	|ACT_Artemis	    |Time	|Alignment	            |Visualization|
|Quality_control1	        |FASTQC	            |15 min	|illumina_reads_before	    |quality_results|
|Reads_Preprocessing	        |Trimmomatics	    |50 min	|illumina_rawreads	    |preprocessed_cleanreads|
|Quality_control2	        |FASTQC	            |15 min	|preprocessed_reads_after   |quality_results|
|RNA-seq_mapping_alignment	|BWA	            |30 min	|RNA_reads&My_assembled_genome |mapping_results|
|Differential_expression1	|HTseq	            |2-7 h	|RNA_mapping_results+Annotation gff_file	    |Count_results_gene identification|
|Differential_expressionVisualization	|Deseq2_R   |Time	|Count_results	            |Table_diff_expr|
|Differential_expressionVisualization	|R          |Time	|Table_diff_expr	    |Visualization|

The Illumina reads can either be analyzed as single reads or as paired end reads (two files available in uppmax).
In the PacBio folder of uppmax a total of six files (subreads) are available for analysis that will be used. 
 
### Data management
The directories for the different analyses should be named informatively and displayed in numbers a consecutive order to assist a proper data management. 
The data, analyses, and codes should be kept in different folders and separate from each other. The guideline in the student manual is useful for the naming of directories, for example: Genome analysis/analyses/01 Preprocessing, Genome analysis/analyses/01 Preprocessing/02 Genome assembly. Codes and information of the project are saved in a GitHub repository.             
                                            
### Time frame
According to the student lab manual we have official check points for the different analyses: Before 19 April we should have finished the part on genome assembly and annotation. Before 11 May we should be ready with all the transcriptomic analysis, but we should aim at having the synteny_homology search done by 27 april. 18 May is the date for the presentations and the submission of the project results should have been made 4 days before this date. The assembly analysis is one of the most time requiring steps as well as the HTseq for the transcriptomic analysis according to Table 1. This should be taken into consideration when planning our time for the project.      

# Summary report of genome analysis project

## Read me
This repository includes all the codes used for generating the analyses for this project within the Genome analysis course (year 2022), a wiki page with project plan and summarizing report and slides for the presentation. The most important output files from the analyses with different software have also been uploaded.  


Below follows a summary for all the analyses that were conducted during this project. Questions from the student manual for each section have been included. 

## Quality control and pre-processing of reads
The quality assessment of raw reads is an important step before any analysis. FASTQC checks the quality of short read length and displays the results in a way that one can easily have an overview of the quality. The raw reads from illumina sequence need also pre-processing as an initial step. Low quality base-calls and adapters are removed in this process. The software Trimmomatic both trims and crops the illumina read in FASTQ format (.fq.gz), as well as remove adapters. In this project the quality of reads was assessed with FASTQC both before and after trimming was made with Trimmomatic. In the Trimmomatic command the following was added: 
ILLUMINACLIP:TruSeq3-PE.fa:2:30:10:2:keepBothReads LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36. The order of these filters are important. 
Html files were generated by FASTQC with results that can be opened in the browser. Basic statistics were displayed, sequence quality per base and per tile, per sequence quality scores, per base quality and N content, per sequence GC content, sequence length distribution, sequence duplication levels, overrepresented sequences and adapter content. The forward and reverse sequences were analyzed separately in the initial quality check, and also as paired and unpaired in the post-trimming phase.

Table 1. Basic statistics for the quality check in the pre-trimming phase with FASTQC
|			|Forward/Reverse|
|-----------------------|---------------| 
|Measure			|Value|
|Total Sequences		|1666667|
|Sequences flagged as poor quality	|0|
|Sequence length		|90|
|%GC			|37  |

Table 2. Basic statistics for the quality check in the post-trimming phase with FASTQC 

|			      |Forward	     |   	|Reverse       |        |
|-----------------------------|--------------|----------|--------------|--------|
|			      |Paired	     |Unpaired 	|Paired	       |Unpaired|
|Measure		      |Value|        |          |              |        |
|Total Sequences	      |1594975	     |70587	|1594975       |433      |
|Sequences flagged as poor quality	|0	|0	|0	       |0        |
|Sequence length		|36-90	|36-90	|36-90	|36-90|
|%GC			      |37	|37	|37	|35|  

The Phred score is the mean sequence quality and used to indicate the measure of base quality in DNA sequencing. High consistency of a sequence base is indicated by greater values. A Phred score of 20 indicates the likelihood of finding 1 incorrect base call among 100 bases. In the pre-trimming quality check quality looked fine (Table 1). The forward sequence showed slightly better Phred scores in general compared to the reverse. In the post-trimming quality check, we had 4 files (paired and unpaired for forward and reverse, respectively) (Table 2). The sequence length distribution was skewed towards the right in the figure but seemed ok. In the reverse unpaired control check there were several problems. The per tile sequence quality was insufficient (red colour all over), the Phred scores were low, the sequence length distribution showed shorter sequences, the per base sequence content was uneven, the GC distribution over all sequences was uneven, and several sequences were overrepresented. The percentage GC content was 35 instead of 37 (Table 2). It seemed from our results that the quality of unpaired reverse sequences was not optimal, but the number of sequences were only 433 in total for that group and hopefully it will not affect the results too much (for all other analyses PacBio reads were used instead).      
To think about: - What is the structure of a FASTQ file? FASTQ format is a text-based format with both nucleotide sequence and its corresponding quality score, each of them coded with a single ASCII character. Four lines per sequence are used. First line starts with @ and then sequence identifier. 
- How is the quality of the data stored in the FASTQ files? See above.
How are paired reads identified? The member of a pair, /1 or /2 (paired-end or mate-pair reads only).
- How is the quality of your data? Read above. The pre-trimmed quality was fine. 
- What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses? Since the number of problematic reads are small and in the unpaired ones probably this would not affect subsequent analyses. But we are using PacBio reads in other analyses. 
To think about: - How many reads have been discarded after trimming? In the forward sequence 1105 were discarded, in the reverse there were 71259 discarded (seem a lot). 
- How can this affect your future analyses and results? - How is the quality of your data after trimming? See text above.
- What do the LEADING, TRAILING and SLIDINGWINDOW options do? ILLUMINACLIP removes adapters, leading, remove leading low quality or N bases (below quality 3), trailing,  removes trailing low quality or N bases (below quality 3), sliding window,  scan the read with a 4-base wide sliding window, cutting when the average quality per base drops below 15. Minlen, drop reads which are less than 36 bases long after these steps.   

## Genome assembly
For assembling the reads into contigs we used the software Canu. This software conducts whole genome shotgun assembling with long-reads such as those generated with Pac Bio. The raw reads from PacBio (*.fastq.gz) were used as input files. Information of the estimated genome size (3m) and the following commands: useGrid=false maxMemory=10g corThreads=2 were included for a successful run with the software. UseGrid restrict the analysis to the current machine, and memory and processors were limited with maxMemory and corThreads. Several files were generated including the contigs.fasta file that was used for the next steps of analyses. Also a report file (.report) was generated summarizing the results from the assembly. 

Table 2. Summary of data from the report (.report) file from the genome assembly with canu. 

|                            	|raw reads    | 		|raw reads    |      |     |
--------------------------------|-------------|-----------------|-------------|------|-----|
|     category                	|w/overlaps   |		        |w/o/overlaps |      |     | 
|                               |             |                 |             |      |     |   
|    Number of Reads            |77120        | 		|23716        |      |     |  
|    Number of Bases          	|424235527    |    		|44270436     |      |     | 
|    Coverage                   |141.412      |               	|14.757       |      |     | 
|    Median                     |4942         |            	|0            |      |     | 
|    Mean                       |5500         | 		|1866         |      |     |
|    N50                        |7019         | 		|5948         |      |     |
|    Minimum                    |1000         |    		|0            |      |     |
|    Maximum                    |21204        | 		|20592        |      |     |
|                               |             |                 |             |      |     |
|                               | corrected   |                 |             |rescued      |     |   
|                               |evidence     |  expected       |             |expected      |     |
| category                      |reads        | raw             |corrected    |raw     |corrected|
| Number of Reads               |77175        |12763            |12763        |384     |384|
| Number of Bases               |427037669    |126897757        |120006614    |1707957  |815403|
| Coverage                      |142.346      |42.299           |40.002       |0.569    |0.272 |
| Median                        |4972         |9362             |8835         |3650     |1840 |

To think about: - What information can you get from the plots and reports given by the assembler (if you get any)? A report (.report) file is generated that summarizes the results. Histogram of length range is obtained, the histogram of k-mers in the raw and corrected reads, a summary of corrected data, a summary of overlaps, and a summary of contig lengths. 
- What intermediate steps generate informative output about the assembly? Canu operates in three phases: correction, trimming and assembly, a bit similar to Trimmomatic before the step of assembly. Intermediate files are written in directories correction, trimming and unitigging. These can be useful in order to investigate how the reads were preprocessed before the aseembly.   
- How many contigs do you expect? How many do you obtain? 9 contigs were obtained. The author used both PacBio, Illumina and nanopore for making contigs, and obtained 10 after excluding contigs with low coverage.   
- What is the difference between a ‘contig’ and a ‘unitig’? Contigs consists of one of more unitigs. A unitig is a special kind of contig, a high confidence contig. 
 - What is the difference between a ‘contig’ and a ‘scaffold’? Scaffold are composed of contigs and gaps. 
- What are the k-mers? A substring of length contained with a biological sequence.  What k-mer(s) should you use?  K-mer frequency and spectrum variation has several applications, for the De Brujin graph for example, for sequence assembly, alignment. The choice of size have large implications. Smaller sizes and larger sizes have benefits and risks. 
What are the problems and benefits of choosing a small kmer? One problem is that information is lost when kmer become smaller, higher ambiguities in the reconstructions. But you increase the chance of overlapping if size is small for construting the De Brujin graph, it reduces the nr of edges and computational requirements.  
And a big k-mer? Increases edges and more computations power, number of vertices decreases which leads to fewer paths, can lead to disjoints in the reads and more smaller contigs, reduces the problems of small repeats regions. 
Some assemblers can include a read-correction step before doing the assembly. What is this step doing? It replaces the original noisy read sequence with a consensus sequence generated from overlapping reads.  
- How different do different assemblers perform for the same data? There are many publications where assemblers have been compared, and different are recommended for short reads vs long reads etc. There are also publications where assemblers have been compared using the same data and different ways of modelling assembler efficacy as to the best way of constructing a genome from sequencing reads. 

## Assembly evaluation 
Two different software, Quast (Quality Assessment Tool) and MUMmer (extra analysis), were used to assess the quality of the assembler. The contigs.fasta file generated from Canu was used as input file. The reference genome was downloaded from NCBI and compared to the assembled contigs file in both Quast and MUMmer. In Quast various metrics are computed (Table 3, fig 1A, 1B). Gene finding was added as an option in the commands for Quast where GeneMarkS is applied. In MUMmer a MUMmerplot was generated from the output of MUMmer which show the maximum unique matches (MUM) between the alignment of the two sequences (fig. 2).

Table 3. Summary results from the assembly evaluation with Quast. 

|Statistics without reference	|ass_canu01.contigs     |Reference genome|
|-------------------------------|-----------------------|----------------|
|contigs		|9		|2|
|contigs (>= 0 bp)	|9		|2|
|contigs (>= 1000 bp)	|9		|2|
|contigs (>= 5000 bp)	|9		|2|
|contigs (>= 10000 bp)	|9		|2|
|contigs (>= 25000 bp)	|4		|2|
|contigs (>= 50000 bp)	|2		|2|
|Largest contig		|2763567		|2796178|
|Total length		|3135573		|2919198|
|Total length (>= 0 bp)	|3135573		|2919198|
|Total length (>= 1000 bp)	|3135573		|2919198|
|Total length (>= 5000 bp)	|3135573		|2919198|
|Total length (>= 10000 bp)	|3135573		|2919198|
|Total length (>= 25000 bp)	|3048456		|2919198|
|Total length (>= 50000 bp)	|2979568		|2919198|
|N50		|2763567		|2796178|
|N75		|2763567		|2796178|
|L50		|1		|1|
|L75		|1		|1|
|GC (%)		|37.79		|37.88|

