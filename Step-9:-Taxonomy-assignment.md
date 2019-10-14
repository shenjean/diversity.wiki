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

#### ==== Other 16S rRNA gene regions ====

For other regions (e.g. V3-V4), you can download the reference sequences from a database (I would recommend **SILVA** because it's the most up to date), then use them to train a classifier based on your region of interest. 

First, go to https://www.arb-silva.de/download/archive/qiime. Right click on the latest version of the SILVA database (e.g. Silva_132_release.zip) and click **copy link**. Then, on your SSH terminal, go to your working directory using **cd** commands. Once you are in your working directory, type **wget** followed by a space, and then the copied link URL:

```
cd /work/x/xxx
wget https://www.arb-silva.de/fileadmin/silva_databases/qiime/Silva_132_release.zip
```
Once successful, you will see a new file **Silva_132_release.zip** in your working directory. Let's unzip this file.

```
unzip Silva_132_release.zip
```
Once successful, you will see a new folder **SILVA_132_QIIME_release** in your working directory. Go to the folder and  read **Silva_132_notes.txt** for an overview of the files within the archive.

Here, we are importing the representative sequences clustered at 99% identity and their taxonomic information (majority_taxonomy_7_levels.txt) into Qiime2.


```
qiime tools import --type 'FeatureData[Sequence]' --input-path $DIR/SILVA_132_QIIME_release/rep_set/rep_set_16S_only/99/silva_132_99_16S.fna 
 --output-path $DIR/99_otus.qza

qiime tools import --type 'FeatureData[Taxonomy]' --source-format HeaderlessTSVTaxonomyFormat --input-path $DIR/SILVA_132_QIIME_release/taxonomy/16S_only/99/majority_taxonomy_7_levels.txt --output-path $DIR/ref-taxonomy.qza
```
Different taxonomy files are available in the taxonomy folder. Choose the taxonomy file best suited for your study. You can read **Silva_132_notes.txt** to understand the differences between the different taxonomy files. Below is an excerpt (but not the whole thing): 

```
raw_taxonomy.txt - these are the sequence IDs followed by the raw taxonomy strings directly pulled from the SILVA NR fasta file (will work with the -m blast assignment method, but n
ot uclust/RDP)

taxonomy_7_levels.txt - This is the raw taxa, forced into exactly 7 levels as described in the preceding paragraph. This will work with all assignment methods

taxonomy_all_levels.txt - This is the raw taxa, expanded out to all levels present in any of the taxonomy strings (14 total levels). Will work with all assignment methods, but will use more memory than the 7 level taxonomy. Deeper levels of taxonomy, which will mostly come from Eukaryotes will require expansion of levels used with QIIME scripts, such as summarize_taxa.py.

consensus_taxonomy_7_levels.txt - This file is the same as the 7 levels, but uses the 100% consensus taxonomy 

consensus_taxonomy_all_levels.txt - This file is the same as the all levels taxonomy, but uses the 100% consensus taxonomy 
  
majority_taxonomy_7_levels.txt - This file is the same as the 7 levels, but uses the 90% majority taxonomy 
     
majority_taxonomy_all_levels.txt - This file is the same as the all levels taxonomy, but uses the 90% majority taxonomy 
```
Now, we're going to extract our target regions (e.g. V3-V4) using the primer sequences used for library construction and the amplicon length. The following example is for this specific primer set used to amplify the V3-V4 region. **Note: The primer sequences and length differ between library protocols. Modify according to what was used in your study.** We're doing this because it has been shown that taxonomic classification accuracy improves when a Naive Bayes classifier is trained on only the region of the target sequences that was sequenced (see [Werner et al., 212])(https://www.ncbi.nlm.nih.gov/pubmed/21716311)

```
qiime feature-classifier extract-reads --i-sequences $DIR/99_otus.qza --p-f-primer CCTACGGGNGGCWGCAG --p-r-primer GACTACHVGGGTATCTAATCC --p-trunc-len 464 --o-reads $DIR/v3v4.qza
```

Now, let's train the classifier based on the region of interest:
```
qiime feature-classifier fit-classifier-naive-bayes --i-reference-reads $DIR/v3v4.qza --i-reference-taxonomy $DIR/ref-taxonomy.qza --o-classifier $DIR/v3v4classifier.qza
```

