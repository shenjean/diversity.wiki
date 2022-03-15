>Before you proceed, please read through and make sure you understand the [key limitations of genome inference from 16S rRNA gene sequence data](https://github.com/picrust/picrust2/wiki/Key-Limitations)

We will be using the [q2-picrust](https://library.qiime2.org/plugins/q2-picrust2/13/) plugin.

Example command
```
qiime picrust2 full-pipeline --i-table bristol-table.qza --i-seq ../fastq/repseqs.qza --output-dir bristol-picrust2 --p-threads 16 
```

A detailed description of each parameter is available [here](https://github.com/picrust/picrust2/wiki/q2-picrust2-Tutorial)

