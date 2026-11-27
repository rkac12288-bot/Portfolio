# 📊 Practice Lab

> Hands-on exercises in **Advanced Excel, SQL, NumPy, Pandas, Seaborn, and Data Visualization**, covering the full analytics workflow from raw data to insight.

---

## 🎯 About

This folder collects my practice work in core data analysis tools. Each section is a self-contained set of exercises built on real or realistic datasets, showing how I clean, transform, query, analyze, and visualize data.

The goal is to show the same analytical thinking across different tools: spreadsheet modeling in Excel, relational querying in SQL, and programmatic analysis in Python.

---

## 🗂️ Folder Structure

```
📁 data-analysis-practice/
│
├── 📁 01_Advanced_Excel/
│   ├── lookup_functions.xlsx        # XLOOKUP, INDEX-MATCH, nested lookups
│   ├── pivot_tables_dashboard.xlsx  # PivotTables, slicers, interactive dashboard
│   ├── power_query_cleaning.xlsx    # Power Query ETL and data shaping
│   └── what_if_analysis.xlsx        # Goal Seek, Scenario Manager, Data Tables
│
├── 📁 02_SQL/
│   ├── basics.sql                   # SELECT, WHERE, ORDER BY, aggregates
│   ├── joins.sql                    # INNER, LEFT, RIGHT, FULL, self joins
│   ├── subqueries_ctes.sql          # Subqueries and Common Table Expressions
│   └── window_functions.sql         # RANK, ROW_NUMBER, LAG/LEAD, running totals
│
├── 📁 03_NumPy/
│   └── numpy_practice.ipynb         # Arrays, broadcasting, indexing, vectorized math
│
├── 📁 04_Pandas/
│   ├── data_cleaning.ipynb          # Missing values, duplicates, dtypes
│   ├── data_wrangling.ipynb         # groupby, merge, pivot, reshape
│   └── eda.ipynb                    # Exploratory data analysis
│
├── 📁 05_Seaborn/
│   └── seaborn_practice.ipynb       # Distributions, categorical plots, heatmaps
│
├── 📁 06_Data_Visualization/
│   ├── matplotlib_basics.ipynb      # Figure anatomy, subplots, styling
│   └── storytelling_charts.ipynb    # Choosing the right chart, design for clarity
│
├── 📁 datasets/                     # CSV / Excel files used in the exercises
├── requirements.txt
└── README.md
```

> 💡 Adjust file names above to match the actual contents of your folder.

---

## 🧰 Skills Covered

### 📗 Advanced Excel
| Topic | What's practiced |
|---|---|
| Lookup & reference | `XLOOKUP`, `INDEX`/`MATCH`, `VLOOKUP` with approximate match |
| Logical & dynamic arrays | `IFS`, `SWITCH`, `FILTER`, `SORT`, `UNIQUE`, `LET`, `LAMBDA` |
| PivotTables | Calculated fields, grouping, slicers, timelines |
| Power Query | Import, clean, merge, and append data sources |
| Analysis tools | Goal Seek, Scenario Manager, Data Tables |
| Dashboards | Interactive KPI dashboards with charts and conditional formatting |

### 🗄️ SQL
| Topic | What's practiced |
|---|---|
| Fundamentals | Filtering, sorting, `GROUP BY`, `HAVING` |
| Joins | All join types, multi-table queries |
| Subqueries & CTEs | Nested logic, readable multi-step queries |
| Window functions | Ranking, running totals, period-over-period comparisons |
| Data quality | `CASE WHEN`, `COALESCE`, handling NULLs and duplicates |

### 🔢 NumPy
- Creating and reshaping arrays
- Indexing, slicing, and boolean masks
- Broadcasting and vectorized operations
- Statistical and aggregate functions
- Random sampling and simulations

### 🐼 Pandas
- Reading data from CSV, Excel, and SQL sources
- Cleaning: missing values, duplicates, type conversion, string methods
- Transforming: `groupby`, `agg`, `merge`, `concat`, `pivot_table`, `melt`
- Working with dates and time series
- Exploratory data analysis (EDA)

### 🎨 Seaborn & Data Visualization
- Distribution plots: `histplot`, `kdeplot`, `boxplot`, `violinplot`
- Relationship plots: `scatterplot`, `lineplot`, `regplot`, `pairplot`
- Categorical plots: `barplot`, `countplot`, `catplot`
- Correlation heatmaps
- Matplotlib customization: titles, labels, annotations, subplots, themes
- Choosing the right chart for the question being asked

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>/data-analysis-practice
```

### 2. Set up the Python environment
```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

**`requirements.txt`**
```
numpy
pandas
matplotlib
seaborn
openpyxl
jupyter
```

### 3. Run the notebooks
```bash
jupyter notebook
```

### 4. Run the SQL exercises
You can run the `.sql` files in any SQL client (MySQL, PostgreSQL, SQLite, or SQL Server). Load the matching tables from `datasets/` first.

### 5. Open the Excel files
Open the `.xlsx` files in Microsoft Excel 365 or 2021+. Dynamic array functions such as `FILTER`, `LET`, and `LAMBDA` need a recent version.

---

## 📈 Sample Workflow

```
Raw data ──► Clean (Excel Power Query / Pandas)
         ──► Query & aggregate (SQL / Pandas groupby)
         ──► Compute (NumPy)
         ──► Visualize (Seaborn / Matplotlib / Excel charts)
         ──► Insight
```

---

## 💡 Key Takeaways

- The same question can be answered in Excel, SQL, and Python. Picking the right tool depends on data size, repeatability, and who will use the result.
- Clean data comes first. Most of the analysis time goes into preparing it.
- A good chart answers one clear question. Design choices should serve that question.

---

## 👩‍💻 Author

**Renata**
AI Solutions Architect & Data Analyst
Background in geology and mineral exploration, now applying data and GenAI to business problems.

- 💼 LinkedIn: [Renata Kac](linkedin.com/in/renata-kac-49803511)
- 🐙 GitHub: [@rkac12288](https://github.com/rkac12288-bot)

