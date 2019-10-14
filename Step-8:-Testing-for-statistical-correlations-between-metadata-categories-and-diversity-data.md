### Qiime2 2017.8
#### Alpha diversity - Discrete (categorical) metadata category
We can test for statistical associations between discrete (categorical) metadata categories and alpha diversity data. Qiime2 outputs Shannon Diversity, Faith Phylogenetic Diversity (a measure of community richness), observed OTUs, and evenness metrics, and we can test each one of them here.

These commands perform an overall (all groups) and pairwise Kruskal-Wallis test between metadata categories and the specified alpha diversity metric. 

```
qiime diversity alpha-group-significance --i-alpha-diversity $DIR/core-metrics-results/shannon_vector.qza  --m-metadata-file $DIR/metadata.tsv --o-visualization $DIR/core-metrics-results/shannon-group-significance.qzv
qiime diversity alpha-group-significance --i-alpha-diversity $DIR/core-metrics-results/observed_otus_vector.qza --m-metadata-file $DIR/metadata.tsv --o-visualization $DIR/core-metrics-results/observedotus-group-significance.qzv
qiime diversity alpha-group-significance --i-alpha-diversity $DIR/core-metrics-results/evenness_vector.qza --m-metadata-file $DIR/metadata.tsv --o-visualization $DIR/core-metrics-results/evenness-group-significance.qzv
qiime diversity alpha-group-significance --i-alpha-diversity $DIR/core-metrics-results/evenness_vector.qza --m-metadata-file $DIR/metadata.tsv --o-visualization $DIR/core-metrics-results/evenness-group-significance.qzv
```
Again, the output files can be exported using the **export** function or visualized in [Qiime2View](https://view.qiime2.org/). Example visualization [here](https://view.qiime2.org/visualization/?type=html&src=https%3A%2F%2Fdocs.qiime2.org%2F2019.7%2Fdata%2Ftutorials%2Fmoving-pictures%2Fcore-metrics-results%2Ffaith-pd-group-significance.qzv).

#### Alpha diversity - Continuous (numerical) metadata category

The **qiime diversity alpha-correlation** command can be used: 
https://docs.qiime2.org/2019.7/plugins/available/diversity/alpha-correlation/

Not sure if it works on Qiime2 2017.8

#### Beta diversity - Discrete (categorical) data **Not working on cluster. Troubleshooting with CIRCE.**

We can also test for associations between discrete (categorical) data and specific a beta diversity metric using the **qiime diversity beta-group-significance** command. For each command, you will have to specify a single category in your metadata file (**--m-metadata-category**) and a specific beta diversity metric (**--i-distance-matrix) to compare. The **--p-pairwise** option tells the command to also perform pairwise comparisons between samples.

```
qiime diversity beta-group-significance --i-distance-matrix $DIR/core-metrics-results/weighted_unifrac_distance_matrix.qza --m-metadata-file $DIR/metadata.tsv --m-metadata-category gender --o-visualization $DIR/core-metrics-results/weighted-unifrac-body-site-significance.qzv --p-pairwise
```
Again, the output files can be exported using the **export** function or visualized in [Qiime2View](https://view.qiime2.org/). Example visualization [here](https://view.qiime2.org/visualization/?type=html&src=https%3A%2F%2Fdocs.qiime2.org%2F2019.7%2Fdata%2Ftutorials%2Fmoving-pictures%2Fcore-metrics-results%2Ffaith-pd-group-significance.qzv).

#### Beta diversity - Continuous (numerical) metadata
For these tests, you can use the **qiime diversity beta-correlation** and **qiime diversity bioenv** commands:
* https://docs.qiime2.org/2019.7/plugins/available/diversity/beta-correlation/
* https://docs.qiime2.org/2017.8/plugins/available/diversity/bioenv/ (Qiime 2017.8)
* https://docs.qiime2.org/2019.7/plugins/available/diversity/bioenv/ (Qiime 2019.7 with more comprehensive documentation)

