# Multiple-Sequence-Alignment-and-a-Phylogenetic-Tree
BRCA1 Multiple Sequence Alignment and Phylogenetic Tree
Objective
Compare BRCA1 protein sequences from nine species using multiple sequence alignment and construct a neighbour-joining phylogenetic tree.

Included species
Homo sapiens
Pan troglodytes
Gorilla gorilla gorilla
Macaca mulatta
Mus musculus
Rattus norvegicus
Canis lupus familiaris
Bos taurus
Arabidopsis thaliana
Arabidopsis is included as a distant outgroup.

Analysis method
Download reviewed UniProt protein sequences in FASTA format.
Remove sequence isoforms and retain one canonical BRCA1 sequence per species.
Align sequences using MUSCLE 3.8.31.
Construct a neighbour-joining tree using the BLOSUM62 substitution model.
Perform 500 bootstrap replications.
Export the tree as a PNG containing species labels and bootstrap percentages.
