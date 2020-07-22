*(Currently only available for internal use!)*

We provide a central installation of _HaMStR-oneSeq_ that you can directly use with your data. To use this, you must however have all the dependencies ready on your computer. You can install these libraries/tools using the script `HaMStR/install_lib.sh`.

The same as the standalone version, you still need a **genome_dir(\*)** folder, where all of your taxa of interest should be found, a **blast_dir(\*)** folder, where the blast DBs of taxa that should be included in the core sets are stored, as well as a **weight_dir(\*)** folder, where the annotation of all taxa in **genome_dir** and **blast_dir** are present in case you want to use *FAS* with *HaMStR-oneSeq*. These data must also follow the format of _HaMStR-oneSeq_. The easiest way to create the data from your genome files is using our scripts `HaMStR/bin/addTaxonHamstr.py` or `HaMStR/bin/addTaxonHamstr.py` using [this instruction](https://github.com/BIONF/HaMStR/wiki/Add-new-taxa-to-HaMStR). 

*(\*) Hint: If you find **genome_dir**, **blast_dir** and **weight_dir** sound not good, you can rename them to anything you want :-)*

We prepare also the ready-to-use data for some taxa. Please make use of them before waisting time for creating them again.

The usage of the central version of *HaMStR-oneSeq* is not much different than the standalone version, you just need to specify these options to your own directories:

- `-hmmpath=/path/to/your/core_orthologs`
- `-searchpath=/path/to/your/genome_dir`
- `-blastpath=/path/to/your/blast_dir`
- `-weightpath=/path/to/your/weight_dir`
- `-output=/path/to/your/output_directory`

Otherwise, *HaMStR-oneSeq* will use the default directories, which are located within the installed HaMStR folder.