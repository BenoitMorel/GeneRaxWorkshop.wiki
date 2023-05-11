# Requirements

* python3
* GeneRax
* [Phylo.io](https://phylo.io/index.html#) or any tree viewer.

# SpeciesRax and missing data

In this context, _missing data_ represents gene sequences that should belong to a gene family but that are not present in our gene family (e.g. because it was filtered out, wrongly placed into another family, or not sampled). A gene sequence that has gaps but also characters that are not gaps does not count as missing data. Lost genes do not count as missing data. To my knowledge, there is no method that can differentiates missing data from gene loss. 

Some species tree inference methods are more sensitive to missing data than others. For all methods, missing data obviously implies less information, and there is nothing that can be done about this. But for some methods, families with missing data might bias the inference process. In particular, reconciliation methods (such as SpeciesRax) that rely on detecting gene events, and in particular gene losses, can be impacted by missing data. This is because they mixed up lost genes and missing genes.

SpeciesRax implements a special mode (`--prune-species-tree`) that partially corrects this bias. If you want to know more, please read our [paper](https://academic.oup.com/mbe/article/39/2/msab365/6503503). In this tutorial, we will illustrate how missing data can bias SpeciesRax and how to fix it.



# Without missing data

We will first analyze a dataset without missing data. This time, I have generated the gene trees for you. The trees and alignments can be found under `data/practical4/mammals/`. We will first use the script `build_family_file.py` 

```
mkdir -p results/practical4/mammals_full
python3 deps/GeneRax/scripts/build_family_file.py NONE data/practical4/mammals_full/trees/ data/practical4/mammals_full/mappings/ NONE results/practical4/mammals_full/families.txt
```

We can then run SpeciesRax:

```
generax -f results/practical4/mammals_full/families.txt -s random --prefix results/practical4/mammals_full/speciesrax_run --strategy SKIP --si-strategy HYBRID --do-not-reconcile
```

You can find the inferred species tree in `results/practical4/mammals_full/speciesrax_run/species_trees/inferred_species_tree.newick `. I also provide a reference tree (`data/practical4/reference_species_tree.newick`). Check that the inferred tree corresponds to the reference tree (either using a tree viewer or by computing the RF distance between the two trees with the script `scripts/rf_distance.py`)


# With missing data

For this section, I randomly filtered out 40% of the genes. The corresponding gene trees can be found under `data/practical4/mammals_missing`. Repeat the steps of the previous section on this dataset. Do not forget to change the output paths.

Do you obtain the correct species tree?

Let's try again with the `--prune-species-tree` option of GeneRax. Do not forget to change the output paths.

Do you obtain the correct species tree?


# Optional

Try to install and run alternative species tree inference methods, such as Astral-Pro. Does it find the correct tree?

# Solution and discussion

You should obtain the wrong tree without `--prune-species-tree` and the correct species tree with `--prune-species-tree`.
 Interestingly, removing 40% of the sequences from the gene families has more impact than removing 90% of the gene families (see practical 3). This is because removing data does not just reduce the quantity of information, but also biases our reconciliation model.

 Astral-Pro should also retrieve the correct tree. Quartet methods are not affected by the missing data bias that I described. However, missing data might generate "hidden paralogy" (see my lecture), which can affect both Astral-Pro and SpeciesRax, even with the `--prune-species-tree` option. 


  

