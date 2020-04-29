Last Updated: 04/29/2020

## Calculating coverage 

Use [bedtools](https://bedtools.readthedocs.io/en/latest/content/tools/genomecov.html) to calculate coverage.

```
bedtools genomecov [-d] -ibam mapped.bam > mapped.bam.cov
```

I use `-d` to generate per-base coverage using 1-based coordinates.



## Calculating effective coverage and missing bases

```
calculate_coverage_and_missing_bases.py [cov] [-a amplicon_bed]
```

Use the CoSA script to calculate the effective coverage given an amplicon BED file. A list of the expected amplicon BED files can be found in [data/](https://github.com/Magdoll/CoSA/tree/master/data).

