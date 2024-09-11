## Filtering data

https://docs.qiime2.org/2024.5/tutorials/filtering/

### Identifier-based filtering
```sh
echo SampleID > samples-to-keep.tsv
echo L1S8 >> samples-to-keep.tsv
echo L1S105 >> samples-to-keep.tsv
qiime feature-table filter-samples \
  --i-table table.qza \
  --m-metadata-file samples-to-keep.tsv \
  --o-filtered-table id-filtered-table.qza
```
### Metadata-based filtering

```sh
qiime feature-table filter-samples \
  --i-table table.qza \
  --m-metadata-file sample-metadata.tsv \
  --p-where "[subject]='subject-1' AND [body-site]='gut'" \
  --o-filtered-table subject-1-gut-filtered-table.qza
```

## ANCOM

This [paper](https://www.nature.com/articles/s41467-022-28034-z) provides a comparison of different tools used for microbiome differential abundance. ANCOM is a conservative method. It requires pseudocounts derived from the imputation of ASV count data because ANCOM cannot tolerate frequencies of zero.

This example command collapses ASVs to the genus level
```sh
qiime taxa collapse --i-table table.qza --i-taxonomy taxonomy.qza --p-level 6 --o-collapsed-table genustable.qza
```

```sh
qiime composition add-pseudocount --i-table gut-table.qza --o-composition-table comp-gut-table.qza

qiime composition ancom \
  --i-table comp-gut-table.qza \
  --m-metadata-file sample-metadata.tsv \
  --m-metadata-column subject \
  --o-visualization ancom-subject.qzv
```

## Analyses with external non-QIIME2 software packages

### Converting counts to relative frequencies
This is useful for downstream applications like [MaAsLin2](https://huttenhower.sph.harvard.edu/maaslin)

```sh
qiime feature-table relative-frequency --i-table feature-table.qza --o-relative-frequency-table feature-relabund.qza
```

### Exporting count tables 

Export count table to BIOM format, then convert BIOM format to TSV

```
qiime tools export --input-path div1003/rarefied_table.qza --output-path div1003tax
biom convert -i div1003tax/feature-table.biom -o OTU.1003.tsv --to-tsv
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
