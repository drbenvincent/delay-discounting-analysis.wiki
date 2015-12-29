## ** Work in progress **

If you want to avoid group-level inference, then you can use a different model class. This will run a model similar to that presented in the paper, just that there are no group-level parameters. The model infers `m`, `c`, `epsilon`, `alpha` parameters separately for each individual participant. 

It is very easy to do this. All you do is, when you create your model object, you create it as an instance of the `modelSeperate` class rather than the `modelHierarchical` class.

An example of how to do this has been added to the demo file `SCRIPT.m`.

This uses a different generative model, which is not outlined in the published paper, but which is a straight forward adaptation. **TODO: finish specifying priors**
![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/ddToolbox/pics/non-hierarchical.png)