

# Subsample the data

We will work with a dataset covering 14 mammal species. This time, the expected species tree is provided. We are working with multi-copy gene families (a family might contain several genes from the same species, e.g. because of duplications). I also provide mapping files, that map each gene to one of the 14 species. You first need to decompress the archive:

```
tar -xzf data/practical3/mammals.tar.gz -C data/practical3
```

The dataset that we want to analyze is quite large (333 mammal gene families) for the practical. We will first randomly select a subset of families to run the analyses faster. If you are ahead of time, you can rewrite the script yourself in the scripting language of your choice, to sharpen your programming skills (without ChatGPT :D). 

My subsampling script takes as input a random seed. If you don't know what a seed is, it's a number that you can give to programs that use randomness, in order to be able to reproduce a run: if you run the same program twice with the same inputs AND the same random seed, they _should_ output the exact same result. If you run them with a different seed, they _might_ output different results. Programs such as RAxML-NG and SpeciesRax/GeneRax also allow users to specify a seed.

I encourage you NOT to use the same seed as your neighbors, to check that you get similar results with different subsamplings.

The first parameter is the input datadir, the second parameter is the output datadir, the third parameter is the proportion of families that we want to keep, and the last parameter is the random seed (replace it with another value):
```
mkdir -p results/practical3/
python ./scripts/subsample_families.py data/practical3/mammals/  results/practical3/mammal_subsampled 0.1 42 # REPLACE 42 with any other number
```

Check the content of the newly created directory `results/practical3/mammal_subsampled`. You should have alignment and mapping files for ~33 families.


# Concatenation

You should now have a dataset with 33 multi-copy gene families. We will try two naive (and not recommended...) approaches to concatenated them into a supermatrix:
* `min` concatenation: for each family, we randomly pick only one gene per species, and add them to the alignment. The other genes are not used.
* `max` concatenation: for each family, we apply the `min` strategy. Then, we remove from the gene alignment the genes that were added to the supermatrix. We repeat the procedure until there is no gene in the gene alignment. This way, we use _all_ the genes.

I provide a script to concatenate the alignments for you. Let's start with the min approach:
```
./scripts/concatenate.py results/practical3/mammal_subsampled/alignments/ GTR results/practical3/mammal_subsampled/concatenation_min results/practical3/mammal_subsampled/mappings/ min
```

The script should generate an alignment file (`results/practical3/mammal_subsampled/concatenation.fasta`) and a partition file (`results/practical3/mammal_subsampled/concatenation.part`).  Then, we can run raxml. This time, we will generate 20 bootstrap trees (we usually generate at least 100, but this would be too slow for this workshop). Note that we replace the model parameter (`--model GTR`) with the partition file:

```
raxml-ng --msa results/practical3/mammal_subsampled/concatenation_min.fasta --model results/practical3/mammal_subsampled/concatenation_min.part --prefix results/practical3/mammal_subsampled/raxml_min --threads 2 --all --tree pars{1} --bs-trees 20
```

This might take quite some time depending on which alignments are in your subsample.

Does the generated tree correspond to the reference tree? If there are differences, are they correlated to low support values? What is the RF distance between the reference tree and your tree (you can use the script `scripts/rf_distance.py`).

If the generated tree does not correspond to the reference tree, maybe it's because we haven't used all the genes (the `min` strategy discards data). Start again this part of the practical but replace `min` with `max` in the commands (don't forget to update the directory names!). If the first run with min was too slow (> 5min), you can also disable the bootstrap trees for this second run.

# SpeciesRax

We will now try to infer the species tree with SpeciesRax. Instead of concatenating genes, we will infer gene trees with ParGenes and then infer a species tree from the (multi-copy) gene trees. 

Note that you could also use SpeciesRax (instead of ParGenes) to perform the gene tree inference. However, I usually prefer to seperate the two steps (because (i) ParGenes has a better parallel efficiency (ii) if you need to rerun the species tree inference with different parameters, you don't want to rerun the gene tree inference step (iii) you can reuse the gene trees to run other methods such as Asteroid or Astral-Pro).

```
pargenes.py -a results/practical3/mammal_subsampled/alignments/ -R "--model GTR" -o results/practical3/mammal_subsampled/pargenes -c 2
```

`-o` indicates the output directory, `c` the number of cores, `-a` the directory containing all the alignments, and `GTR` is the substitution model.

Now, we need to prepare a family file for SpeciesRax. This file is required to run GeneRax/SpeciesRax. Please read the corresponding section [here](https://github.com/BenoitMorel/GeneRax/wiki/GeneRax#families-file). Writting this file usually requires a bit of scripting. GeneRax provides a [script](https://github.com/BenoitMorel/GeneRax/blob/master/scripts/build_families_file.py) to automatically generate such a file. You first need to have a directory with all gene-to-species mappings (you already have one: `results/practical3/mammal_subsampled/mappings/`), and another directory with all the gene trees. The names of the gene trees (without the file extension) should correspond to the names of the mappings (without the file extension). Those three commands will extract the gene trees from ParGenes and rename them:

```
# create the directory that will contain the gene trees
mkdir -p results/practical3/mammal_subsampled/gene_trees/
# copy the gene trees from the output of pargenes to our new directory 
cp results/practical3/mammal_subsampled/pargenes/mlsearch_run/results/*/*.raxml.bestTree results/practical3/mammal_subsampled/gene_trees/
# rename the gene tree files
for file in results/practical3/mammal_subsampled/gene_trees/*; do mv "${file}" "${file/_fasta.raxml}"; done 
```

In case you are wondering how the last line works, I am using a for loop combined with [parameter expansion](http://mywiki.wooledge.org/BashGuide/Parameters?#Parameter_Expansion). It will remove the substring "_fasta.raxml" from the file names. I renamed the file such that the script that generates the family file (see below) works.

Then you can generate the family file with the following script:

```
python3 deps/GeneRax/scripts/build_families_file.py results/practical3/mammal_subsampled/alignments/ results/practical3/mammal_subsampled/gene_trees/ results/practical3/mammal_subsampled/mappings/ GTR results/practical3/mammal_subsampled/speciesrax_families.txt
```

If you don't know/remember what a family file is, have a quick look at the documentation [here](https://github.com/BenoitMorel/GeneRax/wiki/GeneRax#families-file). 


We can now run SpeciesRax:

```
generax -f results/practical3/mammal_subsampled/speciesrax_families.txt -s random --prefix results/practical3/mammal_subsampled/speciesrax_run --strategy SKIP --si-strategy HYBRID --do-not-reconcile --per-family-rates --si-quartet-support
```

`-f` indicates the family file that you just generated. `-s random` indicates that we want to start the search from a random species tree. `--prefix` indicates where to output the files. `--strategy` is the strategy used to perform gene tree correction (but here we want to skip this step). `--si-strategy` is the strategy used to optimize the species tree (by default, GeneRax does not optimize the species tree). `--do-not-reconcile` skips the reconciliation step (we'll play with reconciliation in another practical). `--per-family-rates` allows different DTL rates per family. `--si-quartet-support` will compute support values from quartets.

SpeciesRax outputs several species tree under `results/practical3/mammal_subsampled/speciesrax_run/species_trees/`:
* `starting_species_tree.newick` is the random starting tree (not interesting for us)
* `inferred_species_tree.newick` is the final tree

The other trees are the inferred species tree with different kinds of support values. I encourage you to open the following trees with a viewer:
* `species_tree_quartet_support.newick`: the support value of a branch is the proportion of speciation-driven quartets supporting this branch (the idea was borrowed from Astral-Pro).
* `species_tree_quartet_support_triplet.newick`: same value, but we also provides the proportions of the two alternative quartets.
* `species_tree_llr.newick`: the support value of a branch is the difference between the likelihood of this rooted tree and the likelihood of the tree rooted at this branch. By default, we don't test all the branches, and some branches might not have a diff value.


# Optional 

If are ahead of time, I invite you to try any other multi-copy method. You will have to install the tools yourself and check how to run them
* [Asteroid](https://github.com/BenoitMorel/Asteroid/): distance method, infers an unrooted species tree.
* [Astral-Pro-2](https://github.com/chaoszhang/ASTER/blob/master/tutorial/astral-pro.md): quartet method, infers an unrooted species tree
* DupTree: a parsimony method, infers a rooted species tree. But I can't find it anymore :( Please send me a mail if you find it!

Alternatively, you can reproduce the whole practical with another subsample of the data (use another seed).

# Solution

You have most likely observed that multi-copy methods were able to recover the true tree, while concatenation failed (but don't worry if not, there was some randomness in the subsampling and you might have found different results. For instance, concatenation managed to recover the correct tree when I used the seed 43).

However, do not conclude that concatenation is bad:
* I have "made up" this dataset by selecting multi-copy gene families only
* Serious concatenation analyses would not just randomly pick genes to concatenate, but would rather carefully select orthologous genes (maybe using gene trees!) to avoid this issue
* I have tried to concatenate the _whole dataset_ and to run ramxl-ng, and it recovered the correct tree (feel free to give it a try if you have enough time)

The conclusion here, is that paralogy should be taken seriously. You should either:
* identify ortholog groups to generate single-copy families (and then run concatenation or single-copy gene tree methods)
* run methods that explicitly account for multi-copy gene families
