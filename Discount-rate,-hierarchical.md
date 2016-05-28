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

![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/img/logk-hierarchical.png)


## Example output
This is one of the many plots produced. It shows:
- the posterior distribution for one participant's discount rate, `P( log(k) | data)`
- their response data
- 100 discount functions sampled from the posterior distribution `P( log(k) | data)` (light grey)
- a point estimate of the discount rate (thick line)
 
![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/img/logKexample.png)

## Warning: priors over log(k)
This is a new model that was not included in the original paper. The hyperpriors for `logk` were guesstimated, and so if you are using this for proper work, you will want to check these. More information about priors over `logk` will appear in the future.