./gene_info/
file 	description
summary.txt 	Lists the main assembly metrics (i.e. numbers as well as mean, SD, min and max of length, GC content and coverage) on contig and gene level
raw_gene_table.txt|.csv 	Contains all variables with values as they have been computed on the input data set (for detailed description of each variable, see this table
imputed_gene_table.txt|.csv 	The same as raw_gene_table.txt|.csv except for the variables 'c_genecovsd', 'c_genelensd', 'g_covdev_c', 'g_gcdev_c', 'g_lendev_c' which are rescaled to a range of 0 to 1
NaN (= missing) values are imputed with the mean of the respective variable
./PCA_and_clustering/
file 	description
variables_excluded_from_PCA_and_clustering.txt 	Lists all variables that were excluded from PCS analysis due to containing more than 30% NaN values
genes_excluded_from_PCA_and_clustering.csv 	Genes still containing NaNs after dropping variables and thus being excluded from the analysis
gene_table_coords.csv 	'raw_gene_table' with PCA coordinates of genes appended (required for 'plotting.R')
PCA_results/contribution_of_variables.png|.pdf 	Figure illustrating how much each variable contributes to the first two principal components
PCA_results/genes_and_variables.png|.pdf 	Biplot of variables (vectors) and genes (points) in the new coordinate system defined by the first two principal components. Transparency represents the amount of contribution to the principal components
PCA_results/pca_loadings.csv 	Table listing the loadings of the original variables (rows) on the computed principal components (columns)
PCA_results/pca_summary.csv 	Table listing standard deviation, proportion of explained variance and cumulative proportion of explained variance in the original data for each of the principal components
PCA_results/scree_plot.png|.pdf 	Scree plot visualising the amount of variance in the original data that is explained by each of the principal components (here: dimensions)
PCA_results/parallel_analysis.png|.pdf 	Only available if parallel analysis was performed on the principal components. Results of Horn’s parallel analysis: plotting random eigenvalues for the given number of PCs, adjusted and unadjusted eigenvalues, indicating which one were retained for the subsequent PCA
Clustering

In addition to the PCA results, the script will output one directory for each clustering approach. This means that, besides PCA_results, the script may output the directories

    DBSCAN_clustering
    hierarchical_clustering
    k-means_clustering
    model-based_clustering

By default, each clustering algorithm (except for DBSCAN) is run a few times with different parameters. For each of these runs, the following files will be output:

    *.png|pdf: Genes plotted in the new coordinate system defined by the first two principal components. Colours indicating to which cluster the genes are assigned.
    *.MILTS.csv: A table holding, for each gene, the raw_gene_table variables, together with a 34th and 35th column, providing its new coordinates and a 36th column, holding its cluster assignment. This is the MILTS report that should be provided with each annotated assembly.

The directory genes_by_cluster will, for each run, hold as many files as there are clusters. Each file lists the names of all genes that have been assigned to this cluster. There is an option to incorporate <clustering>.milts.csv into the original GFF file to create annotations.with_milts.<my_clustering>.gff which holds both annotation data and the MILTS report (see sections Additional Scripts).
./taxonomic_assignment/
file 	description
2D_plot_X_Y.png|.pdf 	Dot plot of genes according to the new PCA coordinates with color indicating their taxonomic assignment. Genes which taxon hit is in the <plot_grouping_rank> are merged into one group. Additionally, only the <num_groups_plot> most often occuring taxonomic assignments are plotted individually, all others are merged into the group 'Otherwise assigned'.
density_x|y|z.png|.pdf 	Shows the density in the dot plot of axis x, y and z. Grouping is similar to the one in 2D_plot*. Note: the density of a single dot can’t be computed. Thus, groups of single genes can not be displayed in the 1D density plots
3D_plot.html 	Interactive 3D version of dot_plot. With single-clicks on labels you can hide individual groups. Double-clicks hide every group except for the one that was clicked. Hovering over data points shows additional information. The subdirectory “3D_plot_files” holds additional files for this plot (important when working with MobaXterm for example)
gene_table_taxon_assignment.csv 	raw_gene_table with PCA coordinates for each gene and their taxonomic assignment appended 