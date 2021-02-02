* Export count table to BIOM format

```
qiime tools export --input-path div1003/rarefied_table.qza --output-path div1003tax
```

* Convert BIOM format to TSV
```
biom convert -i div1200tax/feature-table.biom -o OTU.1200.tsv --to-tsv
```