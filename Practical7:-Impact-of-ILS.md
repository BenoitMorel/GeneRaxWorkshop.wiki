# Requirements

* GeneRax

# Gene tree correction and reconciliation in presence of ILS

_Note: for this practical, try to find the command lines to run yourself. But if it takes too much time for you to figure out how to run the tools, you can also check the solution section. _

The data can be found under `data/practical7/speciesTree.newick`. You need to generate a family file with the script `deps/GeneRax/scripts/build_family_file.py`. Then, try to reconcile with





# Solution

```
mkdir -p results/practical7/
./deps/GeneRax/scripts/build_family_file.py data/practical7/alignments data/practical7/trees/ data/practical7/mappings/ GTR results/practical7/families.txt
# Run with HGTs
generax --families results/practical7/families.txt --species-tree data/practical7/speciesTree.newick --rec-model UndatedDTL --prefix results/practical7/dtl_run
# Run without HGTs
generax --families results/practical7/families.txt --species-tree data/practical7/speciesTree.newick --rec-model UndatedDL --prefix results/practical7/dl_run
```
