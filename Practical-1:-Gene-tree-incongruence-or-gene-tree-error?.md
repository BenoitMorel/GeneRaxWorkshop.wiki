_**Important**_: all scripts and command lines will be run from the directory `GeneRaxWorkshop` (the root of this github repository)

# First dataset

## Initial analysis


We are going to analyze three gene families. The corresponding alignments are located in `data/practical1/dataset1/alignments/`. Check the content of this directory (you should have three sequence alignments).
We will first create an empty directory to store our results under the github repository `GeneRaxWorkshop`:

```
mkdir -p results/practical1/dataset1
```

Infer the corresponding gene trees with `raxml-ng` as follows (you have to adapt the paths and to change the prefix for each family):

``` 
raxml-ng --msa data/practical1/dataset1/alignments/fam_0.fasta --model GTR --search1 --prefix results/practical1/dataset1/fam_0
```

`--msa` indicates the alignment file, `--model` the substitution model (here we use the General Time Reversible for DNA data), `--search1` is an alias to run one single search, and `prefix` indicates where to put the results. If you relaunch another run with the same prefix, `raxml-ng` will complain. You either have to remove the files from the previous run or to use another prefix.

Repeat this for all three alignments (and update the prefix!)

Check that the gene trees were generated in `results/practical1/dataset1/fam_0.raxml.bestTree`, `results/practical1/dataset1/fam_1.raxml.bestTree`, and `results/practical1/dataset1/fam_2.raxml.bestTree`. 

It's now time to have a look at the gene trees with a tree viewer (I like [Phylo.io](http://phylo.io/index.html) but feel free to use your favorite tree viewer software). Do they have the same topology? Or are they different from each other? Please note that raxml-ng infers _unrooted_ trees. When comparing the trees, do not look at the position of the root.

A more systematic way for comparing a set of trees is to compute the average distance between each pair of trees (here: (d(tree1, tree2) + d(tree2, tree3) + d(tree1, tree3)) / 3). You can use raxml for that:
```
# concatenate all tree files into one file with the three trees
cat results/practical1/dataset1/fam_[012].raxml.bestTree > results/practical1/dataset1/all_trees.newick
# compute the average RF distance with RAxML-NG:
raxml-ng --rfdist --tree results/practical1/dataset1/all_trees.newick --prefix results/practical1/dataset1/all_trees_distances
```

Note that once again, if you rerun the same command with the same prefix twice, raxml will complain ;-)

In the output logs:
* The average absolute distance is the number of branches that are different (averaged over all pairs)
* The average relative distance is the same score, but normalized to have a score between 0.0 (all trees are identical) and 1.0 (all internal branches of all trees are different)
* The number of unique topologies should be 1 if all trees are the same and 3 if all 3 trees are different

Does the output confirm what you observed with the tree viewer? 

I also provide a python script (`./scripts/rf_distance.py`) to compute the normalized RF distance between two trees. Run it on each of the three pairs of trees. Do you obtain the same average RF distance?

The trees should be drastically different from each other. At this point, I encourage you to stop a bit and to list potential explanations for these differences. Try to think about how you could test test your hypotheses.


## Conflict: biological explanation or tree reconstruction error?

There can be multiple explanations for the conflicts between gene trees. There might be something interesting going on (ILS, paralogy, HGT etc.), or maybe the gene trees are too difficult to infer and the trees are wrong. It could also be both ;-)

In this practical, we will check if gene tree error could explain the conflicts. We will compute the support values on each gene tree. Run for each of the three families (don't forget to update the alignment and prefix paths for each family):

```
raxml-ng --msa data/practical1/dataset1/alignments/fam_0.fasta --model GTR  --prefix results/practical1/dataset1/bs_fam_0 --tree pars{1} --bs-trees 100 --all
```

`-all` indicates that we want to run tree inference, then infer bootstrap trees, and then compute support values on the ML tree. `--tree pars{1}` indicates that we want to start the search from a parsimony tree. `--bs-trees 100` sets the number of bootstrap trees to compute.

The output tree with support values for family `fam_0` can be found at `results/practical1/dataset1/bs_fam_0.raxml.support`. 

Have a look at the support values. Do you think that the high level of conflicts is due to tree inference error?

## Solution

As you might have seen, the trees have quite a good support. This suggests that those strong differences between the topologies have a _biological_ explanation and are not due to tree reconstruction error. I have generated those trees and alignments with SimPhy, a simulator that implements the multi-species coalescent model. I have set a large population size, which resulted in very different trees. In this case, the trees that you obtained exactly correspond to the true gene trees, and the conflicts are due to ILS. Note that it could have been due to any other gene tree evolution mechanism (DTL events for instance). 


# Second dataset

We will now run the same analysis on the second dataset(`data/practical1/dataset2`).
First create a new directory for the results.

```
mkdir -p results/practical1/dataset2
```

This time, we have 50 alignments. You could manually run raxml 50 times, or write a script to do it for you. Instead, we will use ParGenes, a wrapper for inferring trees from multiple alignments. ParGenes can be run on clusters, and is super useful to analyze large datasets with thousands of families. You can find more information about ParGenes on our [application note](https://academic.oup.com/bioinformatics/article/35/10/1771/5132696) or on the [github repository](https://github.com/BenoitMorel/ParGenes).


```
pargenes.py -a data/practical1/dataset2/alignments/ -o results/practical1/dataset2/pargenes_mltrees -c 2  -R "--model GTR"
```

`-a` is the path to a directory containing all alignments, `-o` is the path to the output directory (that will be created), `-c 2` indicates that we want to parallelize with two cores, `-R` is the argument that we want to pass to raxml (here we want the model GTR).


You can find the output gene tree for the family `fam_0` at: `results/practical1/dataset2/pargenes_mltrees/mlsearch_run/results/fam_0_fasta/fam_0_fasta.raxml.bestTree`

You can try to compare a few trees with a tree viewer. Are they similar?

Are you now able to concatenate all the 50 gene trees into one unique file (with `cat`) and compute the average rf distance with raxml-ng? (you can also check the Solution section to get the command for this)

We will now compute the support values with ParGenes (we compute 100 bootstrap trees per family with the option `-b 100`):
```
pargenes.py -a data/practical1/dataset2/alignments/ -o results/practical1/dataset2/pargenes_bstrees -c 2  -R "--model GTR" -b 100
```

The analysis might take quite a few minutes. I invite you to have a look at the logs to get information about the alignment sizes. ParGenes indicates the average number of sites and the maximum number of sites. This might already give you a hint about how much information we have in the MSAs. You can also check that ParGenes parallelizes the computation on two cores (`-c 2`) by typing the command `top` in another console. `top` shows you which process consumes how much CPU.

When the analysis has finished, you can find the trees with support values at `results/practical1/dataset2/pargenes_bstrees/supports_run/results/fam_1_fasta.support.raxml.support` (you can replace `fam_1` with the name of any of the 50 family that you want to check).

What can we conclude from the support values?


## Solution

Here are the commands to compute the average RF distance between the 50 gene trees:
```
cat results/practical1/dataset2/pargenes_mltrees/mlsearch_run/results/fam_*_fasta/fam_*_fasta.raxml.bestTree > results/practical1/dataset2/all_gene_trees.newick
raxml-ng --rfdist --tree results/practical1/dataset2/all_gene_trees.newick --prefix results/practical1/dataset2/all_tree_distances

```

The support values are very low, and most trees are unreliable. There is not much we can say about this dataset, because we can't get good gene trees. As you have already guessed, the number of sites is very low, and this is enough to explain why the alignments don't support well the gene trees. There might have been ILS or something else explaining part of the conflict, but we can't tell. For this practical, I have generated the data with SimPhy, with a very low population size (-> no ILS), and all the conflicts are due to gene tree reconstruction error.







