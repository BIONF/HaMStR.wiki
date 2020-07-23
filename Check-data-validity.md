Normally all data come together with *HaMStR-oneSeq* and data resulted from `bin/addTaxonHamstr.py` or `bin/addTaxaHamstr.py` are ready to use. However, if you manually add taxa into HaMStR, you should check for their validity by running this command:

```
python3 bin/checkDataHamstr.py [-g GENOMEDIR] [-b BLASTDIR] [-w WEIGHTDIR]
```
`GENOMEDIR`, `BLASTDIR` and `WEIGHTDIR` are only needed if they are not placed in the same directory of the installed *HaMStR-oneSeq*.

This script will check for:
* valid folder name (must not contain PIPE, space or some other special characters)
* valid fasta file (no space/tab allowed, no special characters or numbers in the sequences, each sequence must be written in single line)
* missing annotations (all taxa present in *genome_dir* and *blast_dir* must have annotations in *weight_dir*)
* missing or duplicated NCBI taxonomy IDs

You will have options to process the fasta files if they are not in the right format, such as delete special characters in the sequences, or replace them with "X", or convert multi-line sequences into single-line sequences.