## ** EXPERIMENTAL ** I cannot recommend using this. MCMC chain convergence is problematic.

This is a new addition that was not included in the published paper.

If you want to avoid group-level inference, then you can use a different model class. This will run a model similar to that presented in the paper, just that there are no group-level parameters, and the priors have to be modified. The model infers `m`, `c`, `epsilon`, `alpha` parameters separately for each individual participant, there is no group-level or hierarchical inference.

A new model, and corresponding JAGS file, are provided and can be called with code such as:
```
sModel = ModelSeparate(toolboxPath, 'JAGS', myData, 'separate');
sModel.setMCMCtotalSamples(mcmcSamples);
sModel.setMCMCnumberOfChains(mcmcChains);
sModel.conductInference();
sModel.plotMCMCchains()
sModel.plot()
```

The new generative model looks like this...
![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/ddToolbox/pics/non-hierarchical.png)