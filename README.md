# Advanced Market Basket Analysis

A team data mining project that finds products frequently bought together in online retail transactions and turns the results into offers. It compares three algorithms: Apriori, FP-Growth and Eclat.

This is a fork of the [team repository](https://github.com/Sarah-ElShinnawy/Data-Mining_Advanced-market-basket-analysis). **My contribution is the Apriori part:** [`Member3_Apriori_DWH.ipynb`](Member3_Apriori_DWH.ipynb) and [`Apriori_outputs`](Apriori_outputs/apriori).

## Apriori results

The algorithm is implemented from scratch, and its results match the `mlxtend` library.

| Measure | Value |
|:--|--:|
| Transactions | 36,969 |
| Products | 5,158 |
| Minimum support / confidence | 0.01 / 0.5 |
| Frequent itemsets | 733 |
| Association rules | 117 |

FP-Growth and Eclat found the same number of itemsets and rules.

![Apriori association rules](Apriori_outputs/apriori/02_rules_scatter.png)

## Project structure

| Path | Contents |
|:--|:--|
| `Preprocessing.ipynb` | Data preparation |
| `DWH_SQL_Codes/` | PostgreSQL data warehouse: one fact table and three dimension tables |
| `Member3_Apriori_DWH.ipynb` | Apriori, rules, threshold experiments and offers |
| `Member4_FPGrowth_Eclat_DWH.ipynb` | FP-Growth and Eclat |
| `MarketBasketAnalysis.pbip` | Power BI report |

## Tech stack

Python, pandas, NumPy, Matplotlib, mlxtend, PostgreSQL, SQLAlchemy, Power BI
