## Which priors might you want to change?
The paper discusses the priors of the model. 

### Prior over slope of the magnitude effect
The prior over `m` was well thought out and is described in depth in the Appendix of the paper. So there should be little need to change this, aside from perhaps if you were investigating a specific sub-population of people who deviated from the general population in some way. Of course, as we get more information about the magnitude effect, the prior over `m` could be updated to reflect this increased knowledge.

### Prior over the intercept of the magnitude effect
The prior over `c` was kept very uninformative, on the basis that it reflects a scaling up or down of discount rates. This can vary a lot between participants, and of course the intercept will change depending upon the unit of reward, is it £, €, or $, or even in number of chocolates? Therefore people may well want to provide a bit more of an informative prior over the intercepts which is appropriate for your research context.

### Priors over error rate (`epsilon`) and comparison acuity (`alpha`)
It is most likely that priors over `epsilon` and `alpha` need to be updated, in comparison to what was presented in the paper. These worked very well for the dataset included in the paper. However, because the psychometric function was a new proposal to capture errors or deviation from the model, there was little previous basis to choose the priors.

After having analysed a number of other more complex and noisy datasets, MCMC chain convergence is most common with the `epsilon` and `alpha` parameters.

**I am currently working on updated suggestions for priors for `epsilon` and `alpha` that lead to more robust chain convergence across different datasets.** In the mean time, I have provided some additional figures (which are automatically produced and saved) in order to give a bit of insight into the priors and posteriors for these parameters and hyper-parameters.

![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/img/hierarchicalME-methodspaper-kirby27-PsychometricParams.png)

Priors are shown in light gray, although they are not always visible because they are non-informative and thus very broad. Posteriors are shown in dark gray, or in coloured lines for different participants

## How to change priors
If you need to do this, this can be done in the JAGS model description [/ddToolbox/jagsModels/hierarchicalME.txt](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/ddToolbox/models/hierarchicalME.txt). The pertinent information is in the following lines

```
# Group-level hyperpriors (see Appendix A1 and A2 for details)

# slope (uninformative, see Appendix A)
groupMmu        ~ dnorm(-0.243, 1/( (0.027*10)^2))
groupMsigma     ~ dnorm( 0.072, 1/( (0.025*10)^2)) T(0,)

# intercept 
groupCmu        ~ dnorm(0, 1/(10000^2))
groupCsigma     ~ dunif(0, 10000) 

# comparison acuity (alpha)
groupALPHAmu        ~ dunif(0,10000)
groupALPHAsigma     ~ dunif(0,10000)

# error rates (epsilon)
groupW          ~ dbeta(1.1, 10.9)  # mode for lapse rate
groupKminus2    ~ dgamma(0.01,0.01) # concentration parameter
groupK          <- groupKminus2+2
```

It is very important to ensure that changes are reflected in the next part of the JAGS model which samples from the priors. Here is the relevant code snippet:

```
# Sample hyperpriors (Make sure values correspond to the priors given above)
# We draw these samples, that are independent from the data, so that we can plot our prior beliefs of group-level parameters. These will be determined by the actual values given in the priors. 
# IMPORTANT - Make sure the numerical values you provide below match the priors above.

# slope 
glMprior        ~ dnorm(groupMmuprior, 1/(groupMsigmaprior^2))
groupMmuprior   ~ dnorm(-0.243, 1/( (0.027*10)^2))
groupMsigmaprior~ dnorm( 0.072, 1/( (0.025*10)^2)) T(0,)

# intercept (sample from the prior, independent from the data)
glCprior             ~ dnorm(groupCmuprior, 1/(groupCsigmaprior^2))
groupCmuprior        ~ dnorm(0, 1/(10000^2))
groupCsigmaprior     ~ dunif(0, 10000) 

# comparison acuity 
glALPHAprior         ~ dnorm(groupALPHAmu, 1/(groupALPHAsigma^2)) T(0,)
groupALPHAmuprior    ~ dunif(0,10000)
groupALPHAsigmaprior ~ dunif(0,10000)

# error rates 
glEpsilonprior       ~ dbeta(groupWprior*(groupKprior-2)+1 , (1-groupWprior)*(groupKprior-2)+1 ) T(,0.5)
groupWprior          ~ dbeta(1.1, 10.9)  # mode for lapse rate
groupKminus2prior    ~ dgamma(0.01,0.01) # concentration parameter
groupKprior          <- groupKminus2prior+2
```