# Discount functions available

Note that `Separate`, `Mixed` and `Hierarchical` refers to the level of parameter pooling (hierarchical inference). See the page [Decide on level of parameter pooling](https://github.com/drbenvincent/delay-discounting-analysis/wiki/Decide-on-level-of-hierarchical-inference) for more information on this.

## Exponential discounting
|  Model name    | Fixed Effects | Random Effects (by-participant) | Hyper-priors (thus shrinkage to group mean) |
| :---         |     :---:             |         :---:  |  :---:  |
| `ModelSeparateExp1`  |  -  | `k`, `alpha`, `epsilon`  | - |
| `ModelMixedExp1`   |  -  | `k`, `alpha`, `epsilon`  | `alpha`, `epsilon` |
| `ModelHierarchicalExp1`  |  -  | `k`, `alpha`, `epsilon`  | `k`, `alpha`, `epsilon` |

## Hyperbolic discounting
|  Model name    | Fixed Effects | Random Effects (by-participant) | Hyper-priors (thus shrinkage to group mean) |
| :---         |     :---:             |         :---:  |  :---:  |
| `ModelSeparateLogK`  |  -  | `logk`, `alpha`, `epsilon`  | - |
| `ModelMixedLogK`   |  -  | `logk`, `alpha`, `epsilon`  | `alpha`, `epsilon` |
| `ModelHierarchicalLogK`  |  -  | `logk`, `alpha`, `epsilon`  | `logk`, `alpha`, `epsilon` |

## Hyperbolic discounting, with magnitude effect
|  Model name    | Fixed Effects | Random Effects (by-participant) | Hyper-priors (thus shrinkage to group mean) |
| :---         |     :---:             |         :---:  |  :---:  |
| `ModelSeparateME `  |  -  | `m`, `c`, `alpha`, `epsilon`  | - |
| `ModelMixedME`  |  -  | `m`, `c`, `alpha`, `epsilon`  | `alpha`, `epsilon` |
| `ModelHierarchicalME`  |  -  | `m`, `c`, `alpha`, `epsilon`  | `m`, `c`, `alpha`, `epsilon` (model focussed upon in the paper) |

## Hyperboloid
Hyperboloid discounting, of the form `1/[(1+kD)^S]`. This is equivalent to exponential discounting of subjective time (according to Webber's Law).

|  Model name    | Fixed Effects | Random Effects (by-participant) | Hyper-priors (thus shrinkage to group mean) |
| :---         |     :---:             |         :---:  |  :---:  |
| `ModelSeparateHyperboloid `  |  -  | `logk`, `S`, `alpha`, `epsilon`  | - |
| `ModelMixedHyperboloid `  |  -  | `logk `, `S`, `alpha`, `epsilon`  | `alpha`, `epsilon` |
| `ModelHierarchicalHyperboloid `  |  -  | `logk `, `S`, `alpha`, `epsilon`  | `logk `, `S`, `alpha`, `epsilon`|

## Beta-Delta
The discount factor is `beta*delta^D`, see (Laibson, 1997). 

|  Model name    | Fixed Effects | Random Effects (by-participant) | Hyper-priors (thus shrinkage to group mean) |
| :---         |     :---:             |         :---:  |  :---:  |
| `ModelSeparateBetaDelta`  |  -  | `beta`, `delta`, `alpha`, `epsilon`  | - |
| `ModelMixedBetaDelta`  |  -  | `beta `, `delta`, `alpha`, `epsilon`  | `alpha`, `epsilon` |
| `ModelHierarchicalBetaDelta`  |  -  | `beta `, `delta`, `alpha`, `epsilon`  | `beta`, `delta`, `alpha`, `epsilon`|