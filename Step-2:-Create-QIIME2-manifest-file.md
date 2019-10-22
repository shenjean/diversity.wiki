### Manifest file format for Qiime2 2017.8 (available on CIRCE/RRA)
This is how a manifest file looks like for Qiime2 2017.8. Each column is separated by a comma. The file basically tells Qiime2 where to locate your fastq files, and what unique sample IDs you are assigning to them. Qiime2 can import either unzipped fastq files with .fastq or .fq extensions, as well as gunzipped (.gz) fastq files.

```
sample-id,absolute-filepath,direction
TGH-001B,$PWD/TGH-001B_S88_L001_R1_001_val_1.fq.gz,forward
TGH-001B,$PWD/TGH-001B_S88_L001_R2_001_val_2.fq.gz,reverse
TGH-001E,$PWD/TGH-001E_S89_L001_R1_001_val_1.fq.gz,forward
TGH-001E,$PWD/TGH-001E_S89_L001_R2_001_val_2.fq.gz,reverse
```

Qiime2 requires **absolute** filepaths e.g. with full directory paths for its manifest file. You can do that e.g. /work/x/xxx/fastq/yyy.R1.fastq or the easiest way to do is to just use "$PWD" to denote your current working directory. 





#### Should I use raw or trimmed fastq files?
You can specify raw, untrimmed fastq files to Qiime2, and trim them within the Qiime2 environment, e.g. using DADA2. Alternatively, you can also use pre-trimmed fastq files so that you only have to process them minimally in Qiime2. 

#### How do I create the manifest file (Qiime2 2017.8)?

You can create this file on Microsoft Excel and upload or copy and paste it to the server. 

If your sample IDs are already part of your fastq file names, you can use some simple bash one-liners to generate some or all parts of the manifest file. 

For example, if your sample IDs are before the first underscore (_) in your file names, e.g. TGH-001B_S88 in TGH-001B_S88_L001_R1_001_val_1.fq.gz, you can parse them out and save them to a file e.g. sampleIDheader with the one-liner below. Here, | pipes the output of one command (e.g. ls) to another command (e.g. awk). The awk command separates the listed file names into different columns by underscore (-F "_") and prints out only the first column ($1):

```
ls *fq.gz | awk -F "_" '{print $1}' >sampleIDheader
```

Check the output using the **cat** or **more** command:

```
cat sampleIDheader
more sampleIDheader
```

Example output (e.g. sampleIDheader). Check output with **cat** or **more** command:
```
TGH-001B
TGH-001E
```
For Qiime2 2017.8, you can generate the list of files with the **ls** command, and add in the filepaths and direction (forward/reverse) using a bunch of **sed** commands. The first sed command replaces the beginning of each line, specified by ^, with **$PWD/**. The second sed command replaces **1.fq.gz** at the end of each line with itself (&) and adds a tab (\t), followed by the string **forward**. Similarly, the third sed command replaces **2.fq.gz** at the end of each line with itself (&) and adds a comma (,), followed by the string **reverse**. In unix, $ and * are special characters that have to be escaped using the backward slash. We can save this list to a file, e.g. filelist

```
ls *fq.gz | sed "s/^/\$PWD\//" | sed "s/1.fq.gz/&,forward/" | sed "s/2.fq.gz/&,reverse/" >filelist
```
Example output (e.g. filelist). Check output with **cat** or **more** command:
```
$PWD/TGH-001B_S88_L001_R1_001_val_1.fq.gz,forward
$PWD/TGH-001B_S88_L001_R2_001_val_2.fq.gz,reverse
$PWD/TGH-001E_S89_L001_R1_001_val_1.fq.gz,forward
$PWD/TGH-001E_S89_L001_R2_001_val_2.fq.gz,reverse
```

Then, combine the files **sampleIDheader** and **filelist** into a tab-separated table using the **paste** command. We save this table as **table.noheader.txt**. Note that the output file does not contain any header yet:

```
paste -d "," sampleIDheader filelist >table.noheader.txt
```
Example output (without header). Check output with **cat** or **more** command:
```
TGH-001B,$PWD/TGH-001B_S88_L001_R1_001_val_1.fq.gz,forward
TGH-001B,$PWD/TGH-001B_S88_L001_R2_001_val_2.fq.gz,reverse
TGH-001E,$PWD/TGH-001E_S89_L001_R1_001_val_1.fq.gz,forward
TGH-001E,$PWD/TGH-001E_S89_L001_R2_001_val_2.fq.gz,reverse
```
Now you can add the header line below easily using a text editor in Unix (e.g. nano) or save the header line as a file and concatenate header and table files together.

Header line for Qiime2 2017.8:
```
sample-id,absolute-filepath,direction
```

Final output should look like this:
```
sample-id,absolute-filepath,direction
TGH-001B,$PWD/TGH-001B_S88_L001_R1_001_val_1.fq.gz,forward
TGH-001B,$PWD/TGH-001B_S88_L001_R2_001_val_2.fq.gz,reverse
TGH-001E,$PWD/TGH-001E_S89_L001_R1_001_val_1.fq.gz,forward
TGH-001E,$PWD/TGH-001E_S89_L001_R2_001_val_2.fq.gz,reverse
```
Once you're happy with it, save the manifest file as **manifest** or any other file name you like.

### Manifest file format for Qiime2 2019 (now available on CIRCE/RRA, needs to be tested)

```
# make sure there's no conflicting programs in your environment
module purge

# add conda to your path for this login-session AND permanently so you never have to do this again
export PATH=/shares/omicshub/apps/anaconda3/bin:$PATH >> ~/.bashrc

# tell conda to automatically add a block of code to your default environment-settings--your ~/.bashrc file--so you never have to do this again.
conda init

# Now tell your shell to use the environment-settings you just updated
source ~/.bash_profile
    ## alternatively, you can logout of RRA and your new settings will take effect automatically the next time you login.
    
# Now conda has been set up and you're ready to run qiime2!

conda activate qiime2-2019.7
    # "activating" an environment adds all the programs necessary to run a given analysis-pipeline directly to your path. You can now use qiime2 as you normally would. The following will return the qiime2 help-menu.

qiime --help

# to see all the packages installed in this environment, you can type

conda list


# When you are FINISHED using the environment, you should unload it to avoid introducing compatibility-issues with software-versions, etc.:

conda deactivate

```

Note that the manifest file format is different in the latest version of Qiime2. It is tab-separated, and the forward and reverse file paths of each sample is condensed into a single line:

```
sample-id	forward-absolute-filepath	reverse-absolute-filepath
01bas	$PWD/TGH-001B_S88_L001_R1_001_val_1.fq.gz	$PWD/TGH-001B_S88_L001_R2_001_val_2.fq.gz
01end	$PWD/TGH-001E_S89_L001_R1_001_val_1.fq.gz	$PWD/TGH-001E_S89_L001_R2_001_val_2.fq.gz
```
Using similar one-liners as the ones used for Qiime2 2017.8, one can generate the manifest file easily.

First, generate a list of sample IDs, if they are already part of the fastq file names:

```
ls *R1*fq.gz | awk -F "_" '{print $1}' >sampleIDheader
```

You can also use a slightly different one-liner to extract the file names of all forward fastq files, e.g.

```
ls *R1*fq.gz | sed "s/^/\$PWD\//" >forwardfilelist
```

Similarly, you can extract the file names of all reverse fastq files, e.g.

```
ls *R2*fq.gz | sed "s/^/\$PWD\//" >reversefilelist
```

Then, combine the sample IDs, forward fastq file paths, and reverse fastq filepaths into a tab-separated table using the **paste** command. We save this table as **table.noheader.txt**. Note that the output file does not contain any header yet:

```
paste -d "\t" sampleIDheader forwardfilelist reversefilelist >table.noheader.txt
```
Example output (without header):
```
01bas	$PWD/TGH-001B_S88_L001_R1_001_val_1.fq.gz	$PWD/TGH-001B_S88_L001_R2_001_val_2.fq.gz
01end	$PWD/TGH-001E_S89_L001_R1_001_val_1.fq.gz	$PWD/TGH-001E_S89_L001_R2_001_val_2.fq.gz
```
Now you can add the header line below easily using a text editor in Unix (e.g. nano) or save the header line as a file and concatenate header and table files together.

Header line for Qiime2 2018.9:
```
sample-id	forward-absolute-filepath	reverse-absolute-filepath
```

Final output should look like this: 
```
sample-id	forward-absolute-filepath	reverse-absolute-filepath
01bas	$PWD/TGH-001B_S88_L001_R1_001_val_1.fq.gz	$PWD/TGH-001B_S88_L001_R2_001_val_2.fq.gz
01end	$PWD/TGH-001E_S89_L001_R1_001_val_1.fq.gz	$PWD/TGH-001E_S89_L001_R2_001_val_2.fq.gz
```
Once you're happy with it, save the manifest file as **manifest** or any other file name you like.