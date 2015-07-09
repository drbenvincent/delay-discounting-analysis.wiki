# Overview of model classes
A number of analysis classes are provided

*** TOTO: PROVIDE OVERVIEW HERE ***

# modelHierarchical class
The modelHierarchical class implements the main model presented in the paper. That is is is a hierarchical model of multiple participants drawn from a single group. The magnitude effect is modelled, so the key delay discounting parameters are $m$ and $c$. But we also have (potentially nuisance variables) of comparison acuity $(\alpha)$ and error rate $(\eta)$. 

![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/ddToolbox/pics/hierarchical.png)

## modelHierarchical()
This is the class constructor. Create an object by:

    myAnalysis = modelHierarchical(toolboxPath)

where `toolboxPath` is a string defining the path to the toolbox folder

## plot()
This runs a number of functions which plots:
* univariate summary statistics
* group level analyses
* participant level analyses, for each participant
* MCMC diagnostics

To call it you need to provide the data object so that data can be plotted:

    myAnalysis.plot(myDataObject)