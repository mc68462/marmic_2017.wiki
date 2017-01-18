'''Teeling group - Molecular Ecology'''
-----------------
'''16S rRNA gene pipeline for generation of OTUs using Minimum Entropy Decomposition'''
---------------------------------
'''''Preprocessing Illumina paired-end amplicon data - Overlapping Illumina reads'''''
---------------------------------------------------------------------------
{{{
16S Illumina Tags

Region V4 - 292 bp

>515F
GTGCCAGCMGCCGCGGTAA
>806R
GGACTACHVGGGTWTCTAAT

Illumina adapter sequences

5' P-GATCGGAAGAGCTCGTATGCCGTCTTCTGCTTG
5' ACACTCTTTCCCTACACGACGCTCTTCCGATCT
}}}

**FastQC can be used to visualize the quality of the Illumina run. 

It can be run on the command line and also has a graphical interface (start X11)

https://github.com/csf-ngs/fastqc

Usage:
fastqc [-o output dir] [--(no)extract] [-f fastq|bam|sam] 
           [-c contaminant file] seqfile1 .. seqfileN

{{{
fastqc seqfile1 seqfile2 .. seqfileN -o output_dir
}}}

DESCRIPTION

    FastQC reads a set of sequence files and produces from each one a quality
    control report consisting of a number of different modules, each one of 
    which will help to identify a different potential type of problem in your
    data.

    html output from fastqc can be used to visualize a range of quality metrics

**Pre-processing: begin with demultiplexed reads with separate files for R1 and R2 per sample - the correct demultiplexing method will depend on the source company or institute doing the sequencing

**1) Merge overlapping pairs

For amplicons, it is often 2x250 bp chemistry from either Illumina MiSeq or HiSeq. With MiSeq data, reads from the entire run can be given to you raw because the output is lower and usually the entire MiSeq flow cell is devoted to your single project. With HiSeq, because the 16S rRNA amplicons were likely a small part of a single lane multiplexed with samples from different projects, reads are usually sent in their already demultiplexed form. Make sure you know how they were demultiplexed (ie how many mismatches in the barcode were allowed).

Use bbmerge.sh from the bbmap package (/bioinf/software/bbmap/bbmap-35.14/)

Consider use of presets: 'strict', 'verystrict', 'ultrastrict', 'maxstrict', 'loose', 'veryloose', 'ultraloose', 'maxloose', 'fast'. Balance between false positives (FP) and merging rate. 
Or use mismatches=0 (see bash script below for batch runs) - Teeling et al 2016 (eLife) and Chafee et al 2016 (ISME) 16S rRNA sequences were processed using this as the sole merging and quality filtering parameter. If using one of the presets above, consider whether you need to quality trim your reads. bbmerge.sh allows you to set this during the merging process.

sample.list contains a list of unique sample ids that correspond to fastq files without the 'R1.fastq' and 'R2.fastq' extensions

{{{
#!/bin/bash

for f in $(cat sample.list)
do
      /bioinf/software/bbmap/bbmap-35.14//bbmerge.sh in1=$f.R1.fastq in2=$f.R2.fastq out=$f.merged.fasta mismatches=0
done
}}}
	
**2) Remove primer regions from reads

This part of the read is artificial - it came from a primer and must be removed for proper analysis - furthermore, trimming the primer should also ensure that any barcode sequence before the primer region is removed - barcodes can be located either within the read sequence or it is located within the Illumina adapter sequence and is read as a separate indexing read during the Illumina run. Primer trimming also ensures that the reads all contain the same start site. This is critical for MED.

Using trimming program cutadapt, each version of the degenerate primer must be searched for (see below). Install cutadapt into your home directory. Another program that can be used is trimmomatic. 

16S primers:
>515F/1
GTGCCAGCMGCCGCGGTAA

>806R/2
GGACTACHVGGGTWTCTAAT

Used the 2 combinations of the forward and 18 combinations of the reverse to account for degeneracy. Forward and reverse primer trimming must be done separately.
This seemed to work well.

cutadapt command line (see bash script below for batch runs):

For the reverse primer (-a):
 -a ATTAGATACCCTTGTAGTCC -a ATTAGAAACCCTTGTAGTCC -a ATTAGATACCCGTGTAGTCC -a ATTAGAAACCCGTGTAGTCC -a ATTAGATACCCCTGTAGTCC -a ATTAGAAACCCCTGTAGTCC -a ATTAGATACCCTGGTAGTCC -a ATTAGAAACCCTGGTAGTCC -a ATTAGATACCCGGGTAGTCC -a ATTAGAAACCCGGGTAGTCC -a ATTAGATACCCCGGTAGTCC -a ATTAGAAACCCCGGTAGTCC -a ATTAGATACCCTAGTAGTCC -a ATTAGAAACCCTAGTAGTCC -a ATTAGATACCCGAGTAGTCC -a ATTAGAAACCCGAGTAGTCC -a ATTAGATACCCAAGTAGTCC -a ATTAGATACCCAAGTAGTCC -e 0.2 -M 310

For the forward primer (-g):
 -g GTGCCAGCAGCCGCGGTAA -g GTGCCAGCCGCCGCGGTAA -M 310 -e 0.2

-M = minimum length cutoff
-e = error rate

{{{
#!/bin/bash

# forward read trimming
for f in $(cat sample.list)
do
cutadapt -a ATTAGATACCCTTGTAGTCC -a ATTAGAAACCCTTGTAGTCC -a ATTAGATACCCGTGTAGTCC -a ATTAGAAACCCGTGTAGTCC -a ATTAGATACCCCTGTAGTCC -a ATTAGAAACCCCTGTAGTCC -a ATTAGATACCCTGGTAGTCC -a ATTAGAAACCCTGGTAGTCC -a ATTAGATACCCGGGTAGTCC -a ATTAGAAACCCGGGTAGTCC -a ATTAGATACCCCGGTAGTCC -a ATTAGAAACCCCGGTAGTCC -a ATTAGATACCCTAGTAGTCC -a ATTAGAAACCCTAGTAGTCC -a ATTAGATACCCGAGTAGTCC -a ATTAGAAACCCGAGTAGTCC -a ATTAGATACCCAAGTAGTCC -a ATTAGATACCCAAGTAGTCC -e 0.2 -M 310 $f.merged.fasta > $f.merged.cutadapt.F.fasta
done

# reverse read trimming
for f in $(cat sample.list)
do
cutadapt -g GTGCCAGCAGCCGCGGTAA -g GTGCCAGCCGCCGCGGTAA -M 310 -e 0.2 $f.merged.cutadapt.F.fasta > $f.merged.cutadapt.FR.fasta
done
}}}
--------------------------
**Minimum Entropy Decomposition:
-----------------------------

MED provides a great alternative to clustering and is the unsupervised expansion of oligotyping (http://onlinelibrary.wiley.com/doi/10.1111/2041-210X.12114/abstract). Oligotyping is highly supervised but is very useful if you are only interested in analyzing hidden diversity within a single taxonomic group (ie. family, genus or OTU level). For decomposition of higher levels, MED is more practical and less tedious although '''playing with oligotyping on a single genus will greatly enhance your understanding of the process and help you gauge which parameters work best for your dataset.''' Each of these methods are extremely well-documented and published. Documentation should be thoroughly explored.

As an alternative to clustering techniques that use pairwise comparisons, MED utilizes only those 16S positions that are highly informative based on the amount of Shannon entropy at each position (http://www.nature.com/ismej/journal/vaop/ncurrent/full/ismej2014195a.html). Aside from the speed of this analysis for extremely large datasets, this method is most beneficial because it eliminates baseline noise due to error and random SNPs and focuses only on those positions with meaningful polymorphisms that partition closely related species that are differentially abundant and that would otherwise end up in the same OTU cluster. This allows distinction between 16S fragments sometimes >99% similar. However, this analysis removes a lot of rare taxa and is thus less appropriate for questions regarding taxa that straddle the line of noise. Parameters should be adjusted depending on your question.

All submitted reads are pooled together for decomposition. In theory it is alignment-based but Illumina start positions are all the same and thus do not have to be passed through a traditional aligner. However if there are Illumina adapters or random barcode pads present this will interfere with the entropy analysis. I overcame this by using cutadapt to trim reads using the 16S primer sequences as an anchor and this worked very well (see above). (https://pypi.python.org/pypi/cutadapt/1.4.2)

Illumina error profiles contain mostly single basepair substitutions. Unlike indels and homopolymer issues with 454 and ION Torrent, any length variation in Illumina reads should be due to biology, not error. Because of the indel error profile of 454 and ION Torrent reads must be aligned against a reference. Oligotyping.org explains the additional steps required for decomposition of 454 reads.

https://github.com/meren/oligotyping - MED (decompose) is a part of the oligotyping package
{{{
usage: decompose [-h] [-m FLOAT] [-X] [-d INTEGER] [-A INTEGER] [-M INTEGER]
                 [-V INTEGER] [-t CHAR] [-o OUTPUT_DIRECTORY] [-p STR] [-g]
                 [-S] [-H] [-R] [-F] [-K] [-T] [-N INTEGER] [-E FILEPATH]
                 [--gen-html] [--skip-gen-figures] [--skip-check-input-file]
                 [--skip-gexf-files]
                 FILEPATH
}}}
All reads should be present in a single file with the sequence names changed (using sed) to contain samplename_*. Sequence names should be changed first in the demultiplexed fasta files and then concatenated for decomposition. Any character is permitted after the * but strings before the _ are used to parse samples and are used in the data output. 

{{{
#! /bin/bash

#This script changes fasta sequence names so that each tag starts with the sample name (date)
#followed by the sequence name so that samples can be pooled for oligotyping analyses which 
#requires this format and allows for separation of samples using the sequence def lines
#It then concatenates all separate files into one which will contain all 'X' classified
#sequences from all samples directly ready for entropy analysis
#Intermediate files are then deleted
#Change '>MISEQ' part depending on the format of your sequence headers

for file in *fasta  
do
    name=$(echo $file | awk -F '.' '{print$1}')
    sed -e "s/\(>MISEQ\)\(.*\)\(1:N:0\)\(.*\)/>${name}_MISEQ\2/" $file > $file.sed.fasta &   
done

cat *.sed.fasta > all_samples.fasta
}}}

Check format using:
{{{
o-get-sample-info-from-fasta FILE
}}}

Input is a fasta file of aligned sequences. Again, Illumina amplicons do not need to be aligned. If using 454 or ION Torrent reads, alignment against a reference is required to account for homopolymer errors. See oligotyping.org for details (http://oligotyping.org/2012/05/11/oligotyping-pipeline-explained/). Start sites for Illumina should all be the same but length is slightly variable. Pad the ends of the sequences with '-'
{{{
o-pad-with-gaps FILE
}}}
To run decomposition:
{{{
Example: decompose -M 100 -d1  samples.fasta-PADDED-WITH-GAPS 
}}}
**Flag -M do a lot to reduce high diversity noise from low abundant nodes (OTUs). Change depending on your data and question. -M 100 removes all nodes whose most abundant sequence is present less than 100 times - the result is a loss of very rare nodes and a dataset largely devoid of singletons and doubletons, which affects measures of alpha diversity. -d decomposes each 16S rRNA position one nucleotide at a time instead of the default of 4.  One at a time should improve resolution. It does lengthen runtime, but overall runtime is on the order of hours to a day depending on the size of the dataset and the parameters chosen. Look into other decompose flags.

Many network analyses and plots are generated - but often unsuccessfully, at least in my installation. The main files of importance:

NODE-REPRESENTATIVES.fasta - equivalent to OTU reps that can be classified in silva
MATRIX-COUNT.txt and MATRIX-PERCENT.txt contain the abundance matrix
NODES/ contains files that contain all of the fasta sequences of those that make up a single node

Representative nodes generated from MED can then be submitted to silva for classification. 
{{{
./bin/silva_submit --config=/megx/projects/COGITO/tag_sequences/silva/all_dates/silva-ngs.conf init import classify
}}}
Many representative nodes will obviously have the same silva classification. Replace node ids in matrix with nodeid_taxpath to keep the nodes/OTUs/oligotypes separated. Keeping the node id as part of the taxon name creates a unique identifier for each oligotype despite having the same taxonomy. 

------------
**Traditional OTU clustering and classification with silva-ngs ('''permission required from MGG for use of this command-line pipeline'''):
-----------
The in-house silva-ngs pipeline provides a method to cluster OTUs based on pairwise sequence alignments and global identity thresholds. Access to the command-line for both the above classification of MED nodes and the below full-service clustering, classification and visualization pipeline requires special access from MGG (eg Christian Quast).

Merged, high quality reads can then be submitted to silva for OTU clustering and classification.
 
The in-house silva-ngs pipeline was originally developed for 454 sequences and does not scale particularly well for large Illumina datasets. Run modules separately to ensure that each step is accomplished without errors. Sequences from samples are submitted in separate fasta files and are locally clustered on a per sample basis (default settings) such that each sample contains its own set of OTUs. 

You may also need to increase the memory allotment to cdhit so it can handle clustering many sequences together.

**To run silva::

**Make sure you know which VERSION is most current and stable
The most recent release as of this post is silva-119 and can be run with VERSION 1.2 
{{{
# ssh into mg-dispatcher
# create <basedir> (basedir needs to be a shared directory, e.g. on /megx..., NOT sunray-4:/scratch)

# copy silva-ngs.tmpl to your based directory

cp -v /usr/local/software/silva-ngs/<VERSION>/etc/silva-ngs/silva-ngs.tmpl <basedir>/silva-ngs.conf 

#always use official versions (e.g. 1.0 or 1.1) and NOT patch level versions (e.g. 1.1.1)

#modify silva-ngs.conf for your project - The below fields must be changed. The remainder can be changed as needed to over-ride defaults.

[generic]
project_name    -> name of the project of your choosing
release         -> set to 1 (if this is your first analysis of this dataset) 
basedir         -> absolute path of base directory for project
database        -> SQL database name, starting with $USER_slv_ (can be what you whatever you want to name it)
sequence_type   -> SSU 

To globally cluster all samples together add the following line to your config file:

[ngs]
clustering  = global

Global clustering may also require that the memory allotment to cdhit be increased. Make sure that it does not exceed node memory:

[cdhit]
maxmem = 40000

Because so much more memory is required for global clustering add the below to your config which ensures no one else in currently using the node:

[cluster]
sge_extra = '-l excl'

# copy reads to imports dir

cd <basedir>
mkdir imports
cp -v inputreads.fna <basedir>/imports/reads.fas

# run silva (~/.my.cnf must be present)

cd /usr/local/software/silva-ngs/<VERSION>/
	./bin/silva_submit --config=/megx/projects/COGITO/tag_sequences/silva/all_dates/silva-ngs.conf init import align quality dereplicate cluster classify otumap export

}}}	

**Tracking silva progress and errors
{{{
Use grep -iE  'error|warning'` log.files... to find errors in log files	
	
Run /usr/local/software/silva-ngs/VERSION/bin/silva_prj_mgr --config=/megx/projects/COGITO/tag_sequences/silva/all_dates/silva-ngs.conf status		
to check the status of your run. While classifying, reads are tagged as ‘No Relative’ in the status that have not been classified. When classification is done running, the No Relatives include only those who really have no relative within 93% similarity (default) in the database.	
}}}

**To generate taxonomic information
{{{
# build silva taxplot for visualization and abundance matrices

./bin/silva_taxplot --barcharts --fingerprint --krona --tax-matrix --config=<silva-ngs.conf> --raw-data --tax_depth=6

# build export and stats files for sequence cluster maps - these programs will generate the files needed to know which sequences make up each cluster/representative OTU because this information is collapsed in the abundance matrix
	
./slv_exp --config=... -exportdir=/dir
./slv_stats --config=... exportdir=/dir
}}}
    
Useful files to generate your own analyses and visualizations:

*---ssu---tax_matrix----Total---sim_93---tax_silva---td_6-relative.csv : abundance matrix with taxa merged by silva classification

*---ssu---otus.csv : contains sample name, cluster id, cluster acc #, sequences, avg seq. ident., similarity, sequence, classifications

NOTE: The headers in this file indicate 8 columns in the matrix but there are 2 separate columns for classifications, one for ncbi taxonomy and one for silva. Silva taxonomy is in the 9th column. The sequences column indicates how many sequences are in each cluster represented by cluster id. To extract which sequences names correspond to these clusters, use:

*---ssu---sequence_cluster_map---*.clstr - the first > and line with ‘*’ shows the sequence chosen as the cluster representative and the sequence names listed below show the sequences that are at least 98% similar to that representative sequence. This file is useful if you want to separately analyze all of the sequences that make up an OTU (ie. oligotyping). But remember that this OTU is only from a single sample if locally clustered and does not represent sequence abundance from all samples that might also be 98% similar to this representative.
{{{	
>MISEQ06:144:000000000-A4NJN:1:1101:10008:19329
97	297nt, >MISEQ06:144:000000000-A4NJN:1:1101:10008:19329... *
392	297nt, >MISEQ06:144:000000000-A4NJN:1:2101:16385:12230... at +/98%
472	297nt, >MISEQ06:144:000000000-A4NJN:1:2104:19083:8814... at +/98%	
}}}