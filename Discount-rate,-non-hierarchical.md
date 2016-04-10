This is a new addition that was not included in the published paper.

## Using the model

A new model, and corresponding JAGS file, are provided and can be called with code such as:
```matlab
sLogKModel = ModelSeparateLogK(toolboxPath, 'JAGS', myData, 'separate_logk');
sLogKModel.setMCMCtotalSamples(mcmcSamples);
sLogKModel.setMCMCnumberOfChains(mcmcChains);
sLogKModel.conductInference();
sLogKModel.plotMCMCchains()
sLogKModel.plot()
```

## The probabilistic generative model
Note: the precise hyperparameter values may need to be updated.

**TODO: GRAPHIC HERE**