# Rural–Urban Differences in Early-Onset Colorectal Cancer

[Read the report (PDF)](Tavish_H3.pdf) · [View the R analysis](Tavish_H3.Rmd)

Do rural counties have higher colorectal cancer incidence before age 50 than
urban counties in the same state? This was my research question for a group
project in Harvard’s STAT 139 course.

## Method and findings

I used population-weighted linear regression to compare county-level
age-adjusted incidence rates from 2019–2023, controlling for adult obesity,
smoking, median household income, and state fixed effects.

Among 954 counties with complete data, the estimated incidence rate was
10.2% higher in rural counties (95% CI 5.8%–14.7%). Only 9.9% of rural
counties had a published rate, compared with 64.8% of urban counties.
This limits how broadly the result applies to rural counties.

## My contribution

I conducted the rural–urban analysis, compared counties with published and
suppressed rates, checked regression assumptions, and wrote the accompanying
report. My teammate Devin Morales prepared the shared county dataset from NCI
State Cancer Profiles, CDC PLACES, and County Health Rankings.

## Reproduce the analysis

Download the repository and keep the three project files in the same folder.
Open `Tavish_H3.Rmd` in RStudio and click **Knit** to regenerate the PDF.
This requires the R packages `rmarkdown`, `knitr`, and `sandwich`, plus a
LaTeX installation.
