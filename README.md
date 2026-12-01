# Bayesian A/B Analysis of Cookie Cats
SDS 207 • Group 05

## Question
Does assigning the first game gate to level 30 rather than level 40 improve Day 7 player retention by more than 0.5 percentage points?
## Data
[Cookie Cats mobile games A/B test](https://www.kaggle.com/datasets/yufengsui/mobile-games-ab-testing). 90,189 player records, five variables: userid, version, sum_gamerounds, retention_1, retention_7.
## Method
Independent Beta(1,1) priors and Binomial likelihoods, exact conjugate posteriors, 200,000 Monte Carlo draws, prior sensitivity and posterior predictive checking.
## Main result
The individual report estimates a 0.820 percentage-point improvement (95% credible interval 0.313–1.327). Posterior probability of any positive improvement is 99.93%; probability of exceeding 0.5 points is 89.11%. The practical threshold is illustrative.
## What I learned
A high probability of improvement does not imply equally strong evidence of a practically meaningful effect.
## Team and contribution
Shamurat Danial, Sultanbekov Nurkeldi, Aissultan Sultangaziyev, Yerzatkhan Tomiris and Zhalgaskali Elmira. Aissultan contributed data checks, posterior calculations, sensitivity and predictive-check interpretation. ChatGPT assisted with R code and editing, as disclosed in the original report.
## Reproduction
Download the linked dataset, rename the CSV Group05_Data.csv and place beside the R script. Run with base R. The raw player-level dataset is not redistributed here. R execution has not been independently verified in this environment.

## Key figure

![Key project figure](figures/bayesian.png)

The figure is from the prepared portfolio materials. See the analysis source for reproduction.
