A strain of Enterococcus faecium clade-A was collected from a rectal swab of patient committed to a nephrology ward in the Netherlands in 2000, the bacteria was grown in two different environments - human serum and in a medium at 37°C.

Sequencing was done on the instrument illumina HiSeq 2500 to obtain DNA-, RNA- and Transposon-seq data, DNA was also sequenced on the RS II SMRT from Pacific Biosciences and the MinION 2D from Oxford NanoPore. [Click here - EBI](https://www.ebi.ac.uk/ena/browser/view/PRJEB19025) to see more details about the sequencing methods.


## Computational analysis methods
### 1.    Preprocessing
### 1.1    FastQC
Quality control of the raw sequencing data was done with FastQC version 0.11.9 on all DNA and RNA raw read files from illumina. 
First it shows a table with basic statistics which include total number of sequences in the file in question, the read length in basepairs and GC content in %. Then it shows a diagram of the Per base sequence quality, the distribution of quality scores across all bases depending on position in the read, see example below. The report also includes information about GC content, duplication levels, adapters etc. There are no signs of adapters.
![Illumina DNA Raw Read 1](https://github.com/HeidiOttesen/GenomeAnalysis/blob/263f4bbe2c3948eca30338577cb8436b48870364/Report/illumina_DNA_R1_per_base_quality.png) ![Illumina DNA Raw Read 2](https://github.com/HeidiOttesen/GenomeAnalysis/blob/263f4bbe2c3948eca30338577cb8436b48870364/Report/illumina_DNA_R2_per_base_quality.png)


#### Questions: <br>
###### What is the structure of a FASTQ file?<br>
A FastQ file includes a series of individual reads/sequences, every read consists of four lines - the first line is a header which includes the sequence identifier and general information about the experiment run. the second line holds the sequence of bases in a specific read, the third line acts as a seperator with "+", the fourth line gives the quality score of each individual base. 
###### How is the quality of the data stored in the FASTQ files? How are paired reads identified?<br>
The phred score is stored by using ASCII characters (base 33 to 75) representing Q scores(0 to 42)
###### How is the quality of your data?<br>
See example pictures above. Most of the bases are luckily of high quality. The quality seems to dip slightly at the first few positions of each read, and then again at the end.
###### What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?<br>
The lower quality scores are mostly a technical bias, where it is harder for the base caller to distinguish the signals at beginning and end of the read.


### 1.2    Trimmomatic

Trimmomatic version 0.36 was used to remove low quality bases and reads. <br>
Options used: `PE -phred33 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36`<br>
FastQC on the trimmed data did not show a great difference, the "raw" read files seem to have been trimmed before I received them.

#### Questions:
###### How many reads have been discarded after trimming?<br>
For illumina DNA reads (forward and reverse) 103 reads were removed out of 1666667 reads. 
###### How can this affect your future analyses and results?<br>
Since such a small amount of the total number of reads were removed, it probably won't have a great negative impact, like missing coverage of certain areas. Hopefully it will have a positive affect on the assembly and computing, with fewer mismatches and false unitigs. 
###### How is the quality of your data after trimming?<br>
I still have some low quality bases at the end of the reads, there wasn't a great impact of the trimming.
###### What do the LEADING, TRAILING and SLIDINGWINDOW options do?<br>
LEADING removes bases with low quality from the 5' end, TRAILING from the 3' end. SLIDINGWINDOW looks at a window of a given number of bases at the time and based on the average quality score it decides whether to remove or keep.

### 2.    Assembly
#### 2.1. Canu
Assembly of the PacBio DNA reads, all 6 files, was done with canu assembler version 2.0, using one flag `genomeSize=4.5m`. Canu does a quality control, correction, trimming and de novo assembly. 
#### 2.2. Spades
Spades version 3.14.1 was also used as de novo assembler on the different DNA reads. First for only illumina seperately, then with combinations, illumina and NanoPore and lastly illumina with NanoPore and PacBio. 
Options used: `-t 5 -k auto`
#### 2.3. Pilon
Pilon version 1.24 was used to check for errors by combining/mapping illumina and NanoPore reads onto the canu PacBio assembly. 

Questions:
###### What information can you get from the plots and reports given by the assembler (if you get any)? What intermediate steps generate informative output about the assembly?<br>
I didn't get any of interest
###### How many contigs do you expect? How many do you obtain?<br>
I expect at least 7 (1 circular genome and 6 plasmids) I have 10 contigs >1000bp. 
###### What is the difference between a ‘contig’ and a ‘unitig’?<br>
A contig is a continued sequence combining reads with overlaps. A unitig is a unique contig with no repeat conflicts or contradictory overlaps.
###### What is the difference between a ‘contig’ and a ‘scaffold’?<br>
Scaffolds are longer sequences including contigs and gaps are allowed between contigs, due to further information about the sequence structure and orientation, eg from paired-end reads.
###### What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?<br>
Kmer is a way of sub-dividing reads to a given number of bases, this makes it easier to align and overlap, this makes mismatches easier to handle. What size Kmer to choose depends on coverage (more depth can use longer Kmer), error rate, complexity. Shorter Kmer is less sensitive to high error rates but are not good at handling repeats.
###### Some assemblers can include a read-correction step before doing the assembly. What is this step doing?<br>
With error correction it does a quick multiple alignment of shorter reads on the longer reads and makes corrections where it sees fit. 
###### How different do different assemblers perform for the same data?<br>
Every assembler has its strengths so it all depends on what type of data you have and what the genome actually looks like. Genome size, structure (number of chromosomes/plasmids), coverage, error rate etc. Some demand much more computer power or time.
###### Can you see any other letter appart from AGTC in your assembly? If so, what are those?<br>
No (except for the contig headers ">xxxxx_xxxx")

### 3. Assembly Evaluation
#### 3.1. Quast
Quast is a tool which calculates parameters to show the quality of one or more assemblies.
Quast version 4.5.4 was run on all assemblies with the flags `-t 2 --scaffolds`.
![Quast Report](https://github.com/HeidiOttesen/GenomeAnalysis/blob/602a533d25c8b61983bdcff761236f5dfb7494cf/Report/quast.jpg)

#### Questions:
###### What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)<br>
N50 is like a cut off parameter, when all the contigs are sorted by length, N50 represents the length where all the contigs longer than N50 make upp 50% of the assembled genome. N90 is the length of the shortest contig involved in making up 90% of the genome etc, like a minimum threshold. It tells you whether you have an assembly made up of many short contigs or a few long ones, how fragmented the assembly is. If we have a reference genome an important parameter is of course the total size of the assembly, are we missing large parts, and especially are we missing essential genome markers. So a combination of these assembly scores, especially N50 and total genome size compared to expected size. 

###### How does your assembly compare with the reference assembly? What can have caused the differences?
###### Why do you think your assembly is better/worse than the public one?
###### When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes.
###### Is this expected?
###### Does that mean your assembly is bad? Why?


### Annotation 
Annotation was done using PROKKA

#### Questions:
###### What types of features are detected by the software? Which ones are more reliable a priori?
###### How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
###### Why is it more difficult to do the functional annotation in eukaryotic genomes?
###### How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?
###### How can you evaluate the quality of the obtained functional annotation?
###### How comparable are the results obtained from two different structural annotation softwares?


### Homology and synteny
(blastn)
#### Questions:
###### How relevant is the output format that you choose?
###### How do the resulting hits vary when you change the minimum e-value?
###### How is the alignment score calculated?
###### How important is the number of threads when you blast against a database, or against a particular sequence?


### Mapping 
#### Questions:
###### What percentage of your reads map back to your contigs? Why do you think that is?
###### What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?
###### What percentage of reads map to genes?
###### How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?
###### What do you interpret from your read coverage differences across the genome?
###### Do you see big differences between replicates?

Mapping was done using BWA

###### What is the structure of a SAM file, and how does it relate to a BAM file?
###### What is the structure of vcf and bcf files?
###### How many SNPs and INDELs do you get?
###### How is the quality of those variants?
###### What is the difference between the variant quality, the mapping quality and the fastq quality?
###### How are these variantes distributed along the genome?


### Read counting (HTSeq)
#### Questions:
###### What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?
###### In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?

### Differential Expression (deseq2)
#### Questions:
###### If your expression results differ from those in the published article, why could it be?
###### How do the different samples and replicates cluster together?
###### What effect and implications has the p-value selection in the expression results?
###### What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?
###### Do you need a normalization step? What would you normalize against? Does DESeq do it?
###### What would you do to increase the statistical power of your expression analysis?
###### In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data?

