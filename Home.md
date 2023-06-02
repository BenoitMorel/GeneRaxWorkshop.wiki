Welcome to the GeneRax workshop! 

# General guidelines: 

* If you need help: first ask your neighbor if he can help you. Otherwise, do not hesitate to ask the instructors. If you are doing this from home, you can ask questions by [opening an issue](https://github.com/BenoitMorel/GeneRaxWorkshop/issues).
* Work with your neighbors: I sometimes ask questions in the practical, I encourage you to discuss the answer with your neighbors. 
* If you are ahead of time, I sometimes suggest some optional tasks that are a bit more challenging. Alternatively, you can skip the optional tasks and challenge the tools by running some of the analyses on your own data. 
* If you run late, skip the practical that is blocking you and go to the next one.
* If there is a mistake in the practical, or if a command does not work on your laptop (I only tried on linux, there might be a few differences on mac for instance) and you have a bypass, please share it with your colleagues: [open an issue](https://github.com/BenoitMorel/GeneRaxWorkshop/issues), describe the problem and your solution.   
* I ran the practical myself on my laptop, and provide all the output file [here](https://github.com/BenoitMorel/GeneRaxWorkshop/blob/main/benoit_results.tar.gz). You can extract the file with `tar -xzf benoit_results.tar.gz`. You shouldn't need those file if everything goes fine. 
* Enjoy ;-)

# Are you familiar with the UNIX command lines?

Most tools that we will use do not have a graphical interface. You will have to use the UNIX console to run them. If you don't know the basic commands (`ls`, `rm`, `cp`, `mv`, `cat` etc.), you might want to learn them first. For instance:
* A quick introduction to the command line [here](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview) (read 3, 4, and 5)
* A [list](https://www.guru99.com/linux-commands-cheat-sheet.html) of the basic commands

If you are uncomfortable with using the console, I strongly encourage you to do this practical in pair with another student that knows how to use it.

In this workshop, all commands and scripts can be run from the root directory of this github repository (`GeneRaxWorkshop`).


# Getting started:

Before starting, please update the repository:
```
git pull
```

Check that you have all the required dependencies installed (check the README file). Here is the list of all practicals. Each of them should not require more than 30min. I highlighted the most important ones (if you run late, skip the non-highlighted ones):

First session:
* [**practical 1**](https://github.com/BenoitMorel/GeneRaxWorkshop/wiki/Practical-1:-Gene-tree-incongruence-or-gene-tree-error%3F): Gene tree incongruence or gene tree error?
* [practical 2](https://github.com/BenoitMorel/GeneRaxWorkshop/wiki/Practical-2:-Species-tree-inference-from-single-copy-families): Species tree inference from single-copy gene families
* [**practical 3**](https://github.com/BenoitMorel/GeneRaxWorkshop/wiki/Practical-3:-Species-tree-inference-from-multi-copy-gene-trees): Species tree inference from multi-copy gene families
* [practical 4](https://github.com/BenoitMorel/GeneRaxWorkshop/wiki/Practical-4:-Species-tree-inference-from-multi-copy-gene-trees-with-missing-data): Species tree inference from multi-copy gene families with missing data

Second session: 
* [**practical 5**](https://github.com/BenoitMorel/GeneRaxWorkshop/wiki/Practical-5:-Gene-tree-correction-and-reconciliation-with-GeneRax): Gene tree correction and reconciliation with GeneRax
* [practical 6](https://github.com/BenoitMorel/GeneRaxWorkshop/wiki/Practical-6:-Gene-tree-reconciliation,-what's-wrong-with-this-dataset%3F): What's wrong with this dataset?
* [practical 7](https://github.com/BenoitMorel/GeneRaxWorkshop/wiki/Practical-7:-Impact-of-ILS): Impact of ILS on gene tree reconciliation
* [practical 8](https://github.com/BenoitMorel/GeneRaxWorkshop/wiki/Practical-8:-Introduction-to-AleRax): Introduction to AleRax
