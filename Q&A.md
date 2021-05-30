### Questions:
Quality Check:
###### How many reads have been discarded after trimming?<br>
For illumina DNA reads 103 reads were removed out of 1666667 reads for both forward and reverse. 
###### How can this affect your future analyses and results?<br>
Since such a small amount of the total number of reads were removed, it probably won't have a great negative impact, like missing coverage of certain areas. Hopefully it will have a positive affect on the assembly and computing, with fewer mismatches and false unitigs. 
###### How is the quality of your data after trimming?<br>
I still have some low quality bases at the end of the reads, there wasn't a great impact of the trimming.
###### What do the LEADING, TRAILING and SLIDINGWINDOW options do?<br>
LEADING removes bases with low quality from the 5' end, TRAILING from the 3' end. SLIDINGWINDOW looks at a window of a given number of bases at the time and based on the average quality score it decides whether to remove or keep.

Assembly:
###### What information can you get from the plots and reports given by the assembler (if you get any)? What intermediate steps generate informative output about the assembly?<br>
With canu it gives some output statistics between the contig overlapping steps, such as length of contigs, how many etc.. 
###### How many contigs do you expect? How many do you obtain?<br>
I expect at least 7 (1 circular genome and 6 plasmids) I have 10 contigs >1000bp. 
###### What is the difference between a ‘contig’ and a ‘unitig’?<br>
A contig is a continued sequence combining reads with overlaps. A unitig is a unique contig with no repeat conflicts or contradictory overlaps.
###### What is the difference between a ‘contig’ and a ‘scaffold’?<br>
Scaffolds are longer sequences including contigs and gaps are allowed between contigs, due to further information about the sequence structure and orientation, eg from paired-end reads.
###### What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?<br>
Kmer is a way of sub-dividing reads to a given number of bases, this makes it easier to align and overlap, this makes mismatches easier to handle. What size Kmer to choose depends on coverage (more depth can use longer Kmer), error rate, complexity. Shorter Kmer is less sensitive to high error rates but are not good at handling repeats.
###### Some assemblers can include a read-correction step before doing the assembly. What is this step doing?<br>
With error correction it does a quick multiple alignment of shorter reads on the longer reads and makes corrections based on the consensus. 
###### How different do different assemblers perform for the same data?<br>
Every assembler has its strengths so it all depends on what type of data you have and what the genome actually looks like. Genome size, structure (number of chromosomes/plasmids), coverage, error rate etc. Some demand much more computer power or time. Also some assemblers use different techniques, like overlap graph (canu) vs de Bruijn graph (spades).
###### Can you see any other letter appart from AGTC in your assembly? If so, what are those?<br>
No (except for the contig headers ">(xxxxx_xxxx)")

Assembly evaluation:
###### What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)<br>
N50 is like a cut off parameter, when all the contigs are sorted by length, N50 represents the length where all the contigs longer than N50 make upp 50% of the assembled genome. N90 is the length of the shortest contig involved in making up 90% of the genome etc, like a minimum threshold. It tells you whether you have an assembly made up of many short contigs or a few long ones, how fragmented the assembly is. If we have a reference genome an important parameter is of course the total size of the assembly, are we missing large parts, and especially are we missing essential genome markers. So a combination of these assembly scores, especially N50 and total genome size compared to expected size. 
###### How does your assembly compare with the reference assembly? What can have caused the differences?
It looks quite similar, my assembly has 10 contigs and is a little shorter 3.163Mb, reference has 7 contigs and is 3.168Mb long.
It could be due to assembly tool difference, they used celera and I used canu (based on celera but slightly different). Also I believe they used more sequencing data than I had access to. My circular chromosome is longer than theirs though.
###### Why do you think your assembly is better/worse than the public one?
Again there isn't a huge difference, but I seem to be missing some data in the plasmids.
###### (When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes.)
###### (Is this expected?)
###### (Does that mean your assembly is bad? Why?)

Annotation:
###### What types of features are detected by the software? Which ones are more reliable a priori?
With PROKKA I found predicted coding sequences and the different RNA coding sequences (tRNA, rRNA, tmRNA)
###### How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
Feature: |My assembly: |In the article: 
---------|------------|------------
CDS: |3126 |3,046
rRNA: |18 |18
tRNA: |70 |71

###### Why is it more difficult to do the functional annotation in eukaryotic genomes?
###### How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?
###### How can you evaluate the quality of the obtained functional annotation?
###### How comparable are the results obtained from two different structural annotation softwares?
