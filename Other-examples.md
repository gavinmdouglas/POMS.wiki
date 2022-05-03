### Table of contents

* [Identifying representative taxa on each side of a particular node](https://github.com/gavinmdouglas/POMS/wiki/Other-examples#identifying-representative-taxa-on-each-side-of-a-particular-node)

* [Visualizing FSNs and BSNs for a given function](https://github.com/gavinmdouglas/POMS/wiki/Other-examples#visualizing-fsns-and-bsns-for-a-given-function)

<br/>


### Identifying representative taxa on each side of a particular node

You can use the `node_taxa` function to get representative taxa on the left-hand and right-hand side of a specific node.

For instance, **after running the [basic workflow example](https://github.com/gavinmdouglas/POMS/wiki/Basic-workflow)** you could imagine that we were interested in determining the representative taxa underlying all BSNs in the tree. You can see how one could do an analysis like that with the below code.

```R
setwd("path/to/POMS/example_files/")

library(POMS)
```

Read in example taxa labels (part of POMS GitHub repository). This table needs to contain taxonomic levels as column names (e.g., Kingdom, Class...) and the tip labels of tree as the row names. The exact taxonomic labels do not matter: all that matters is that they are ordered from broadest (e.g., Kingdom) to narrowest (e.g., Species).

```R
ex_taxa_labels <- read.table("ex_taxa_labels.tsv.gz", header = TRUE, row.names = 1, sep = "\t")
```

This is what the top of this example taxa labels file looks like:

```R
head(ex_taxa_labels)
#                   Kingdom        Phylum       Class         Order             Family       Genus
# SRR5558051_bin.9 Bacteria Bacteroidetes Bacteroidia Bacteroidales Porphyromonadaceae Odoribacter
# ERR321543_bin.17 Bacteria Bacteroidetes Bacteroidia Bacteroidales Porphyromonadaceae Odoribacter
# 18048_2_90       Bacteria Bacteroidetes Bacteroidia Bacteroidales Porphyromonadaceae Odoribacter
# GCF_000243215    Bacteria Bacteroidetes Bacteroidia Bacteroidales Porphyromonadaceae Odoribacter
# GCF_900091655    Bacteria Bacteroidetes Bacteroidia Bacteroidales Porphyromonadaceae Odoribacter
# GCF_001487125    Bacteria Bacteroidetes Bacteroidia Bacteroidales Porphyromonadaceae        <NA>
```

Get vector of all BSN labels in output (note that this assumes that the [basic workflow example](https://github.com/gavinmdouglas/POMS/wiki/Basic-workflow)** was already run in this environment)
```R
all_BSNs <- names(POMS_out$BSNs)

all_BSNs
# [1] "n1"  "n2"  "n13" "n17" "n18" "n20" "n32" "n46"
```

Here is an example of how to run node_taxa for the first BSN listed. The threshold option correspond to the proportion of tips that must share the label for it to be considered representative. The combine_labels flag indicates that the full taxonomic lineage should be concatenated. I.e., all higher lineages will be added to the output labels, rather than just the label at the representative taxonomic level.

```R
node_taxa(in_tree = POMS_out$tree,
          taxon_labels = ex_taxa_labels,
          node_label = "n1",
          threshold = 0.75,
          combine_labels = TRUE)

# [1] "Bacteria; Bacteroidetes; Bacteroidia; Bacteroidales; Porphyromonadaceae (Family)"
# [2] "Bacteria; Bacteroidetes; Bacteroidia; Bacteroidales; Porphyromonadaceae (Family)"
```

The output is the full taxonomic string for the representative taxa on the left and right-hand side of the node (note that which is left vs right is arbitrary). As is often the case when looking at representative taxa underlying nodes, it's often quite broad (family-level in this case) and also very similar on both sides of the node (or identical, as is the case here!). This was one motivating factor for why we wanted to add microbial functions into the balance tree framework by making POMS: identifying BSNs on their own often is not very biologically informative.
<br/>
<br/>


### Visualizing FSNs and BSNs for a given function

The key POMS output corresponds to counts of different node types in an input phylogenetic tree. It can be helpful to visualize how these nodes are distributed across the phylogenetic tree, at least for a handful of functions of interest.

One way to do this is with the [ggtree](http://bioconductor.org/packages/release/bioc/html/ggtree.html) R package, which is an extremely useful tool. If you use ggtree, please make sure to cite the [paper](https://doi.org/10.1111/2041-210X.12628). 

You can see how to make quick visualizations based on the output of POMS_pipeline below. As above, this assumes that you have already run  the [basic workflow example](https://github.com/gavinmdouglas/POMS/wiki/Basic-workflow)** in this R environment.

```R
library(POMS)
library(ggplot2)
library(ggtree)
```

As a reminder, this is what the key results table looks like for that really quick example:
```R
t(POMS_out$results)

#                        K07106 K02036
# num_FSNs                    4 5.0000
# num_FSNs_group1_enrich      2 5.0000
# num_FSNs_group2_enrich      1 0.0000
# num_FSNs_at_nonBSNs         1 0.0000
# multinomial_p               1 0.0272
# multinomial_corr            1 0.0544
```

Let's imagine we want to plot the distribution of the different categories of FSNs for function K07106 across the phylogenetic tree, as well as other nodes of interest, such as BSNs not intersecting with FSNs, and tested nodes that were never significant. This can all be done with the `prep_func_node_info` function (for details type `?prep_func_node_info`).

In addition, optionally we could label nodes with representative taxa. This gets messy with large tree, but nonetheless is useful in some cases. Note that this requires taxa labels in the same format as described in the [Identifying representative taxa on each side of a particular node](https://github.com/gavinmdouglas/POMS/wiki/Other-examples#identifying-representative-taxa-on-each-side-of-a-particular-node) example.

Again, `POMS_out` in the below code is assumed to be present in your output after running the [basic workflow example](https://github.com/gavinmdouglas/POMS/wiki/Basic-workflow)**.

```R
taxa_table <- read.table("ex_taxa_labels.tsv.gz", header = TRUE, sep = "\t", row.names = 1)

K07106_node_info <- prep_func_node_info(POMS_output = POMS_out,
                                        func_id = "K07106",
                                        taxa_table = taxa_table,
                                        full_taxon_label = FALSE)

# This is what this object contains:
K07106_node_info

# $prepped_tree
# 
# Phylogenetic tree with 60 tips and 59 internal nodes.
# 
# Tip labels:
#   SRR5558051_bin.9, ERR321543_bin.17, 18048_2_90, GCF_000243215, GCF_900091655, GCF_001487125, ...
# Node labels:
#   Porphyromonadaceae (Family) / Porphyromonadaceae (Family), Odoribacter (Genus) / Butyricimonas (Genus), , , , , ...
# 
# Rooted; includes branch lengths.
# 
# $tested_nodes_i
#  [1]  61  62  73  77  78  80  85  92  93 106
# 
# $all_FSNs_i
# [1] 78 80 61 93
# 
# $all_BSNs_i
# [1]  61  62  73  77  78  80  92 106
# 
# $FSNs_group1_enrich_i
# [1] 78 80
# 
# $FSNs_group2_enrich_i
# [1] 61
# 
# $FSNs_at_nonBSNs_i
# [1] 93
# 
# $BSNs_at_nonFSNs_i
# [1]  62  73  77  92 106
```

The integers printed to console above correspond to the node indices of each category. E.g., node #93 is the only FSN that was identified at a node that was not a BSN.

This is a convenient format for annotating nodes when plotting a tree with ggtree. This is one example of how you might want to visualize the data:

```R
ggtree(K07106_node_info$prepped_tree, layout  =  "rectangular", branch.length = "branch.length") +
  geom_nodepoint(aes(subset = (node %in% K07106_node_info$tested_nodes)), color = "black", fill = "white", alpha = 1, size = 10, pch = 22) +
  geom_nodepoint(aes(subset = (node %in% K07106_node_info$FSNs_group1_enrich_i)), color = "black", fill = "red", alpha = 0.3, size = 10, pch = 22) +
  geom_nodepoint(aes(subset = (node %in% K07106_node_info$FSNs_group2_enrich_i)), color = "black", fill = "blue", alpha = 0.3, size = 10, pch = 22) +
  geom_nodepoint(aes(subset = (node %in% K07106_node_info$FSNs_at_nonBSNs_i)), color = "black", fill = "grey", alpha = 0.75, size = 10, pch = 22) +
  geom_nodepoint(aes(subset = (node %in% K07106_node_info$all_BSNs_i)), color = "black", fill = "black", alpha = 0.75, size = 6, pch = 21) +
  geom_nodepoint(aes(subset = (node %in% K07106_node_info$BSNs_at_nonFSNs_i)), color = "black", fill = "grey", alpha = 0.75, size = 6, pch = 21) +
  geom_nodelab(hjust = -0.1, vjust = 0.5)
```

<img src="https://github.com/gavinmdouglas/POMS/blob/main/images/ggtree_ex1.png" width=700/>

In this example, all tested nodes are annotated with squares (i.e., all nodes lacking a square at all were considered negligible and were ignored by the pipeline).

The square colour represents whether it is a FSN or not, and what type of FSN if it intersects with a BSN. The presence and circle colour represent the different BSN types.

Specifically:
* Square present: Node tested
* White square: Non-FSN
* Grey square: FSN at node, but no BSN
* Red square: FSN at node, and enrichment is in taxa relatively more abundant in group 1 samples
* Blue square: FSN at node, and enrichment is in taxa relatively more abundant in group 2 samples
* Missing circle: Non-BSN
* Grey circle: BSN at node, but no FSN
* Black circle: BSN at node and also a FSN

This is just one way that I believe is reasonable to visualize this data and you may find you prefer a different annotation system.

There are also many different ways you can create plots with ggtree. For instance, you might instead prefer a circular tree, while ignoring branch lengths and node labels:

```R
ggtree(K07106_node_info$prepped_tree, layout  =  "circular", branch.length = "none") +
  geom_nodepoint(aes(subset = (node %in% K07106_node_info$tested_nodes)), color = "black", fill = "white", alpha = 1, size = 10, pch = 22) +
  geom_nodepoint(aes(subset = (node %in% K07106_node_info$FSNs_group1_enrich_i)), color = "black", fill = "red", alpha = 0.3, size = 10, pch = 22) +
  geom_nodepoint(aes(subset = (node %in% K07106_node_info$FSNs_group2_enrich_i)), color = "black", fill = "blue", alpha = 0.3, size = 10, pch = 22) +
  geom_nodepoint(aes(subset = (node %in% K07106_node_info$FSNs_at_nonBSNs_i)), color = "black", fill = "grey", alpha = 0.75, size = 10, pch = 22) +
  geom_nodepoint(aes(subset = (node %in% K07106_node_info$all_BSNs_i)), color = "black", fill = "black", alpha = 0.75, size = 6, pch = 21) +
  geom_nodepoint(aes(subset = (node %in% K07106_node_info$BSNs_at_nonFSNs_i)), color = "black", fill = "grey", alpha = 0.75, size = 6, pch = 21)

```

<img src="https://github.com/gavinmdouglas/POMS/blob/main/images/ggtree_ex2.png" width=700/>
