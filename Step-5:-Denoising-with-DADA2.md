### Qiime2 2017.8

Here, I used the imported **q25.qza** file as input for DADA2. If your input fastq files have not been quality- and/or length-trimmed, trimming and truncation options are useful if you want to trim a specified number of bases off the end or beginning of your fastq files, or if you want to truncate your reads to a specific length. Options available for paired-end reads include: --p-trim-left-f, --p-trim-left-r, --p-trunc-len-f, --p-trunc-len-r. 

The trimming and truncation values to set, if you are passing these parameters, are data-dependent. If unsure, you can experiment with different possible values, and compare the results.

#### Brief Qiime2-specific tutorials on DADA2 denoising command
1. Atacama soil microbiome tutorial (paired-end reads): https://docs.qiime2.org/2019.7/tutorials/atacama-soils/
2. Moving pictures tutorial (single reads): https://docs.qiime2.org/2019.7/tutorials/moving-pictures/

In this workflow, the fastq files are all pre-trimmed to Q25 and above, so no further trimming and truncation is necessary. Pre-trimming the fastq files allows more consistent standardization of the workflow across datasets, but may not always be applicable. Fastq file qualities may differ across runs, so, during the quality assessment step, always check your fastq files with fastQC or similar software to see if you need further processing (e.g. removal of adapter sequences) or if you need to change the trimming parameters (e.g. set a higher or lower quality score) before importing your files to Qiime2.

DADA2 is pretty memory-intensive and you will want to request for more memory and more CPUs for the job. Setting **--mem-per-cpu** specifies ~64gb of ram and setting **--ntasks=8** specifies 12 CPUs for a multi-core job, so the total memory requested is 64gbx8=512gb. You might also need to increase the time (--time) option in line 2 if you have a lot of fastq files. Refer to the CIRCE documentation for more info: https://wiki.rc.usf.edu/index.php/Guide_to_SLURM

In the Qiime2 command, you can also specify the number of threads to use using the --p-n-threads option (--p-n-threads 0 uses all available threads). 

```
#!/bin/bash
#SBATCH --job-name=qiimecc
#SBATCH --time=72:00:00
#SBATCH --partition=rra
#SBATCH --qos=rra
#SBATCH --mem-per-cpu=64000
#SBATCH --ntasks=8

DIR="/work/x/xxx"

module add apps/miniconda/3.6.1-intel
module add apps/python/intelpython3
module add apps/qiime2/2017.8-intel
source activate qiime2-2017.8

qiime dada2 denoise-paired --i-demultiplexed-seqs q25.qza --p-trim-left-f 0 --p-trim-left-r 0 --p-trunc-len-f 0 --p-trunc-len-r 0 --o-table $DIR/q25table.qza --o-representative-sequences $DIR/repseqs.qza --p-n-threads 0
```
Once done, two new **qza** files will be generated. **repseqs.qza** contains sequences of representative sequences identified by DADA2 and **q25table.qza** is a table containing counts of each representative sequence in each sample. 

### Requesting more resources on the cluster

If the memory on the RRA cluster is not enough for DADA2, you can request for access to the large memory nodes by e-mailing rc-help@usf.edu. Access is for a certain length of time you specify.

Once you get access, you can submit your job by adding these lines to your script.

```
#SBATCH --partition=himem
#SBATCH --qos=memaccess
```
#### Exporting data from qza files

The **qza** format is basically a zipped file format, and you can always extract the files using the **qiime export** function:

Qiime export (Qiime 2017.8): https://docs.qiime2.org/2017.8/tutorials/exporting/ (Click show me the content of the page)
Qiime export (latest version): https://docs.qiime2.org/2019.7/tutorials/exporting/

In this case, the feature table **q25table.qza** will be exported to the BIOM format, while **repseqs.qza** will be exported to FASTA format.

#### Visualizing qza files in qzv format

With the qza files, you can now generate interactive graphic summaries of your feature table (**q25table**) and representative sequences (**repseqs**)

The feature-table summarize step is also memory-intensive, so you may need to request for more computing resources.

```
#!/bin/bash
#SBATCH --job-name=summarize
#SBATCH --time=2:00:00
#SBATCH --partition=rra
#SBATCH --qos=rra
#SBATCH --mem-per-cpu=64000
#SBATCH --ntasks=8

DIR="/work/x/xxx"

module add apps/miniconda/3.6.1-intel
module add apps/python/intelpython3
module add apps/qiime2/2017.8-intel
source activate qiime2-2017.8

qiime feature-table summarize --i-table $DIR/table.qza --o-visualization $DIR/table.qzv --m-sample-metadata-file $DIR/metadata.tsv
```

The feature-table tabulate-seqs command is not memory intensive, so you can submit the job using the default (minimal) resources:

```
#!/bin/bash
#SBATCH --job-name=summarize
#SBATCH --time=2:00:00
#SBATCH --partition=rra
#SBATCH --qos=rra

DIR="/work/x/xxx"

qiime feature-table tabulate-seqs --i-data $DIR/repseqs.qza --o-visualization $DIR/repseqs.qzv
```
To visualize the summaries, download the **qzv** files and upload/drop them to Qiime2view https://view.qiime2.org/. 

#### It is especially important to visualize the feature table (**q25table.qzv**) so you know the number of representative sequences found in each sample. This information is needed for subsampling, where you select the sampling depth for  downstream alpha and beta diversity analyses.

### Qiime2 2019

The only difference in the DADA2 commands between Qiime2 2017.8 and later versions is that the latter also outputs denoising-stats, which can be visualized.

```
qiime dada2 denoise-paired --i-demultiplexed-seqs $DIR/q25.qza --p-trim-left-f 0 --p-trim-left-r 0 --p-trunc-len-f 0 --p-trunc-len-r 0 --o-table $DIR/q25table.qza --o-representative-sequences $DIR/q25rep-seqs.qza --o-denoising-stats $DIR/q25.denoise.stats.qza --p-n-threads 0
```
You can export and visualize the qza files using the commands in the previous section. You can also visualize the denoising stats:

```
qiime metadata tabulate --m-input-file $DIR/q25.denoise.stats.qza --o-visualization $DIR/denoising-stats.qzv
```