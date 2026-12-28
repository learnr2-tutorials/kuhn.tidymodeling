# Project guide: kuhn.tidymodeling

`kuhn.tidymodeling` is a learnr2 tutorial package with one tutorial per
chapter of *Tidy Modeling with R* (1st edition, online version 1.0.0,
2023) by Max Kuhn and Julia Silge, covering the **tidymodels** ecosystem
(**rsample**, **parsnip**, **workflows**, **recipes**, **yardstick**,
**tune**, **dials**, **finetune**, **workflowsets**, **embed**,
**applicable**, **stacks**, **tidyposterior**, and **infer**).

## Read first: making-tutorials

The rules for every tutorial live in
**[learnr2-tutorials/making-tutorials](https://github.com/learnr2-tutorials/making-tutorials)**
(locally:
[`../making-tutorials/`](https://learnr2-tutorials.github.io/making-tutorials/)):
its
[guide](https://github.com/learnr2-tutorials/making-tutorials/blob/main/guide.md)
and [style
rules](https://github.com/learnr2-tutorials/making-tutorials/blob/main/style.md).
Read them first. They are the default wherever this file is silent.

This file is the package’s `PROJECT-GUIDE.md`, which the guide requires
of every collection (§1, *The project guide*). It says only what is
specific to this package: its source, what the guide leaves to the
project, and the departures. `CLAUDE.md` only imports it. Both are
build-ignored.

## The source

**[*Tidy Modeling with R*](https://www.tmwr.org/)** (1st edition, online
version 1.0.0, 2023) by Max Kuhn and Julia Silge. Its R Markdown source
is [tidymodels/TMwR](https://github.com/tidymodels/TMwR), with 21
numbered chapters (`01-software-modeling.Rmd` through
`21-inferential-analysis.Rmd`; the unnumbered `Hello World` preface and
preprocessing appendix table are omitted).

**License: [CC BY-NC-SA
4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)** for the
online version, as stated in `DESCRIPTION` and `README.md` of
`tidymodels/TMwR`. The guide’s *copy and adapt* rules apply (§7, *The
source’s license*), under both SA and NC. Acknowledge in the last
paragraph of each tutorial’s Summary with:
`Many sentences in this tutorial come from the chapter, used under the book's [CC BY-NC-SA 4.0 license](https://creativecommons.org/licenses/by-nc-sa/4.0/).`

Each chapter’s tutorial:

| \# | Directory | Chapter | Source file |
|----|----|----|----|
| 1 | `software-for-modeling` | [Software for Modeling](https://www.tmwr.org/software-modeling.html) | `01-software-modeling.Rmd` |
| 2 | `tidyverse-primer` | [A Tidyverse Primer](https://www.tmwr.org/tidyverse.html) | `02-tidyverse.Rmd` |
| 3 | `r-modeling-fundamentals` | [A Review of R Modeling Fundamentals](https://www.tmwr.org/base-r.html) | `03-base-r.Rmd` |
| 4 | `ames-housing-data` | [The Ames Housing Data](https://www.tmwr.org/ames.html) | `04-ames.Rmd` |
| 5 | `spending-our-data` | [Spending our Data](https://www.tmwr.org/splitting.html) | `05-data-spending.Rmd` |
| 6 | `fitting-models` | [Fitting Models with parsnip](https://www.tmwr.org/models.html) | `06-fitting-models.Rmd` |
| 7 | `model-workflow` | [A Model Workflow](https://www.tmwr.org/workflows.html) | `07-the-model-workflow.Rmd` |
| 8 | `feature-engineering` | [Feature Engineering with recipes](https://www.tmwr.org/recipes.html) | `08-feature-engineering.Rmd` |
| 9 | `judging-effectiveness` | [Judging Model Effectiveness](https://www.tmwr.org/performance.html) | `09-judging-model-effectiveness.Rmd` |
| 10 | `resampling` | [Resampling for Evaluating Performance](https://www.tmwr.org/resampling.html) | `10-resampling.Rmd` |
| 11 | `comparing-models` | [Comparing Models with Resampling](https://www.tmwr.org/compare.html) | `11-comparing-models.Rmd` |
| 12 | `model-tuning` | [Model Tuning and the Dangers of Overfitting](https://www.tmwr.org/tuning.html) | `12-tuning-parameters.Rmd` |
| 13 | `grid-search` | [Grid Search](https://www.tmwr.org/grid-search.html) | `13-grid-search.Rmd` |
| 14 | `iterative-search` | [Iterative Search](https://www.tmwr.org/iterative-search.html) | `14-iterative-search.Rmd` |
| 15 | `workflow-sets` | [Screening Many Models](https://www.tmwr.org/workflow-sets.html) | `15-workflow-sets.Rmd` |
| 16 | `dimensionality-reduction` | [Dimensionality Reduction](https://www.tmwr.org/dimensionality.html) | `16-dimensionality-reduction.Rmd` |
| 17 | `encoding-categorical-data` | [Encoding Categorical Data](https://www.tmwr.org/categorical.html) | `17-encoding-categorical-data.Rmd` |
| 18 | `explaining-models` | [Explaining Models and Predictions](https://www.tmwr.org/explain.html) | `18-explaining-models-and-predictions.Rmd` |
| 19 | `trusting-predictions` | [When Should You Trust Your Predictions?](https://www.tmwr.org/trust.html) | `19-when-should-you-trust-predictions.Rmd` |
| 20 | `ensemble-models` | [Ensembles of Models](https://www.tmwr.org/ensembles.html) | `20-ensemble-models.Rmd` |
| 21 | `inferential-analysis` | [Inferential Analysis](https://www.tmwr.org/inferential.html) | `21-inferential-analysis.Rmd` |

## What this package sets

- **Package name:** `kuhn.tidymodeling` takes lead author Max Kuhn’s
  surname and `tidymodeling` from *Tidy Modeling with R* (distinguishing
  it from Kuhn and Johnson’s *Applied Predictive Modeling*).
- **Reference tutorial:** `inst/tutorials/software-for-modeling/`. Copy
  its patterns.
- **Data** comes from CRAN
  **[modeldata](https://modeldata.tidymodels.org/)** (`ames`,
  `crickets`, `cells`, `Chicago`, `concrete`, `bivariate_train`,
  `bivariate_val`, `bivariate_test`, `hpc_data`, `bioassay`) and
  **[beans](https://cran.r-project.org/package=beans)**. Never depend on
  non-CRAN `learntidymodels`: implement PCA/PLS loading plots or
  diagnostics directly with **broom** / `tidy()` and **ggplot2**.
- **Fast rendering without caching:** Keep grid searches, resampling
  folds, bootstrap replicates, and Bayesian/stacking fits compact enough
  (e.g., 5-fold CV or compact grids/subsets where the book runs
  multi-minute parallel jobs) that every tutorial renders cleanly in
  ~10–25 seconds on 1 core with no `cache: true`.
- **Base pipe:** Use R’s native pipe `|>` in all tutorial code chunks
  (per style §4).
- **Help-page exercises:** each of the first two tutorials (Chapters 1
  and 2) has exactly one help-page exercise (`?<dataset_or_topic>`);
  Chapters 3 to 21 have none.
- **Voice questions:** every tutorial has three
  (`allow_audio = TRUE, allow_text = FALSE, max_seconds = 45`), usually
  one after each topic’s finished plot and one on a recent knowledge
  drop. The Introduction tells students to open the tutorial in Chrome
  or Edge.

## Departures from the guide

None.
