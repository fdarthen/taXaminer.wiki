- genomic FASTA file
  - nucleotide sequence of your assembly divided in contigs/scaffolds
- GFF3 file
- proteins FASTA file (optional)
  - protein sequences for all protein coding genes in your data set
  - can be extracted within MILTS pipeline using the tool gffread (see [Configuration parameters](https://github.com/fdhubert/MILTS/wiki/Configuration-parameters))
- coverage information (optional, but recommended)
  - MILTS can run with or without coverage information
  - if you wish to include it, you need one of the following (see [Configuration parameters](https://github.com/fdhubert/MILTS/wiki/Configuration-parameters) and [Additional information](https://github.com/fdhubert/MILTS/wiki/Additional-information) for details):
    - per base coverage (PBC) file: tab-separated file with 3 columns (scaffold name, base number and coverage at given position) \
      multiple PBC files are possible
    - mapping file (BAM format): sorted and indexed \
    the bedtools command 'genomecov' with option -d can be used to generate the PBC based on a BAM file or use ./additional_scripts/compute_pbc.sh (see Additional information [TODO])    
    - raw read FASTA files: forward and backward or unpaired raw read files \
    a pipeline to generate the PBC file from the unmapped read files is provided with ./additional_scripts/compute_pbc.sh (see section Additional Information [TODO]) \\
    you can also choose to automatically compute the PBC when running MILTS         
- config file
  - YAML format

