
#### qiime2-2017.8

```
qiime tools import --type 'SampleData[PairedEndSequencesWithQuality]' --input-path $DIR/manifest --output-path $DIR/q25.qza --source-format PairedEndFastqManifestPhred33
```

#### qiime2-2019.x and qiime2-2020.x

```
qiime tools import --type 'SampleData[PairedEndSequencesWithQuality]' --input-path $DIR/manifest --output-path $DIR/q25.qza --input-format PairedEndFastqManifestPhred33V2
```
Besides paired-end fastq files, many other file types (e.g. single-end fastq files, fasta files, biom files) can also be imported into QIIME2 for analyses. Visit QIIME2's wiki page: https://docs.qiime2.org/2020.6/tutorials/importing/ for details.

#### A note on Phred offset used for positional quality scores: 
Newer Illumina software uses Phred33 and older Illumina software uses Phred64. See: http://scikit-bio.org/docs/latest/generated/skbio.io.format.fastq.html#quality-score-variants. Don't worry if you are not sure about this. If set incorrectly, the command will throw an error and you can change the parameter accordingly. 





