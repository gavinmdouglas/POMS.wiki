These are the functions that are accessible after loading the POMS library in R. There is detailed documentation for each function that is part of the package, which you can access with `?` in R (e.g., `?POMS_pipeline`). Essentially `POMS_pipeline` is the main function, while the others are mainly quick utility functions to help pre- and post-process the workflow data.

* **POMS_pipeline** - Main function to run the POMS workflow

* **abun_isometric_log_ratios** - Compute isometric log ratio based on abundance of feature sets

* **compute_node_balances** - Compute balances at tree nodes

* **node_taxa** - Determine taxa labels of tips on each side of a node

* **prep_func_node_info** - Get node indices of function-significant node and balance-significant node categories across tree for a given function

* **filter_rare_table_cols** - Filters out columns of dataframe based on number of proportion of non-zero cells

* **subset_by_col_and_filt** - Subset dataframe by column names and then post-filter
