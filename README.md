# Corporate Innovation and Future Stock Returns

ACCT 3112 group project by Xi Cheng, Zhou Zhengyu, and Xie Hongyi.

[Read the live report](https://xiehxcc0219.github.io/corporate-innovation-stock-returns/) · [View the poster](project_poster.pdf) · [Personal website](https://xiehxcc0219.github.io/)

## Research question

Do firms with more granted patents earn higher future market-adjusted returns? We also test whether early patent citations add explanatory power after accounting for patent count.

## Data and methods

The project combines US Patents by WRDS, Compustat North America, and CRSP data accessed through WRDS. We sum monthly stock returns minus the CRSP value-weighted market return over a 12-month window. We compare patent-count groups and estimate OLS models with company size, operating profitability, and grant-year controls.

## Findings

In the sample of 14,670 company-years with matched grants and complete returns, average market-adjusted returns were 2.32% for one patent, 3.33% for two to five patents, and 4.96% for six or more. Early citations showed little additional explanatory power on the separate sample of 12,936 company-years.

## Source files

- [Report R Markdown](final_report.Rmd)
- [Poster R Markdown](project_poster.Rmd)
- [Shared analysis code](project_models.Rmd)

Rebuilding the outputs requires the licensed company-year input file at the path referenced in the analysis code. Obtain the data through authorized WRDS access. The repository contains code and rendered outputs.
