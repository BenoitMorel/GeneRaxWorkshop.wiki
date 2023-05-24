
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

Now let's have a look at the outputs. The inferred species tree can be found here: `results/practical8/alerax/species_trees/inferred_species_tree.newick` 

All the reconciliation outputs can be found under `results/practical8/alerax/reconciliations/`. Remember that for each gene family, we sampled `100` reconciled gene trees.  The detail of each reconciliation is in the subdirectory `all`.

Per-family summaries of those reconciliations can be found under `summary`. For instance, have a look at the file `summaries/fam_3_transfers.txt`. This file lists all potential HGTs, with for each line, the two species involved in the transfer, and the proportion of the samples that recovered this HGT. You should observe a high proportion of samples recovering a transfer from the species `14` to the species `12`. Let's now open `summaries/fam_3_perspecies_eventcount.txt`. This file gives for each species the number of each event (normalized by the number of samples). Those numbers can be greater than 1 (for instance if their were two duplications in the same species). What is the proportion of samples that recover a transfer starting from `14`? Is that consistent with what you observed in the transfers file? Open any reconciliation sample (e.g. `all/fam_3_4.xml`) from this family with Thirdkind. Do you observe a transfer starting from `14`?

If you now look at `summaries/fam_10_transfers.txt`, the inferred transfers should be less clear (in my run, the strongest transfer that I observe is supported by only half of the samples). The advantage of AleRax is that you can quantify how confident you can be that an event occurred, and that alternative plausible reconciliations are also listed.

At the top level of the reconciliation directory, AleRax also provides general information about the per-species number of gene events and all the transfers (and their number) that occurred. Those numbers are summed over all families (but normalized by the number of samples). 









# Optional

Infer gene trees with ParGenes, and compute the species tree with SpeciesRax from the inferred gene trees. Do you obtain the same species tree (the true species tree can be found here: `data/practical8/referenceSpeciesTree.newick`)? 


# Solution


