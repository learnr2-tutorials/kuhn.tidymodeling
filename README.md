
<!-- README.md is generated from README.Rmd. Edit ONLY this file if you need to make a change in README.md. But, after you edit it, you run `rmarkdown::render("README.Rmd")` in order to create the new README.md, which is the thing which is actually used. -->

# Tidy Modeling with R Tutorials

<!-- badges: start -->

[![R build
status](https://github.com/learnr2-tutorials/kuhn.tidymodeling/workflows/R-CMD-check/badge.svg)](https://github.com/learnr2-tutorials/kuhn.tidymodeling/actions)
<!-- badges: end -->

Package website:
<https://learnr2-tutorials.github.io/kuhn.tidymodeling/>

## About this package

**kuhn.tidymodeling** is a collection of tutorials, one per chapter,
accompanying [*Tidy Modeling with R*](https://www.tmwr.org/) (1st
edition, online version 1.0.0, 2023) by Max Kuhn and Julia Silge.
Students work through each chapter’s **tidymodels** ideas in R, using AI
to build an analysis in their own Quarto document. Built with
**[learnr2](https://github.com/PPBDS/learnr2)**: each tutorial is a
Quarto document rendered to a static web page.

## Installation

Install the development version from [GitHub](https://github.com/) with:

``` r
remotes::install_github("learnr2-tutorials/kuhn.tidymodeling", dependencies = TRUE)
```

This also installs **learnr2** from CRAN and every package the tutorials
use, including **tidymodels** and **modeldata**. Rendering a tutorial
requires the [Quarto CLI](https://quarto.org/docs/get-started/).

## Suggested paths

- **Full tidymodels sequence:** Tutorials 1 through 21 in order across
  Introduction (1–3), Modeling Basics on the Ames housing data (4–9),
  Resampling and Hyperparameter Tuning (10–15), and Advanced Feature
  Engineering, Explainability, Trust, Ensembles, and Inference (16–21).
- **Core tidymodels essentials:** Tutorials 4 through 13 for courses
  focused on data spending (`rsample`), `parsnip`, `workflows`,
  `recipes`, `yardstick`, cross-validation, and hyperparameter grid
  search.
- **Advanced predictive modeling:** Tutorials 14 through 20 for
  iterative Bayesian/annealing search, `workflowsets`, dimensionality
  reduction (`beans`), high-cardinality encodings (`embed`), DALEX
  explainability, applicability domains (`applicable`), and model
  stacking (`stacks`).

No tutorial relies on one-time setup done in another, so a course can
start anywhere on its path.

## Tutorials

The recommended way to launch tutorials is with the [R Tutorials
extension for VS
Code](https://open-vsx.org/extension/PPBDS/vscode-r-tutorials), which
lists every installed tutorial and lets you start one with a click.

As a backup, you can launch a tutorial from the R console with
`learnr2::run_tutorial()`, providing the short name of the tutorial and
the package name.

    learnr2::run_tutorial(name = "software-for-modeling",
                         package = "kuhn.tidymodeling")

- *Software for Modeling* (“software-for-modeling”). Chapter 1
  (`01-software-modeling.Rmd`).
- *A Tidyverse Primer* (“tidyverse-primer”). Chapter 2
  (`02-tidyverse.Rmd`).
- *A Review of R Modeling Fundamentals* (“r-modeling-fundamentals”).
  Chapter 3 (`03-base-r.Rmd`).
- *The Ames Housing Data* (“ames-housing-data”). Chapter 4
  (`04-ames.Rmd`).
- *Spending our Data* (“spending-our-data”). Chapter 5
  (`05-data-spending.Rmd`).
- *Fitting Models with parsnip* (“fitting-models”). Chapter 6
  (`06-fitting-models.Rmd`).
- *A Model Workflow* (“model-workflow”). Chapter 7
  (`07-the-model-workflow.Rmd`).
- *Feature Engineering with recipes* (“feature-engineering”). Chapter 8
  (`08-feature-engineering.Rmd`).
- *Judging Model Effectiveness* (“judging-effectiveness”). Chapter 9
  (`09-judging-model-effectiveness.Rmd`).
- *Resampling for Evaluating Performance* (“resampling”). Chapter 10
  (`10-resampling.Rmd`).
- *Comparing Models with Resampling* (“comparing-models”). Chapter 11
  (`11-comparing-models.Rmd`).
- *Model Tuning and the Dangers of Overfitting* (“model-tuning”).
  Chapter 12 (`12-tuning-parameters.Rmd`).
- *Grid Search* (“grid-search”). Chapter 13 (`13-grid-search.Rmd`).
- *Iterative Search* (“iterative-search”). Chapter 14
  (`14-iterative-search.Rmd`).
- *Screening Many Models* (“workflow-sets”). Chapter 15
  (`15-workflow-sets.Rmd`).
- *Dimensionality Reduction* (“dimensionality-reduction”). Chapter 16
  (`16-dimensionality-reduction.Rmd`).
- *Encoding Categorical Data* (“encoding-categorical-data”). Chapter 17
  (`17-encoding-categorical-data.Rmd`).
- *Explaining Models and Predictions* (“explaining-models”). Chapter 18
  (`18-explaining-models-and-predictions.Rmd`).
- *When Should You Trust Your Predictions?* (“trusting-predictions”).
  Chapter 19 (`19-when-should-you-trust-predictions.Rmd`).
- *Ensembles of Models* (“ensemble-models”). Chapter 20
  (`20-ensemble-models.Rmd`).
- *Inferential Analysis* (“inferential-analysis”). Chapter 21
  (`21-inferential-analysis.Rmd`).
