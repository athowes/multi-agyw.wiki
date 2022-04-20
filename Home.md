## Improving the estimates for FSW

- Previous estimates from workbook are based upon national estimates of FSW population size. Think about how to integrate these
* Biases and variation in methodology for key population data which vary by country. Survey estimates have more comparable methodology but depending on KP features (for example proportion in households included in survey sampling frame) may have varying bias. See working paper "Laga - Mapping the population size of female sex worker in countries across sub-Saharan Africa"
* Survey question "did you have sex in exchange for money or goods" has been critisied. Likely too broad with regard to key population of female sex workers
  * Only the most recent round of DHS has this survey question (change was made in 2013 and started to be implemented in 2015, although this may vary by country with some countries still not using this question). Alternative question regards last three sexual partners
* Other sources of data about key populations
  * The [UNAIDS Key Population Atlas](https://kpatlas.unaids.org/dashboard)
  * Johnston et al. (2021, preprint) Deriving and interpreting population size estimates for adolescent and young key populations at higher risk of HIV transmission: men who have sex with men, female sex workers and transgender persons 
    * Disaggregates the UNAIDS published population size estimates by age using proportion of sexually active adults
    * Kinh is a coauthor
      * Warns that the estimates should be seen as expert opinion rather than based on data
      * Several countries had no data
      * Rounding up when the number is too small
  * Laga et al. (2021, preprint) Mapping female sex worker prevalence (aged 15-49 years) in sub-Saharan Africa
    * Has [code and data](https://github.com/ilaga/Mapping-FSW-SSA)
    * Jeff is a coauthor
      * Variation across countries may be implausibly large
      * Uses study type random effects but implementation differences even within studies belonging to the same group likely to be large
* Possible approaches
  * Move all `sexpaid12m` into `sexnonreg`, then get the FSW estimates from other data sources. Is there a way to integrate this data in a coherent way?
  * Use the `sexpaid12m` data to learn the spatial pattern and the other data sources to learn the level
* Is there a coherent way to use existing estimates? Penalise distance from existing estimates equivalent to placing a prior on estimate? 
  * Sounds similar to Bayesian melding, but implementing Bayesian melding is intractable for all but the simplest models
  * Can we get distributions or standard errors on the existing estimates? Not for Johnston
  * Work of Jon Wakefield / Taylor Okonek on calibration of estimates?
* Other possible data source on men who paid for sex
  * See Hodgkins et al. (2021, preprint)
  * The proportion of men who pay for sex (CFSW) can be estimated from the data, and then this can be linked to the proportion of FSW by some model like `p_{CFSW} = B * p_{FSW}` where a strongly informative prior is placed on `B` (around 10 say)
* [Fully Bayesian benchmarking of small area estimation models](https://sciendo.com/article/10.2478/jos-2020-0010) (Zhang and Bryant, 2020)
  * Zhang and Bryant have quite a few [papers](https://www.bayesiandemography.com/papers) which look interesting

## Resources

* [Which logit to use](https://stats.stackexchange.com/questions/307249/guidance-on-when-to-use-cumulative-vs-stopping-ratio-vs-continuation-ratio-vs) SE question
* [The Poisson transform for unnormalised statistical models](https://warwick.ac.uk/fac/sci/statistics/crism/workshops/estimatingconstants/chopin.pdf) slides by Chopin
* [Nested logit model](https://www.youtube.com/watch?v=5MuJ95nHISM) from EPFL MOOC
* [DHS Recode manual](https://dhsprogram.com/publications/publication-dhsg4-dhs-questionnaires-and-manuals.cfm)
* [Multinomial Response Models](https://data.princeton.edu/wws509/notes/c6.pdf) by Rodriguez
* [Ordinal Regression](https://betanalpha.github.io/assets/case_studies/ordinal_regression.html) case study by Betancourt
* [Poisson GLMs and the Multinomial model](http://www.statslab.cam.ac.uk/~qz280/teaching/modelling-2020/L14.pdf) lecture notes from Cambridge
* [Online lecture material](https://online.stat.psu.edu/stat504/lesson/8/8.4) from PennState
* [`orderly`](https://www.vaccineimpact.org/orderly/index.html) documentation
* [Example using survey weight in multinomial model](https://core.ac.uk/download/pdf/95690175.pdf), where they put the weights in the log-likelihood
* [How to use `rdhs`](https://cran.r-project.org/web/packages/rdhs/vignettes/introduction.html)
* [Separable models using the `group` option](https://becarioprecario.bitbucket.io/inla-gitbook/ch-temporal.html#separable-models-with-the-group-option) from Bayesian inference with INLA by Virgilio Gómez-Rubio
* [Gaussian Kronecker product Markov random fields](https://raw.githubusercontent.com/hrue/r-inla/devel/internal-doc/group/group-models.pdf) presentation by Andrea Riebler
* [Grouped models](https://faculty.washington.edu/jonno/SISMIDmaterial/8-Groupedmodels.pdf) presentation by Daniel Simpson
* [Primer on crashing INLA models](https://avianecologist.com/2018/05/25/a-primer-on-crashing-inla-models/)
* [Thread on multinomial logit models in Stan](https://github.com/stan-dev/rstanarm/issues/20)
* [...you might like to give a talk about how priors are useful for modelling spatial data but we certainly would not hold you to that](https://www.birs.ca/workshops/2017/17w5153/files/talk.pdf)
* [Some topics in inference with `R-INLA`](https://informatique-mia.inrae.fr/reseau-resste/sites/default/files/2020-09/Opitz-TopicsInINLAPractica.pdf)
* [The AIDS Data Repository](https://adr.unaids.org/en/dataset/)
* [KP Atlas](https://kpatlas.unaids.org/dashboard)
* [Bayesian and frequentist approaches to multinomial count models in ecology](https://www.sciencedirect.com/science/article/pii/S157495412030159X)
* [A tour of regression models for explaining shares](https://www.tse-fr.eu/sites/default/files/TSE/documents/doc/wp/2016/wp_tse_742.pdf)
* [Bayesian spatial and spatio-temporal approaches to modelling dengue fever: a systematic review](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/172B331C11CDDA3C0A14C667708C248F/S0950268818002807a.pdf/bayesian_spatial_and_spatiotemporal_approaches_to_modelling_dengue_fever_a_systematic_review.pdf)
* [Dependent Multinomial Models Made Easy: Stick Breaking with the Polya-Gamma Augmentation](https://papers.nips.cc/paper/2015/file/07a4e20a7bbeeb7a736682b26b16ebe8-Paper.pdf)
* [A tutorial in spatial and spatio-temporal models with `R-INLA`](https://discovery.ucl.ac.uk/id/eprint/1415919/1/Baio_BlaCamBaiRue.pdf)
* [`makemyprior`](https://arxiv.org/pdf/2105.09712.pdf)
* [`svydesign`](https://www.rdocumentation.org/packages/survey/versions/4.1-1/topics/svydesign)
* [Multinomial to Poisson transformation](https://discourse.mc-stan.org/t/multinomial-to-poisson-transformation/5766)
* [A tutorial in spatial and spatio-temporal models with `R-INLA`](https://discovery.ucl.ac.uk/id/eprint/1415919/1/Baio_BlaCamBaiRue.pdf)
* [Overview of the 2020-2022 Allocations and Catalytic 
Investments](https://www.theglobalfund.org/media/9225/fundingmodel_2020-2022allocations_overview_en.pdf)
* [`survey` package](https://ftp.acc.umu.se/mirror/CRAN/web/packages/survey/survey.pdf)
* [UN Inter-agency Group for Child Mortality Estimation](https://childmortality.org/) and their report on Subnational Under-five Mortality Estimates, 1990–2019
* [Splines in Stan](https://mc-stan.org/users/documentation/case-studies/splines_in_stan.html)
* [2025 AIDS targets](https://aidstargets2025.unaids.org/)
* [Thirty Years of The Network Scale-up Method](https://www.tandfonline.com/doi/full/10.1080/01621459.2021.1935267)
* [Indicators for monitoring the 2016 Political Declaration on Ending AIDS](https://www.unaids.org/sites/default/files/media_asset/global-aids-monitoring_en.pdf)
* [End Inequalities. End AIDS. Global AIDS Strategy 2021–2026](https://www.unaids.org/sites/default/files/media_asset/global-AIDS-strategy-2021-2026_en.pdf)
* [Constraints in Knorr-Held Type IV](https://groups.google.com/g/r-inla-discussion-group/c/7iML824jdt4/m/aghwGJmEBwAJ)

## Notes

* The 13 AGYW Global Fund priority countries are Botswana, Cameroon, Kenya, Lesotho, Malawi, Mozambique, Namibia, South Africa, Swaziland, Tanzania, Uganda, Zambia and Zimbabwe, from ["The Global Fund measurement framework for adolescents girls and young women programs"](https://www.theglobalfund.org/media/8076/me_adolescentsgirlsandyoungwomenprograms_frameworkmeasurement_en.pdf)
* Use same model for all countries or select to best model in each country?
  * Same model for all is a good default, unless something really stands out
* In which countries, ages or categories are there the greatest changes?

## Gaussian Markov Kronecker random fields

`R-INLA`'s group argument allows specifying Gaussian Kronecker product random fields with covariance given as the Kronecker product of between group and within group covariance matrices.
If A (m x n) and B (p x q) are matrices then their Kronecker product C (pm x qn) is the block matrix

```
C = [a_11 B ... a_1n B]
    [...    ...    ...]
    [a_m1 B ... a_mn B]
```

Within-group is controlled by f(), and between group is controlled by the control.group argument.
See https://becarioprecario.bitbucket.io/inla-gitbook/ch-temporal.html#sec:spacetime.

Often the group argument is used to define (separable) spatiotemporal covariance structures.
Following e.g. Blangiardo and Cameletti (2015), let delta_it be spatio-temporal interaction random effects.
Knorr-Held (2000) present four ways to specify the structure matrix R_delta, where in the following R_space and R_time refer to spatially or temporally structured random effects and I_space and I_time unstructured random effects:

* Type I: I_space (x) I_time `f(spacetime, model = "iid")`
* Type II: I_space (x) R_time `f(space, model = "iid", group = time, control.group = list(model = "rw1"))`
* Type III: R_space (x) I_time `f(time, model = "iid", group = space, control.group = list(model = "besag"))`
* Type IV: R_space (x) R_time `f(space, model = "besag", group = time, control.group = list(model = "rw1"))`

We use the group option to define random effects for each of the multinomial categories.
For example, setting `f(sur_idx)` with `group = cat_idx` gives the grouped survey random effects for each category.

### Additional constraints

Interaction random effects should be constrained such that the sum over the non-category index is zero.
For example, in each category the sum over ages of \alpha_{ak} should be zero:

\sum_a \alpha_{ak} = 0 \forall k = 1, ..., K

Intuition for this constraint is as follows. Suppose that the sum over age groups in category k is non-zero.

```
\sum_a \alpha_{a1} = C_1,
...
\sum_a \alpha_{ak} = C_k,
...
\sum_a \alpha_{aK} = C_K,
```

If C_1 =/= C_k =/= C_K, then the age x category interactions have the effect of increasing the likelihood of a particular category. This isn't the desired effect: increasing the likelihood of any of the categories relative to the others should be left to the category random effects \beta_k.

Additional linear constraints may be enforced on random effects in `R-INLA` using `extraconstr = list(A = A, e = e)`
See https://becarioprecario.bitbucket.io/inla-gitbook/ch-INLAfeatures.html#sec:constraints.
`A` should be a matrix which has `ncol(A) = length(u)` and `nrow(A)` equal to the number of constraints required.
`e` should have length equal to the number of constraints required.