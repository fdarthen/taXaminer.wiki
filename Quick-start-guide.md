Before starting, please make sure to have MILTS installed and the database set up as described in chapter [Installation](https://github.com/fdhubert/MILTS/wiki/Installation).

MILTS handles user input via a config file. If you have your parameters set, you can run MILTS with
```
./MILTS.sh path/to/config.yml
```

But let's got through it step by step:
1. You have MILTS installed and the database set up as described in [Installation](https://github.com/fdhubert/MILTS/wiki/Installation)
2. In the MILTS directory you can find the default config file 'config.yml'. Make a copy of the file to a location of your choice to edit it.
3. The minimum information you need to run MILTS is the FASTA file of the assembly and the GFF. Change the paths accordingly in the section 'Input and output options' and set the output directory as well. Also state the NCBI taxon ID of the species your are examining.
- The following sections give options on which steps of the analysis to perform
4. Section 'Coverage options':
   1. run MILTS without coverage information? -> set 'include_coverage' to FALSE and continue with step 5 _or_
   2. run with coverage information? -> set 'include_coverage' to TRUE
   3. coverage information ready in per base coverage file format? -> set 'compute_coverage' to FALSE _or_
   4. coverage information not in per base coverage file format? -> set 'compute_coverage' to TRUE and set output location in 'pbc_paths'
      1. BAM file available? -> fill in path to BAM _or_
      2. read files available? -> state paths in 'reads' (if paired end data state as comma-separated list and set insert size)
5. Section 'Taxonomic assignment options':
   1. set 'compute_tax_assignment' to TRUE
   2. FASTA file with protein sequences of the assembly available? -> set 'extract_proteins' to FALSE and state file in 'proteins_path' _or_
   3. FASTA file of protein sequences not available? -> set 'extract_proteins' to TRUE and state path to store file to in 'proteins_path'
   4. set location for hit results from sequence similarity search in 'tax_assignment_path'
   5. state location of database in 'database_path'
   6. disable self-hits to query species? -> set 'taxon_exclude' to TRUE _or_
   7. allow self-hits to query species? -> set 'taxon_exclude' to FALSE
   8. set 'assignment_mode' to 'exhaustive'

The basic parameters are now set and you are good to start MILTS. Start run with
```
./MILTS.sh path/to/config.yml
```
Note: for the similarity search with Diamond there are quite some resources required, so it is advisable to run it on a cluster.

For details on additional options see [Configuration parameters](https://github.com/fdhubert/MILTS/wiki/Configuration-parameters). 
