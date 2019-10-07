There are a couple of pre-installed modules, including miniconda, qiime2 and python, that have to be loaded to run Qiime2 on CIRCE/RRA. Here is an example bash script that can be submitted to the server, the **qiime --help** command on the last line tests whether Qiime2 can be activated successfully. 

You can submit one or multiple Qiime2 commands in the job script. Just replace **qiime --help** with the command(s) that you would like to run. I always like to specify my working directory *DIR* (line 7) in the script so I don't have to keep specifying my file paths. You can also use *cd* in the script to go to your working directory before running other downstream commands, e.g. **cd /work/x/xxx**. 

```
#!/bin/bash
#SBATCH --job-name=qiime
#SBATCH --time=1:00:00
#SBATCH --partition=rra
#SBATCH --qos=rra

DIR="/work/x/xxx/"
cd /work/x/xxx/

module add apps/miniconda/3.6.1-intel
module add apps/python/intelpython3
module add apps/qiime2/2017.8-intel
source activate qiime2-2017.8

qiime --help
```

After you create the manifest file, you can import the fastq files specified in the manifest to Qiime2. The commands differ slightly between the older Qiime2 2017.8 and newer versions of Qiime2. Here, I saved the output file as **q25.qza**.

#### Qiime2 2017.8

```
cd /work/x/xxx/
qiime tools import --type 'SampleData[PairedEndSequencesWithQuality]' --input-path $DIR/manifest --output-path $DIR/q25.qza --source-format PairedEndFastqManifestPhred33
```

#### Qiime2 2019

```
cd /work/x/xxx/
qiime tools import --type 'SampleData[PairedEndSequencesWithQuality]' --input-path $DIR/manifest --output-path $DIR/q25.qza --input-format PairedEndFastqManifestPhred33V2
```
Besides paired-end fastq files, many other file types (e.g. single-end fastq files, fasta files, biom files) can also be imported into Qiime2 for analyses. Visit Qiime2's wiki page: https://docs.qiime2.org/2019.7/tutorials/importing/ for details.

#### A note on Phred offset used for positional quality scores: 
Newer Illumina software uses Phred33 and older Illumina software uses Phred64. See: http://scikit-bio.org/docs/latest/generated/skbio.io.format.fastq.html#quality-score-variants. Don't worry if you are not sure about this. If set incorrectly, the command will throw an error and you can change the parameter accordingly. 





