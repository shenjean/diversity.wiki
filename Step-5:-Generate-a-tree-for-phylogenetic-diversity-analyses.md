## Default approach - de novo tree

### qiime2-2017.8

QIIME supports several phylogenetic diversity metrics, including Faith’s Phylogenetic Diversity and weighted and unweighted UniFrac. These metrics require a rooted phylogenetic tree relating the features to one another. 
<br><br>
For that, we need to:
1. Perform a multiple sequence alignment of our representative sequences 
2. Mask the alignment to remove highly variable positions 
3. Generate a phylogenetic tree from the masked alignment 
4. Root the phylogenetic tree at the midpoint of the longest tip-to-tip distance in the unrooted tree:

```
qiime alignment mafft --i-sequences $DIR/repseqs.qza  --o-alignment $DIR/aligned.qza
qiime alignment mask --i-alignment $DIR/aligned.qza --o-masked-alignment $DIR/masked.qza
qiime phylogeny fasttree --i-alignment $DIR/masked.qza --o-tree $DIR/unrooted-tree.qza
qiime phylogeny midpoint-root --i-tree $DIR/unrooted-tree.qza --o-rooted-tree $DIR/rooted-tree.qza
```
### qiime2-2019.x and qiime2-2020.x

In later versions of QIIME2, the phylogenetic tree generation step is much more straightforward, as the four commands above are condensed into one:

```
qiime phylogeny align-to-tree-mafft-fasttree --i-sequences peo.repseqs.qza --o-alignment peo.aligned.qza \
--o-masked-alignment peo.masked.qza --o-tree peo.unrooted-tree.qza --o-rooted-tree peo.rooted-tree.qza
```

## Phylogenetic placement with SEPP
- Examples: https://library.qiime2.org/plugins/q2-fragment-insertion/16/
- Paper: https://doi.org/10.1128/mSystems.00021-18

Default is to use the **GreenGenes** reference
```
qiime fragment-insertion sepp --p-threads 20 \
  --i-representative-sequences rep-seqs-dada2.qza \
  --o-tree insertion-tree.qza \
  --o-placements insertion-placements.qza
```
```
qiime fragment-insertion filter-features \
  --i-table table.qza \
  --i-tree insertion-tree.qza \
  --o-filtered-table filtered_table.qza \
  --o-removed-table removed_table.qza
```

