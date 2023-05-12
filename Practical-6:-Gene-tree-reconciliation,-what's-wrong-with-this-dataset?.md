# Requirements

* GeneRax

# Let's reconcile

Your team has managed to build a cool and fancy dataset with 15 penguins. Your job is to analyze it to see if there is anything interesting going on. You remember this guy at a workshop that talked about a mircaulous tool called GeneRax that can infer DTL events, and you decide to try it on your dataset. You remember what you have learned in this workshop and decide to start working with a subset of 20 gene families, to get a feeling on the dataset.

The 20 families can be found under `data/practical6/pinguins/`. You remember that there is a script (`python3 GeneRax/scripts/build_family_file.py`) that can generate the family file for you (you can use the subsitution model `GTR+G`). Now run GeneRax to correct and reconcile the gene trees with the species tree that your team inferred (`data/practical6/pinguins/species_tree.newick`).






# Solutions

Here are the commands to run the whole tutorial:

First GeneRax run:
```
mkdir -p results/practical6/firstrun
python3 deps/GeneRax/scripts/build_family_file.py data/practical6/pinguins/alignments/ data/practical6/pinguins/trees/ data/practical6/pinguins/mappings/ GTR results/practical6/firstrun/families.txt
generax -f results/practical6/firstrun/families.txt -s data/practical6/pinguins/species_tree.newick -p results/practical6/firstrun/generax
```
