### 16S rRNA primer and Illumina adapter sequences
***
16S rRNA Region V4 - 292 bp

    >515F
    GTGCCAGCMGCCGCGGTAA
    >806R
    GGACTACHVGGGTWTCTAAT

Illumina adapter sequences

    5' P-GATCGGAAGAGCTCGTATGCCGTCTTCTGCTTG
    5' ACACTCTTTCCCTACACGACGCTCTTCCGATCT
***
Pre-processing: begin with demultiplexed reads with separate files for R1 and R2 per sample
***
###FastQC can be used to visualize the quality of the Illumina run

It can be run on the command line and also has a graphical interface (start X11)

<https://github.com/csf-ngs/fastqc>

First change to the MED working directory. Start in your home directory (/home/yourname)

    cd marmic2017/MED

Examine the help menu:

    ../software/fastqc -h

Run fastQC on raw Illumina files using regular expression to capture all R1 and R2 files

    ../software/fastqc fastq_files/*.fastq

Examine the output. Open the html file in a web browser. What happens towards the end of reads 1 and 2?
***
###Merge overlapping read pairs

Illumina paired-end reads generated for 16S rRNA amplicons are overlapping and need to be merged to obtain a longer sequence or to use as a quality control of sequences that have 100% overlap. 

How can we use sequences with 100% sequenced overlap to control for quality?

Examine the help menu:

    ./software/bbmap/bbmap-35.14/bbmerge.sh -h

Run bbmerge.sh as part of a for loop to run merge on each pair of read 1 and read 2

    for f in 20160401 20160408 20160418 20160427
    do
        /bioinf/software/bbmap/bbmap-35.14/bbmerge.sh in1=fastq_files/$f.R1.fastq in2=fastq_files/$f.R2.fastq out=fastq_files/$f.merged.fastq mismatches=0
    done

bbmerge.sh is quite 'smart'. It takes the extension you provide in your command line and outputs that file. Many merge programs provide merged fasta files but the generation of fastq files allow you to examine the quality of merged reads (fastQC).

###Collect some stats about read length statistics

    ./software/bbmap/bbmap-35.14/stats.sh fastq_files/*merged.fastq

Note that the stats print to screen. How would we save this to a file?

Re-run fastqc on merged reads

    ../software/fastqc rafastq/*merged.fastq

Examine quality of merged reads. Consider trying different settings for bbmerge.sh and check to see the effect on the quality of merged reads.


###Convert fastq to fasta

    for f in 20160401 20160408 20160418 20160427
    do
        ./software/bbmap/bbmap-35.14/reformat.sh in=fastq_files/$f.merged.fastq out=fastq_files/$f.merged.fasta
    done
***
###Remove primer sequence from merged reads

This part of the read is artificial - it came from a primer and should be removed for proper analysis. Furthermore, trimming the primer should also ensure that any adapter sequence before the primer region is removed. Primer trimming also ensures that the reads all contain the same start site. This is critical for MED entropy analysis.

Using trimming program cutadapt, each version of the degenerate primer must be searched for (see below).

    16S primers:
    >515F/1
    GTGCCAGCMGCCGCGGTAA
    >806R/2
    GGACTACHVGGGTWTCTAAT

Used the 2 combinations of the forward and 18 combinations of the reverse to account for degeneracy. Forward and reverse primer trimming must be done separately.

-a reverse primer
-g forward primer
-M = minimum length cutoff
-e = error rate

First trim the forward read

    for f in 20160401 20160408 20160418 20160427
    do
        cutadapt -g GTGCCAGCAGCCGCGGTAA -g GTGCCAGCCGCCGCGGTAA -M 310 -e 0.2 fastq_files/$f.merged.fasta > fastq_files/$f.merged.cutadapt.F.fasta
    done

Then trim the reverse read from the forward-trimmed read

    for f in 20160401 20160408 20160418 20160427
    do
        cutadapt -a ATTAGATACCCTTGTAGTCC -a ATTAGAAACCCTTGTAGTCC -a ATTAGATACCCGTGTAGTCC -a ATTAGAAACCCGTGTAGTCC -a ATTAGATACCCCTGTAGTCC -a ATTAGAAACCCCTGTAGTCC -a ATTAGATACCCTGGTAGTCC -a ATTAGAAACCCTGGTAGTCC -a ATTAGATACCCGGGTAGTCC -a ATTAGAAACCCGGGTAGTCC -a ATTAGATACCCCGGTAGTCC -a ATTAGAAACCCCGGTAGTCC -a ATTAGATACCCTAGTAGTCC -a ATTAGAAACCCTAGTAGTCC -a ATTAGATACCCGAGTAGTCC -a ATTAGAAACCCGAGTAGTCC -a ATTAGATACCCAAGTAGTCC -a ATTAGATACCCAAGTAGTCC -e 0.2 -M 310 fastq_files/$f.merged.cutadapt.F.fasta > fastq_files/$f.merged.cutadapt.FR.fasta
    done
***

###Minimum Entropy Decomposition:

####Re-formatting files for input
All submitted reads are pooled together for decomposition. In theory it is alignment-based but Illumina start positions are all the same and thus do not have to be passed through a traditional aligner. However if there are Illumina adapters or random barcode pads present this will interfere with the entropy analysis.We trimmed primer and adapter, so alles gut. 

MED is a part of the oligotyping github repository (https://github.com/meren/oligotyping)

We cannot run this on the sun-rays. It requires a more up-to-date OS.

All reads should be present in a single file with the sequence names changed (using sed - see unix commands are helpful!) to contain: samplename_* 

Sequence names should be changed first in the merged fasta files and then concatenated for decomposition. Any character is permitted after the * but strings before the _ are used to parse samples and are used in the data output. 

This script changes fasta sequence names so that each tag starts with the sample name (date) followed by the sequence name so that samples can be pooled for oligotyping analyses which requires this format and allows for separation of samples using the sequence def lines. It then concatenates all separate files into one which will contain all sequences from all samples directly ready for entropy analysis. Intermediate files are then deleted.

    for f in 20160401 20160408 20160418 20160427
    do
        name=$(echo fastq_files/$f | awk -F '.' '{print$1}')
        sed -e "s/\(>MISEQ\)\(.*\)\(1:N:0\)\(.*\)/>${name}_MISEQ\2/" fastq_files/$f > fastq_files/$f.sed.fasta &   
    done

    cat fastq_files/$f*.sed.fasta > fastq_files/$f.merged.all.samples.fasta

Check to see if our sed command did what we thought. 

    head fastq_files/$f.merged.all.samples.fasta

Look at the help menu of sed to see how we would could run sed without having to write to a file.

####Run MED (in theory - watch the demo)
If you could run MED next, you would first check to make sure our sequence names are properly formatted and the correct number of samples are detected in our concatenated file.

    o-get-sample-info-from-fasta fastq_files/$f.merged.all.samples.fasta

Input is a fasta file of aligned sequences. Again, Illumina amplicons do not need to be aligned. But the ends need to be padded with gaps for MED to be happy.

    o-pad-with-gaps fastq_files/$f.merged.all.samples.fasta

And to run decomposition:
    
    decompose -M 100 -d1  fastq_files/$f.merged.all.samples.fasta-PADDED-WITH-GAPS 

**Flag -M do a lot to reduce high diversity noise from low abundant nodes (OTUs). Change depending on your data and question. -M 100 removes all nodes whose most abundant sequence is present less than 100 times - the result is a loss of very rare nodes and a dataset largely devoid of singletons and doubletons, which affects measures of alpha diversity. -d decomposes each 16S rRNA position one nucleotide at a time instead of the default of 4.

###Examine pre-computed MED output directory

    cd 

NODE-REPRESENTATIVES.fasta - equivalent to OTU reps that can be classified in silva
MATRIX-COUNT.txt and MATRIX-PERCENT.txt contain the abundance matrix
NODES/ contains files that contain all of the fasta sequences of those that make up a single node

Explore the output.

###SilvaNGS classification

Use unix commands to grep, copy and paste abundant sequences in the four samples and classify using the SilvaNGS web interface (https://www.arb-silva.de/aligner/).