# Requirements

* GeneRax

# The penguin expert

_Note: for this practical, try to find the command lines to run yourself. But if it takes too much time for you to figure out how to run the tools, you can also check the solution section._

Your team has managed to build a cool and fancy dataset with 15 penguin genomes. Your job is to analyze it to see if there is anything interesting going on. You remember this French guy at a workshop that talked about a miraculous tool called GeneRax that can infer DTL events, and you decide to try it on your dataset. You decide to start with a subset of 20 gene families, to get a feeling on the dataset.

The 20 families can be found under `data/practical6/pinguins/`. Remember that there is a script (`python3 GeneRax/scripts/build_family_file.py`) that can generate the family file for you. You decide to use `GTR+G` for the substitution model. Now run GeneRax to correct and reconcile the gene trees with the species tree that your team inferred (`data/practical6/pinguins/species_tree.newick`). As an expert in penguins, you already know what to expect: maybe a few duplications and losses, and no horizontal gene transfers. 

Check the DTL rates in the logs. Are there any transfers?

Penguins should not transfer genes... Have a look at the pairs of species that have exchanged genes (`per_species_pair_transfers.txt` in the output directory). This file contains a list of pairs of species and the number of transfers between those species:
```
Species1 Species2 #(number of transfers from Species1 to Species2)
Species3 Species4 #(number of transfers from Species3 to Species4)
etc.
```

You realize that there are many transfers from penguin `10` to penguin `9`. You tell your PI, and he starts to write a Nature paper "New evidence of horizontal gene transfers between two penguins".

# What's wrong with this dataset?

You have serious doubts about those transfers. And you don't believe that this can be a hybridization. Also, you don't really trust the master student that generated the dataset. There must be something wrong, and you decide to investigate. What do you think could cause such a high number of transfers between two species?

You decide to run SpeciesRax on the gene trees to confirm your hypothesis. Can you guess which species will be moved, and where? Run SpeciesRax and check your answer. Note that if you run SpeciesRax from the suspicious species tree, you can see which node is moved next to which node in the logs. Do not disable gene tree correction with `--strategy SKIP`. You also want to see 

Then run GeneRax on the new species tree. Do you still observe a high rate of transfer?





# Solutions

Here are the commands to run the whole tutorial:

First GeneRax run:
```
mkdir -p results/practical6/firstrun
python3 deps/GeneRax/scripts/build_family_file.py data/practical6/penguins/alignments/ data/practical6/penguins/trees/ data/practical6/penguins/mappings/ GTR results/practical6/firstrun/families.txt
generax -f results/practical6/firstrun/families.txt -s data/practical6/penguins/species_tree.newick -p results/practical6/firstrun/generax
```

SpeciesRax run:
