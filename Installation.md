Installation

You can get the code at my github
anaconda

To create the anaconda (version 3) environment 'milts' with all dependencies installed run:

. ./setup_conda.sh

non-anaconda

The script 'setup.sh' installs Python and R packages into their respective default installation (see Dependencies for details on version requirements). Additional tools will be installed into the directory 'path/to/MILTS/tools/'. Run setup script with:

. ./setup.sh

Database

The script 'setup_db.sh' downloads the files for the NCBI non-redundant DB and generates the Diamond formatted version 'nr_taxonomy.dmnd' in the working directory. Run the script with:

. ./setup_db.sh

A pre-formatted version of the NCBI NR database is available here: /share/gluster/Databases/NCBI/nr_taxonomy.dmnd Or for Diamond version 2.0.11 here: /share/gluster/NOTLOESUNG/freya/NCBI/nr_prot_dmnd-v2-0-11.dmnd

If you want to configure a database for Diamond yourself, run this code:

diamond makedb --in "path/to/sequences.fasta" -d "path/to/output/nr_taxonomy.dmnd"

Note: set the number of threads to be used with option '-p', otherwise Diamond will use all threads available
Dependencies

Detailed list of dependencies

    operating system: Unix-based
    Python (version 3.6.1 or higher)
        packages:
            sys
            numpy
            scipy
            itertools
            Bio.Seq
            yaml
            taxopy
    R (version 4.0.1 or higher)
        packages:
            factoextra
            stats
            data.table
            ggplot2
            plotly
            htmlwidgets
            paran
            mclust
            dbscan
            yaml
            Biostrings
    Diamond (v)
    gffread (v0.12.1)
    orca
    samtools
    bedtools
    Bowtie2
    Database:
        NCBI non-redundant protein database
        taxdmp
        prot2accesion

