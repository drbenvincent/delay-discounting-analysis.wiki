Models developed so far...

|              | Discount rate | Magnitude Effect |
| :---         |     :---:             |         :---:  |
| **Discounting parameters**  |  `log(k)`  | `(m,c)`  |
| **Response error parameters**  |  `(alpha, epsilon)`  | `(alpha, epsilon)`  |
| **Independent participants models**  | [ModelSeparateLogK](https://github.com/drbenvincent/delay-discounting-analysis/wiki/Discount-rate,-non-hierarchical) | [ModelSeparateME](https://github.com/drbenvincent/delay-discounting-analysis/wiki/Model:-non-hierarchical) |
| **Hierarchical estimation models**   | [ModelHierarchicalLogK](https://github.com/drbenvincent/delay-discounting-analysis/wiki/Discount-rate,-hierarchical)       | [ModelHierarchicalME](https://github.com/drbenvincent/delay-discounting-analysis/wiki/Regular-hierarchical-model)      |

## Hierarchical models

### ModelHierarchicalME
The published paper presented the [ModelHierarchicalME](https://github.com/drbenvincent/delay-discounting-analysis/wiki/Regular-hierarchical-model) model, which estimates the magnitude effect, and uses hierarchical Bayesian inference to make estimates about group-level discounting behaviour.

After publication of [the paper](http://link.springer.com/article/10.3758/s13428-015-0672-2) the following models were added...

### ModelHierarchicalLogK
This model retains the hierarchal estimation, but rather than estimating magnitude effect parameters, it just estimates a discount rate. Basically, use of this model assumes that the discount rate is independent from the reward magnitude, i.e. constant. Of course, the magnitude effect is still likely to be present in people's real behaviour, and so it probably makes most sense to use this model when the discounting questions presented to participants involve a relatively narrow range of reward magnitudes.

## Non-Hierarchical models
While hierarchical inference is very useful and has a number of virtues (discussed in the paper), it is also not appropriate in all research contexts. For example, it assumes that participants are drawn from one group. This assumption is not a sensible one to make if you know _a priori_ that your participants come from different populations, or control vs experiment groups etc. 

In these cases the hierarchical estimation would act to decrease the chances of finding differences in discounting behaviour between groups because of the 'shrinkage effect' common in hierarchical models. In these cases, it would be ideal to use models which explicitly incorporate the group or condition that participant data comes from. These models might be developed in the future. If you develop them, that would be interesting, please get in touch.

Currently, the most appropriate way to deal with this is to do away with the hierarchical estimation and make independent inferences about each participant. See the table above for the non-hierarchical models available so far.