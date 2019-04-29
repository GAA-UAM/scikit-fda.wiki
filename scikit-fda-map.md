Map of the status of the features in scikit-fda:

![Alt text](https://g.gravizo.com/source/svg/custom_mark10?https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2FGAA-UAM%2Ffda%2Fscikit-fda-map.md)
<details> 
<summary></summary>
custom_mark10
  digraph G {
    skfda -> types
    skfda -> preprocessing
    skfda -> datasets
    skfda -> clustering
    skfda -> regression
    skfda -> classification
    skfda -> "dimensionality reduction"
    skfda -> visualization
    skfda -> depth

    dense [style=filled,color=lightgrey,label="dense",URL="https://fda.readthedocs.io/en/latest/modules/autosummary/skfda.grid.FDataGrid.html#skfda.grid.FDataGrid"]
    types -> dense
    types -> "irregularly sampled"
    basis [style=filled,color=lightgrey,label="basis (FDataBasis)"]
    types -> basis

    preprocessing -> derivatives
    "symmetric difference" [style=filled,color=lightgrey,label="symmetric difference (derivative method, 1d)"]
    derivatives -> "symmetric difference"

    preprocessing -> registration
    "shift registration" [style=filled,color=lightgrey,label="shift (shift_registration)"]
    registration -> "shift registration"
    "landmark shift" [style=filled,color=lightgrey,label="landmark shift (landmark_shift)"]
    registration -> "landmark shift"
    "landmark registration" [style=filled,color=lightgrey,label="landmark (landmark_registration)"]
    registration -> "landmark registration"
    "elastic registration" [style=filled,color=lightgrey,label="elastic (elastic_registration)"]
    registration -> "elastic registration"
    "MSE decomposition" [style=filled,color=lightgrey,label="MSE decomposition (mse_decomposition)"]
    registration -> "MSE decomposition"

    FM [style=filled,color=lightgrey,label="FM (fraiman_muniz_depth)"]
    depth -> FM
    BD [style=filled,color=lightgrey,label="BD (band_depth)"]
    depth -> BD
    MBD [style=filled,color=lightgrey,label="MBD (modified_band_depth)"]
    depth -> MBD
    depth -> "h-mode"
    depth -> "random projections"
    depth -> median
    boxplot [style=filled,color=lightgrey,label="boxplot (Boxplot)"]
    depth -> boxplot
    depth -> "depth outliers"
    depth -> "DD plot"

    visualization -> boxplot
    visualization -> "DD plot"
  }
custom_mark10
</details>