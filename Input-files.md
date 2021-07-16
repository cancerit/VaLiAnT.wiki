Input files can be considered either a parameter input file or a reference input file depending on the information they contain.

Here we describe the inputs required to generate SGE libraries. For the file formats required by cDNA DMS, see [here](../cDNA-DMS-file-formats).

## Parameter input files 

Contain user-defined information, with fields populated by the user. 

* Targeton file (TSV)  
* PAM protection VCF file (VCF, _optional_)  
* VCF manifest file (CSV, _optional_)  

Example tables are shown in the [README](https://github.com/cancerit/VaLiAnT/tree/main/README.md) and also the [BRCA1 library example](https://github.com/cancerit/VaLiAnT/tree/main/examples/README.md). 

## Reference input files 

Selected by the user from data repositories and may or may not be filtered for certain attributes and/or modulated, depending on requirements. 

* Reference genome sequence (FASTA)
* Reference genome index (FAI) 
* Custom variant files (VCF, _optional_)
* Transcript features/annotations (GTF/GFF2, _optional_)
* Codon table with frequencies (CSV, human default provided, _optional_) 

## Preparation of input files

The `ref_chr` field in the **targeton file** and the `#CHROM` fields in both **custom variant VCF files** (e.g. ClinVar and gnomAD) and **PAM protection VCF files** should have consistent nomenclature; either `chrN` or `N`. 

### Targeton file

The **targeton file** is used to define targeton ranges and parameters and to configure required mutations within ranges. Targetons are also tagged with specific sgRNA identifiers to allow for the introduction of any required PAM/protospacer protection edits. 

The entire targeton range is defined using `ref_start` and `ref_end`, which are 1-based genomic coordinates, corresponding to user-supplied genome sequence.

`r2_start` and `r2_end` are used to define region 2 within the targeton, which would typically be a whole exon or exonic sequence. 
`ext_vector` is used to define the length in base-pairs of regions 1 and 3. These regions are either side of region 2 and will typically be intronic sequence flanking the exonic sequence defined by `r2_start` and `r2_end`.  

The `action_vector` field, is populated by a list of functions that are to be run on the defined targeton regions. The list in the first parentheses are applied to region 1, the second to region 2 and the list in the third set of parentheses to region 3.  

Targetons can be tagged with sgRNA PAM/protospacer protection parameters via the `sgrna_vector` field. This identifier links the targeton to the edits defined in the **PAM protection VCF file**. 

### PAM protection VCF file

PAM/protospacer protection edits can be introduced within certain targetons defined within the **targeton file**. The genomic coordinate for the change is defined by the user in the `POS` field of the **PAM protection VCF file**. `REF` is the wild-type nucleotide at this position, `ALT` is the new nucleotide required. Each row within the file defines a change to the reference genome sequence. The `INFO` field contains an sgRNA identifier which links the defined change (`REF`>`ALT` at `POS`) to particular targetons within the **targeton file**. 

Multiple rows within the PAM protection VCF file can be tagged with the same identifier in the INFO field to edit multiple positions within the same sgRNA binding sequence, or to introduce multiple protection regions within the a targeton. For instance if PAM and/or protospacer protection edits are required at more than one sgRNA position within the same targeton within the library. This could be the case if multiple sgRNAs will be used for SGE using the same targeton library as HDR template. 

Changes will only be introduced into targetons that are tagged with the sgRNA identifier in the **targeton file**. Entries in the **PAM protection VCF file** not tagged in the **targeton file** will be ignored. 

After the **PAM protection VCF file** is prepared, the user must specify that PAM protection edit option is required, and state the directory on the command line, using:

`--pam ${PATH}`


### VCF manifest file

To include custom variants the path to the directories containing the VCF files must be specified in a **VCF manifest file**. Each VCF file is given an alias, such as '_20201107_clinvar_'. If a tag is specified in `vcf_id_tag`, the `VCF INFO` field will be expected to contain it and its values will be used as variant identifiers. If no tag is specified, the `ID` field will be used instead. Both `vcf_alias` and `vcf_id_tag` or `ID` are reported in library metadata output files.
 
After the **VCF manifest file** is prepared, the user must specify that the custom variant inclusion option is required, and state the directory on the command line, using:

`--vcf ${PATH}`

### Reference genome sequences and index

Genomic sequence necessary must be provided and the path stated at the command line. A r**eference sequence index file** should be included in the same directory as the FASTA genomic sequence, with the same name before the file extension (e.g. _chr9.fa_ and _chr9.fai_). [Rsamtools](https://bioconductor.org/packages/release/bioc/html/Rsamtools.html) can be used to generate index files using `indexFA(<PATH to chrN.fa>)`.

### Custom variant files

VCF files defined in the **VCF manifest file**, can be filtered for genomic range to reduce file size if required. The chromosome label in the `#CHROM` field must also be consistent with other fields. To change VCF files, the following bash commands can be used (assumes standard VCF file column order).

For instance, to change numeric (N) chromosome labels to chrN:

`(cat YOUR_VCF | grep ^# ; cat YOUR_SAME_VCF | grep -v ^# | awk '{print "chr"}' | tr ' ' '\t') >YOUR_OUTPUT_FILE`

To change chromosome label and filter for a range, use this awk command:

`awk '=="CHROMOSOME_YOU_WANT" && >START_COORDINATE && <END_COORDINATE {print "chr"}'`

`vcf_parse` warnings may be displayed when chromosome labels are not definfed in VCF headers, these can be safely ignored.  

Occasionally VCF files from genomic repositories list monomorphic variants, with the `ALT` field populated with `.` rather than a nucleotide the same as `REF`, such accessions will not be included in outputs and logs will display the following: `INFO:root:Skipping monomorphic variant at X:100`.

### Transcript features/annotations

GTF/GFF2 files can be used. One specific transcript must be supplied for an execution. _**GTF/GFF files should not contain multiple transcripts.**_

GTF files can be filtered for specific identifiers using [R](https://www.r-project.org/) with commands such as `dplyr::filter(GTF, grepl(ID, COLUMN)` and then using `write.table` used to make a tab-delimited text file (new GTF for input). The file extenstion can be `.txt`, VaLiAnT will recognise the format to be GTF/GFF2. 

If CDS-specific mutations are not required, then a GTF/GFF2 file need not be supplied, the frame calculations are an optional feature. 

CDS and UTR features are required. The last CDS feature gets extended by one codon to include STOP in computation. Whilst features other than CDS and UTR can be included and are loaded they are ignored for computation purposes. 

### Codon table with frequencies

The human codon frequency table is the default used in CDS-specific mutation actions are required. The format is comma-separated values (CSV):

* **Column1** = triplet code

* **Column2** = single letter amino acid symbol:  
  “STOP” rather than * is used for termination codons

* **Column3** = frequency value

* **Column4** = “RANKN”, ranking:   
  where; N= “T” (top), N= integer (2, 3, 4 etc, for 2nd, 3rd, 4th most frequent etc), N= “U” (unique, ATG[M] and TGG[W] in the default)



