## Input and output options

- `fasta_path` 	path to genomic FASTA file  
- `gff_path` 	path to GFF file
- `output_path` 	path to output directory
- `taxon_id` 	NCBI taxonomy ID of the query species

## Coverage options
- `include_coverage: TRUE/FALSE` 	include coverage information in the analysis
- `compute_coverage: TRUE/FALSE` 	compute the per base coverage file ('pbc_paths') based on the files provided in 'reads' or 'bam'
- `pbc_paths` 	comma-separated list of paths to files specifying the coverage per base (PBC files)
  - either file(s) exist(s) or can one by one be generated within the pipeline (set 'compute_pbc' to “TRUE”, first path in the list will be used as output path)
- `bam`	path to BAM file
- `reads`	path to read file(s) in FASTA format
  - paired-end reads: state paths as comma-separated list
- `insert_size`	 average insert size for paired-end reads (200bp radius will be searched; default will work for standard Illumina protocols)

## Taxonomic assignment options
- `compute_tax_assignment: TRUE/FALSE` 	run sequence similarity search for protein products of genes with Diamond
- `extract_proteins: TRUE/FALSE` 	automatic generation of protein FASTA file based on genomic FASTA and GFF; saved to 'proteins_path'
- `proteins_path` 	path to FASTA file containing the protein sequences
  - either  file exists or can be generated within the pipeline (set 'extract_proteins' to “TRUE”)
- `tax_assignment_path` 	hit file of sequence similarity search in database
- `database_path` 	path to diamond-formatted NCBI NR protein database (set this up according to the instructions in [Installation](https://github.com/fdhubert/MILTS/wiki/Installation))
- `taxon_exclude: TRUE/FALSE`	allow self-hits in similarity search (query taxon is either in- or excluded)
- `assignment_mode`	mode in which to perform similarity search
  - "exhaustive": default mode
  - "quick": mode to speed up similarity search [TODO: details (page) on this topic]
- `quick_mode_search_rank`	rank at which to create the subset of the database
- `quick_mode_match_rank`	rank which taxonomic assignment of genes has to reach to be accepted in first search

## Plot output options
- `update_plots: TRUE/FALSE` 	update plots only 
- `num_groups_plot: x/"all"` 	number of distinct taxonomic groups to display in the plots
  - "all": every taxonomic assignment is displayed
  - x: TODO
- `merging_labels` 	TODO
  - NCBI IDs
  - rank
  - rank-all
- `output_pdf: TRUE/FALSE`	save plots in PDF format
- `output_png: TRUE/FALSE` 	save plots in PNG format

## Gene info options
- `include_pseudogenes: TRUE/FALSE` 	include pseudogenes in the analysis
- `gff_source` 	TODO

## PCA options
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

## Clustering options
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
- `perform_dbscan: TRUE/FALSE` 	perform DBSCAN clustering 
- `dbscan_groups: "default"/"custom"`	number of clusters to generate with DBSCAN clustering
  - “default” → six runs of DBSCAN with different parameter combinations of epsilon and minimum number of points
  -  “custom” → customize epsilon and minimum number of points; specify 'custom_eps' and 'custom_minPts', e.g. 
- `custom_eps` 	custom value for epsilon in DBSCAN clustering 
- `custom_minPts` 	custom minimum number of points in DBSCAN clustering 


 