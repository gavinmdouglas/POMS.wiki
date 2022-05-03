### Questions

* [How should I cite POMS?](https://github.com/gavinmdouglas/POMS/wiki/Frequently-Asked-Questions#how-should-i-cite-poms)
 
* [How can I get help using POMS?](https://github.com/gavinmdouglas/POMS/wiki/Frequently-Asked-Questions#how-can-i-get-help-using-poms)

* [What if I want to use a different approach for calculating (or testing for differences in) sample balances?](https://github.com/gavinmdouglas/POMS/wiki/Frequently-Asked-Questions#what-if-i-want-to-use-a-different-approach-for-calculating-or-testing-for-differences-in-sample-balances)
 
* [What if I have continuous sample data rather than specific groups?](https://github.com/gavinmdouglas/POMS/wiki/Frequently-Asked-Questions#what-if-i-have-continuous-sample-data-rather-than-specific-groups)

* [How can I get the taxa labels of tips on either side of a node?](https://github.com/gavinmdouglas/POMS/wiki/Frequently-Asked-Questions#how-can-i-get-the-taxa-labels-of-tips-on-either-side-of-a-node)

* [How could I visualize the POMS results?](https://github.com/gavinmdouglas/POMS/wiki/Frequently-asked-questions#how-could-i-visualize-the-poms-results)

<br/>


### How should I cite POMS? 
Please cite this pre-print if you use POMS:

[Gavin M. Douglas, Molly G. Hayes, Morgan G. I. Langille, Elhanan Borenstein. 2022. Integrating phylogenetic and functional data in microbiome studies. bioRxiv. doi: 10.1101/2022.02.21.480893.](https://www.biorxiv.org/content/10.1101/2022.02.21.480893v1)

Be sure to also cite any related tools you might have used as well, such as [ape](https://rdrr.io/cran/ape/) and [ggtree](https://guangchuangyu.github.io/ggtree-book/chapter-ggtree.html), depending on your workflow.

<br/>

### How can I get help using POMS?

Please [open an issue](https://github.com/gavinmdouglas/POMS/issues) on this repository if you would like to ask a question or make a comment.

<br/>

### What if I want to use a different approach for calculating (or testing for differences in) sample balances?

You can specify custom balances for all non-negligible nodes in a tree, as well as the set of balance significant nodes, and direction of the difference (i.e., group1 or group2) in the POMS_pipeline function. Check out the `manual_BSNs`, `manual_balances`, and `manual_BSN_dir` options in the function documentation for details. Not that this requires that node names be present in the input tree. 

This means that you can use any statistical framework you want for identifying BSNs! E.g., you could perform tests that take confounding variables and repeated measures into account. Alternatively, you might want to use a tool like [PhILR](https://bioconductor.org/packages/release/bioc/html/philr.html) to compute balances using a more sophisticated approach.

<br/>

### What if I have continuous sample data rather than specific groups?

You can use continuous sample data as long as this data is used to identify BSNs before running the POMS workflow. The only thing that matters is whether the BSNs can be split into one of two groups. For instance, based on a correlation test one could identify BSNs with balances that are positively or negatively associated with a given continuous sample variable. One would just need to re-code "positive" and "negative" as "group1" and "group2", and specify the BSN results with the `manual_BSN_dir` option ([see related question above](https://github.com/gavinmdouglas/POMS/wiki/Frequently-Asked-Questions#what-if-i-want-to-use-a-different-approach-for-calculating-or-testing-for-differences-in-sample-balances)) to use this data with POMS.

<br/>

### How can I get the taxa labels of tips on either side of a node?

You can use the `node_taxa` function for this purpose ([see example](https://github.com/gavinmdouglas/POMS/wiki/Other-examples#identifying-representative-taxa-on-each-side-of-a-particular-node)), which is useful if you would like to see the representative taxa underlying a certain BSN, for instance.

<br/>


### How could I visualize the POMS results?

One key way to visualize the results would be to make summaries of the number of FSNs of each type, particularly for any functions that are significant based on the multinomial test.

If you want to visualize the FSNs and BSNs for a small set of functions over a phylogenetic tree, you can see how to do that in [this example](https://github.com/gavinmdouglas/POMS/wiki/Other-examples#visualizing-fsns-and-bsns-for-a-given-function).

<br/>
