Map of the status of the features in scikit-fda:

![Alt text](https://g.gravizo.com/source/custom_mark10?https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2FGAA-UAM%2Ffda%2Fscikit-fda-map.md)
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

    dense [style=filled,color=lightgrey,label="dense (FDatagrid)"]
    types -> dense
    types -> "irregularly sampled"
    basis [style=filled,color=lightgrey,label="basis (FDataBasis)"]
    types -> basis

    preprocessing -> derivatives
    "symmetric difference" [style=filled,color=lightgrey,label="symmetric difference (derivative method, 1d)"]
    derivatives -> "symmetric difference"

    preprocessing -> registration
    "shift registration" [style=filled,color=lightgrey,label="shift registration (shift_registration)"]
    registration -> "shift registration"
    "landmark shift" [style=filled,color=lightgrey,label="landmark shift (landmark_shift)"]
    registration -> "landmark shift"
    "landmark registration" [style=filled,color=lightgrey,label="landmark registration (landmark_registration)"]
    registration -> "landmark registration"
    "elastic registration" [style=filled,color=lightgrey,label="elastic registration (elastic_registration)"]
    registration -> "elastic registration"
    "MSE decomposition" [style=filled,color=lightgrey,label="MSE decomposition (mse_decomposition)"]
    registration -> "MSE decomposition"
  }
custom_mark10
</details>