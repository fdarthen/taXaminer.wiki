

    genomic FASTA file
        nucleotide sequence of your assembly divided in contigs/scaffolds
    GFF3 file
    proteins FASTA file (optional)
        peptide sequences of all protein coding genes in your data set
        can be extracted within the MILTS pipeline using the tool gffread (see section Configuration)
    coverage information (optional, but recommended)
        MILTS can run without coverage information
        if you wish to include it, you need one of the following:
            per base coverage (PBC) file
                tab-separated file with 3 columns
                    contig/scaffold name
                    position in the contig/scaffold (i.e. base number, starting with 1)
                    coverage at the given position
                you can pass multiple PBC files (see section Configuration)
            raw read FASTA files
                forward and backward or unpaired raw read files
                a pipeline to generate the PBC file from the unmapped read files is provided with ./additional_scripts/compute_pbc.sh (see section Additional Scripts)
                you can also choose to automatically compute the PBC when running MILTS (see section Configuration)
            mapping file (BAM format)
                sorted and indexed
                the bedtools command 'genomecov' with option -d can be used to generate the PBC based on the BAM file or use ./additional_scripts/compute_pbc.sh (see section Additional Scripts)
    config file
        YAML format

