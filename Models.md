Models developed so far...

|              | Discount rate | Magnitude Effect |
| :---         |     :---:             |         :---:  |
| **Discounting parameters**  |  `log(k)`  | `(m,c)`  |
| **Response error parameters**  |  `(alpha, epsilon)`  | `(alpha, epsilon)`  |
| **Independent participants models**  | [ModelSeparateLogK](https://github.com/drbenvincent/delay-discounting-analysis/wiki/Discount-rate,-non-hierarchical) | [ModelSeparateME](https://github.com/drbenvincent/delay-discounting-analysis/wiki/Model:-non-hierarchical) |
| **Semi-Hierarchical estimation models**   |  ModelMixedLogK  | pending      |
| **Hierarchical estimation models**   | [ModelHierarchicalLogK](https://github.com/drbenvincent/delay-discounting-analysis/wiki/Discount-rate,-hierarchical)       | [ModelHierarchicalME](https://github.com/drbenvincent/delay-discounting-analysis/wiki/Regular-hierarchical-model)      |

Alternative models _(currently in experimental phase)_

- **ModelGaussianRandomWalkSimple:** This model tries to model a discount function as a random walk. We infer indifference points as a function of delay (`DB`) and also infer the 'nuisance' response error parameters (`alpha` and `epsilon`). It is non-parametric in the sense that we don't make assumptions about the parametric form of the discount function (e.g. exponential or hyperbolic, etc).



## Hierarchical models

Currently, the hierarchical models estimate discount parameters (either `logk` or `(m, c)`) and the 'nuisance' parameters governing response errors (`alpha` and `epsilon`) by assuming participants are all drawn from a single group. This has the advantage of creating a 'shrinkage effect' which is a core component of hierarchical modelling. This uses our knowledge that participants are drawn from a single group in order to refine our beliefs toward the group mean, but in a principled manner.

If your dataset consists of one homogenous group, then you should use these models.

If you dataset is heterogeneous (i.e. if you have multiple experimental conditions or distinctly different participant groups) then you should either:
- split your data up and apply the hierarchical models to each homogenous group, OR
- use the semi-hierarchical or non-hierarchical models, see below.

[**TODO LIST:** Incorporate a GLM to govern discrete or continuous variables which describe things like group, treatment level, condition, etc.].

### ModelHierarchicalME
The published paper presented the [ModelHierarchicalME](https://github.com/drbenvincent/delay-discounting-analysis/wiki/Regular-hierarchical-model) model, which estimates the magnitude effect, and uses hierarchical Bayesian inference to make estimates about group-level discounting behaviour.

After publication of [the paper](http://link.springer.com/article/10.3758/s13428-015-0672-2) the following models were added...

### ModelHierarchicalLogK
This model retains the hierarchal estimation, but rather than estimating magnitude effect parameters, it just estimates a discount rate. Basically, use of this model assumes that the discount rate is independent from the reward magnitude, i.e. constant. Of course, the magnitude effect is still likely to be present in people's real behaviour, and so it probably makes most sense to use this model when the discounting questions presented to participants involve a relatively narrow range of reward magnitudes.

## Mixed (semi-hierarchical) models
One situation were you would _not_ want to use hierarchical inference is when you have a heterogeneous data sample. For example, if you are testing different groups of people, or they are in different conditions, then it is not valid to assume all participants are coming from a single group. If anything this would lead you to miss genuine differences in discounting behaviour. The 'mixed' models:
- do use prior knowledge about the important discount rate parameters (either `logk` or `(m, c)`).
- but _do not_ use hierarchical inference on the important discounting parameters to avoid the shrinkage effect that would occur from assuming they derive from a single group.
- do use hierarchical inference on the 'nuisance' parameters describing response errors (`alpha` and `epsilon`) because these parameters are unlikely to vary systematically between participant groups or conditions. If you suspect that this might not be the case, then you should use the entirely non-hierarchical models below. 


## Non-Hierarchical models
While hierarchical inference is very useful and has a number of virtues (discussed in the paper), it is also not appropriate in all research contexts. For example, it assumes that participants are drawn from one group. This assumption is not a sensible one to make if you know _a priori_ that your participants come from different populations, or control vs experiment groups etc. 

In these cases the hierarchical estimation would act to decrease the chances of finding differences in discounting behaviour between groups because of the 'shrinkage effect' common in hierarchical models. In these cases, it would be ideal to use models which explicitly incorporate the group or condition that participant data comes from. These models might be developed in the future. If you develop them, that would be interesting, please get in touch.

Currently, the most appropriate way to deal with this is to do away with the hierarchical estimation and make independent inferences about each participant. See the table above for the non-hierarchical models available so far.

## Shrinkage effect of doing hierarchical estimation.
The effect of doing hierarchical estimation, can be seen in the figure below. We will always have uncertainty about a participant's true discount rate (seen here with log(k)) but we can improve our estimates when we assume participants are drawn from a population. When we do this, our belief of the group-level discount rate (bottom panel, thick line) acts to 'shrink' our participant-level estimates toward the group mean. 

![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/img/logk-shrinkage.png)

## Summary
Hopefully the descriptions above are clear. But another way of thinking about the difference between the separate, mixed, and hierarchical terminology that I'm using is in terms of what parameters have hyper-priors which impose shrinkage to the group mean.

### Hyperbolic discounting
|  Model name    | Fixed Effects | Random Effects (by-participant) | Hyper-priors (thus shrinkage to group mean) |
| :---         |     :---:             |         :---:  |  :---:  |
| `separateLogK`  |  -  | `logk`, `alpha`, `epsilon`  | - |
| `mixedLogK`   |  -  | `logk`, `alpha`, `epsilon`  | `alpha`, `epsilon` |
| `hierarchicalLogK`  |  -  | `logk`, `alpha`, `epsilon`  | `logk`, `alpha`, `epsilon` |

### Hyperbolic discounting, with magnitude effect
|  Model name    | Fixed Effects | Random Effects (by-participant) | Hyper-priors (thus shrinkage to group mean) |
| :---         |     :---:             |         :---:  |  :---:  |
| `separateME`  |  -  | `m`, `c`, `alpha`, `epsilon`  | - |
| `mixedME`  |  -  | `m`, `c`, `alpha`, `epsilon`  | `alpha`, `epsilon` |
| `hierarchicalME`  |  -  | `m`, `c`, `alpha`, `epsilon`  | `m`, `c`, `alpha`, `epsilon` (model focussed upon in the paper) |

## When, and how, to use hierarchical inference
[pending]