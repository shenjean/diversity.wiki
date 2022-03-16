This is useful for downstream applications like [MaAsLin2](https://huttenhower.sph.harvard.edu/maaslin)

```sh
qiime feature-table relative-frequency --i-table feature-table.qza --o-relative-frequency-table feature-relabund.qza
```

### MaAsLin2

>[MaAsLin2](https://huttenhower.sph.harvard.edu/maaslin) is comprehensive R package for efficiently determining multivariable association between phenotypes, environments, exposures, covariates and microbial meta’omic features. MaAsLin2 relies on general linear models to accommodate most modern epidemiological study designs, including cross-sectional and longitudinal, and offers a variety of data exploration, normalization, and transformation methods.

```r
library(Maaslin2)
library(WGCNA)

setwd("/Volumes/GoogleDrive/My Drive/xxx/")

# Import relative abundances
input_data=read.delim("maaslin-relabund.tsv",header=T,sep="\t",row.names=1)
input_meta=read.delim("maaslin-metadata.tsv",header=T,sep="\t",row.names=1)

# The goodSampleGenes function in library WGCNA checks count data for
# missing entries, entries with weights below a threshold, and zero-variance genes
# The function returns a list of samples and genes that pass criteria on maximum number of missing or low weight values. 
# If necessary, the filtering is iterated.
gsg = goodSamplesGenes(input_data, verbose = 3)

# Check if all genes and samples are good
gsg$allOK

# Filter out "bad" genes if necessary
input_filtered<- input_data[,gsg$goodGenes==TRUE]
gsg_filtered = goodSamplesGenes(input_filtered, verbose = 3)

# Run Maaslin
genus_fit=Maaslin2(input_filtered,input_meta,"maaslin_ASV_output",fixed_effects="Diagnosis")
```
