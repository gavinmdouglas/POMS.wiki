### Table of contents

* [Identifying representative taxa on each side of a particular node](https://github.com/gavinmdouglas/POMS/wiki/Other-examples#identifying-representative-taxa-on-each-side-of-a-particular-node)

* [Visualizing FSNs and BSNs for a given function](https://github.com/gavinmdouglas/POMS/wiki/Other-examples#visualizing-fsns-and-bsns-for-a-given-function)

<br/>


### Identifying representative taxa on each side of a particular node

You can use the `node_taxa` function to get representative taxa on the left-hand and right-hand side of a specific node.

For instance, **after running the [basic workflow example](https://github.com/gavinmdouglas/POMS/wiki/Basic-workflow)** you could imagine that we were interested in determining the representative taxa underlying all BSNs in the tree. You can see how one could do an analysis like that with the below code.

```R
setwd("path/to/POMS/example_files/")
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


