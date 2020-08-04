### Manifest file format for qiime2-2017.8 
Qiime2 requires **absolute** file paths for its manifest file and will throw an error if the file paths are not absolute. 

```
sample-id,absolute-filepath,direction
TGH-001B,$PWD/TGH-001B_S88_L001_R1_001_val_1.fq.gz,forward
TGH-001B,$PWD/TGH-001B_S88_L001_R2_001_val_2.fq.gz,reverse
TGH-001E,$PWD/TGH-001E_S89_L001_R1_001_val_1.fq.gz,forward
TGH-001E,$PWD/TGH-001E_S89_L001_R2_001_val_2.fq.gz,reverse
```

 ### Manifest file format for qiime2-2019.x and Qiime2-2020.x

```
sample-id	forward-absolute-filepath	reverse-absolute-filepath
01bas	$PWD/TGH-001B_S88_L001_R1_001_val_1.fq.gz	$PWD/TGH-001B_S88_L001_R2_001_val_2.fq.gz
01end	$PWD/TGH-001E_S89_L001_R1_001_val_1.fq.gz	$PWD/TGH-001E_S89_L001_R2_001_val_2.fq.gz
```
