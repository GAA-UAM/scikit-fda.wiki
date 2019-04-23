Map of the status of the features in scikit-fda:

![Alt text](https://g.gravizo.com/source/custom_mark10?https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2FGAA-UAM%2Ffda%2Fscikit-fda-map.md)
<details> 
<summary></summary>
custom_mark10
  digraph G {
    skfda -> types
    skfda -> datasets
    skfda -> registering
    skfda -> clustering
    skfda -> regression
    skfda -> classification
    skfda -> "dimensionality reduction"

    "dense (FDatagrid)" [style=filled,color=lightgrey]
    types -> "dense (FDatagrid)"
    types -> "irregularly sampled"
    "basis (FDataBasis)" [style=filled,color=lightgrey]
    types -> "basis (FDataBasis)"
  }
custom_mark10
</details>