## GFF source
The following information will be needed in the file containing the rule on how to parse gene and protein information from GFF file:
- source: 'source' tag in GFF to consider (2nd field)
- gene_tag: tag with which to identify genes (3rd field)
- fasta_header_type: type of feature where to find the header of the proteins in the FASTA in (3rd field)
- fasta_header_attr: attribute which corresponds to FASTA header of proteins
- gene_connection: how connection between gene and FASTA header can be drawn; available options are:
  - inline: FASTA header can be found in same feature as the gene -> fill in 'gene_attr'
  - parent/child: connection can be drawn via Parent attribute or alike -> fill in 'parent_child_types' and 'parent_child_attr'
- gene_attr: in which attribute in the line of 'fasta_header_type' can the gene ID be found (gene ID = attribute 'ID' in lines with 'gene_tag')
- parent_child_types: which features to parse for the parent/child connection
- parent_child_attr: which attribute is the 'child attribute' and which is the 'parent attribute' 
  - state as dictionary like this: {parent: Parent, child: ID}

File setup: information each line by line, identifier and information separated by ':'

## PCA variables
The following variables are computed for each gene and any combination of these can be used in the PCA:

 
