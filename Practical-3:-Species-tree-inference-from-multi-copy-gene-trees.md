# Requirements

* python3 with ete3
* GeneRax (we'll use SpeciesRax)
* RAxML-NG (if you have installed ParGenes, you already have it)

# Subsample the data

We will work with a dataset covering 14 mammal species. This time, the expected species tree is provided. We are working with multi-copy gene families (a family might contain several genes from the same species, e.g. because of duplications). I also provide mapping files, that map each gene to one of the 14 species. You first need to decompress the archive:

```
tar -xzf data/practical3/mammals.tar.gz -C data/practical3/
```

The dataset that we want to analyze is quite large (333 mammal gene families) for the practical. We will first randomly select a subset of families to run the analyses faster. If you are ahead of time, you can rewrite the script yourself in the scripting language of your choice, to sharpen your programming skills (without ChatGPT :D). 

My subsampling script takes as input a random seed. If you don't know what a seed is, it's a number that you can give to programs that use randomness, in order to be able to reproduce a run: if you run the same program twice with the same inputs AND the same random seed, they _should_ output the exact same result. If you run them with a different seed, they _might_ output different results. Programs such as RAxML-NG and SpeciesRax/GeneRax also allow users to specify a seed.

I encourage you NOT to use the same seed as your neighbors, to check that you get similar results with different subsamplings.

The first parameter is the input datadir, the second parameter is the output datadir, the third parameter is the proportion of families that we want to keep, and the last parameter is the random seed (replace it with another value):
```
mkdir -p results/practical3/
python ./scripts/subsample_families.py data/practical3/mammals/  results/practical3/mammal_subsampled 0.1 42 # REPLACE 42 with any other number
```


# Concatenation

```
./scripts/concatenate.py results/practical3/mammal_subsampled/alignments/ GTR results/practical3/mammal_subsampled/concatenation none min
```

The script should generate an alignment file (`results/practical3/mammal_subsampled/concatenation.fasta`) and a partition file (`results/practical3/mammal_subsampled/concatenation.part`). You can now run RAxML-NG yourself on the generated supermatrix. The partition file can be specified with the `--model` option. I let you find the command yourself, but you can also look at the command that I have used in the `Solution` section.




# SpeciesRax


# Optional 

If are ahead of time, I invite you to try any other multi-copy method. You will have to install the tools yourself and check how to run them
* [Asteroid](https://github.com/BenoitMorel/Asteroid/): distance method, infers an unrooted species tree.
* [Astral-Pro-2](https://github.com/chaoszhang/ASTER/blob/master/tutorial/astral-pro.md): quartet method, infers an unrooted species tree
* DupTree: a parsimony method, infers a rooted species tree. But I can't find it anymore :( Please send me a mail if you find it!

# Solution

Running raxml-ng on the concatenated alignment:
```

```

You have most likely found out that multi-copy methods are able to recover the true tree, while concatenation often fails.

However, do not conclude that concatenation is bad:
* I have "made up" this dataset by selecting multi-copy gene families only and selecting a set of species for which I expected lots of duplication
* Serious concatenation analyses would not just randomly pick genes to concatenate, but would rather carefully select orthologous genes (maybe with gene trees!) to avoid this issue
* I have tried to concatenate the whole dataset and to run ramxl-ng, and it recovered the correct tree (feel free to give it a try if you have enough time)

