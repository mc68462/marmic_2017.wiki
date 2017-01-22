### Assemble a single genome

First let's move to the day_3 genome working directory
```
cd ~/marmic2017/day_3/genome
ls
```
Reads:
```
reads_B1_80000x150bp.R1.fq.gz
reads_B1_80000x150bp.R2.fq.gz
```

These reads were generated from a completed genome using a bbtool script called randomreads.sh, which generates randomly generated reads with Illumina or PacBio error profiles that can be tweaked. It is common to create these test read dataset with different error profiles to evaluate assembly performance. Having a known reference/answer to the assembly problem allows for evaluations of precision and accuracy. 

Note that reads are gzipped:
```
gunzip reads_B1_80000x150bp.*
```
Examine fastq files with unix commands. Check the sequence headers. Which regular expression could we use to count the number of sequences in each file?

Assemble the reads using the SPAdes. First explore the help menu:
```
~/marmic2017/software/SPAdes-3.5.0-Linux/bin/spades.py -h
```

SPAdes is optimized for assembling genomes from different sources, namely regular shot-gun reads and from MDA amplified reads. Not the flexibility available for input from different sequencing platforms.

Run SPAdes:
```
~/marmic2017/software/SPAdes-3.5.0-Linux/bin/spades.py -1 reads_B1_80000x150bp.R1.fq -2 reads_B1_80000x150bp.R2.fq -t 3 -o spades_output
```

Examine the directory structure

```
ls spades_output
```
Examine contig fasta file with unix commands. Check the sequence headers. Which regular expression could we use to count the number of contigs in each file?

Collect some stats on the contig fasta file:
```
~/marmic2017/software/bbmap/stats.sh in=spades_output/contigs.fasta
```

When examining the directory structure, did you notice a fastg file? This can be used to visualize the connectivity in the assembly graph. Karen will now demo this for you.

***