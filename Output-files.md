Output files are either targeton-specific or execution-specific. 

### Execution-specific output file

* reference sequence retrieval quality check file (CSV)

### Targeton-specific output files

* oligonucleotide metadata file (CSV)
* excluded oligonucleotide metadata file (CSV)
* variant file (VCF)
* unique oligonucleotides file (CSV)

Output data are outlined terms of `Field`, `Format` and `Description` in the [VaLiAnT README](https://github.com/cancerit/VaLiAnT/blob/main/README.md) and examples of each file can be seen in the [BRCA1 example](https://github.com/cancerit/VaLiAnT/blob/main/examples/README.md). 

### Reference sequence retrieval quality check file

This is a quality control file, that is produced at each execution of VaLiAnT, returning retrieved nucleotide sequence for the genomic ranges defined in the **targeton file**. Each row details the values for a single targeton. 

### Oligonucleotide metadata file

File detailing generated sequences and corresponding metadata. 

### Excluded oligonucleotide metadata file

Metadata for generated oligonucleotide sequences that exceed a user-specified length.   

### Variant file

A subset of metadata that can be loaded as variant call function (VCF) annotations in genome browsers. 

### Unique oligonucleotides file

A file with oligonucleotide name and generated sequence, stripped of multiple identical sequences. 

Oligonucleotides for a specific targeton within this file typically represent the complexity of the library for SGE studies. This file useful for submission to oligonucleotide synthesis platforms.  
