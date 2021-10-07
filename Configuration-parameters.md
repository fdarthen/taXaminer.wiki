# Input and output options

- `gff_path` 	path to GFF file
- `fasta_path` 	path to genomic FASTA file  
- `pbc_paths` 	comma-separated list of paths to files specifying the coverage per base (PBC files)
  - either file(s) exist(s) or can one by one be generated within the pipeline (set 'compute_pbc' to “TRUE”, first path in the list will be used as output path)
  - example: “./example/test.pbc.txt”,“./example/test.pbc_2.txt”
- `proteins_path` 	path to FASTA file containing the protein sequences
  - either  file exists or can be generated within the pipeline (set 'extract_proteins' to “TRUE”)
- `reads`	path to read file(s) in FASTA format
  - paired reads: state paths as comma-separated list
- `insert_size`	 average insert size for paired reads (200bp radius will be searched; default will work for standard Illumina protcols)
- `bam`	path to BAM file
- `output_path` 	path to output directory

- `taxon_id` 	NCBI taxonomy ID of the query species
- `output_pdf: TRUE/FALSE`	save plots in PDF format
- `output_png: TRUE/FALSE` 	save plots in PNG format

- `database_path` 	path to the diamond-formatted NCBI NR protein database (set this up according to the instructions in Installation)
- `include_coverage: TRUE/FALSE` 	include coverage information in the analysis
- `include_pseudogenes: TRUE/FALSE` 	include pseudogenes in the analysis
- `compute_coverage: TRUE/FALSE` 	compute the per base coverage file ('pbc_paths') based on the files provided in 'reads' or 'bam'
- `extract_proteins: TRUE/FALSE` 	automatic generation of 'proteins_path' file based on genomic FASTA and GFF
- `compute_tax_assignment: TRUE/FALSE` 	run sequence similarity search for protein products of genes with Diamond
- `taxon_exclude: TRUE/FALSE`	allow self-hits in similarity search (query taxon is either in- or excluded)
- `update_plots: TRUE/FALSE` 	update plots only 
- `input_variables` 	variables to be used for the PCA
  - list of variables separated by ',', no spaces, whole list put in quotes ('“ ”')
  - default:“c_name,c_num_of_genes,c_len,c_genelenm,c_genelensd,g_len,g_lendev_c,g_abspos,g_terminal,c_cov,c_covsd,g_cov,g_covsd,g_covdev_c,c_pearson_r,g_pearson_r_o,g_pearson_r_c”
- `perform_parallel_analysis: TRUE/FALSE` 	perform parallel analysis to determine the best number of principal components to be retained (overwrites 'num_pcs')
- `num_pcs` 	number of principal components to be retained for clustering and plotting (overwritten when 'perform_parallel_analysis' = TRUE)
 - set number to at least 3 to genereate interactive 3D plot 
- `coverage_cutoff_mode` 	coverage cutoff modes to exclude genes with abnormal coverage. Options:
  - “default” → all genes are used in PCA
  - “contamination” → only genes with coverage below the median are used for PCA
  - “transposons” → ony genes with coverage above the median are used in PCA

- `perform_kmeans: TRUE/FALSE` 	perform k-means clustering
- `kmeans_k: k/"default"` 	number of clusters to generate with k-means clustering 
  - “default” → clustering reports for k = 2, 3 and 4
  - “k” → custom number of clusters, i.e. k cluster
- `perform_hclust: TRUE/FALSE` 	perform hierarchical clustering
- `hclust_k: k/"default"` 	number of clusters to generate with hierarchical clustering 
  - “default” → clustering reports for 2, 3 and 4 groups
  - “k” → custom number of clusters, i.e. k cluster
- `perform_mclust: TRUE/FALSE` 	perform model-based clustering
- `mclust_k: k/"default"/"BIC"` 	number of clusters to generate with model-based clustering 
  - “default” → clustering reports for 2, 3 and 4 groups
  - “BIC” → optimal number of clusters based on Bayesian Information Criterion will be automatically chosen
  - “k” → custom number of clusters, i.e. k cluster
- `perform_dbscan 	number of clusters to generate with DBSCAN clustering 
- `dbscan_groups`	number of clusters to generate with DBSCAN clustering
  - “default” → six runs of DBSCAN with different parameter combinations of epsilon and minimum number of points
  -  “custom” → customize epsilon and minimum number of points; specify 'custom_eps' and 'custom_minPts', e.g. 
- `custom_eps` 	custom value for epsilon in DBSCAN clustering 
- `custom_minPts` 	custom minimum number of points in DBSCAN clustering 


- `num_groups_plot` 	number of distinct groups to display in the plots
the most abundant taxonomic assignments are picked, additional ones are merged into “Otherwise assigned”
options: either a specific number or “all” to display every group
- `merging_labels` 