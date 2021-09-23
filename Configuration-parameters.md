Input/Output

gff_path 	path to the GFF file
fasta_path 	path to genomic FASTA file
pbc_paths 	list of paths to the files specifying the coverage per base (PBC files)
- put paths in quotes (“ ”), separate with ',' and put everything in squared brackets ('[ ]')
- example: [“./example/test.pbc.txt”,“./example/test.pbc_2.txt”]
- either this file exists, or it can be generated within the pipeline (set the bool 'compute_pbc' to “TRUE”, then the first path in the list will be used as output path)
proteins_path 	path to the FASTA file of peptide sequences
- either this file exists, or it can be generated within the pipeline (set the bool 'extract_proteins' to “TRUE” to enable this)
reads_1	path to paired reads FASTA file 1
reads_2	path to paired reads FASTA file 2
ins_size	insert size for paired reads
- Bowtie2 will search in an 200bp radius around the insert size
- if not stated, the default insert size which works for most Illumnia reads is used
reads_un	path to unpaired reads FASTA file
bam	path to BAM file
output_path 	path to the output directory
ATTENTION: must end with '\'!
taxon_hits_lca_path 	path to the LCA hits of the taxonomic assignment (based on the top 10% of all hits)
best_taxon_hit_path 	path to the best hits of the taxonomic assignment
tax_id 	NCBI taxonomy ID of the query species
output_pdf 	bool for saving plots in PDF format
“TRUE” → plots will be saved as PDF
“FALSE” → plots will not be saved as PDF
output_png 	bool for saving plots in PNG format
“TRUE” → plots will be saved as PNG
“FALSE” → plots will not be saved as PNG
General options
parameter 	description
nr_db_path 	path to the diamond-formatted NCBI NR protein database (set this up according to the instructions in Installation)
include_coverage 	bool for including coverage information in the analysis
“TRUE” → the 'pbc_paths' is/are used for coverage information
“FALSE” → coverage information is not used (you don't need to state any 'pbc_paths', uniform mock coverage of 1 is generated automatically)
include_pseudogenes 	bool for including pseudogenes in the analysis
“TRUE” → pseudogenes are included
“FALSE” → pseudogenes are skipped
compute_pbc 	bool for computing the per base coverage file ('pbc_paths') based on the files provided in 'reads_1', 'reads_2', 'reads_un' or 'bam'
“TRUE” → 'pbc_paths' file will be computed
“FALSE” → 'pbc_paths' file will not be computed
extract_proteins 	bool for automatic generation of 'proteins_path' file based on FASTA and GFF
“TRUE” → 'proteins_path' file will be automatically generated
“FALSE” → 'proteins_path' file will not be generated, thus this file must exist beforehand
compute_tax_assignment 	bool for running the taxonomic assignment of genes with Diamond
“TRUE” → genes will be taxonomically characterized with Diamond
“FALSE” → genes will not be taxonomically characterized; for plotting, the files 'taxon_hits_lca_path' and 'best_taxon_hit_path' must exist beforehand
taxon_exclude	bool for allowing self-hits or not
“TRUE” → query taxon is excluded from assignment
“FALSE” → self-hits to query taxon are allowed
only_plotting 	bool for running only the plotting script
“TRUE” → only the plots will be updated
“FALSE” → the whole pipeline will be executed (depending on your other configurations)
PCA options
parameter 	description
input_variables 	variables to be used for the PCA
- a list of variables separated by ',', no spaces, the whole list put in quotes ('“ ”')
-default:“c_name,c_num_of_genes,c_len,c_genelenm,c_genelensd,g_len,g_lendev_c,g_abspos,g_terminal,c_cov,c_covsd,g_cov,g_covsd,g_covdev_c,c_pearson_r,g_pearson_r_o,g_pearson_r_c”
perform_parallel_analysis 	bool for performing the parallel analysis to determine the best number of principal components to be retained
- overwrites 'num_pcs'
“TRUE” → parallel analysis will be performed
“FALSE” → parallel analysis will not be performed
num_pcs 	number of principal components to be retained for clustering and plotting
- overwritten by 'perform_parallel_analysis'
- if this number equals at least 3, an interactive 3D plot is generated
coverage_cutoff_mode 	coverage cutoff modes to exclude genes with abnormal coverage. 3 options:
“default” → all genes are used in PCA
“contamination” → only genes with coverage below the median are used for PCA
“transposons” → ony genes with coverage above the median are used in PCA
Clustering options
clustering methond 	should be performed? 	specify number of clusters
k-means 	no → perform_kmeans: “FALSE”
yes → perform_kmeans: “TRUE” 	kmeans_k: “default” → clustering reports for k = 2, 3 and 4
kmeans_k: “X” → custom number of clusters, i.e. X cluster
hierarchical clustering 	no → perform_hclust: “FALSE”
yes → perform_hclust: “TRUE” 	hclust_k: “default” → clustering reports for 2, 3 and 4 groups
hclust_k: “X” → custom number of clusters, i.e. X cluster
model based clustering 	no → perform_mclust: “FALSE”
yes → perform_mclust: “TRUE” 	mclust_k: “default” → clustering reports for 2, 3 and 4 groups
mclust_k: “BIC” → the optimal number of clusters based on the Bayesian Information Criterion will be automatically chosen
mclust_k: “X” → custom number of clusters, i.e. X cluster
DBSCAN 	no → perform_dbscan: “FALSE”
yes → perform_dbscan: “TRUE” 	dbscan_groups: “default” → six runs of DBSCAN with different parameter combinations of epsilon and minimum number of points
dbscan_groups: “custom” → customize epsilon and minimum number of points; specify custom_eps and custom_minPts, e.g. custom_eps: “0.3” and custom_minPts: “10”
Plotting options
parameter 	description
num_groups_plot 	number of distinct groups to display in the plots
- the most abundant taxonomic assignments are picked, additional ones are merged into “Otherwise assigned”
- options: either a specific number or “all” to display every group
merging_labels 