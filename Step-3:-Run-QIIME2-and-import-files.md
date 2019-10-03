There are a couple of pre-installed modules, including miniconda, qiime2 and python, that have to be loaded to run Qiime2 on CIRCE/RRA. Here is an example bash script that can be submitted to the server, the **qiime --help** command on the last line tests whether Qiime2 can be activated successfully. 

```
#!/bin/bash
#SBATCH --job-name=qiime
#SBATCH --time=1:00:00
#SBATCH --partition=rra
#SBATCH --qos=rra

module add apps/miniconda/3.6.1-intel
module load apps/qiime2/2017.8-intel
module load apps/python/intelpython3
source activate qiime2-2017.8

qiime --help
```

After you create the manifest file, you can import the fastq files specified in the manifest to Qiime2:

```
qiime tools import --type 'SampleData[PairedEndSequencesWithQuality]' --input-path $DIR/manifest --output-path $DIR/q25.qza --input-format PairedEndFastqManifestPhred33V2
```

#### A note on Phred offset used for positional quality scores: ####
Newer Illumina software uses Phred33 and older Illumina software uses Phred64. See: http://scikit-bio.org/docs/latest/generated/skbio.io.format.fastq.html#quality-score-variants. Don't worry if you are not sure about this. If set incorrectly, the command will throw an error and you can change the parameter accordingly. 





