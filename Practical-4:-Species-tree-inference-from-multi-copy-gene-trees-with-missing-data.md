# Requirements

* python3
* GeneRax
* [Phylo.io](https://phylo.io/index.html#) or any tree viewer.

# SpeciesRax and missing data

In this context, _missing data_ represents genes that should belong to a gene family but that is not present in our gene family (e.g. because it was filtered out, wrongly placed into another family, or not sampled). There is no method (to my knowledge) to differentiate missing data from gene loss. 

Some species tree inference methods are more sensitive to missing data than others. For all methods, missing data obviously implies less information, and there is nothing that can be done about this. But for some methods, families with missing data might bias the inference process. In particular, reconciliation methods (such as SpeciesRax) that rely on detecting gene events, and in particular gene losses, can be impacted by missing data. 

SpeciesRax implements a special mode (`--prune-species-tree`) that partially corrects this bias. If you want to know more, please read our [paper](https://academic.oup.com/mbe/article/39/2/msab365/6503503). In this tutorial, we will illustrate how missing data can bias 



# Without missing data

```
mkdir -p results/practical4/no_missing
python3 deps/GeneRax/scripts/build_families_file.py NONE data/practical4/mammals/trees/ data/practical4/mammals/mappings/ NONE results/practical4/no_missing/families.txt
generax -f results/practical4/no_missing/families.txt -s random --prefix results/practical4/no_missing/speciesrax_run --strategy SKIP --si-strategy HYBRID --do-not-reconcile --si-quartet-support
./scripts/rf_distance.py data/practical4/reference_species_tree.newick results/practical4/no_missing/speciesrax_run/species_trees/inferred_species_tree.newick 
```

```
generax -f results/practical4/no_missing/families.txt -s random --prefix results/practical4/no_missing/speciesrax_run_prune --strategy SKIP --si-strategy HYBRID --do-not-reconcile --si-quartet-support --prune-species-tree
./scripts/rf_distance.py data/practical4/reference_species_tree.newick results/practical4/no_missing/speciesrax_run_prune/species_trees/inferred_species_tree.newick
```


