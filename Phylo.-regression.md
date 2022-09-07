**UNDER CONSTRUCTION**

### Overview

Although the POMS workflow (i.e., `POMS_pipeline`) is the key purpose of this R package, we also implemented convenience functions for running phylogenetic regression as part of the `POMS` R package. These functions are `phylolm_summary` and `genome_content_phylo_regress`, which are wrappers for the [`phylolm` R package](https://cran.r-project.org/web/packages/phylolm/index.html). Please make sure you cite the paper describing this package if you use these functions:

> _[Ho, L. S. T. & Ané, C. A linear-time algorithm for gaussian and non-gaussian trait evolution models. Syst. Biol. 63, 397–408 (2014).](https://academic.oup.com/sysbio/article/63/3/397/1649891)_

***

[Phylogenize](https://phylogenize.org/tutorial) is a tool for running phylogenetic regression with microbiome data as well that implemented several novel metrics, including prevalence and specificity scores. We re-implemented the R functions for computing these scores, based on minor modifications of the original `phylogenize` R functions so that they would be compatible with more general input files. The POMS functions for computing these scores are `prevalence_norm_logit` and `specificity_scores` for the prevalence and environmental specificity scores, respectively. If you use these functions please be sure to cite the paper where these metrics were first described and the `phylogeneize` paper:

> _[Bradley, P. H., Nayfach, S. & Pollard, K. S. Phylogeny-corrected identification of microbial gene families relevant to human gut colonization. PLoS Comput. Biol. 14, e1006242 (2018).](https://academic.oup.com/sysbio/article/63/3/397/1649891)_

> _[Bradley, P. H. & Pollard, K. S. Phylogenize: Correcting for phylogeny reveals genes associated with microbial distributions. Bioinformatics 36, 1289–1290 (2020).](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1006242)_



