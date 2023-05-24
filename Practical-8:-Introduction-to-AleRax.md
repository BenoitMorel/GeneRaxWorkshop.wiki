
_Warning: at this time, AleRax is not published nor officially released. If you want to use it for a real analysis, let me know beforehand, to make sure that the features that you need are already working properly._

You can get more information about AleRax in the [wiki](https://github.com/BenoitMorel/AleRax/wiki/Running-AleRax)


# Requirements

* AleRax

# Practical

We first build the family file. This time, we only need the gene tree distributions and the mappings. We do not need the alignments nor any substitution model. 

```
mkdir -p results/practical8
./deps/AleRax/scripts/build_family_file.py data/practical8/trees/ data/practical8/mappings/ results/practical8/families.txt
```

Now let's run AleRax. We will infer the species tree and sample gene tree distributions in one run:

```
alerax -f results/practical8/families.txt -s MiniNJ -p results/practical8/alerax --gene-tree-samples 100 --species-tree-search HYBRID
```
`-f`, `-s`, and `-p` commands (family file, starting species tree, and output directory) are similar to GeneRax options. `MiniNJ` is a quick inference method to estimate a good starting species tree. `--species-tree-search HYBRID` will estimate the species tree from the distributions using maximum likelihood. `--gene-tree-samples 100` indicates that we want to sample `100` reconciled gene trees per gene family. 


# Optional 

Infer gene trees with ParGenes, and compute the species tree with SpeciesRax from the inferred gene trees. Do you obtain the same species tree (the true species tree can be found here: `data/practical8/referenceSpeciesTree.newick`)? 


# Solution


