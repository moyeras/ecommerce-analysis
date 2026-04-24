# Food Products Nutrition Analysis

Real-world nutrition data analysis using the Open Food Facts dataset.
Pulls 50,000+ product records, stores in PostgreSQL, and runs SQL + Python analysis to uncover health trends across brands, countries, and food categories.

---

## Stack

| Tool | Role |
|------|------|
| Python 3.12 | Data fetching & analysis |
| pandas | Data cleaning & transformation |
| matplotlib / seaborn | Visualizations |
| PostgreSQL 15 | Data storage & SQL analysis |
| SQLAlchemy | Python-to-PostgreSQL connector |
| Docker | Isolated PostgreSQL environment |
| Open Food Facts | Real product dataset (3M+ products) |

---

## Dataset

Source: [Open Food Facts](https://world.openfoodfacts.org/) — open database of food products worldwide.

Fields used:
- `product_name`, `brands`, `categories_en`, `countries_en`
- `nutriscore_grade` — EU nutrition grade (a=best, e=worst)
- `nova_group` — food processing level (1=unprocessed, 4=ultra-processed)
- `pnns_groups_1` — food group classification
- Nutrition per 100g: energy, fat, sugars, proteins, salt

---

## Pipeline
Open Food Facts CSV (50K rows)
│
▼
pandas cleaning
- drop missing product names
- filter valid nutriscore grades (a-e)
- remove multi-country rows
- fill missing nutrition values
│
▼
PostgreSQL (fooddb)
└── food_products table
│
▼
SQL Analysis + Python Visualizations
---

## Analysis

### SQL Queries

**1. Top countries by product count + avg health score**
```sql
SELECT countries_en, COUNT(*) as product_count,
    ROUND(AVG(CASE 
        WHEN nutriscore_grade = 'a' THEN 1
        WHEN nutriscore_grade = 'b' THEN 2
        WHEN nutriscore_grade = 'c' THEN 3
        WHEN nutriscore_grade = 'd' THEN 4
        WHEN nutriscore_grade = 'e' THEN 5
    END)::numeric, 2) as avg_grade_score
FROM food_products
GROUP BY countries_en
ORDER BY product_count DESC
LIMIT 10;
```

**2. Window function — top 3 sugary products per food group**
```sql
SELECT pnns_groups_1, product_name, brands, sugars_100g, sugar_rank
FROM (
    SELECT pnns_groups_1, product_name, brands, sugars_100g,
        RANK() OVER (PARTITION BY pnns_groups_1 ORDER BY sugars_100g DESC) as sugar_rank
    FROM food_products
    WHERE pnns_groups_1 IS NOT NULL AND sugars_100g > 0
) ranked
WHERE sugar_rank <= 3
ORDER BY pnns_groups_1, sugar_rank;
```

---

## Key Insights

| # | Insight |
|---|---------|
| 1 | USA dominates with 1,236 products (46% of dataset), France second with 754 |
| 2 | Ireland has the healthiest avg grade score (2.76), Spain the worst (3.80) |
| 3 | Grade E products contain **80x more salt** than Grade A (20.73g vs 0.26g per 100g) |
| 4 | Rummo (Italian pasta brand) — 100% of products rated A or B |
| 5 | One fruit product showed 3,010g sugar per 100g — flagged as data entry error |
| 6 | Ultra-processed products (NOVA 4) cluster almost entirely in grades D and E |

---

## Visualizations

![Nutrition Analysis](nutrition_analysis.png)

Charts included:
- Nutriscore grade distribution across all products
- Top 10 countries by product count
- Average sugar & fat per 100g by nutriscore grade
- Average nutriscore by food group (color coded)

---

## Run Locally

**Prerequisites:** Docker Desktop, Python 3.12+

```bash
# Clone the repo
git clone https://github.com/moyeras/ecommerce-analysis.git
cd ecommerce-analysis

# Start PostgreSQL
docker-compose up postgres -d

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook
```

Open `analysis.ipynb` and run all cells.

---

## Key Concepts Demonstrated

- **Real open dataset** — not synthetic, actual product records from a live database
- **Data quality handling** — outlier detection, null filtering, type validation
- **SQL window functions** — RANK() OVER PARTITION BY for within-group ranking
- **Exploratory analysis** — finding non-obvious patterns (salt gap, country health scores)
- **Reproducible environment** — Docker + requirements.txt, anyone can run it
