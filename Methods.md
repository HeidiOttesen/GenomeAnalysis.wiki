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



### 2.    Assembly
#### 2.1. Canu
Assembly of the PacBio DNA reads, all 6 files, was done with canu assembler version 2.0, using one flag `genomeSize=4.5m`. Canu does a quality control, correction, trimming and de novo assembly. 
#### 2.2. Spades
Spades version 3.14.1 was also used as de novo assembler on the different DNA reads. First for only illumina seperately, then with combinations, illumina and NanoPore and lastly illumina with NanoPore and PacBio. 
Options used: `-t 5 -k auto`
#### 2.3. Pilon
Pilon version 1.24 was used to check for errors by combining/mapping illumina and NanoPore reads onto the canu PacBio assembly. 



### 3. Assembly Evaluation
#### 3.1. Quast
Quast is a tool which calculates parameters to show the quality of one or more assemblies.
Quast version 4.5.4 was run on all assemblies with the flags `-t 2 --scaffolds`.
![Quast Report](https://github.com/HeidiOttesen/GenomeAnalysis/blob/602a533d25c8b61983bdcff761236f5dfb7494cf/Report/quast.jpg)


### Annotation 
Annotation was done using PROKKA



### Homology and synteny
(blastn)



### Mapping 


Mapping was done using BWA




### Read counting (HTSeq)


### Differential Expression (deseq2)
#### Questions:


