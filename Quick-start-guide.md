## Installation

1. Clone the repository
```
git clone https://github.com/fdhubert/taXaminer.git
```
2. Go to the taXaminer directory and setup the conda environment 'taxaminer' 
```
./setup_conda.sh
```
## Running the analysis
1. Make a copy of the default config file 'config.yml' from the taXaminer directory
2. Adjust the following parameters to your data:
```
fasta_path: "path/to/assembly.fasta" # path to assembly FASTA
gff_path: "path/to/assembly.gff" # path to GFF
output_path: "path/to/output_directory/" # directory to save results to
taxon_id: "<NCBI taxon ID>" # NCBI Taxon ID of query species
database_path: "path/to/database.dmnd" # path to database for protein alignment
```
3. To include coverage information, add paths for one of the following parameters:
```
pbc_path_1: "path/to/pbc.txt" # path to PBC file; omit to use default location in output directory
bam_path_1: "path/to/mapping.bam" # path to BAM; file; omit to use default location in output directory
read_paths_1: ["path/to/read_file_1.fa","path/to/read_file_2.fa"] # path to read file(s)
```


* Note: When using multiple coverage sets, duplicate the parameter you need and increase the number in the suffix
* Adjust the parameter `insert_size_X` if this size varies from the standard Illumina value for your paired end reads  
4. Run taXaminer on slurm using your config file
```
sbatch path/to/taxaminer.slurm path/to/config.yml
```

For details on additional options see [Configuration parameters](https://github.com/fdhubert/taXaminer/wiki/Configuration-parameters). 
