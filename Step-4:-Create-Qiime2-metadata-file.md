Qiime2's metadata file is a tab-separated text file.  The best way is to create this in Excel then upload/copy and paste into server. 

### Qiime2 2017.8

This follows the Qiime1 format at: http://qiime.org/documentation/file_formats.html. First column of the header line starts with **#SampleID**, the second and third columns (**BarcodeSequence** and **LinkerPrimerSequence**) are required but their values can be left blank, the last column must be **Description** and must be different from values in SampleID.

```       
#SampleID	BarcodeSequence	LinkerPrimerSequence	gender	age	Description
01bas			m	65	sample01bas
01end			m	65	sample01end
01mid			m	65	sample01mid
02bas			f	65	sample02bas
02mid			f	65	sample02mid
04end			f	58	sample04end
04mid			f	58	sample04mid
```

You can visualize your metadata file:

```
qiime metadata tabulate --m-input-file $DIR/metadata.tsv --o-visualization $DIR/metadata.qzv
```

### Qiime2 2019
First row and first column must be sample-id. Subsequent columns is based on your metadata.
Second row must start with #q2:types. Subsequent columns specify whether the corresponding column in the first row is categorical or numeric.

```
sample-id       gender  age           
#q2:types       categorical     numeric 
01bas   m       65     
01end   m       65      
01mid   m       65     
02bas   f       65      
02mid   f       65     
04end   f       58  
04mid   f       58      
```

Once you are happy with the file, save it as, for example, **metadata.tsv**.
