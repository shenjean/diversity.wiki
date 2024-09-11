## Build a phylogenetic tree using fasttree and mafft alignment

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

