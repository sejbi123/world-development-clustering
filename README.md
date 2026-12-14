# world-development-clustering

![197 economies in three groups](banner.png)

**What we found.** Using eight World Bank indicators for 2021, 197 economies can be described by three broad groups: high fertility with limited access (45), connected, small-family, middle-income (101), and high-income, long-lived, urban (51). K-Means with k = 3 is stable under resampling (mean ARI 0.95). Some countries sit between groups: in a spherical Gaussian mixture, Turkiye is about half middle-income and half high-income, and Tajikistan is about half middle-income and half high-fertility. In the 1990 vs 2021 extension, 21 of 179 economies changed their group relative to other countries.

**What we would not claim.** These are not natural types of country, rankings or causes. Silhouette and the Ward tree prefer two groups and BIC prefers six. The membership percentages depend on the mixture's covariance assumption. National averages hide inequality, missing values were filled with medians, 20 economies were excluded, and a group label should not be used to decide funding or policy.

Run `notebook.ipynb` top to bottom; it works offline from the files in `data/`. It also rebuilds `poster.pdf`.
