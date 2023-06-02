In this practical, we will cover two standard method for inferring a species tree from single copy gene families: supermatrix (with RAxML-NG) and gene tree (ASTRAL-III). 


# Supermatrix

We will first build a partitioned supermatrix from all gene alignments, and then run RAxML-NG to infer a tree.
I have written a script to do the concatenation for you: `concatenate.py` takes as input a directory with MSAs, a substitution model, and the prefix for the output files. The two last parameters are irrelevant for this practical.

```
mkdir -p results/practical2/supermatrix
 ./scripts/concatenate.py data/practical1/dataset2/alignments/ GTR results/practical2/supermatrix/supermatrix none min
```

Have a look at the partition file (`results/practical2/supermatrix/supermatrix.part`): each line corresponds to a partition (a chunk of the supermatrix). Here, we use the same model (GTR) for each partition, but you could also use different models.  You can also have a look at the output alignment file, and check that it's the concatenation of all the input alignments.

We can now run RAxML-NG. You can use the parameter "--model" to specify the partition file. 
```
raxml-ng --msa results/practical2/supermatrix/supermatrix.fasta --model results/practical2/supermatrix/supermatrix.part --prefix results/practical2/supermatrix/raxml --threads 2 --all
```

`-all` performs 20 tree searches and automatically decides the number of bootstrap trees required to get stable support values (here it should need 50). We are using 2 threads for this run. You can type the command `top` in another console to check that raxml uses ~200% of CPU.

Have a look at the output file tree (`results/practical2/supermatrix/raxml.raxml.support`). How much would you trust the (unrooted) tree topology?

Do you remember which unit raxml-ng uses for the branch lengths? Assuming a constant rate of mutations across species, where would you place the root? (There is a solutions section at the end of this page)

# ASTRAL

To run ASTRAL, we first need to infer the gene trees, and then to run ASTRAL on the list of trees. You can do it manually (we already computed the gene trees in practical 1). You can also use ParGenes to perform both operations for you:

```
pargenes.py -a data/practical1/dataset2/alignments/ -o results/practical2/astral -c 2 -R "--model GTR" --use-astral 
```

This is almost the same command as in the practical 1, but we add `--use-astral` to infer a species tree from the gene trees. Have a look at the astral tree (`results/practical2/astral/astral_run/output_species_tree.newick`). Please note that the convention for support values (between 0 and 1) is different than the raxml convention (between 0 and 100). How much would you trust the species tree?

Do you remember the unit used for branch lengths with Astral?

Do raxml-ng and astral produce the same tree? If not, what could explain the difference? (spoiler: there are many potential explanation, and it's hard to tell which one is correct :)).


# Solutions

RAxML-NG outputs branch lengths in units of expected average number of substitutions per sites. The root should be placed between taxa `1` and `2` on one side, and the rest of the tree on the other side, because it would balance the tree best. Note that this is more or less what methods such as midpoint rooting, MAD rooting, or MinVar do.

Astral outputs branch lengths in coalescent units.

In my case, I obtained different trees with raxml and astral. Here are potential explanations for the differences:
- 1) Astral is wrong, because the input gene trees are unreliable (remember, that was the conclusion from practical 1)
- 2) RAxML-NG is wrong, because of ILS 
- 3) Astral and/or RAxML-NG are wrong, because there is not enough data or because some branch lengths of the true species tree are very short and thus difficult to resolve.

It turns out that both are wrong. I generated the dataset without ILS, but there is not that much data. Interestingly, RAxML-NG is quite confident (high support values) despite being wrong on one split.

