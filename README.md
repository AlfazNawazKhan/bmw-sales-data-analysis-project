# BMW Sales Data | Exploratory Analysis (2010–2024)

A reproducible exploratory data analysis of **50,000 BMW sales records** from 2010 to 2024, built with Python, pandas, Matplotlib, and Seaborn.

The notebook looks at reported sales volume over time and by model, listed price by fuel type, and linear relationships among the numeric fields. It is deliberately careful about what the data can and cannot support.

---

## Key Findings

| Question | Result |
| --- | --- |
| Is the data clean? | No missing cells and no duplicate rows across 50,000 records |
| How does sales volume change over time? | Yearly averages are almost flat: roughly 5,007 to 5,153 per record, against an overall mean of about 5,068 |
| Do some models sell much more than others? | Differences are small: about 5,009 (i3) to 5,122 (X1) mean volume per record |
| Does listed price differ by fuel type? | Median prices for Diesel, Electric, Hybrid and Petrol all sit within about $75,000 ± $700 |
| Are the numeric fields related? | Pearson correlations among price, sales volume, engine size and mileage are all close to zero (|r| < 0.01) |

**Bottom line:** the dataset is broadly balanced across years, models and fuel types. It supports a clear *descriptive* analysis, but not a confident ranking, market-trend claim, or revenue estimate.

---

## Dataset

**File:** `BMW sales data (2010-2024).csv` (50,000 rows × 11 columns)

| Column | Type | Description |
| --- | --- | --- |
| `Model` | categorical | BMW model (11 values, e.g. 3 Series, 5 Series, 7 Series, X1, X3, X5, X6, M3, M5, i3, i8) |
| `Year` | integer | Year of the record (2010–2024) |
| `Region` | categorical | Asia, Africa, Europe, Middle East, North America, South America |
| `Color` | categorical | Black, Blue, Grey, Red, Silver, White |
| `Fuel_Type` | categorical | Petrol, Diesel, Hybrid, Electric |
| `Transmission` | categorical | Manual, Automatic |
| `Engine_Size_L` | float | Engine size in litres (up to 5.0) |
| `Mileage_KM` | integer | Mileage in kilometres (up to about 200,000) |
| `Price_USD` | integer | Listed price in USD (up to about 120,000) |
| `Sales_Volume` | integer | Reported sales volume (up to 9,999) |
| `Sales_Classification` | categorical | `High` / `Low` label |

### Important limitations

The source does not include a data dictionary, so the notebook treats these points as open questions rather than assumptions:

- **Record grain is undocumented.** One row is treated as one source record.
- **`Sales_Volume` units are undefined.** It could be a unit count, a period total, or something else.
- **`Price_USD` is treated as a listed price.** It is not stated whether it is new, used, or a transaction price.
- **`Sales_Classification` is excluded** because the rule behind `High` / `Low` is not documented.
- **No revenue is estimated**, since multiplying price by an undefined volume measure could be misleading.
- Group comparisons use the **mean volume per record**, not sums, so groups with more rows do not look larger just because of row count.

All findings are descriptive associations in the supplied dataset, not causal claims or verified statements about BMW's real market performance.

---

## Analysis Workflow

1. **Load and validate.** Checks for required columns, missing values, duplicates, value ranges and non-positive prices or volumes. Nothing is silently dropped or imputed.
2. **Sales volume over time.** Line chart of average reported volume per record by year, with a dashed all-record mean as reference.
3. **Model comparison.** Horizontal bar chart of mean volume per record by model. Bars start at zero to avoid exaggerating small differences.
4. **Price by fuel type.** Box plots of `Price_USD` across fuel types, plus a summary table of counts, medians and means. Outlier markers are hidden only to keep the plot readable.
5. **Numeric relationships.** Pearson correlation heatmap on the full −1 to +1 scale, so weak relationships are not visually inflated.
6. **Conclusion and next steps.** What the data supports, and what a decision-grade follow-up would need.

---

## Tech Stack

- Python 3
- pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Install dependencies

```bash
pip install pandas matplotlib seaborn jupyter
```

### 3. Check the file layout

Keep the CSV **in the same folder as the notebook**, with exactly this name:

```
.
├── bmw_sales_data.ipynb
├── BMW sales data (2010-2024).csv
└── README.md
```

> If your copy of the CSV has a different filename (for example `BMW_sales_data__2010-2024_.csv`), either rename it to match, or change the `data_path` line in the notebook.

### 4. Run the notebook

```bash
jupyter notebook bmw_sales_data.ipynb
```

Run all cells from top to bottom. The first code cell raises a clear error if the CSV or any required column is missing.

---

## Suggested Next Steps

To turn this into a decision-grade analysis:

- Obtain a data dictionary and the provenance of the dataset.
- Confirm the record grain and the units of `Sales_Volume`.
- Define the rule behind `Sales_Classification`.
- Validate the records against an authoritative source.
- Compare properly normalized trends and test segment differences with uncertainty intervals.

---

## Author

**Md. Alfaz Nawaz Khan Shrabon**
Diploma in Computer Science & Technology, Rajshahi Polytechnic Institute
Founder of DiplomaByte

---

*All findings in this project are limited to the supplied CSV and its documented fields.*
