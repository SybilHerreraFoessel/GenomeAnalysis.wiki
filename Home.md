## Project plan

### Student: Sybil Herrera Foessel

### Paper 1
Zhang, X., de Maat, V., Guzmán Prieto, A. M., Prajsnar, T. K., Bayjanov, J. R., de Been, M., Rogers, M., Bonten, M., Mesnage, S., Willems, R., & van Schaik, W. (2017). RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. BMC genomics, 18(1), 893. https://doi.org/10.1186/s12864-017-4299-9

Data:  Accession number PRJEB19025 at Sequence Read Archive (https://www.ncbi.nlm.nih.gov/sra/). Illumina and PacBio reads. 


### Aim of project
The objective of this study is to repeat some of the analyses that were made in the paper by Zhang et al., 20017. 

### Data
The analyses to perform are displayed below in Table 1 together with software, estimated time and input and output for each analysis. 

Three sequencing platforms were used in the study: Paired-end sequencing with Illumina with short 100 bp reads, long- read sequencing with PacBio and MinION system R7 flow cell chemistry. The last mentioned was used for gap closing of plasmids. The genome assembly of reads into contigs was performed using BWA. Annotation was performed using prokka where functionally and structurally important genes were identified. Sequence homology with reference genome was conducted to investigate synteny.     

Transcriptome analyses with RNA-seq was performed to compare the expression of genes and adaptation of the nonsocomial pathogen Enterococcus faecium in two different treatments (Rich medium BHI and Human serum). This differential expression analysis enabled the identification of genes required for growth in human serum. 


Table 1. Analysis to perform during the project. 

|Analysis	                |Software	    |Time	|Input	                    |Output|
|-------------------------------|-------------------|-----------|---------------------------|-------|
|DNA_Genome_assembly	        |Canu	            |4.5 h	|DNA_reads	            |Contigs|
|Assembly_evaluation1	        |Quast	            |15 min	|assembled_contigs	    |Results|
|Assembly_evaluation2	        |MUMmerplot	    |5 min	|assembled_contigs	    |Results|
|Annotation	                |Prokka	            |5 min	|assembled_contigs	    |structural_functional_genes|
|Synteny_Homology_search_	|BLASTn	            |time_short	|assembled_contigs&referenceGenome_NCBI	|Alignment|
|Synteny_Homology_search	|ACT_Artemis	    |Time	|Alignment	            |Visualization|
|Quality_control1	        |FASTQC	            |15 min	|illumina_reads_before	    |quality_results|
|Reads_Preprocessing	        |Trimmomatics	    |50 min	|illumina_rawreads	    |preprocessed_cleanreads|
|Quality_control2	        |FASTQC	            |15 min	|preprocessed_reads_after   |quality_results|
|RNA-seq_mapping_alignment	|BWA	            |15 min	|RNA reads&Reference_genome |mapping_results|
|Differential_expression1	|HTseq	            |2-7 h	|RNA_count	            |Count_results_gene identification|
|Differential_expressionVisualization	|Deseq2_R    |Time	|Count_results	            |Visualization|

### Data management
The directories for the different analyses should be named informatively and displayed in numbers a consecutive order. 
The data, analyses, and codes should be kept in different folders and separate from each other. The guideline in the student manual is useful for the named of directories: Genome analysis/
                              |-------analyses                    
                                      |-------01 Preprocessing        
                                            |-------                 
                                      |-------02 Genome assembly            
                                            
### Time frame
According to the student lab manual we have official check points for the different analyses: Before 19 april we should have finished the part on genome assembly and annotation. Before 28 of april we should be ready with all the transcriptomic analysis. 18 May is the date for the presentations and the submission of the project results should have been made 4 days before this date. The assembly analysis is one of the most time requiring steps as well as the HTseq for the transcriptomic analysis according to Table 1. This should be taken into consideration when planning our time for the project.      

### Questions
Differential expression: Is BWA used twice for paired-end reads (30 min?) and single reads (15 min?) s. 45 manual.

Differential expression HTseq-use paired-end reads, 2-7 h.

BCFtools, page 39 manual, this is to identify significant SNPs. Should this be included?

For RNA assebly, we will not use Trinity for RNA assembly? ´p.31 manual.

Tn-seq was used in the study to generate transposon mutant libraries. This will not be performed?

