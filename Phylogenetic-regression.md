### Overview

Although the POMS workflow (i.e., `POMS_pipeline`) is the key purpose of this R package, we also implemented convenience functions for running phylogenetic regression as part of the `POMS` R package. These functions are `phylolm_summary` and `genome_content_phylo_regress`, which are wrappers for the [`phylolm` R package](https://cran.r-project.org/web/packages/phylolm/index.html). Please make sure you cite the paper describing this package if you use these functions:

> _[Ho, L. S. T. & Ané, C. A linear-time algorithm for gaussian and non-gaussian trait evolution models. Syst. Biol. 63, 397–408 (2014).](https://academic.oup.com/sysbio/article/63/3/397/1649891)_

***

[Phylogenize](https://phylogenize.org/tutorial) is a tool for running phylogenetic regression with microbiome data as well that implemented several novel metrics, including prevalence and specificity scores. We re-implemented the R functions for computing these scores, based on minor modifications of the original `phylogenize` R functions so that they would be compatible with more general input files. The POMS functions for computing these scores are `prevalence_norm_logit` and `specificity_scores` for the prevalence and environmental specificity scores, respectively. If you use these functions please be sure to cite the paper where these metrics were first described and the `phylogeneize` paper:

> _[Bradley, P. H., Nayfach, S. & Pollard, K. S. Phylogeny-corrected identification of microbial gene families relevant to human gut colonization. PLoS Comput. Biol. 14, e1006242 (2018).](https://academic.oup.com/sysbio/article/63/3/397/1649891)_

> _[Bradley, P. H. & Pollard, K. S. Phylogenize: Correcting for phylogeny reveals genes associated with microbial distributions. Bioinformatics 36, 1289–1290 (2020).](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1006242)_



### Example usage: Phylogenetic regression of function copy number against taxa specificity scores

The main phylogenetic regression workflow we focus on in the POMS manuscript is regression of function copy number against taxa environmental specificity scores. There is a separate regression for each different microbial function in the dataset (and the environmental specificity scores are the same in all cases, as they are not based on the functional content). The "environment" in this case will be a specific sample grouping.

You can see an example of how to do this, using the same dataset as used for the `POMS_pipeline` example usage, below.


First read in the test files, which are packaged as part of this repo.

```R
setwd("path/to/POMS/example_files/")

library(POMS)

ex_taxa_abun <- read.table("ex_taxa_abun.tsv.gz", header = TRUE, sep = "\t", row.names = 1)
ex_func <- read.table("ex_func.tsv.gz", header = TRUE, sep = "\t", row.names = 1)
ex_tree <- ape::read.tree("ex_tree.newick")
ex_group1 <- read.table("ex_group1.txt.gz", stringsAsFactors = FALSE)$V1
ex_group2 <- read.table("ex_group2.txt.gz", stringsAsFactors = FALSE)$V1
```

Then format sample groupings into table format.

```R
sample_metadata <- data.frame(Sample = c(ex_group1, ex_group2),
                              Group = c(rep(x = "Group1", times = length(ex_group1)),
                                        rep(x = "Group2", times = length(ex_group2))))

head(sample_metadata)
#      Sample  Group
# 1  ERR321132 Group1
# 2 SRR2992903 Group1
# 3  DRR042340 Group1
# 4 SRR5127856 Group1
# 5 SRR5127795 Group1
# 6  DRR042349 Group1
```

Compute the taxa specificity scores
```R
specificity <- specificity_scores(abun_table = ex_taxa_abun,
                                  meta_table = sample_metadata,
                                  focal_var_level = "Group1",
                                  var_colname = "Group",
                                  sample_colname = "Sample")
```

These environmental specificity scores (`ess` in the returned object) are a measure of how specific each taxon is for Group1 samples.
Take a peek at some of this values:

```R
head(specificity$ess)

# SRR5558051_bin.9 ERR321543_bin.17       18048_2_90    GCF_000243215    GCF_900091655    GCF_001487125 
#         4.549826         4.245221         0.526192         4.210167         4.210167         4.549826
```


We need to subset the function copy number table for this example so that it contains the same  genomes as in the taxa abundance table (and not more, as it currently does).
```R
ex_func_subset <- ex_func[names(specificity$ess), ]
```

Finally, run regression of the copy numbers of each function independently against the specificity scores.

```R
regress_out <- genome_content_phylo_regress(y = specificity$ess,
                                            func = ex_func_subset,
                                            in_tree = ex_tree,
                                            ncores = 1)
```

This is the final output (for only two functions for this quick example), which describes the intercept, slope, and p-value for each model fit.

```R
regress_out

#        intersect      slope           p
# K07106  3.196044 -0.6341404 0.329669934
# K02036  1.316976  1.7667240 0.003438729
```