# Requirement

For this practical, you need the following tools:
* [ParGenes](https://github.com/BenoitMorel/ParGenes)
* [RAxML-NG](https://github.com/amkozlov/raxml-ng), but it is already shipped with ParGenes (`ParGenes/raxml-ng/bin/raxml-ng`)
* Any tree viewer that can display bootstrap support. I recommend [Phylo.io](https://phylo.io/index.html#) because it allows to easily compare two trees.

RAxML-NG is the most recent implementation of RAxML. ParGenes is a wrapper around RAxML-NG for gene tree inference.

# First dataset

We are going to analyze three gene families. The corresponding alignments are located in `data/tp1/dataset1/alignments/`.
We will first create an empty directory to store our results under the github repository `GeneRaxWorkshop`:
```
cd GeneRaxWorkshop
mkdir -p results/tp1/dataset1
```

Infer the corresponding gene trees with `raxml-ng` as follows (you have to adapt the paths and to change the prefix for each family):

``` 
raxml-ng --msa data/tp1/dataset1/alignments/fam_0.fasta --model GTR --search1 --prefix results/tp1/dataset1/fam_0
```

`--msa` indicates the alignment file, `--model` the substitution model (here we use the General Time Reversible for DNA data), `--search1` is an alias to run one single search, and `prefix` indicates where to put the results. If you relaunch another run with the same prefix, `raxml-ng` will complain. You either have to remove the files from the previous run or to use another prefix.

Repeat this for all three alignments (and update the prefix!)

Check that the gene trees were generated in `results/tp1/dataset1/fam_0.raxml.bestTree`. 

It's now time to have a look at the gene trees with any tree viewer. Do they have the same topology? Or are they different from each other? Please note that raxml-ng infers _unrooted_ trees. When comparing the trees, do not look at the position of the root.

A more systematic way for comparing a set of trees is to compute the average distance between each pair of trees (here: (d(tree1, tree2) + d(tree2, tree3) + d(tree1, tree3)) / 3). You can use raxml for that:
```
# concatenate all tree files into one file with the three trees
cat results/tp1/dataset1/fam_[012].raxml.bestTree > results/tp1/dataset1/all_trees.newick
# compute the average RF distance with RAxML-NG:
raxml-ng --rfdist --tree results/tp1/dataset1/all_trees.newick --prefix results/tp1/dataset1/all_trees_distances
```

Note that once again, if you rerun the same command with the same prefix twice, raxml will complain ;-)

In the output logs:
* The average absolute distance is the number of branches that are different (averaged over all pairs)
* The average relative distance is the same score, but normalized to have a score between 0.0 (all trees are identical) and 1.0 (all internal branches of all trees are different)
* The number of unique topologies should be 1 if all trees are the same and 3 if all 3 trees are different
```
 
Does the output confirm what you observed with the tree viewer?




