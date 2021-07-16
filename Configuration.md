Arguments and optional functions are configured on the command line.  

**Required arguments:**

* `OLIGO_INFO`   
  File path of the targeton file

* `REF_FASTA`   
  File path of the target reference genomes

* `OUTPUT`   
  File path for where generate files are to be stored (_should already exist_)

* `SPECIES` and `ASSEMBLY`   
  Text strings which will be reported in oligonucleotide metadata

**Optional arguments:**

Optional functions that VaLiAnT can run are listed in the [README](https://github.com/cancerit/VaLiAnT/tree/main/README.md). For options with a flag format, typing the option into the command line execution script will run the function. Options that require additional information to run are:

* `--codon-table [PATH to CSV codon table]`   
  This option only needs to be stated if a codon table other than the default is required.

* `--gff [PATH to GTF/GFF2 transcript annotation file]`   
  Transcript annotation file should contain CDS and UTR features for one transcript.

* `--pam [PATH to PAM protection VCF file]`  
  VCF file for PAM protection edits.

* `--vcf ${PATH to custom variant manifest file}`
* CSV manifest file should contain file paths to custom variant VCF files and optional vcf_alias and vcf_id_tag for metadata inclusion if required.

* `--adaptor-5 NNNNN`    
  Input required adaptor sequence at the command line.

* `--adaptor-3 NNNNN`    
  Input required adaptor sequence at the command line.

* `--max-length integer`
  Input required maximum length integer at the command line.

* `--log`    
  Default log level will be WARNING. For alternative levels, type log level numeric integer value after `--log`. (See official documentation of the [Python logging module](https://docs.python.org/3.7/library/logging.html#levels).  
