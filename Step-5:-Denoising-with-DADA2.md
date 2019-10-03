### Qiime2 2017.8

Here, I used the imported *q25.qza* file as input for DADA2. If your input fastq files have not been quality- and/or length-trimmed, trimming and truncation options are useful if you want to trim a specified number of bases off the end or beginning of your fastq files, or if you want to truncate your reads to a specific length. Options available for paired-end reads include: --p-trim-left-f, --p-trim-left-r, --p-trunc-len-f, --p-trunc-len-r. 

Brief Qiime2-specific tutorials on this are also available:
Atacama soil microbiome tutorial (paired-end reads): https://docs.qiime2.org/2019.7/tutorials/atacama-soils/
Moving pictures tutorial (single reads): https://docs.qiime2.org/2019.7/tutorials/moving-pictures/

The trimming and truncation values to set, if you are passing these parameters, are data-dependent. In this workflow, the fastq files are all pre-trimmed to Q25 and above, so I am not performing any more trimming and truncation. This allows more consistent standardization of the workflow across datasets, but is not set in stone. During the quality assessment step, always check your fastq files with fastQC or similar software to see if you need further processing (e.g. removal of adapter sequences) or if you need to change the trimming parameters (e.g. set a higher or lower Q score) before importing your files to Qiime2.

```
qiime dada2 denoise-paired --i-demultiplexed-seqs q25.qza --p-trim-left-f 0 --p-trim-left-r 0 --p-trunc-len-f 0 --p-trunc-le
n-r 0 --o-table $DIR/q25table.qza --o-representative-sequences $DIR/repseqs.qza 
```

### Qiime2 2019