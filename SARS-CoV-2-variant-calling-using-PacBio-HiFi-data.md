**Last Updated**: 04/15/2020

**Workflow Version**: v04-15-20 (the versioning is used here to help track changes in analysis recommendation overtime)

## PacBio Tool Prerequisites

* [ccs](https://github.com/PacificBiosciences/ccs)
* [lima](https://github.com/PacificBiosciences/barcoding)
* [juliet](https://github.com/PacificBiosciences/minorseq)

You can get these PacBio tools either through [SMRTLink](https://www.pacb.com/products-and-services/analytical-software/) or [pbbioconda](https://github.com/pacificbiosciences/pbbioconda)

## Other Prerequisites 

* CoSA - this repository. Follow the [install](https://github.com/Magdoll/CoSA/#install) directions.
* [samtools](http://www.htslib.org/)
* [bamtools](https://github.com/pezmaster31/bamtools)


***


![](https://github.com/Magdoll/CoSA/blob/master/data/workflow-04-15-2020.png)


***

## 1. Generate CCS data

```
ccs movie.subreads.bam ccs.bam
```

### 2. (if multiplexed) de-multiplex different patient samples

Depending on how you multiplexed the samples, please use [lima](https://github.com/PacificBiosciences/barcoding) to demultiplex accordingly. The next few steps assume you are working on the ccs reads of a single patient sample.

### 3. (optional) trim primers and downsample

We have found that trimming away primers and downsampling over-sequenced regions help with reducing false positive variant calls. 

First, run lima to identify and trim the primers. We have provided the [ARTIV v3 primers](https://github.com/Magdoll/CoSA/blob/master/data/arctic_ncov_v3.primers.renamed_for_lima.fasta) as an example.


```
lima -j 30 --split-bam-named \
     --different \
     --ccs \
     --min-score-lead -1 \
     ccs.bam arctic_ncov_v3.primers.renamed_for_lima.fasta output.bam
```

Informative output files from lima include `output.lima.summary` and `output.lima.counts`. It is the `output.lima.counts` file that the CoSA script [subsample_amplicons.py](https://github.com/Magdoll/CoSA/blob/master/cosa/pacbio/subsample_amplicons.py) uses to downsample certain amplicons.

```
subsample_amplicons.py output --subsample_size 1000 > cmd
```

This will generate a `cmd` file that has the commands for subsampling each amplicon bam file. For example:

```
samtools view -b -s 0.24 output.nCoV_3F--nCoV_3R.bam | bamtools convert -format fastq > output.nCoV_3F--nCoV_3R.subsampled.fastq
samtools view -b -s 0.10 output.nCoV_5F--nCoV_5R.bam | bamtools convert -format fastq > output.nCoV_5F--nCoV_5R.subsampled.fastq
```

Execute the cmd file, then concatenate the outputs into a single FASTQ file.

```
bash cmd
cat output*subsampled.fastq > subsampled.ccs.Q20.fastq
```






