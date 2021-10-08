### anaconda

To create the anaconda (version 3) environment 'milts' with all dependencies installed run:

```
. ./setup_conda.sh
```

The script also sets MILTS.sh as executable and downloads taxonomy information from NCBI (taxdmp.tar.gz)

### non-anaconda

The script 'setup.sh' installs Python and R packages into their respective default installation (see [Dependencies](https://github.com/fdhubert/MILTS/wiki/Installation#dependencies) for details on version requirements). Additional tools will be installed into the directory 'path/to/MILTS/tools/'. Run script with:

```
. ./setup.sh
```

The script also sets MILTS.sh as executable and downloads taxonomy information from NCBI (taxdmp.tar.gz)

## Database

The script 'setup_db.sh' downloads all required files to create a Diamond formatted version of the NCBI non-redundant protein database and creates it in the working directory. Run the script with:

```
. ./setup_db.sh
```

See the MILTS project page in the Dokuwiki for the location of the current, pre-formatted version of the NCBI-nr protein DB


## Dependencies

Detailed list of dependencies that will be installed with the above mentioned setup scripts:

* operating system: Unix-based
* Python (version 3.6.1 or higher)
   * packages: sys, numpy, scipy, itertools, Bio.Seq, yaml, taxopy (v0.8.0)
* R (version 4.0.1 or higher)
   * packages: factoextra, stats, data.table, ggplot2, plotly (v4.9.2.1), htmlwidgets (v1.5.2), paran, mclust, dbscan, yaml, Biostrings
* Diamond
* orca
* samtools
* bedtools
* optional:
   * Bowtie2
   * gffread (v0.12.1)
