### Qiime2 2017.8
#### Alpha diversity
We can test for statistical associations between discrete (non-numerical) metadata categories and alpha diversity data. Qiime2 outputs Shannon Diversity, Faith Phylogenetic Diversity (a measure of community richness), observed OTUs, and evenness metrics, and we can test each one of them here:

```
qiime diversity alpha-group-significance --i-alpha-diversity $DIR/core-metrics-results/shannon_vector.qza  --m-metadata-file $DIR/metadata.tsv --o-visualization $DIR/core-metrics-results/shannon-group-significance.qzv
qiime diversity alpha-group-significance --i-alpha-diversity $DIR/core-metrics-results/observed_otus_vector.qza --m-metadata-file $DIR/metadata.tsv --o-visualization $DIR/core-metrics-results/observedotus-group-significance.qzv
qiime diversity alpha-group-significance --i-alpha-diversity $DIR/core-metrics-results/evenness_vector.qza --m-metadata-file $DIR/metadata.tsv --o-visualization $DIR/core-metrics-results/evenness-group-significance.qzv
qiime diversity alpha-group-significance --i-alpha-diversity $DIR/core-metrics-results/evenness_vector.qza --m-metadata-file $DIR/metadata.tsv --o-visualization $DIR/core-metrics-results/evenness-group-significance.qzv
```