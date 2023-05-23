# Requirements

* GeneRax

# Gene tree correction and reconciliation in presence of ILS

_Note: for this practical, try to find the command lines to run yourself. But if it takes too much time for you to figure out how to run the tools, you can also check the solution section. _

The data can be found under `data/practical7/speciesTree.newick`. I generated this dataset with a simulator, without any DTL event, but with quite a lot of ILS (the average relative RF distance between the true gene trees and the species tree is `0.5`). We are doing this to understand the limitations of GeneRax (and all competing tools that I know!!) in presence of very high levels of ILS.

You need to generate a family file with the script `deps/GeneRax/scripts/build_family_file.py`. Then, use GeneRax to reconcile the gene trees with the species tree. Try to run with `--rec-model UndatedDL` and then with `--rec-model UndatedDTL`. What do you observe? You can look at the number of events and/or visualize a few reconciliations with ThirdKind.




# Solution

You should observe that GeneRax greatly overestimates the number of DL or DTL events. This is a limitation of the model, which does not account for ILS. The problem would be the same if we had the "true" gene trees, because ILS cause conflicts between species and gene histories. Reconciliation can only resolve those conflicts by adding spurious DTL events. 


The command lines to run the practical:
```
mkdir -p results/practical7/
./deps/GeneRax/scripts/build_family_file.py data/practical7/alignments data/practical7/trees/ data/practical7/mappings/ GTR results/practical7/families.txt
# Run with HGTs
generax --families results/practical7/families.txt --species-tree data/practical7/speciesTree.newick --rec-model UndatedDTL --prefix results/practical7/dtl_run
# Run without HGTs
generax --families results/practical7/families.txt --species-tree data/practical7/speciesTree.newick --rec-model UndatedDL --prefix results/practical7/dl_run
```
