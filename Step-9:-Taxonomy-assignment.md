### Qiime2 2017.8

In Qiime2, taxonomy is assigned to each reference sequence using a pre-trained Naïve Bayesian classifier. Here is a list of available classifiers and references sequences: https://docs.qiime2.org/2019.7/data-resources/

#### ==== V4 region ====

There is a pre-trained classifier specifically for the V4 region (**Silva 132 99% OTUs from 515F/806R region of sequences**).

To download this, right click on **Silva 132 99% OTUs from 515F/806R region of sequences** and click **copy link**. Then, on your SSH terminal, go to your working directory using **cd** commands. Once you are in your working directory, type **wget** followed by a space, and then the copied link URL:

```
cd /work/x/xxx/
wget https://data.qiime2.org/2019.7/common/silva-132-99-515-806-nb-classifier.qza
```
Once successful, you will see a new file **silva-132-99-515-806-nb-classifier.qza** in your working directory.

#### Other 16S rRNA gene regions

For other regions (e.g. V3-V4), you can download the reference sequences from a database (I would recommend **SILVA** because it's the most up to date), then use them to train a classifier based on your region of interest. 

First, go to https://www.arb-silva.de/download/archive/qiime. Right click on the latest version of the SILVA database (e.g. Silva_132_release.zip) and click **copy link**. Then, on your SSH terminal, go to your working directory using **cd** commands. Once you are in your working directory, type **wget** followed by a space, and then the copied link URL:

```
cd /work/x/xxx
wget https://www.arb-silva.de/fileadmin/silva_databases/qiime/Silva_132_release.zip
```
Once successful, you will see a new file **Silva_132_release.zip** in your working directory. Let's unzip this file"

```
unzip Silva_132_release.zip
```

