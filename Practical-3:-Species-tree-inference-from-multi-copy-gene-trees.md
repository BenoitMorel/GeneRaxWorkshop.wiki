# Requirements

# Concatenation


# SpeciesRax


# Optional 

If are ahead of time, I invite you to try any other multi-copy method. You will have to install the tools yourself and check how to run them
* [Asteroid](https://github.com/BenoitMorel/Asteroid/): distance method, infers an unrooted species tree.
* [Astral-Pro-2](https://github.com/chaoszhang/ASTER/blob/master/tutorial/astral-pro.md): quartet method, infers an unrooted species tree
* DupTree: a parsimony method, infers a rooted species tree. But I can't find it anymore :( Please send me a mail if you find it!

# Solution

You have most likely found out that multi-copy methods are able to recover the true tree, while concatenation often fails.

However, do not conclude that concatenation is bad:
* I have "made up" this dataset by selecting multi-copy gene families only and selecting a set of species for which I expected lots of duplication
* Serious concatenation analyses would not just randomly pick genes to concatenate, but would rather carefully select orthologous genes (maybe with gene trees!) to avoid this issue
* I have tried to concatenate the whole dataset and to run ramxl-ng, and it recovered the correct tree (feel free to give it a try if you have enough time)