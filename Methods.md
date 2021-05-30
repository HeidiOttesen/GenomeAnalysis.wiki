A strain of Enterococcus faecium clade-A was collected from a rectal swab of patient committed to a nephrology ward in the Netherlands in 2000, the bacteria was grown in two different environments - human serum and in a medium at 37°C.

Sequencing was done on the instrument illumina HiSeq 2500 to obtain DNA-, RNA- and Transposon-seq data, DNA was also sequenced on the RS II SMRT from Pacific Biosciences and the MinION 2D from Oxford NanoPore. [Click here - EBI](https://www.ebi.ac.uk/ena/browser/view/PRJEB19025) to see more details about the sequencing methods.


## Computational analysis methods
### 1.    Preprocessing
### 1.1    FastQC
Quality control of the raw sequencing data was done with FastQC version 0.11.9 on all DNA and RNA raw read files from illumina. 
First it shows a table with basic statistics which include total number of sequences in the file in question, the read length in basepairs and GC content in %. Then it shows a diagram of the Per base sequence quality, the distribution of quality scores across all bases depending on position in the read, see example below. The report also includes information about GC content, duplication levels, adapters etc. There are no signs of adapters.
![Illumina DNA Raw Read 1](https://github.com/HeidiOttesen/GenomeAnalysis/blob/263f4bbe2c3948eca30338577cb8436b48870364/Report/illumina_DNA_R1_per_base_quality.png) ![Illumina DNA Raw Read 2](https://github.com/HeidiOttesen/GenomeAnalysis/blob/263f4bbe2c3948eca30338577cb8436b48870364/Report/illumina_DNA_R2_per_base_quality.png)


### 1.2    Trimmomatic

Trimmomatic version 0.36 was used to remove low quality bases and reads. <br>
FastQC on the trimmed data did not show a great difference, the "raw" read files seem to have been trimmed before I received them so I will continue with assembly and transcriptomics using the original files received. <br>
``
module load bioinfo-tools
module load trimmomatic/0.36 
module load java/sun_jdk1.8.0_151


id="illumina"

read1=$1 #forward
read2=$2 #reverse

java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE -phred33 $read1 $read2 ${id}.trimmomatic_r1_P ${id}.trimmomatic_r1_U ${id}.trimmomatic_r2_P ${id}.trimmomatic_r2_U TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```


### 2.    Assembly
#### 2.1. Canu
Assembly of the PacBio DNA reads, all 6 files, was done with canu assembler version 2.0. Canu does a quality control, correction, trimming and de novo assembly. 
`module load bioinfo-tools
module load canu/2.0

id="E745"
output="/domus/h1/heidio/GenomeAnalysis/03_Assembly/1_PacBio/"

read1=$1
read2=$2
read3=$3
read4=$4
read5=$5
read6=$6

canu -p $id -d $output genomeSize=4.5m -pacbio $read1 $read2 $read3 $read4 $read5 $read6`

#### 2.2. Spades
Spades version 3.14.1 was also used as de novo assembler on the different DNA reads. First for only illumina seperately, then with combinations, illumina and NanoPore and lastly illumina with NanoPore and PacBio. 
`module load bioinfo-tools 
module load spades/3.14.1    #spades/3.14.1 latest version in April 2021

read1="/domus/h1/heidio/GenomeAnalysis/01_RawData/GenomicsData/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz"
read2="/domus/h1/heidio/GenomeAnalysis/01_RawData/GenomicsData/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz"
#read3="/domus/h1/heidio/GenomeAnalysis/01_RawData/GenomicsData/Nanopore/E745_all.fasta.gz" #Nanopore
read4="/domus/h1/heidio/GenomeAnalysis/01_RawData/GenomicsData/PacBio/m131023_233432_42174_c100519312550000001823081209281335_s1_X0.1.subreads.fastq.gz" #PacBio
read5="/domus/h1/heidio/GenomeAnalysis/01_RawData/GenomicsData/PacBio/m131023_233432_42174_c100519312550000001823081209281335_s1_X0.2.subreads.fastq.gz"
read6="/domus/h1/heidio/GenomeAnalysis/01_RawData/GenomicsData/PacBio/m131023_233432_42174_c100519312550000001823081209281335_s1_X0.3.subreads.fastq.gz"
read7="/domus/h1/heidio/GenomeAnalysis/01_RawData/GenomicsData/PacBio/m131024_200535_42174_c100563672550000001823084212221342_s1_p0.1.subreads.fastq.gz"
read8="/domus/h1/heidio/GenomeAnalysis/01_RawData/GenomicsData/PacBio/m131024_200535_42174_c100563672550000001823084212221342_s1_p0.2.subreads.fastq.gz"
read9="/domus/h1/heidio/GenomeAnalysis/01_RawData/GenomicsData/PacBio/m131024_200535_42174_c100563672550000001823084212221342_s1_p0.3.subreads.fastq.gz"

#id="EfaeciumE745"
outdir="/domus/h1/heidio/GenomeAnalysis/03_Assembly/5_illumina_PacBio/"

spades.py --careful -t 5 -k auto -o $outdir --pe1-1 $read1 --pe1-2 $read2 --pacbio -s1 $read4 -s2 $read5 -s3 $read6 -s4 $read7 -s5 $read8 -s6 $read9`

#### 2.3. Pilon
Pilon version 1.24 was used to check for errors and correct based on consensus. First I did BWA-mapping illumina and NanoPore reads onto the canu PacBio assembly and then combining with Pilon. 
`module load bioinfo-tools
module load samtools/1.10
module load bwa/0.7.17

ref="/domus/h1/heidio/GenomeAnalysis/03_Assembly/1_PacBio/E745.contigs.fasta" #eg pacbio contigs
read1="/domus/h1/heidio/GenomeAnalysis/03_Assembly/3_illumina_Nanopore/contigs.fasta"
#read1="/proj/g2021012/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz"
#read2="/proj/g2021012/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz"

id="BWA_illumina+Nanopore_contigs_on_PacBio"

bwa index $ref

bwa mem -t 5 $ref $read1 > ${id}.sam

samtools view -b ${id}.sam > ${id}.bam
samtools sort -o ${id}_sorted.bam ${id}.bam
samtools index ${id}_sorted.bam`
`module load bioinfo-tools
module load Pilon/1.24
module load java/sun_jdk1.8.0_151


ref="/domus/h1/heidio/GenomeAnalysis/03_Assembly/contig_links/PacBio.contigs.fasta"
mapped_reads="/domus/h1/heidio/GenomeAnalysis/03_Assembly/4_BWA/2_illumina_Nanopore_contigs_on_PacBio/BWA_illumina+Nanopore_contigs_on_PacBio_sorted.bam"
outdir="/domus/h1/heidio/GenomeAnalysis/03_Assembly/5_Pilon_combined/"
id="Pilon_illumina_Nanopore_PacBio"

java -jar $PILON_HOME/pilon.jar --genome $ref --frags $mapped_reads --outdir $outdir --output $id`

### 3. Assembly Evaluation
#### 3.1. Quast
Quast is a tool which calculates parameters to show the quality of one or more assemblies.
Quast version 4.5.4 was run on all assemblies, including reference assembly from article.
`odule load bioinfo-tools
module load quast/4.5.4 

out="/domus/h1/heidio/GenomeAnalysis/04_Assembly_evaluation/2_Quast/2021.04.15_All"
mkdir $out
#input=$1
indir="/domus/h1/heidio/GenomeAnalysis/03_Assembly/contig_links"

#quast.py -t 2 --scaffolds -o $out $input
quast.py -t 2 --scaffolds -o $out $indir/*.fasta`
![Quast Report](https://github.com/HeidiOttesen/GenomeAnalysis/blob/cb8bf7e0f5b0fc0049098dd31575922e3947f1c4/Report/quast_stats.jpg)
![Quast plot](https://github.com/HeidiOttesen/GenomeAnalysis/blob/cb8bf7e0f5b0fc0049098dd31575922e3947f1c4/Report/quast_plot.jpg)


### Annotation 
Annotation was done using PROKKA



### Homology and synteny
(blastn)



### Mapping 


Mapping was done using BWA




### Read counting (HTSeq)


### Differential Expression (deseq2)

