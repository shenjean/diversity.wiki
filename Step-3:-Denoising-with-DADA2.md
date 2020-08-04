#### qiime2-2020.x

First, visualize the read qualities:
```
qiime demux summarize --i-data peo.pe.qza --o-visualization peo.demux.qzv
```
To visualize the summaries, download the **qzv** files and upload/drop them to [qiime2view](https://view.qiime2.org/). Click on the "**Interactive Quality Plot**" tab on the resulting qzv file in QIIME 2 view. Example qzv file [here](https://view.qiime2.org/visualization/?type=html&src=https%3A%2F%2Fdocs.qiime2.org%2F2020.6%2Fdata%2Ftutorials%2Fmoving-pictures%2Fdemux.qzv)
<p>Hover your mouse over each read position on the interactive plot to get the quality score summary (parametric seven-number summary) in real-time. From the visualization and the summaries, you can identify start and end positions where quality scores begin to increase or drop. These will guide the trimming parameters for DADA2.
<p>
Options available for trimming paired-end reads using DADA2 include: _--p-trim-left-f_, _--p-trim-left-r_, _--p-trunc-len-f_, _--p-trunc-len-r_. Visit this[QIIME2 wiki page](https://docs.qiime2.org/2020.6/plugins/available/dada2/denoise-paired/) for more info

```
qiime dada2 denoise-paired --i-demultiplexed-seqs peo.pe.qza --p-n-threads 8 \
--p-trim-left-f 14 --p-trunc-len-r 277 --p-trunc-len-f 0 \
--o-table dada2.qza --o-representative-sequences peo.repseqs.qza --o-denoising-stats dada2-stats.qza 
```

Once done, two new **qza** files will be generated. **repseqs.qza** contains sequences of representative sequences identified by DADA2 and **q25table.qza** is a table containing counts of each representative sequence in each sample. 

With the qza files, you can  generate interactive graphic summaries of your feature table (**q25table**) and representative sequences (**repseqs**)

##### feature-table tabulate-seqs 
```
qiime feature-table tabulate-seqs --i-data $DIR/repseqs.qza --o-visualization $DIR/repseqs.qzv
```


#### feature-table summarize

```
qiime feature-table summarize --i-table $DIR/table.qza --o-visualization $DIR/table.qzv --m-sample-metadata-file $DIR/metadata.tsv
```
To visualize the summaries, download the **qzv** files and upload/drop them to Qiime2view https://view.qiime2.org/. You can get the number of features (ESV) per sample by clicking on the **Interactive Sample Detail** tab

#### Exporting data from qza files

```
qiime tools export --input-path $DIR/table.qza --output-path $DIR/feature_export
biom convert -i $DIR/feature_export/feature-table.biom -o $DIR/feature_export/otu_table.txt --to-tsv
```
If you want to download your ESV sequences in FASTA format, you can similarly use the export command. The command below will create a new folder **repseqs_export** and save the fasta file in the new folder.

```
qiime tools export --input-path $DIR/repseqs.qza --output-path $DIR/repseqs_export
```
It is especially important to visualize the feature table (**q25table.qzv**) so you know the number of representative sequences found in each sample. This information is needed for subsampling, where you select the sampling depth for  downstream alpha and beta diversity analyses.

####  Filtering data from feature table

Depending on your dataset, you may want to filter out low-frequency features using **total-frequency based filtering**:

```
qiime feature-table filter-features --i-table $DIR/table.qza --p-min-frequency 10 --o-filtered-table $DIR/feature-frequency-filtered-table.qza
```
You may also want to filter out features that only show up in <x number of samples with **contingency-based filtering**:

```
qiime feature-table filter-features --i-table $DIR/feature-frequency-filtered-table.qza --p-min-samples 2 --o-filtered-table $DIR/sample-contingency-filtered-table.qza
```
You can also perform other types of filtering. Here is the tutorial: https://docs.qiime2.org/2020.6/tutorials/filtering/

