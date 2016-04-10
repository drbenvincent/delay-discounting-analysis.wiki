This is a new addition that was not included in the published paper.

If you want to avoid group-level inference, then you can use a different model class. This will run a model similar to that presented in the paper, just that there are no group-level parameters, and the priors have to be modified. The model infers `m`, `c`, `epsilon`, `alpha` parameters separately for each individual participant, there is no group-level or hierarchical inference.

## Using the model

A new model, and corresponding JAGS file, are provided and can be called with code such as:
```matlab
sModel = ModelSeparateME(toolboxPath, 'JAGS', myData, 'separate');
sModel.setMCMCtotalSamples(mcmcSamples);
sModel.setMCMCnumberOfChains(mcmcChains);
sModel.conductInference();
sModel.plotMCMCchains()
sModel.plot()
```

## The probabilistic generative model
Note: the precise hyperparameter values may need to be updated.
![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/ddToolbox/pics/non-hierarchical.png)

## ** Warning ** 
Be especially careful to check chain convergence with this model. I have found it works fine for some datasets, but has problematic convergence for other datasets. Current ideas are:
- priors may need some adjustment
- may need to rethink parameterisation of response errors (`alpha`,`epsilon`).