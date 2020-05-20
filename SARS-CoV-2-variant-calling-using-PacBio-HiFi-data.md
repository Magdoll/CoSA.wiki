**Last Updated**: 05/16/2020

**Workflow Version**: v05-01-20 (this versioning is to help <a href="#change">track changes</a> in the analysis recommendation overtime)

## PacBio Tool Prerequisites

* [ccs](https://github.com/PacificBiosciences/ccs)
* [lima](https://github.com/PacificBiosciences/barcoding)
* [pbmm2](https://github.com/pacificbiosciences/pbmm2)
* [juliet](https://github.com/PacificBiosciences/minorseq)

These PacBio tools can be obtained either through [SMRTLink](https://www.pacb.com/products-and-services/analytical-software/) or [pbbioconda](https://github.com/pacificbiosciences/pbbioconda)

## Other Prerequisites 

* CoSA - this repository. Follow the [install](https://github.com/Magdoll/CoSA/#install) directions.
* [samtools](http://www.htslib.org/)
* [bamtools](https://github.com/pezmaster31/bamtools)
* [PyVCF](https://github.com/jamescasbon/PyVCF), optional, only if you need to convert json to vcf
* [Racon](https://github.com/lbcb-sci/racon), optional, if you want to use it to generate consensus sequence


***

(1) <a href="#ccs">Generate CCS data</a><br/>
(2) <a href="#demux">(if multiplexed) de-multiplex different patient samples</a><br/>
(3) <a href="#trim">Trim primers and downsample</a><br/>
(4) <a href="#cov">Generating per amplicon coverage BED file</a><br/>
(5a) <a href="#map">Mapping and variant calling using juliet</a><br/>
(5b) <a href="#lofreq">Variant calling using lofreq</a><br/>
(6) <a href="#consensus">Generating consensus sequence</a>

***


![](https://github.com/Magdoll/CoSA/blob/master/data/workflow-04-22-2020.png)


***

<a name="ccs"/>

## 1. Generate CCS data

```
ccs movie.subreads.bam ccs.bam
```

<a name="demux"/>

### 2. (if multiplexed) de-multiplex different patient samples

Depending on how the samples were multiplexed, use [lima](https://github.com/PacificBiosciences/barcoding) to demultiplex accordingly. The next few steps assume you are working on the CCS reads of a single patient sample.

If you are using the M13 barcodes, for example, the [fasta sequences](https://github.com/Magdoll/CoSA/blob/master/data/Sequel_96_M13_Asymmetric.fasta) may look like this:

```
>bc1001_M13F
CACATATCAGAGTGCGGTAAAACGACGGCCAGT
>bc1002_M13F
ACACACAGACTGTGAGGTAAAACGACGGCCAGT
...
>bc1066_M13R
TATATGCTCTGTGTGACAGGAAACAGCTATGAC
>bc1067_M13R
CTCTATATATCTCGTCCAGGAAACAGCTATGAC
```

After running lima to demultiplex the barcodes, you may end up with *multiple F/R barcode pairs relating to a single patient*. To make these demux ccs bam files into separate directories by patient, make a tab-delimited, sample metadata file `sample_barcodes.metadata.txt` like this:

```
BarcodeName Sample
bc1001_M13F--bc1066_M13R patient1
bc1002_M13F--bc1067_M13R patient1
bc1003_M13F--bc1068_M13R patient2
bc1004_M13F--bc1069_M13R patient2
```

Then run the script:

```
combine_demux_by_patient.py \
    sample.demux \
    sample_barcodes.metadata.txt \
    [--fofn_only]
```

use `--fofn_only` will generate just a `ccs.fofn` text file showing the location of the ccs bam files, instead of actually creating a new, merged ccs bam file per patient.

After running this script you should get two directories:

```
patient1
└── ccs.bam (or ccs.fofn)
patient2
└── ccs.bam (or ccs.fofn)
```


<a name="trim"/>

### 3. Trim primers and downsample

Trimming away primers and downsampling over-sequenced regions help with reducing false positive variant calls. 

First, run lima to identify and trim the primers. The [ARTIV v3 primers](https://github.com/Magdoll/CoSA/blob/master/data/arctic_ncov_v3.primers.renamed_for_lima.fasta) are provided as an example.


```
lima -j 30 --split-bam-named \
     --different [or --neighbors, see note below]\
     --ccs \
     --min-score-lead -1 \
     --peek-guess \
     --window-size-multi 1.1 \
     ccs.bam arctic_ncov_v3.primers.renamed_for_lima.fasta output.bam
```

*NOTE* using `--window-size-multi 1.1` instead of the default which is `--window-size-multi 3` shows dramatic improvement in discerning similar amplicon primers. 

#### Option 1. Use --neighbors to indicate distinct F/R primer pairs that are not re-used

Place the F/R primers adjacent in the primer fasta file and call lima with `--neighbors`. In this way, only valid amplicons (ex: 3F--3R) will be output. We've noticed non-valid amplicons (ex: 3F--10R) tend to be artifacts. To use `--neighbors`, your primer fasta must list F/R in adjacent manner like below:

```
>SARS2_A1F_31
ACCAACCAACTTTCGATCTCTTGT
>SARS2_A1R_2569
GCTTCAACAGCTTCACTAGTAGGT
>SARS2_A2F_4295
ACAGTGCTTAAAAAGTGTAAAAGTGCC
>SARS2_A2R_6847
ACAGTATTCTTTGCTATAGTAGTCGGC
...
```

#### Option 2. Use --different if some primer sequences are re-used

If you are using, say, ARTIC primers that have 1-to-many primer pairings, run lima with `--different`. Later, when you run `subsample_ampclions.py`, you can provide a whitelist of valid primer pairs using `--valid_pairs_file`.

#### Subsampling by amplicon

Informative output files from lima include `output.lima.summary` and `output.lima.counts`. It is the `output.lima.counts` file that the CoSA script [subsample_amplicons.py](https://github.com/Magdoll/CoSA/blob/master/cosa/pacbio/subsample_amplicons.py) uses to downsample certain amplicons.

```
subsample_amplicons.py \
   output \
   [--valid_pairs_file valid_pairs.txt] \
   --subsample_size 1000 > cmd
```

If you had run lima with `--different` and want to indicate which primer pairs are valid, use the `--valid_pairs_file` option and provide a tab-delimited like this [valid_pairs.txt file](https://github.com/Magdoll/CoSA/blob/master/data/artic.example_valid_pairs.txt).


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

<a name="cov"/>

### 4. Generating per amplicon coverage BED file

You will likely want to see a coverage BED file that is before the subsampling. To do this, use the `output.lima.counts` output file after running lima with a BEDPE file that gives the pairings of primers for each expected amplicon.

```
generate_cov_bed_from_lima_counts.py \
     output.lima.counts \
     artic.expected_amplicon.bedpe \
     --bedpe > output.lima.counts.bedgraph
```

To generate a BEDGRAPH file that you can load into IGV to show the per-amplicon coverage. See [here for an example for amplicon BEDPE](https://github.com/Magdoll/CoSA/blob/master/data/artic.example_amplicon.bedpe)


<a name="map"/>

### 5a. Mapping and variant calling

We use [pbmm2](https://github.com/pacificbiosciences/pbmm2) which is a [minimap2](https://github.com/lh3/minimap2) wrapper to align to the reference genome. Then use [juliet](https://github.com/PacificBiosciences/minorseq) to call the minor variants.

The reference genome and the configuration .json file are in the [CoSA/data](https://github.com/Magdoll/CoSA/tree/master/data) directory. Note that in order to visualize the results on the [UCSC genome browser](https://genome.ucsc.edu/cgi-bin/hgTracks?db=wuhCor1), the genome name has to be "NC_045512v2".

```
pbmm2 align --sort --preset HiFi \
      NC_045512.2.fasta subsampled.ccs.Q20.fastq subsampled.mapped.bam 

juliet -c sarscov2.json \
     subsampled.mapped.bam \
     subsampled.minperc10.juliet.html \
     subsampled.minperc10.juliet.json \
     --min-perc 10
```

We currently recommend using `--min-perc 10` to only look at minor variant frequencies above 10%. We welcome feedback on trying different frequency cutoffs. 

To convert the juliet json into VCF, use the CoSA script below (this requires [PyVCF](https://github.com/jamescasbon/PyVCF)):

```
juliet_json_to_vcf.py \
      subsampled.minperc10.juliet.json \
      sarscov2.json \
      subsampled.minperc10.juliet.vcf
```


<a name="lofreq"/>

### 5b. Variant calling using lofreq

Alternatively, you can use [lofreq](https://csb5.github.io/lofreq/commands/) to call the variants.

```
lofreq call-parallel \
    --pp-threads 30 \
    --no-default-filter \
    --max-depth 1000 \
    --ref NC_045512.2.fasta \
    --out subsampled.lofreq.vcf \
    subsampled.mapped.bam

lofreq filter \
    -i subsampled.lofreq.vcf \
    -o subsampled.lofreq.minperc10.vcf \
    --af-min 0.1
```

<a name="consensus"/>

### 6. Generating consensus sequence 

There are multiple ways to generate consensus sequence.

#### Option 1. Use Racon

You can use [Racon](https://github.com/lbcb-sci/racon) to generate consensus sequence.

```
samtools view -h subsampled.mapped.bam > subsampled.mapped.sam

racon subsampled.ccs.Q20.fastq \
      subsampled.mapped.sam \
      NC_045512.2.fasta \
      --no-trimming --no-trimming \
      -q 20 -e 0.01 \
      -t 30 > \
      subsampled.minperc10.juliet.racon_consensus.fasta
```

#### Option 2. Use bcftools

```
bgzip subsampled.minperc10.juliet.vcf

bcftools index subsampled.minperc10.juliet.vcf.gz

cat  NC_045512.2.fasta | bcftools consensus \
      subsampled.minperc10.juliet.vcf.gz > \
      subsampled.minperc10.juliet.vcf_consensus.fasta
```


#### Option 3. Use ConsensusFixer

Using [ConsensusFixer](https://github.com/cbg-ethz/ConsensusFixer) you can determine the minimum coverage to call a consensus, otherwise it will be replaced with dash (`-`) first which we can then convert to `N`s.

```
java -jar ConsensusFixer.jar \
    -i subsampled.mapped.bam -r NC_045512.2.fasta \
     -mcc 20 -dash

sed -i 's/-/N/g' consensus.fasta
```

where `-mcc` determines the minimum coverage required to a consensus base. The output filename is `consensus.fasta`


<a name="change"/>

## Workflow Changelog

<details>
    <summary>Click here to see workflow changes by version</summary>
   
*04-22-2020*: using `-w 1.1 --peek-guess` dramatically improves primer differentiations. validated on Artic v3 and Eden primer sets.

*04-30-2020*: modified lima to using `--neighbors` for valid F/R primer pairs only.

*05-01-2020*: added section on consensus calling.

</details>
