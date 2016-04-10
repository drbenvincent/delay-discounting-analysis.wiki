This is a new addition that was not included in the published paper.

## Using the model

A new model, and corresponding JAGS file, are provided and can be called with code such as:
```matlab
hLogKModel = ModelHierarchicalLogK(toolboxPath, 'JAGS', myData, 'hierarchical_logk');
hLogKModel.setMCMCtotalSamples(mcmcSamples);
hLogKModel.setMCMCnumberOfChains(mcmcChains);
hLogKModel.conductInference();
hLogKModel.plotMCMCchains()
hLogKModel.plot()
```

## The probabilistic generative model
Note: the precise hyperparameter values may need to be updated.

**TODO: GRAPHIC HERE**