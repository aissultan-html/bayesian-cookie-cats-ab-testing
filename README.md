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

The original [dataset](Group05_Data.csv) is included (90,189 records). Its source is the [Cookie Cats mobile games A/B testing dataset on Kaggle](https://www.kaggle.com/datasets/yufengsui/mobile-games-ab-testing). Keep the CSV and R script in the same folder. Use base R (no additional packages required):

```sh
Rscript Group05_Analysis.R
```

The script writes tables and plots to an `output/` folder. The archived outputs from the team's run are provided in [results/](results/) and [figures/](figures/). A fresh run has not been independently executed here.

## Original analysis figures

### 1. Player retention
![Player retention](figures/01_retention.png)

### 2. Game rounds
![Game rounds](figures/02_rounds.png)

### 3. Posterior retention rates
![Posterior retention rates](figures/03_posterior_rates.png)

### 4. Posterior difference
![Posterior difference](figures/04_difference.png)

### 5. Prior sensitivity
![Prior sensitivity](figures/05_prior_sensitivity.png)

### 6. Sample size sensitivity
![Sample size sensitivity](figures/06_sample_size.png)

### 7. Posterior predictive check
![Posterior predictive check](figures/07_predictive_check.png)

## Result tables

- [Exploratory summary](results/01_eda.csv)
- [Day 7 posterior](results/02_posterior.csv)
- [Prior sensitivity](results/03_prior_sensitivity.csv)
- [Sample size sensitivity](results/04_sample_size.csv)
- [Predictive checks](results/05_predictive_check.csv)
- [Day 1 outcome](results/06_day1.csv)
