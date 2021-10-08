- genomic FASTA file
  - nucleotide sequence of your assembly divided in contigs/scaffolds
- GFF3 file
- proteins FASTA file (optional)
  - protein sequences for all protein coding genes in your data set
  - can be extracted within MILTS pipeline using the tool gffread (see [Configuration parameters](https://github.com/fdhubert/MILTS/wiki/Configuration-parameters))
- coverage information (optional, but recommended)
  - MILTS can run with or without coverage information
  - if you wish to include it, you need one of the following:
    1. per base coverage (PBC) file: tab-separated file with 3 columns (scaffold name, base number and coverage at given position) \
      multiple PBC files are possible
    2. mapping file (BAM format): sorted and indexed \
    PBC needs to be computed, see Note below  
    3. raw read FASTA files: forward and backward or unpaired raw read files \
    PBC needs to be computed, see Note below  
    - Note: if you have a single dataset of coverage information, see [Configuration parameters](https://github.com/fdhubert/MILTS/wiki/Configuration-parameters) on how to include the computation of PBC (if required) within the MILTS pipeline; if you have multiple datasets, see [Additional information](https://github.com/fdhubert/MILTS/wiki/Additional-information#computing-the-pbc-file) for more information 
- config file
  - YAML format

