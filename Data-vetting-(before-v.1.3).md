# _This advice applies to old code (before version 1.3)_

Because the analysis includes a parameter for each participant's baseline error rate (`epsilon`) it should mean that participants who are not paying attention should not have undue influence on parameter estimates of other participants - through the group-level estimates.

However, it still makes a lot of sense to exclude participant data if their error rates are genuinely very high because it doesn't contribute any meaningful information to your dataset. This is of course a matter of judgement, but I provide some guidance and thoughts here.

The recommended approach is to:

1. run the entire analysis on all participant data
2. make participant exclusion decisions based on this
3. re-run the entire analysis without excluded participants. It is important to do this - the hierarchical nature of the inferences means that inferences about individual participants are affected by the rest of the participants.

As part of the outputs, we will get a univariate summary which includes our inferences for the participant's lapse rate (`epsilon`). We could then base our participant exclusion criteria on this inferred lapse rate.

![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/img/example-univariate.png)

We can see in this dataset, some participants have high inferred error rates (see shaded region). These participants also have very wide credible regions for the slope and intercept parameters of the magnitude effect compared to the other participants.

However, I think that exclusion should be based on a more thorough examination of the data. Examples are provided below, along with the reasoning.

## Example 1 - clearly exclude
This next participant should clearly be excluded. We can see that the model is not capable of accounting for this participant's responses, and so estimates of `m` and `c` are effectively meaningless. We can tell this because:
- The posterior for `epsilon` shows credibility for high values (close to 50%).
- This means that the psychometric curve is fairly flat, meaning that the model is predicting the probability of choosing the delayed reward is about 50:50 regardless of the difference between present subjective values of the immediate and delayed rewards (VB-VA)
- We can also see that the posterior over `m` and `c` is very broad compared to other participants, and so the data is unable to well-specify precise parameter values. Put another way, many `(m,c)` parameters are equally capable of accounting for the data.
- Finally, we can see that the preferences between immediate and delayed choices (far right plot) displays no clear pattern. This suggests that this participant was either responding randomly, or that they have very exotic discounting preferences.

![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/img/HH-data-param.png)

## Example 2 - exclude: data unable to constrain parameter estimates

This next participant shows an interesting edge case. We can see (far right plot) that they always chose the delayed reward, and so the data is insufficient to properly assess the posterior over parameters. If we were using a likelihood approach then this data would be unusable. But because we have a prior, it is interesting to note that the Bayesian approach does in fact let us do inference, and we do have a posterior over `(m,c)`. If I had participants like this in a dataset for a paper I would exclude them on the basis that their data are insufficient to provide information to the group level estimates. However, there could be some research situations where this pattern of results is particularly interesting. It also perhaps highlights a limitation in the delay discounting experiment used: in theory one should be able to find an indifference point for even the most impulsive, or non-impulsive person. Unless of course they are trying to prove a point, in which case their data is not useful anyway.

![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/img/BF-data-param.png)

## Example 3 - could be argued both ways

This participant is more complex and cases like this deserve careful thought.

![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/img/KR-data-param.png)

The posterior over error rate (epsilon) gives us an indication that we should pay attention to this participant. Higher error rates (toward 0.5) correspond to flat psychometric functions, meaning that the model cannot describe the participant's responses very well. 

We can see the psychometric function (2nd subplot) is not completely flat, but it visually demonstrates how the model's guess of probability of choosing the delayed reward is quite tepid. We can also see that the participant's data is not well described by the model (far right plot). The plane (indifference surface) would ideally separate the immediate from the delayed responses, but we can see that it does not do a good job of this.

**Arguments to exclude participants such as this:** According to the `epsilon` parameter, we are lead to believe that the model is not a good explanation of the participant's responses. One could argue exclusion on the basis that even though the `(m,c)` parameters are sensible, they are in effect meaningless because the model is not a good description of the data. Setting a threshold on epsilon would be a reasonable criterion to use for participant exclusion. However this must be made very clear in any paper because it could introduce a selection bias for participants who happen to discount according to the hyperbolic + magnitude effect model. Although how much of a problem this would be is unknown.

**Arguments against excluding participants such as this:** We can also see, looking at their responses and the indifference surface, that there responses are not completely arbitrary. They seem to have a consistent and coherent set of preferences, just that they are not adequately described by the current model. Under this view, while the model is not a perfect description of the participant, the `(m,c)` estimates are meaningful best guess at describing the participant's data.

## Examples of 'good' data
Here are a number of examples of quality data. They are all marked by:
- belief that `epsilon` (error rates) are toward the low side
- which means that psychometric functions are not flat. The more like a step function the psychometric functions are, the better the model is able to account for participant responses
- relatively precise posterior distributions over `(m,c)`
- an indifference surface which does a reasonable job of separating immediate from delayed rewards

![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/img/XB.png)

![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/img/OQ.png)

![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/img/JC.png)

![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/img/DO.png)