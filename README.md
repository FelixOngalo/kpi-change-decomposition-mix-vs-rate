# Why Did Conversion Fall? KPI Change Decomposition in R

## Question
Overall conversion fell, yet almost every segment improved. How much of the change is traffic mix shifting toward low-converting segments, how much is real rate change, and which segment is the real problem?

## Key findings
*(Fill in from your own run — see `reports/report.qmd`.)*

## What is in it
- Simulated daily traffic for 8 channel x device segments across two 30-day periods, with known true conversion rates and a known mix shift
- Messy raw export: label variants and whitespace, duplicates, impossible rows (orders > sessions), with a cleaning log
- Exact mix/rate decomposition of the change in conversion rate (midpoint version and Kitagawa version with interaction)
- Segment ranking by contribution, and the same change decomposed at four levels of detail
- Comparison with the true decomposition, and day-level bootstrap intervals

## Tools
R, dplyr, tidyr, tibble, Quarto.

## Reproduce
```r
install.packages(c("dplyr", "tidyr", "tibble", "knitr"))
source("R/00_simulate_data.R"); source("R/01_clean_explore.R")
source("R/02_decomposition.R"); source("R/03_uncertainty.R")
# then render reports/report.qmd
```

## Project structure
```
R/            functions and numbered scripts 00-03
data/raw/     simulated daily traffic
data/clean/   cleaned data and results (.rds)
reports/      report.qmd
```

## Limitations
Simulated data; a decomposition describes what changed, not why; results depend on the chosen segments.
