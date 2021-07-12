We have designed Saturation Prime Editing libraries to saturate the coding sequence and flanking intronic sequence of BRCA1 exon 2. The sequence is covered by using two pegRNAs with variant harbouring RTT regions. pegRNA_a and pegRNA_b have an RTT of 47bp and 49bp respectively. Together the RTT regions cover the 54bp CDS of BRCA1 exon2 and 4bp flanking intron 5' and 3' of the CDS. The following sequences were used:

**pegRNA_a**

```
gRNA_a  TGCTAGTCTGGAGTTGATCA
PBS_a   TCAACTCCAGACT
RTT_a   TTACTTGCAAAATATGTGGTCACACTTTGTGGAGACAGGTTCCTTGA
```

**pegRNA_b**

```
gRNA_b  AAACTTACTTGCAAAATATG
PBS_b   ATTTTGCAAGTAA
RTT_b   CTAGTCTGGAGTTGATCAAGGAACCTGTCTCCACAAAGTGTGACCACAT
```

GRCh38 coordinates were entered into input targeton and PAM protection files. `ref_start` and `ref_end` in the targeton file are coordinates for RTT start and RTT end. `r2_start` and `r2_end` in the targeton file are coordinates for a CDS-specific (frame-considered) range within the targeton range.

A PAM protection and protospacer synonymous mutation were defined for pegRNA_a and a PAM protection synonymous mutation for sgRNA_b; mutations are in the r2 range for both pegRNA_a and pegRNA_b.

The transcript GTF file (for ENST00000357654.9), genomic sequence reference file (FASTA and index), custom VCF manifest (and defined VCF files), are not changed from a standard SGE library design approach.

`adapter-5` was used to the append the following segments 5' of the RTT targeton (5'-3' order):

- P5 primer binding sequence
- Type IIS restriction enzyme cohesive end for Golden Gate Assembly
- sgRNA spacer
- pegRNA scaffold

`adapter-3` was used to the append the following segments 3' of the RTT targeton (5'-3' order):

- Primer Binding Site (PBS)
- Type IIS restriction enzyme cohesive end for Golden Gate Assembly
- P7 primer binding sequence

After synthesis of the oligonucleotide library, the following cloning process could be performed:

1. Use P5 and P7 primers to amplify all oligonucleotides en masse to increase starting material for cloning.

2. Use targeton specific AmpF and AmpR primers in order to:

    1. amplify specific targeton from an oligonucleotide pool (potentially from a pool of many targetons targeting different loci in the same gene or other genes)
    2. add cloning adapters*

3. Clone amplicons into PCR linearized or digested ‘pU6-pegRNA-GG’ – Addgene #132777 (Anzalone et al., 2019) using either Gibson or Golden Gate Assembly.

*AmpF and AmpR can contain plasmid sequence at the 5' ends to allow for Gibson Assembly. This PCR appended plasmid sequence can also contain type IIS restriction enzyme recognition sites (5' of the enzyme cohesive end sequence in the amplicon), the amplicon could then be digested with the enzyme, in this case BsaI, together with the pU6-pegRNA-GG plasmid and ligated using Golden Gate. Alternatively pU6-pegRNA-GG could be linearized using PCR primers that are the reverse complement of AmpF and AmpR and ligated using Gibson Assembly.

AmpR and AmpR generically could be:

```
AmpF   5' [Plasmid sequence for Gibson]-[Enzyme cohesive end]-[part of sgRNA-spacer sequence] 3'
AmpR   5' [Plasmid sequence for Gibson]-[Enzyme cohesive end]-[part of PBS sequence]          3'
```

Full primer sequence for pegRNA_a example:

```
AmpF   5' tgtggaaaggacgaaa-[CACC]-[GTGCTAGTCTG]  3'
AmpR   5' gcggcccaagcttaaa-[AAAA]-[AGTCTGGAGTTG] 3'
```

The pegRNA_a RTT library contains 454 unique sequences, and the pegRNA_b 483. Sequences longer than 250bp were excluded using the `max-length` feature.

Input and output files together with command line script are available [here](https://github.com/cancerit/VaLiAnT/tree/main/examples/sge_prime_editing).

![pegRNA](https://github.com/cancerit/VaLiAnT/blob/release/2.0.0/examples/images/wiki/peg_rna.png)

**pegRNA design schematic**: pegRNAs are constructed in three major segments; the 5'-append, the variant containing RTT and the 3'-append (grey annotation segments). Nucleotides are shown in black with PAM/protospacer protection edits in red font and the Cas9 nickase site in blue font.

The RTT is a targeton that is split into r1 and r2 regions for pegRNA_a and r2 and r3 regions for pegRNA_b (r1 and r3 (blue) are flanking intron and r2 is CDS (red)). The RTT is the ‘antisense’ orientation for pegRNA_a as the sgRNA sequence is ‘sense’ and the converse for pegRNA_b (therefore ‘revcomp-minus-strand’ feature would be run for pegRNA_b but not pegRNA_a). The Primer Binding Site (PBS, dark green) is the reverse complement of the spacer sequence (orange), the RTT/PBS region which overlaps the sgRNA binding site is shown by the sgRNA_ex_a/b (yellow) annotations. P5 and P7 sequences for generic amplification are highlighted in light blue. Primers (amp_f/r) for the amplification of the library from an oligonucleotide pool are shown in light green. Type IIS (e.g. BsaI) restriction enzyme cohesive ends for Golden Gate assembly (for subsequent downstream cloning into an expression vector) are highlighted in pink, the restriction enzyme recognition sites can be appended by PCR using AmpF and AmpR – this sequence could also be used for Gibson Assembly. The generic pegRNA scaffold sequence is annotated in white.