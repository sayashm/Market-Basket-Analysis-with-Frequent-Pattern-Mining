# Market Basket Analysis with Frequent Pattern Mining

Discovers which products are frequently bought together in retail transactions, 
using the Apriori algorithm on a real grocery dataset.

## What This Project Does

- Loads and explores 38,765 grocery transactions from 3,898 unique customers
- Encodes transactions into a binary matrix across 167 product categories
- Runs the Apriori algorithm across a range of support thresholds (1%–19%)
- Generates 199 association rules (confidence ≥ 0.5, lift ≥ 1.1)
- Visualizes top purchased items and frequent itemsets

## Key Findings

- Whole milk, other vegetables, and rolls/buns are the top 3 most purchased items
- Strong rules found: e.g. {rolls/buns, yogurt, sausage} → whole milk (confidence 64%, lift 1.4)
- At min_support=0.02, 894 frequent itemsets are discovered

## Tech Stack

- Python, pandas, mlxtend (Apriori, TransactionEncoder, association_rules)
- matplotlib for visualization

## How to Run

```bash
git clone https://github.com/sayashm/market-basket-analysis.git
cd market-basket-analysis
pip install pandas mlxtend matplotlib
jupyter notebook PatterMining.ipynb
```

> Dataset: `Groceries_dataset.csv` — place in the `data/` folder before running.

## Course Context

Data Mining assignment — Advanced Master's in Statistical Data Analysis, Ghent University (2025)
