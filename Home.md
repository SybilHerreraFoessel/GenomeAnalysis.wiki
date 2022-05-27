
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

Fig 1. A)  B)

Fig 2. MUMmerplot (dotplot) from MUMmer showing alignment between the genome assembly and reference genome.  

To think about: - What do measures like N50, N90, etc. mean? These are metrics for assessing the contiguity or completeness of an assembly defined by the length of the shortest contig for which equal and longer length contigs cover 50% of the assembly in N50, or 90% in N90 etc.  
How can they help you evaluate the quality of your assembly? It is telling us about the distribution of contig length. 
Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...) – In general it is good to look at all these parameters to make yourself a picture of how the quality of the assembly is.   
How does your assembly compare with the reference assembly? The reads were mapped to 98% of the reference genome which is not bad. 
What can have caused the differences? - Why do you think your assembly is better/worse than the public one? The public one should be better because more information is being used for the assembly (PacBio, Illumina, nanopore etc) and more corrections have been made and more analyses.  
(- When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes. - Is this expected? - Does that mean your assembly is bad? Why?)

## Annotation
In order to predict the genetic elements encoded in the de novo assembled genome, both structural and functional annotation was performed using the software pipeline Prokka. This pipeline has been developed for prokaryotic genomes. The contigs.fasta files generated from the assembly were used as input file. In the batch script also additional information was added, such as species and strain. The output files generated with Prokka were the following: fasta files of translated coding genes (.faa), fasta files of all genomic features (.ffn), contigs.fasta sequence file for submission (.fsa), feature table for submission (.tbl), gene bank file with sequences and annotations (.gbk), v3 file containing sequences and annotations (gff), log output file of Prokka processing (.log), and the annotation summary statistics (.txt). The gff files will be used for the mapping of RNA reads (further below). 
From the annotation 3118 CDS, 3207 genes, 18 rRNA, 70 tRNA, and 1 tmRNA were identified (Table 4). The first lines of the .gbk file generated from the annotation with feature information is displayed in Table 5. The annotation can be visualized by opening the .gff in Artemis. To run artemis in interactive mode write art. 
 
Table 4. Summary statistics (.txt) from the annotation with Prokka. 

|            |                 |     |
|------------|-----------------|-----|
|organism: |Enterococcus faecium E745|
|contigs: |9|
|bases: |3135573|
|CDS: |3118|
|gene: |3207|
|rRNA: |18|
|tRNA: |70|
|tmRNA: |1|

Table 5. First lines of the gene bank (.gbk). file generated from the annotation with Prokka.  
LOCUS       tig00000001          2763567 bp    DNA     linear       19-APR-2022
DEFINITION  Enterococcus faecium strain E745.
ACCESSION
VERSION
KEYWORDS    .
SOURCE      Enterococcus faecium
  ORGANISM  Enterococcus faecium
            Unclassified.
COMMENT     Annotated using prokka 1.14.6 from
            https://github.com/tseemann/prokka.
FEATURES             Location/Qualifiers
     source          1..2763567
                     /organism="Enterococcus faecium"
                     /mol_type="genomic DNA"
                     /strain="E745"
     gene            complement(493..795)
                     /locus_tag="EFEADKAH_00001"
     CDS             complement(493..795)
                     /locus_tag="EFEADKAH_00001"
                     /inference="ab initio prediction:Prodigal:002006"
                     /codon_start=1
                     /transl_table=11
                     /product="hypothetical protein"
                     /translation="MLMEGKTQLWFKFDPSNRFVKDFYKVWDSEVFFLAIEDSLLINL
                     YYSNKNYFKIPATKTRMKKDVYFLFDIVTDVPDARSDHRRYDYLKYTFVDPERYKD"
     gene            complement(1018..1383)
                     /gene="ssrA"
                     /locus_tag="EFEADKAH_00002"
     tmRNA           complement(1018..1383)
                     /gene="ssrA"
                     /locus_tag="EFEADKAH_00002"
                     /product="transfer-messenger RNA, SsrA"
                     /inference="COORDINATES:profile:Aragorn:001002"


Fig. Visualization in Artemis.

To think about: - What types of features are detected by the software? See above in table 5. Which ones are more reliable a priori? In general rRNA, tRNA, tmRNA are easier to predict. 
- How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? In the article by Zhang et al., 2017 the total number of predicted coding sequences (CDS) identified were 3095, which is not much different from the 3118 obtained from the annotation in this study using the same software. 
How do they differ? - Why is it more difficult to do the functional annotation in eukaryotic genomes? - How many genes are annotated as ‘hypothetical protein’? The .faa file is the protein fasta file with all the translated CDS.   Use command: grep -o -i hypothetical efaecium.faa | wc -l in linux. Then I obtain 1372. 

Why is that so? How would you tackle that problem? Alternative splicing in eukaryotes, introns and high number of repetitive elements makes it more difficult.  
- How can you evaluate the quality of the obtained functional annotation? - How comparable are the results obtained from two different structural annotation software?

## Syntheny homology search
A sequence homology search was made using BLASTn between the contigs.fasta file generated from the assembly and the reference genome downloaded from NCBI to compare the sequence alignments. The BLASTn commands was run directly (no batchscript) by connecting to a computation node (salloc) in snowy with 2n threads. The output format (outfmt 7) was selected to have the results in a tabular form (Fig 3). The visualization of the alignment was made using ACT (Artemis Comparison Tools) by starting an interactive session in a working node. Three files were opened in the ACT for the alignment (the contigs.fasta file from our assembly, the reference genome fasta file and the output file from the BLASTn).     
To think about: - How relevant is the output format that you choose? - How do the resulting hits vary when you change the minimum e-value? - How is the alignment score calculated? - How important is the number of threads when you blast against a database, or against a particular sequence?

Fig 3. Screen-shot of output file generated from the BLASTn homology search.

The alignment of the contigs with respect to the reference genome seemed acceptable (fig 4.). There seem to have been a flip between two big sections but no inversions or deletions were apparent.  

Fig 4. Visualization of alignment with BLASTn using ACT.

## RNA_seq mapping alignment 
The software BWA (Burrows-Wheeler Aligner) was used for mapping/align the illumina RNA reads to the contigs file. This software is used for mapping low-divergent sequences against a reference genome. The algorithm BWA-MEM was used in the analysis which is faster and more accurate compared to the other two available algorithms by the software. The reference genome (Enterococcus faecium strain E745) was downloaded from the NCBI page. The illumina reads were analyzed as paired-end reads. Each treatment (BHI vs heat-inactivated human Serum) had 6 files in total, three replicates with forward and reverse reads respectively. The SAM files that were generated were piped and also sorted in the same batch script to BAM files using SAMtools (see below in next section for details).  The percentage (%) mapped reads for BH1 to BH3 (treatment 1 with 3 replicates) were 98.59, 98.65 and 98.64, whereas the percentage (%) mapped reads for Ser1 to 3 (treatment 2 with 3 replicates) were 98.25, 98,35 and 98.30 (Table 7).   
To view bamfile: samtools view outBH1.bam | head -n 3 (Table 6).

Table 6. Bam file. 
ERR1797972.11501476     163     tig00000001     263     60      29M1D71M        =       300     137     ATTAGTTTCAATGTTTACTGAGTAACTAATTATTTTGCAGGAGGACAATTTATTTACACAAAATTATTGACGCTCCCAATTAGTGACTTATTTTTGATTT     @@@DFFFFFHHHHDEBEGHHIJI<<<AFDHHIHJJIIIJEGHHJJJJJJIJIJJJIJIHGIJJJEHGIGHGIJIGHHHBEFFF@CE
CCEEEEDDC@BDDE     NM:i:1  MD:Z:29^T71     MC:Z:100M       AS:i:93 XS:i:80
ERR1797972.19785170     163     tig00000001     263     60      29M1D71M        =       308     145     ATTAGTTTCAATGTTTACTGAGTAACTAATTATTTTGCAGGAGGACAATTTATTTACACAAAATTATTGACGCTCCCAATTAGTGACTTATTTTTGATTT     @@@DDADEHDHHHHIIGIIIJJFHIIIGGIJIIGIJIIJIJIJGGHIGIIJJEHIIJJIHIJIIIJIGIIGHIJJHHHDFFFFEECEEEEEEE
EDDBDDE     NM:i:1  MD:Z:29^T71     MC:Z:100M       AS:i:93 XS:i:80


To obtain number of mapped reads: samtools flagstat -O tsv outSer1.bam (Table 7)

Table 7. Number of mapped reads for first bamfile (treatment BHI, rep 1). 
27538352 + 0 in total (QC-passed reads + QC-failed reads)
27513752 + 0 primary
0 + 0 secondary
24600 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
27149180 + 0 mapped (98.59% : N/A)
27124580 + 0 primary mapped (98.59% : N/A)
27513752 + 0 paired in sequencing
13756876 + 0 read1
13756876 + 0 read2
26620598 + 0 properly paired (96.75% : N/A)
27123446 + 0 with itself and mate mapped
1134 + 0 singletons (0.00% : N/A)
2420 + 0 with mate mapped to a different chr
1249 + 0 with mate mapped to a different chr (mapQ>=5)


To think about: - What percentage of your reads map back to your contigs? The percentage mapped reads were approximately 98%. But the numbers reported in samtools flagstat include multiple mapped reads, so these would really have to be excluded. 
Why do you think that is? Actually the percentage mapped reads is very high, but perhaps there could have been some problems for few reads during the assembly. 
- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects? - What percentage of reads map to genes? 
- How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping? - What do you interpret from your read coverage differences across the genome? - Do you see big differences between replicates?

## Read count and post mapping processes
After the previous step of mapping RNA reads to the assembled genome, HTseq (python package) was used for counting the reads that map on genomic features (genes) or on special contigs. This is an essential step for doing the expression analysis. In this analysis the bam files (a for-loop in the batch script) were used that were generated in mapping RNA reads, together with the gff files generated from the annotation with prokka. The gff file had to be modified first, the fasta sequences were deleted using the ctrlW(search “fasta”) and altT (deletes from cursor down to end). The bam files had to be indexed using SAMtools (see script file). SAMtools is useful tool for post-mapping manipulation (sorting, merging, indexing etc) of SAM (Sequence Alignment Map) files. Since SAM tools are extremely big it is useful to pipe the SAM files into BAM files instead. 
Post mapping processes. To think about: - What is the structure of a SAM file, and how does it relate to a BAM file? The SAM format have a header and alignment section with alignment information of sequences that are aligned to the reference genome. BAM files are the same as SAM files but in binary format file (reduces computation and storage space). 
What is the structure of vcf and bcf files? The VCF (variant call format) contains information about a position in the genome, with a header (meta-information) and data lines. BCF is the binary version of a VCF. BCF tools is used for generating VCF. Link for VCF information: https://angus.readthedocs.io/en/2017/variant-calling.html
- How many SNPs and INDELs do you get? - How is the quality of those variants? - What is the difference between the variant quality, the mapping quality and the fastq quality? - How are these variants distributed along the genome?
Read count. To think about: - What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed? - In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?

## Differential expression
DESeq2 (from package Bioconductor) was used in Rstudio for the differential expression analysis. The counts of reads were compared for the two treatments (BHI versus Serum). The output information from HTseq was therefore used. Visualization of the results was also made with Rstudio (Fig. 5-9).
A clear differentiation was obtained between the counts between treatments. Out of 3013 counts with nonzero read count, a total of 2382 had adjusted P-values that were less than 0.1. Of these 2382, 40% were up-regulated and 39% were down-regulated.     

Order by smallest P-value
resOrdered <- res[order(res$pvalue),]
summary(res)

out of 3013 with nonzero total read count
adjusted p-value < 0.1
LFC > 0 (up)       : 1200, 40%
LFC < 0 (down)     : 1182, 39%

res
log2 fold change (MLE): condition outSer vs outBH 
Wald test p-value: condition outSer vs outBH 
DataFrame with 3118 rows and 6 columns
|Count         |baseMean |log2FoldChange     	|lfcSE      	|stat      	|pvalue        |padj|
|--------------|----------|---------------------|---------------|---------------|--------------|-----|
|EFEADKAH_00001   |140.991      |0.2746309 	|0.1588095   |1.72931 |8.37535e-02 |1.05323e-01|
|EFEADKAH_00003  |1172.691     |-0.7586092 |0.0747841 |-10.14399 |3.52393e-24 |9.28924e-24|
|EFEADKAH_00004   |278.967     |-0.9811356 |0.1294769  |-7.57769 |3.51770e-14 |7.52223e-14|
|EFEADKAH_00005  |1211.355      |0.0766191 |0.0755172   |1.01459 |3.10301e-01 |3.59038e-01|
|EFEADKAH_00006   |927.018      |0.4528247 |0.0809775   |5.59198 |2.24491e-08 |4.06241e-08|
|...               |   ...       |     ...  |     ...     |  ...   |      ...   |      ...|
|EFEADKAH_03203  |0.150920      |-0.770988   |4.08047 |-0.188946    |0.850135    |0.872728|
|EFEADKAH_03204  |0.000000         |    NA    |    NA       | NA         | NA       |   NA|
|EFEADKAH_03205  |1.197111       |0.584076   |1.70914  |0.341737    |0.732549    |0.770767|
|EFEADKAH_03206  |0.000000         |    NA    |    NA      |  NA      |    NA        |  NA|
|EFEADKAH_03207  |0.494303       |1.009457   |2.69120  |0.375095    |0.707589    |0.748321|

How many adjusted p-values were less than 0.1?
sum(res$padj < 0.1, na.rm=TRUE)
[1] 2382

Figure 5. MA plot, showing the log2-fold changes from the treatment over the mean of normalized counts. 

Figure 6. Plot of dispersion estimates.

Figure 7. PCA-plot.

Figure 8. Heatmap of the count matrix.

Figure 9. Gene plotted with smallest adjusted P-value. 

head(res[order(res$padj),], 10)

Top 10 genes with highest adjusted P-value
log2 fold change (MLE): condition outSer vs outBH 
Wald test p-value: condition outSer vs outBH 
DataFrame with 10 rows and 6 columns

|Count             |baseMean           |log2FoldChange |lfcSE   |stat    |pvalue   |padj|
|------------------|-------------------|---------------|--------|--------|---------|----|
|EFEADKAH_00096   |3911.28        |3.82953 |0.0673316   |56.8757         |0         |0|
|EFEADKAH_00119  |64736.09        |3.09969 |0.0538826   |57.5269         |0         |0|
|EFEADKAH_00124  |28477.97       |-2.77322 |0.0599671  |-46.2456         |0         |0|
|EFEADKAH_00144   |3455.09        |2.60946 |0.0671443   |38.8634         |0         |0|
|EFEADKAH_00145   |2676.73        |3.14019 |0.0737566   |42.5751         |0         |0|
|EFEADKAH_00186  |25707.36       |-2.10560 |0.0504222  |-41.7593         |0         |0|
|EFEADKAH_00189   |2905.74        |2.99470 |0.0729773   |41.0361         |0         |0|
|EFEADKAH_00192   |5481.00       |-5.40898 |0.0843941  |-64.0919         |0         |0|
|EFEADKAH_00193   |8885.92       |-6.02492 |0.1012892  |-59.4824         |0         |0|
|EFEADKAH_00194   |8204.40       |-5.49465 |0.0715219  |-76.8248         |0         |0|

To think about: - If your expression results differ from those in the published article, why could it be? - How do the different samples and replicates cluster together? - What effect and implications has the p-value selection in the expression results? - What is the q-value and how does it differ from the p-value? Q-value is the adjusted p-value taking into account the false discovery rate (FDR). Which one should you use to determine if the result is statistically significant? - Do you need a normalization step? What would you normalize against? Does DESeq do it? 
A normalization step is conducted by DESeq. Variance stabilizing transformation (VST) and regularized logarithm (rlog), both produce transformed data on the log2 scale which has been normalized with respect to library size or other normalization factors.
- What would you do to increase the statistical power of your expression analysis?  
(- In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data?)

# Conclusions
In general, the main objective of reproducing some of the analyses from the article by Zhang et al., (2017) was fulfilled. The quality of illumina reads was in general high. Only the reverse unpaired reads from the posttrimming process showed some problems in quality but these were few reads and was hopefully not affecting the analyses. The PacBio reads were used for the remaining analyses and showed high quality for a successful assembly of reads into 9 contigs. Zhang et al. (2017) used a combination of PacBio, illumina and nanopore to construct the contigs (15 in total and then reduced to 10 after excluding those with low coverage) so it is not totally comparable. However, the assembly showed good results in the quality evaluations. The alignment between contigs and the reference genome seemed acceptable, without major deletions or inversions. From the annotation 3118 CDS, 3207 genes, 18 rRNA, 70 tRNA, and 1 tmRNA were identified. In the article by Zhang et al (2917) the total number predicted CDS were 3096. A total of 98% of the illumina RNA reads could be mapped backed to the assembled genome. The differential expression analysis showed a clear differentiation between treatments. Out of 3013 counts with nonzero read count, a total of 2382 had adjusted P-values that were less than 0.1, of which 40% were upregulated and 39% were downregulated. A total of 2022 counts were significant with a P-value threshold of 0.001. More time would have been desirable for further conclusions of the expression analysis part, such as adding gene names, extracting important differentially expressed genes and answering all of the questions.     



