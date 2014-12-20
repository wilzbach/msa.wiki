You can either import [GFF3](http://www.sequenceontology.org/gff3.shtml) or the [Jalview feature format](http://www.jalview.org/help/html/features/featuresFormat.html)


## Simplified Jalview feature format

```
domain	red
coil	cccccc
Your Own description here	FER_CAPAA	-1	3	93	domain
Your Own description here	FER_CAPAN	-1	48	144	chain
startgroup	secondarystucture
PDB secondary structure annotation	FER1_SPIOL	-1	52	59	strand
PDB secondary structure annotation	FER1_SPIOL	-1	74	80	helix
endgroup	secondarystructure
```

* tab-separated file
* this format doesn't allow comments


## GFF3

```
##gff-version 3
ctg123 . gene            10  90  .  +  .  ID=gene00001;Name=EDEN
ctg123 . TF_binding_site 20  32  .  +  .  ID=tfbs00001;Parent=gene00001
ctg123 . mRNA            50  90  .  +  .  ID=mRNA00001;Parent=gene00001;Name=EDEN.1
ctg123 . mRNA            60  65  .  +  .  ID=mRNA00002;Parent=gene00001;Name=EDEN.2
ctg123 . mRNA            13  40  .  +  .  ID=mRNA00003;Parent=gene00001;Name=EDEN.3
```


* tab-separated file
* `.` is `undefined`
* the header `##gff-version 3` is required
* comments will be ignored
* define
 - colors with `Color`
 - text with `Name`