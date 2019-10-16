### Qiime2 2017.8

Here, I used the imported **q25.qza** file as input for DADA2. If your input fastq files have not been quality- and/or length-trimmed, trimming and truncation options are useful if you want to trim a specified number of bases off the end or beginning of your fastq files, or if you want to truncate your reads to a specific length. Options available for paired-end reads include: --p-trim-left-f, --p-trim-left-r, --p-trunc-len-f, --p-trunc-len-r. 

The trimming and truncation values to set, if you are passing these parameters, are data-dependent. If unsure, you can experiment with different possible values, and compare the results.

#### Brief Qiime2-specific tutorials on DADA2 denoising command
1. Atacama soil microbiome tutorial (paired-end reads): https://docs.qiime2.org/2019.7/tutorials/atacama-soils/
2. Moving pictures tutorial (single reads): https://docs.qiime2.org/2019.7/tutorials/moving-pictures/

In this workflow, the fastq files are all pre-trimmed to Q25 and above, so no further trimming and truncation is necessary. Pre-trimming the fastq files allows more consistent standardization of the workflow across datasets, but may not always be applicable. Fastq file qualities may differ across runs, so, during the quality assessment step, always check your fastq files with fastQC or similar software to see if you need further processing (e.g. removal of adapter sequences) or if you need to change the trimming parameters (e.g. set a higher or lower quality score) before importing your files to Qiime2.

DADA2 is pretty memory-intensive and you will want to request for more memory and more CPUs for the job. Setting **--mem-per-cpu** specifies ~64gb of ram and setting **--ntasks=8** specifies 12 CPUs for a multi-core job, so the total memory requested is 64gbx8=512gb. You might also need to increase the time (--time) option in line 2 if you have a lot of fastq files. Refer to the CIRCE documentation for more info: https://wiki.rc.usf.edu/index.php/Guide_to_SLURM

In the Qiime2 command, we also specify **--p-n-threads 0** to use all available threads. 

```
#!/bin/bash
#SBATCH --job-name=dada2
#SBATCH --time=72:00:00
#SBATCH --partition=rra
#SBATCH --qos=rra
#SBATCH --mem-per-cpu=64000
#SBATCH --ntasks=8
#SBATCH --output=dada2.out   
#SBATCH --mail-user=xxx@usf.edu  

DIR="/work/x/xxx"

module add apps/miniconda/3.6.1-intel
module add apps/python/intelpython3
module add apps/qiime2/2017.8-intel
source activate qiime2-2017.8

qiime dada2 denoise-paired --i-demultiplexed-seqs q25.qza --p-trim-left-f 0 --p-trim-left-r 0 --p-trunc-len-f 0 --p-trunc-len-r 0 --o-table $DIR/table.qza --o-representative-sequences $DIR/repseqs.qza --p-n-threads 0
```
Once done, two new **qza** files will be generated. **repseqs.qza** contains sequences of representative sequences identified by DADA2 and **q25table.qza** is a table containing counts of each representative sequence in each sample. 

### ==== Requesting more resources on the cluster ====

If the memory on the RRA cluster is not enough for DADA2, you can request for access to the large memory nodes by e-mailing rc-help@usf.edu. Access is for a certain length of time you specify.

Once you get access, you can submit your job by adding these lines to your script.

```
#SBATCH --partition=himem
#SBATCH --qos=memaccess
```
### ==== Visualizing qza files in qzv format ====

With the qza files, you can  generate interactive graphic summaries of your feature table (**q25table**) and representative sequences (**repseqs**)

#### Feature-table tabulate-seqs 

The feature-table tabulate-seqs command is not memory intensive, so you can submit the job using the default (minimal) resources:

```
#!/bin/bash
#SBATCH --job-name=summarize
#SBATCH --time=2:00:00
#SBATCH --partition=rra
#SBATCH --qos=rra
#SBATCH --output=summarize.out   
#SBATCH --mail-user=xxx@usf.edu 

DIR="/work/x/xxx"

qiime feature-table tabulate-seqs --i-data $DIR/repseqs.qza --o-visualization $DIR/repseqs.qzv
```
To visualize the summaries, download the **qzv** files and upload/drop them to Qiime2view https://view.qiime2.org/. 

#### Feature-table summarize (not working on the cluster)

The feature-table summarize step seems to be memory-intensive, so you may need to request for more computing resources. **Somehow, when this command is run on the cluster, the script crashes with a core dumped error.** If it doesn't work, we can work around this problem by extracting data from the qza file (see next section). 

```
#!/bin/bash
#SBATCH --job-name=summarize
#SBATCH --time=2:00:00
#SBATCH --partition=rra
#SBATCH --qos=rra
#SBATCH --mem-per-cpu=64000
#SBATCH --ntasks=8
#SBATCH --output=summarize.out   
#SBATCH --mail-user=xxx@usf.edu 

DIR="/work/x/xxx"

module add apps/miniconda/3.6.1-intel
module add apps/python/intelpython3
module add apps/qiime2/2017.8-intel
source activate qiime2-2017.8

qiime feature-table summarize --i-table $DIR/table.qza --o-visualization $DIR/table.qzv --m-sample-metadata-file $DIR/metadata.tsv
```
To visualize the summaries, download the **qzv** files and upload/drop them to Qiime2view https://view.qiime2.org/. You can get the number of features (ESV) per sample by clicking on the **Interactive Sample Detail** tab

###  ==== Exporting data from qza files ====

The **qza** format is basically a zipped file format, and you can always extract raw files from qza files using the **qiime export** function:

**Qiime 2017.8 documentation**: https://docs.qiime2.org/2017.8/tutorials/exporting/ *Click show me the content of the page*

If feature-table summarize is not working on the cluster, we can export the feature table **q25table.qza** to the BIOM format (first command), then convert the table to text format (second command). The first command will create a new file **feature-table.biom** in the new folder **feature_export**.  The biom file is not human-readable, so the second command converts it to **otu_table.txt** which is readable.

```
qiime tools export $DIR/table.qza --output-dir $DIR/feature_export
biom convert -i $DIR/feature_export/feature-table.biom -o $DIR/feature_export/otu_table.txt --to-tsv
```
If you want to download your ESV sequences in FASTA format, you can similarly use the export command. The command below will create a new folder **repseqs_export** and save the fasta file in the new folder.

```
qiime tools export $DIR/repseqs.qza --output-dir $DIR/repseqs_export
```
#### It is especially important to visualize the feature table (**q25table.qzv**) so you know the number of representative sequences found in each sample. This information is needed for subsampling, where you select the sampling depth for  downstream alpha and beta diversity analyses.

###  ==== Filtering data from feature table ====

Depending on your dataset, you may want to filter out low-frequency features using **total-frequency based filtering**:

```
qiime feature-table filter-features --i-table $DIR/table.qza --p-min-frequency 10 --o-filtered-table $DIR/feature-frequency-filtered-table.qza
```
You may also want to filter out features that only show up in <x number of samples with **contingency-based filtering**:

```
qiime feature-table filter-features --i-table $DIR/feature-frequency-filtered-table.qza --p-min-samples 2 --o-filtered-table $DIR/sample-contingency-filtered-table.qza
```
You can also perform other types of filtering. Here is the tutorial: https://docs.qiime2.org/2017.8/tutorials/filtering/

### Qiime2 2019

The only difference in the DADA2 commands between Qiime2 2017.8 and later versions is that the latter also outputs denoising-stats, which can be visualized.

```
qiime dada2 denoise-paired --i-demultiplexed-seqs $DIR/q25.qza --p-trim-left-f 0 --p-trim-left-r 0 --p-trunc-len-f 0 --p-trunc-len-r 0 --o-table $DIR/q25table.qza --o-representative-sequences $DIR/q25rep-seqs.qza --o-denoising-stats $DIR/q25.denoise.stats.qza --p-n-threads 0
```
You can export and visualize the qza files using the commands in the previous section. You can also visualize the denoising stats:

```
qiime metadata tabulate --m-input-file $DIR/q25.denoise.stats.qza --o-visualization $DIR/denoising-stats.qzv
```
#### Export

**Qiime 2019 export documentation**: https://docs.qiime2.org/2019.7/tutorials/exporting/

The export commands are slightly different. Here, the input file is specified with the **--input-path** option. Here is an example:

```
qiime tools export --input-path $DIR/table.qza --output-path exported_feature
```
#### Feature table filtering

Here is the tutorial: https://docs.qiime2.org/2019.7/