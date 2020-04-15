Last Updated: 04/15/2020

## Calculating coverage 

Use [bedtools](https://bedtools.readthedocs.io/en/latest/content/tools/genomecov.html) to calculate coverage.

```
bedtools genomecov [-d] -ibam mapped.bam 
```

I use `-d` to generate per-base coverage using 1-based coordinates.



