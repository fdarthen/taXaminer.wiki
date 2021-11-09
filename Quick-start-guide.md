Before starting, make sure to have MILTS installed and the database set up as described in chapter [Installation](https://github.com/fdhubert/MILTS/wiki/Installation).

MILTS handles user input via a config file. If you have your parameters set, you can run MILTS with
```
./MILTS.sh path/to/config.yml
```
To setup the config file follow these steps:
1. In your cloned MILTS directory you can find the default config file 'config.yml'. Make a copy of the file to a location of your choice to edit it.
2. The minimum data you need to run MILTS is the FASTA file of the assembly and the annotation in GFF3 format. Change the paths accordingly in the section 'Input and output options' and specifiy the output directory as well. Also state the NCBI taxon ID of the species you are examining and the path to the database for the taxonomic assignment at 'database_path'
3. To include coverage information, you need to provide at least one of read files, mapped reads in BAM format or a PBC (per base coverage) file 
   1. reads available -> state paths in 'read_paths' (if reads are paired end state as comma-separated list in brackets and set 'insert_size' as well)
   2. BAM available -> state path in 'bam_path'
   3. PBC available -> state path in 'pbc_path'  
 When using multiple coverage sets, number the parameter names by appending the suffix '\__X_' (e.g. 'bam_path_1')
4. Specifiy whether the query species should be excluded from taxonomic assignment or not in 'taxon_exclude'
5. The rest of the parameters you can leave as is. 

The basic parameters are now set and you are good to start MILTS. Start run with
```
./MILTS.sh path/to/config.yml
```
Note: as MILTS runs sequence alignment with Diamond there are quite some resources required, so it is advisable to run it on a cluster.

For details on additional options see [Configuration parameters](https://github.com/fdhubert/MILTS/wiki/Configuration-parameters). 
