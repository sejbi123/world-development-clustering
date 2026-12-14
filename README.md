# World Development Clustering

**How many kinds of country are there?** Grouping 197 economies by how people live, not by where they are.

`Project 5` · `Group E` · `World Bank indicators, 2021` · [**View the poster**](poster.pdf) · [**Open the notebook**](notebook.ipynb)

![197 economies in three groups](banner.png)

## What we found

Using eight World Bank indicators for 2021, 197 economies can be described by three broad groups. K-Means with k = 3 is stable under resampling (mean ARI 0.95). Some countries sit between groups: in a spherical Gaussian mixture, Turkiye is about half middle-income and half high-income, and Tajikistan is about half middle-income and half high-fertility. In the 1990 vs 2021 extension, 21 of 179 economies changed their group relative to other countries.

| Group | Economies | GDP per person | Life expectancy | Births per woman | Internet users |
|---|--:|--:|--:|--:|--:|
| High fertility, limited access | 45 | $1,127 | 62 | 4.3 | 28% |
| Connected, small families, middle income | 101 | $5,626 | 72 | 2.0 | 75% |
| High income, long lives, urban | 51 | $44,885 | 81 | 1.6 | 93% |

<sub>Medians of observed values.</sub>

## What we would not claim

These are not natural types of country, rankings or causes. Silhouette and the Ward tree prefer two groups and BIC prefers six. The membership percentages depend on the mixture's covariance assumption. National averages hide inequality, missing values were filled with medians, 20 economies were excluded, and a group label should not be used to decide funding or policy.

---

## Method

| Step | Choice |
|---|---|
| Indicators | GDP per capita, life expectancy, infant mortality, fertility, urban population, internet use, electricity access, secondary enrollment |
| Missing values | Keep economies with at most 2 gaps, fill with the median |
| Scaling | Standardized (unscaled, GDP is over 99.99% of the distance) |
| Models | K-Means, Ward linkage, Gaussian mixture |
| Number of groups | Elbow 3, silhouette and Ward 2, BIC 6; kept 3 |
| Stability (k = 2 / 3 / 4) | 0.93 / 0.95 / 0.71 |

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

Run all cells from top to bottom. The data is cached in `data/`, so no internet connection is needed. The notebook also rebuilds `poster.pdf` and `banner.png`.

## Repository

```
├── data/            cached World Bank data
├── notebook.ipynb   full analysis
├── poster.pdf       one-page summary
├── banner.png       README header
└── requirements.txt
```

Data: [World Bank, World Development Indicators](https://databank.worldbank.org/source/world-development-indicators). The 1990 vs 2021 files come from the [open-numbers mirror](https://github.com/open-numbers/ddf--open_numbers--world_development_indicators).
