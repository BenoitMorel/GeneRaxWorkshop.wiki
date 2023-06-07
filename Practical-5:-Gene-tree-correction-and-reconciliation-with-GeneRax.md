# Reconciliation with GeneRax (without gene tree correction)

In this practical, we will work with two plant gene families (under `data/practical5/plants/families/`). Feel free to explore the files under this directory. I already precomputed gene trees with RAxML-NG. I also provide alignment files, mapping files (to map genes to species), and the species tree is provided (`data/practical5/plants/speciesTree.newick`). 

First, create an empty directory to store our results:
```
mkdir -p results/practical5/plants/
```

Let's try to reconcile the gene trees _without_ gene tree correction:


```
generax --families data/practical5/plants/families.txt --species-tree data/practical5/plants/speciesTree.newick  --rec-model UndatedDL --prefix results/practical5/plants/no_correction/ --strategy EVAL
```

* The file [families.txt](https://github.com/BenoitMorel/GeneRaxWorkshop/blob/main/data/practical5/plants/families.txt) contains the paths to the per-family files (the gene trees, the gene-species mappings, and the substitution model).
* `UndatedDL` is the model of gene tree evolution, that allows duplications and losses (no HGT). To allow HGT, you need to replace it with `UndatedDTL` (which is the default model). Here, we don't expect HGT so we disable it.
* `EVAL` is the gene tree search strategy. Here, we do not want to optimize the gene tree topology. We only want to reconcile the precomputed gene tree with the species tree.
* `results/practical5/plants/no_correction/` is the output directory. This directory will be created. **Important**: do not forget to remove it or to use another prefix if you want to rerun GeneRax from scratch.

We can now check the number of inferred events for one of the two families in the file `results/practical5/plants/no_correction/reconciliations/Phy003AED5_CUCME_eventCounts.txt`.  
* S is the number of speciations for which both child lineages survived
* SL is the number of speciations for which one of the two child lineages went extinct
* D is the number of duplications
* T is the number of transfers for which both child lineages survived
* TL is the number of transfers for which the gene went extinct in the origin species.
* Leaf is the number of leaves in the gene tree

That's quite a lot of duplications and losses (to count the losses, count the "SL" and "TL" events)... We can also have a closer look by visualizing the reconciliation. Open the reconciliation file `results/practical5/plants/no_correction/reconciliations/Phy003AED5_CUCME_reconciliated.xml` with  [ThirdKind](http://thirdkind.univ-lyon1.fr/). You have to use the Browse button under "Single recPhyloXML file : 2-level reconciliation", find your xml file, open it, and then click on "Generate SVG" (you don't need to check the optional box).

If you encounter in issue with Thirdkind, you can also have a look at the Thirdkind output that I generated [here](https://github.com/BenoitMorel/GeneRax/blob/master/data/pictures/rec_no_correction.svg).

Why do we observe so many duplications and losses? 

# Gene tree correction and reconciliation

Gene MSAs are often too short to correctly resolve the gene trees. As a result, the gene trees inferred from the MSAs are often inaccurate. Most of the time, this causes reconciliation tools to **overestimate** the number of duplication, loss, and transfer events, as well as the ancestral gene content size. Indeed, adding "artificial" gene events is the only way for making the (wrong) gene trees and the species tree compatible with each other.

To solve this problem, we have to perform gene tree correction first. GeneRax uses a joint model of sequence and gene evolution to infer accurate gene trees from the MSAs _and_ the species tree. For more information about the method, please read our [manuscript](https://academic.oup.com/mbe/article/37/9/2763/5851843). Run the following command (if you have MPI installed, you can also parallelize with `mpiexec -np 4` and replace `4` with the number of cores that you have on your machine):
```
generax --families data/practical5/plants/families.txt --species-tree data/practical5/plants/speciesTree.newick  --rec-model UndatedDL --prefix results/practical5/plants/correction/ --strategy SPR --max-spr-radius 3
```

We have changed the strategy (SPR instead of EVAL) and the output directory name. The gene tree correction is a tree search algorithm and takes more time than the reconciliation alone. The parameter `--max-spr-radius 3` makes the run faster but potentially less accurate (we only use it for this workshop because some of your workstations are very slow). The new reconciliation file is: `results/practical5/plants/correction/reconciliations/Phy003AED5_CUCME_reconciliated.xml`. I obtain the following [reconciliation](https://github.com/BenoitMorel/GeneRax/blob/master/data/pictures/rec_correction.svg). 

What is the effect on the number of gene duplications and losses? Does it look more plausible?


# Per family DTL probabilities

By default, all families share the same DTL rates. GeneRax also provides an option to estimate one set of DTL rates per family (`--per-family-rates`).

Run:
```
generax --families data/practical5/plants/families.txt --species-tree data/practical5/plants/speciesTree.newick  --rec-model UndatedDL --prefix results/practical5/plants/correction_perfam/ --strategy SPR --per-family-rates  --max-spr-radius 3
```

You can find the per-family rates in the `stats.txt` files: `results/practical5/plants/correction_perfam/results/Phy003AED5_CUCME/stats.txt`
Check this [page](https://github.com/BenoitMorel/GeneRax/wiki/GeneRax#outputs) for a description of the file. Do the families have the same duplication and loss rates? 


# Optional: what about HGTs?

Try to run GeneRax on the cyanobacteria dataset (`data/practical5/cyanobacteria/`). You will need to create a family file with the unique gene family from this dataset. Do not forget to replace the `UndatedDL` model with the `UndatedDTL` model, to allow transfer events.

