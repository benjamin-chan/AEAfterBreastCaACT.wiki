# Meta-analysis

Standardized mean differences (SMD) between pre-treatment and 12+ month post-treatment cognitive impairment measures is modeled with a multilevel mixed effects model.
Cognitive domain is modeled as a fixed effect, with one effect size for each of the 8 domains.
In our meta-analysis, we have multiple SMDs from each study (one for each cognitive test reported).
Instead of modeling the random effect as a single parameter (as we would if we only had one SMD per study),
we partition the random effect into variance components for SMD and for study.
The two variance components allow for the computation of an intraclass correlation.
In addition, study-level mean age is included as a covariate.
Age is centered around a mean of 50.7.

Mathematically, the model is represented as

$$
y = \sum_{i=1}^\text{# of domains} \beta_i + \gamma_\text{age} + \sigma_\text{test} + \sigma_\text{study}
$$

A second model to estimate a global SMD is

$$
y = \beta + \gamma_\text{age} + \sigma_\text{test} + \sigma_\text{study}
$$

Models were estimated using the `rma.mv()` function from the `metafor` package for R.


```r
citation("metafor")
```

```
## 
## To cite the metafor package in publications, please use:
## 
##   Viechtbauer, W. (2010). Conducting meta-analyses in R with the
##   metafor package. Journal of Statistical Software, 36(3), 1-48.
##   URL: http://www.jstatsoft.org/v36/i03/
## 
## A BibTeX entry for LaTeX users is
## 
##   @Article{,
##     title = {Conducting meta-analyses in {R} with the {metafor} package},
##     author = {Wolfgang Viechtbauer},
##     journal = {Journal of Statistical Software},
##     year = {2010},
##     volume = {36},
##     number = {3},
##     pages = {1--48},
##     url = {http://www.jstatsoft.org/v36/i03/},
##   }
```

An additional reference is

[Konstantopoulos, S. (2011)](http://onlinelibrary.wiley.com/doi/10.1002/jrsm.35/abstract), Fixed effects and variance components estimation in three-level meta-analysis. *Res. Synth. Method*, 2: 61-76. doi: 10.1002/jrsm.35
