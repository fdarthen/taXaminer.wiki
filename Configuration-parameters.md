## Minimal required information

- `fasta_path` 	path to genomic FASTA file  
- `gff_path` 	path to GFF file
- `output_path` 	path to output directory
- `taxon_id` 	NCBI taxonomy ID of the query species
- `database_path` 	path to diamond-formatted NCBI NR protein database (set this up according to the instructions in [Installation](https://github.com/fdhubert/MILTS/wiki/Installation))

## Coverage options
- `include_coverage: TRUE/FALSE` 	include coverage information in the analysis or not
- `compute_coverage: TRUE/FALSE` 	compute per base coverage file ('pbc_paths') based on the files provided in 'reads' or 'bam'
- `pbc_paths` 	comma-separated list of paths to files specifying the coverage per base (PBC files)
  - either file(s) exist(s) or can one by one be generated within the pipeline (set 'compute_pbc' to "TRUE", first path in the list will be used as output path)
- `bam`	path to BAM file
- `reads`	path to read file(s) in FASTA format
  - paired-end reads → state paths as comma-separated list
- `insert_size`	 average insert size for paired-end reads (200bp radius will be searched; default [don't state anything] will work for standard Illumina protocols)

## Taxonomic assignment options
- `compute_tax_assignment: TRUE/FALSE` 	run sequence similarity search with longest representative protein of genes with Diamond
- `extract_proteins: TRUE/FALSE` 	automatic generation of protein FASTA file based on genomic FASTA and GFF; saved to 'proteins_path'
  - currently only possible with default GFF gene and CDS features!
- `proteins_path` 	path to FASTA file containing the protein sequences
  - either  file exists or can be generated within the pipeline (set 'extract_proteins' to "TRUE")
- `tax_assignment_path` 	hit file of sequence similarity search in database
- `taxon_exclude: TRUE/FALSE`	allow self-hits in similarity search (query taxon is either in- or excluded)
- `assignment_mode: "exhaustive"/"quick"`	mode in which to perform similarity search
  - "exhaustive" → default mode
  - "quick" → speed up of similarity search - genes with origin most likely in query species are identified by doing an inital search in small subset of database, other genes are then forwarded to search in whole database
- `quick_mode_search_rank`	rank at which to create the subset of the database for inital filtering search 
  - can be either taxonomic rank like phylum or order and is then based on query species or can be NCBI taxon ID
- `quick_mode_match_rank`	rank which taxonomic assignment of genes has to reach to be accepted in first search, i.e. be identified as belonging to the query species
  - can be either taxonomic rank like phylum or order and is then based on query species or can be NCBI taxon ID

## Plot output options
- `update_plots: TRUE/FALSE` 	update plots only 
- `num_groups_plot: x/"all"` 	number of distinct taxonomic groups to display in the plots
  - x → only x labels are displayed; taxonomic assignments are iteratively merged to higher ranks until number is exhausted
  - "all" → every taxonomic assignment is displayed
- `merging_labels: <NCBI IDs>/<rank>/<rank>-all` 	merging of taxonomic assignments can be manually influenced
  - NCBI IDs → comma-separated list of NCBI taxon IDs; taxonomic assignments are merged at each of these IDs (please make sure the IDs are not within the same lineage)
  - \<rank\> → a taxonomic rank; taxon to merge taxonomic assignments at will be inferred from rank for the query species
  - \<rank\>-all → a taxonomic rank with suffix '-all'; all taxonomic assignments will be generalized to this rank
- `output_pdf: TRUE/FALSE`	save plots in PDF format
- `output_png: TRUE/FALSE` 	save plots in PNG format

## Gene info options
- `include_pseudogenes: TRUE/FALSE` 	include pseudogenes in the analysis
- `gff_source: "default"/"maker"/"augustus_masked"/<path>` 	 select the source where gene and protein information will be picked from in the GFF; underlying is the information on how to match the FASTA headers of the proteins to the gene IDs
  - "default" → information about genes and proteins is retrieved from all gene, mRNA and CDS features
  - "maker" → source type "maker" is used
  - "augustus_masked" →  source type "augustus_masked" is used
  - \<path\> → create own rule on how to parse gene and protein information from GFF and match gene ID and FASTA header; see [Additional information](https://github.com/fdhubert/MILTS/wiki/Additional-information#gff-source) for details 

## PCA options
- `input_variables` 	variables to be used for the PCA
  - comma-separated list of variables, no spaces, whole list put in quotes ('" "')
  - default →  "c_name,c_num_of_genes,c_len,c_genelenm,c_genelensd,g_len,g_lendev_c,g_abspos,g_terminal,c_cov,c_covsd,g_cov,g_covsd,g_covdev_c,c_pearson_r,g_pearson_r_o,g_pearson_r_c"
  - see [Additional information](https://github.com/fdhubert/MILTS/wiki/Additional-information#pca-variables) for details on options
- `perform_parallel_analysis: TRUE/FALSE` 	perform parallel analysis to determine the best number of principal components to be retained (overwrites 'num_pcs')
- `num_pcs` 	number of principal components to be retained for clustering and plotting (overwritten when 'perform_parallel_analysis' = TRUE)
 - set number to at least 3 to genereate interactive 3D plot 
- `coverage_cutoff_mode: "default"/"contamination"/"transposons"` 	coverage cutoff modes to exclude genes with abnormal coverage
  - "default" → all genes are used in PCA
  - "contamination" → only genes with coverage below the median are used for PCA
  - "transposons" → ony genes with coverage above the median are used in PCA

## Clustering options
- `perform_kmeans: TRUE/FALSE` 	perform k-means clustering
- `kmeans_k: k/"default"` 	number of clusters to generate with k-means clustering 
  - "default" → clustering reports for k = 2, 3 and 4
  - k → custom number of clusters, i.e. k cluster
- `perform_hclust: TRUE/FALSE` 	perform hierarchical clustering
- `hclust_k: k/"default"` 	number of clusters to generate with hierarchical clustering 
  - "default" → clustering reports for 2, 3 and 4 groups
  - k → custom number of clusters, i.e. k cluster
- `perform_mclust: TRUE/FALSE` 	perform model-based clustering
- `mclust_k: k/"default"/"BIC"` 	number of clusters to generate with model-based clustering 
  - "default" → clustering reports for 2, 3 and 4 groups
  - "BIC" → optimal number of clusters based on Bayesian Information Criterion will be automatically chosen
  - k → custom number of clusters, i.e. k cluster
- `perform_dbscan: TRUE/FALSE` 	perform DBSCAN clustering 
- `dbscan_groups: "default"/"custom"`	number of clusters to generate with DBSCAN clustering
  - "default" → six runs of DBSCAN with different parameter combinations of epsilon and minimum number of points
  -  "custom" → customize epsilon and minimum number of points; specify 'custom_eps' and 'custom_minPts', e.g. 
- `custom_eps` 	custom value for epsilon in DBSCAN clustering 
- `custom_minPts` 	custom minimum number of points in DBSCAN clustering 


 