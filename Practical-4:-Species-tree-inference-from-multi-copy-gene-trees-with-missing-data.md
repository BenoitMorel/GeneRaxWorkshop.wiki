# Requirements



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


