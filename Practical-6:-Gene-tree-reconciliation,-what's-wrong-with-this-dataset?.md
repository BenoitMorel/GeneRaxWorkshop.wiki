

# The penguin expert

_Note: for this practical, try to find the command lines to run yourself. But if it takes too much time for you to figure out how to run the tools, you can also check the solution section._

Your team has managed to build a cool and fancy dataset with 15 penguin genomes. Your job is to analyze it to see if there is anything interesting going on. You remember this French guy at a workshop that talked about a miraculous tool called GeneRax that can infer DTL events, and you decide to try it on your dataset. You decide to start with a subset of 20 gene families.

The 20 families can be found under `data/practical6/pinguins/`. Remember that there is a script (`python3 GeneRax/scripts/build_family_file.py`) that can generate the family file for you. You decide to use `GTR+G` for the substitution model. Now run GeneRax to correct and reconcile the gene trees with the species tree that your team inferred (`data/practical6/pinguins/species_tree.newick`). You expect a few duplications and losses, and no horizontal gene transfers. 

Check the DTL rates in the logs. Are there any transfers?

Penguins should not transfer genes... Have a look at the pairs of species that have exchanged genes (`per_species_pair_transfers.txt` in the output directory). This file contains a list of pairs of species and the number of transfers between those species:
```
Species1 Species2 #(number of transfers from Species1 to Species2)
Species3 Species4 #(number of transfers from Species3 to Species4)
etc.
```

You realize that there are many transfers from penguin `10` to penguin `9`. You tell your PI, and he starts to write a Nature paper "New evidence of horizontal gene transfers between two penguins".

# What's wrong with this dataset?

You have serious doubts about those transfers. And you don't believe that this can be a hybridization. Also, you don't really trust the master student that generated the dataset. There must be something wrong, and you decide to investigate. What do you think could cause such a high number of transfers between two specific species? How could you confirm your hypothesis? 

Try to fix the problem by yourself and to run GeneRax again on the corrected input dataset, to see if you still observe many transfers. If you don't know what to do, go to the solution section.

Hint: you might want to run SpeciesRax ;-)









# Solutions

The problem is that the species tree is wrong. The high transfer between two species suggests that those two species might be sister in the true species tree. Here, you can easily check by running SpeciesRax on the input gene trees to recompute the species tree. If you run SpeciesRax and use the wrong species tree as the starting species tree, you will see in the logs which species is/are moved by SpeciesRax.

Here are the commands to run the whole tutorial:

First GeneRax run:
```
mkdir -p results/practical6/firstrun
python3 deps/GeneRax/scripts/build_family_file.py data/practical6/penguins/alignments/ data/practical6/penguins/trees/ data/practical6/penguins/mappings/ GTR results/practical6/firstrun/families.txt
generax -f results/practical6/firstrun/families.txt -s data/practical6/penguins/species_tree.newick -p results/practical6/firstrun/generax
```

SpeciesRax run:
```
mkdir -p results/practical6/secondrun
generax -f results/practical6/firstrun/families.txt -s data/practical6/penguins/species_tree.newick -p results/practical6/secondrun/generax --strategy SKIP --si-strategy HYBRID
cp results/practical6/secondrun/generax/species_trees/inferred_species_tree.newick results/practical6/corrected_species_tree.newick
```

Second GeneRax run:
```
generax -f results/practical6/firstrun/families.txt -s results/practical6/corrected_species_tree.newick -p results/practical6/secondrun/generax
```

You might get a few spurious transfers, but substantially less than in the second run. 
