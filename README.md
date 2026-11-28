# Python | Data Analytics
## Aling Nena's Grocery — Weekday Frozen-Goods Waste Analysis

A beginner-level data analytics project using **Python, pandas, and Google Colab** to investigate weekday frozen-goods waste at Aling Nena's Grocery.

This project demonstrates how Python can transform raw tabular data into useful information through data inspection, filtering, sorting, calculations, grouping, visualization, and CSV exports.

---

## 1. Project Overview

### Business Problem

Aling Nena's Grocery wants to understand how much money is being lost through weekday frozen-goods waste.

The goal is to identify:
- The total waste cost of weekday frozen products.
- Which frozen products contribute the most to waste costs.
- How waste costs change across different weeks.
- Which waste reason accounts for the highest financial loss.
- Which products appear most frequently under the most expensive waste reason.

### Project Objectives

1. Load and inspect a CSV dataset using Python.
2. Understand the structure of a dataset using pandas.
3. Select relevant columns for analysis.
4. Filter records using multiple conditions.
5. Sort records based on waste costs.
6. Create derived columns through calculations.
7. Group records and calculate summaries.
8. Visualize findings using charts.
9. Export clean CSV files for further analysis.
10. Interpret the results and identify limitations.

---

## 2. Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Environment for writing and executing Python code |
| pandas | Data manipulation and analysis |
| NumPy | Numerical operations and handling missing values |
| Matplotlib | Data visualization |
| CSV | Dataset storage and export |

---

## 3. Project Workflow

The project follows a basic data analytics workflow:

**1. Data Loading**

Imported the original grocery records using pandas.

```python
import pandas as pd

df = pd.read_csv("aling_nena_daily_records.csv")
```

**2. Data Inspection**

Examined the dataset to understand its size, columns, data types, and numerical summaries.

```python
df.shape
df.columns.tolist()
df.info()
df.describe()
df.head()
```

**3. Data Selection and Filtering**

Selected the relevant columns and filtered records to retain weekday frozen-goods transactions.

```python
weekday_frozen = df[
    (df["DayType"] == "Weekday") &
    (df["Category"] == "Frozen & Chilled")
].copy()
```

**4. Waste Filtering and Sorting**

Identified records with actual waste and arranged them from highest to lowest waste cost.

**5. Derived Columns**

Recalculated waste costs using the number of wasted units and their unit costs.

```python
waste_sorted["MyWasteCost"] = (
    waste_sorted["UnitsWasted"] *
    waste_sorted["UnitCost"]
).round(2)
```

**6. Grouping and Aggregation**

Used `groupby()` and `agg()` to summarize waste by product and other categories.

**7. Data Visualization**

Created charts to examine product-level waste costs, weekly waste trends, and waste reasons.

**8. CSV Export**

Exported clean datasets using `index=False` to avoid unnecessary pandas row-index columns.

---

## 4. Key Findings

### Weekday Frozen-Goods Waste

| Metric | Result |
|---|---:|
| Total original records | 3,024 |
| Weekday Frozen & Chilled records | 240 |
| Weekday frozen records with waste | 95 |
| Total weekday frozen waste cost | ₱24,978.63 |

### Waste Cost by Product

| Product | Waste Cost |
|---|---:|
| Tocino 250 g | ₱7,674.38 |
| Longganisa 250 g | ₱7,059.78 |
| Hotdogs 500 g | ₱5,814.57 |
| Siomai pack | ₱4,429.90 |

Tocino 250 g recorded the highest total weekday frozen-goods waste cost.

### Independent Challenge: Waste Reason Analysis

The independent challenge investigated which waste reason contributed the most to weekday frozen-goods waste.

| Waste Reason | Total Waste Cost | Records |
|---|---:|---:|
| Expiry / quality withdrawal | ₱19,317.69 | 79 |
| Thawing / storage incident | ₱5,000.78 | 8 |
| Damaged packaging | ₱660.16 | 8 |

**Most expensive waste reason:** Expiry / quality withdrawal.

Within this category, the most frequently appearing products were:

| Product | Number of Records |
|---|---:|
| Tocino 250 g | 23 |
| Longganisa 250 g | 23 |
| Siomai pack | 17 |
| Hotdogs 500 g | 16 |

Tocino and Longganisa were tied for the highest number of records under this waste reason.

---

## 5. Learnings and Concepts Acquired

This section contains the concepts I learned and practiced while working with Python and pandas.

### A. Understanding Python Libraries and Packages

A library or package is like an application that adds abilities to a computer program.

For example:
- A maps application provides navigation.
- A camera application provides photo filters.
- pandas provides tools for working with tables and datasets.

`import` allows us to use a library in our Python program.

```python
import pandas as pd
```

The `pd` part is simply a shorter name or alias for pandas.

### B. Understanding a DataFrame

A DataFrame is pandas' name for a table.

It is composed of rows and columns.

| Concept | Meaning |
|---|---|
| DataFrame | The entire table |
| Column | A particular kind of information, such as Product or WasteCost |
| Row | One record or observation |
| Index | pandas' row labels, usually starting at 0 |

Example:

```python
tiny = pd.DataFrame({
    "Product": ["Hotdogs 500 g", "Siomai pack", "Rice 1 kg"],
    "Category": [
        "Frozen & Chilled",
        "Frozen & Chilled",
        "Rice & Grains"
    ],
    "UnitsWasted": [2, 4, 8],
    "UnitCost": [102.01, 71.45, 41.12]
})
```

We can also create a new column through calculations:

```python
tiny["WasteCost"] = (
    tiny["UnitsWasted"] * tiny["UnitCost"]
)
```

Typing `tiny` displays the resulting table.

### C. Understanding Dataset Inspection

These commands help us understand the dataset before performing analysis.

| Command | Learning |
|---|---|
| `df.shape` | Returns the number of rows and columns |
| `df.shape[0]` | Gets the number of rows |
| `df.shape[1]` | Gets the number of columns |
| `df.columns.tolist()` | Displays the exact column names |
| `df.info()` | Displays column information and data types |
| `df.describe()` | Summarizes numerical columns |
| `df.value_counts()` | Counts the occurrences of values in a column |
| `df.head()` | Displays the first five records |

An important lesson is that we should inspect our dataset before making conclusions.

### D. Understanding Lists and Tuples

**List**

A list is an ordered collection of values that can be modified.

```python
products = ["Tocino", "Longganisa", "Siomai"]
```

We can add, remove, or replace items in a list.

**Tuple**

A tuple is an ordered collection that cannot be reassigned or modified after creation.

```python
coordinates = (10, 20)
```

The main difference is that lists are mutable, while tuples are immutable.

### E. Understanding `.copy()`

The `.copy()` method creates a separate copy of a DataFrame.

```python
waste_sorted = weekday_frozen.copy()
```

This is useful because we can perform changes on the copied table without unintentionally modifying the original DataFrame.

### F. Filtering and Sorting

Filtering allows us to keep only records that satisfy specific conditions.

Example:

```python
weekday_frozen = df[
    (df["DayType"] == "Weekday") &
    (df["Category"] == "Frozen & Chilled")
]
```

Before filtering, we have records from different product categories and day types.

After filtering, we retain only weekday Frozen & Chilled records.

**Logical operators:**

| Operator | Meaning |
|---|---|
| `&` | AND — both conditions must be true |
| `|` | OR — at least one condition must be true |
| `~` | NOT — reverses a Boolean condition |
| `!=` | NOT EQUAL — checks whether two values differ |

Sorting helps arrange records in ascending or descending order.

```python
df.sort_values("WasteCost", ascending=False)
```

`ascending=False` puts the highest values first.

### G. Understanding `groupby()` and `agg()`

`groupby()` gathers records that share the same category or value.

For example:

```python
df.groupby("Product")
```

This groups the records according to their products.

`agg()` defines what calculations should be performed for each group.

```python
by_product = (
    waste_sorted
    .groupby("Product", as_index=False)
    .agg(
        WasteEvents=("UnitsWasted", "count"),
        UnitsWasted=("UnitsWasted", "sum"),
        WasteCost=("WasteCost", "sum")
    )
)
```

This allows us to compare total waste costs and quantities across different products.

### H. Understanding Functions and Methods

A function is a reusable tool that we call by its name.

Examples:

```python
print("Hello, Python!")
len(products)
```

A method is a function associated with an object.

Examples:

```python
df.head()
df.sort_values("WasteCost")
```

The difference is that a function is called independently, while a method is called through an object.

### I. Understanding CSV Export

We can save a DataFrame as a CSV file.

```python
subset.to_csv(
    "aling_nena_weekday_frozen_waste.csv",
    index=False
)
```

The `index=False` setting prevents pandas from adding its row labels as an extra column.

This makes the exported file cleaner when sharing it with other people or importing it into another analysis tool.

---

## 6. Business Interpretation and Limitations

The analysis shows that weekday frozen-goods waste represents a measurable financial concern for Aling Nena's Grocery.

Expiry / quality withdrawal accounts for the largest portion of the identified waste cost. Tocino 250 g and Longganisa 250 g also appear frequently within this waste category.

These findings suggest that the store should pay closer attention to:
- Product expiration dates.
- Frozen-product storage conditions.
- Inventory levels.
- Ordering quantities.
- Waste monitoring.

However, the analysis does not establish the definite cause of the waste.

A higher number of waste records does not automatically mean a product has the highest spoilage rate. Additional information, such as inventory levels, stock receipts, and storage records, would be needed to investigate the underlying causes.

---

## 7. Repository Contents

```text
python-data-analytics/
│
├── README.md
│
├── Day5_Python_template.ipynb
│
├── aling_nena_daily_records.csv
│
├── aling_nena_weekday_frozen_waste.csv
│
└── day4_challenge_subset.csv
```

**File descriptions:**

| File | Description |
|---|---|
| `README.md` | Project overview, findings, and learning documentation |
| `Day5_Python_template.ipynb` | Completed Python and pandas notebook |
| `aling_nena_daily_records.csv` | Original source dataset required to rerun the notebook |
| `aling_nena_weekday_frozen_waste.csv` | Clean weekday frozen-goods waste subset |
| `day4_challenge_subset.csv` | Exported records for the most expensive waste reason |

---

## 8. How to Run the Project

1. Clone or download this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Upload the original `aling_nena_daily_records.csv` into the notebook environment.
4. Run the notebook cells in order.
5. Review the generated tables, charts, and exported CSV files.

### References

- [Python Documentation](https://docs.python.org/3/)
- [pandas Documentation](https://pandas.pydata.org/docs/)
- [pandas Getting Started](https://pandas.pydata.org/docs/getting_started/overview.html)
- [Google Colab](https://colab.research.google.com/)
- [Matplotlib Documentation](https://matplotlib.org/stable/)

---

## 9. Personal Reflection

This activity helped me understand how Python can be used in data analytics, especially when working with structured datasets.

I learned that analyzing data is not just about writing code. It also involves understanding the dataset, selecting the right information, applying appropriate conditions, organizing records, and interpreting the results.

One of my biggest takeaways was learning how pandas makes it easier to manipulate tables and perform calculations without manually editing every row.

I also learned that the results of an analysis should be interpreted carefully. Data can reveal patterns and possible problems, but it does not always explain the exact reason behind them.

**Overall, this project strengthened my understanding of Python, pandas, data manipulation, and the process of turning raw data into meaningful business insights.**
