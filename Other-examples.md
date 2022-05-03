### Examples

* [Identifying representative taxa on each side of a particular node](https://github.com/gavinmdouglas/POMS/wiki/Other-examples#identifying-representative-taxa-on-each-side-of-a-particular-node)


* [Visualizing FSNs and BSNs for a given function]()


### Identifying representative taxa on each side of a particular node

You can use the `node_taxa` function to get representative taxa on the left-hand and right-hand side of a specific node.

For instance, after running the [basic workflow example](https://github.com/gavinmdouglas/POMS/wiki/Basic-workflow) you could imagine that we were interested in determining the representative taxa underlying all BSNs and at all FSNs in the tree. You can see how one could do that based on the below code.

```R

ex_taxa_labels <- read.table("ex_taxa_labels.tsv.gz", header = TRUE, row.names = 1, sep = "\t")

node_taxa(in_tree=ex_tree_prepped, taxon_labels = ex_taxa_labels, node_label="n2", threshold=0.75)



### Visualizing FSNs and BSNs for a given function


