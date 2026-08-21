# Customer Shopping Dataset — GroupBy Analysis

This project demonstrates how to use **Pandas GroupBy** operations to analyze the [Customer Shopping Dataset](https://www.kaggle.com/datasets/mehmettahiraslan/customer-shopping-dataset) from Kaggle. It covers loading data directly from Kaggle using `kagglehub`, performing single-column and multi-column groupby aggregations, and visualizing the results with Matplotlib.

## Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Requirements](#requirements)
- [Step-by-Step Walkthrough](#step-by-step-walkthrough)
  - [Step 1: Import Libraries](#step-1-import-libraries)
  - [Step 2: Download the Dataset](#step-2-download-the-dataset)
  - [Step 3: Load the CSV into a DataFrame](#step-3-load-the-csv-into-a-dataframe)
  - [Step 4: Preview the Data](#step-4-preview-the-data)
  - [Step 5: Single-Column GroupBy](#step-5-single-column-groupby)
  - [Step 6: Multi-Column GroupBy](#step-6-multi-column-groupby)
  - [Step 7: Visualize the Results](#step-7-visualize-the-results)
- [Results](#results)
- [How to Run](#how-to-run)
- [License](#license)

---

## Overview

The goal of this notebook is to explore how product **price** varies across different **categories**, and how it further breaks down by **gender**, using Pandas' `groupby()` function — one of the most powerful tools for summarizing and aggregating data.

## Dataset

- **Source:** [mehmettahiraslan/customer-shopping-dataset](https://www.kaggle.com/datasets/mehmettahiraslan/customer-shopping-dataset) on Kaggle
- **Rows:** 99,457
- **Columns:** `invoice_no`, `customer_id`, `gender`, `age`, `category`, `quantity`, `price`, `payment_method`, `invoice_date`, `shopping_mall`

## Requirements

```bash
pip install pandas matplotlib seaborn kagglehub
```

> **Note:** `kagglehub` requires a Kaggle account/API access to download datasets. In Google Colab, this usually works out of the box or after a quick authentication prompt.

---

## Step-by-Step Walkthrough

### Step 1: Import Libraries

We start by importing the core libraries needed for data handling (`pandas`), visualization (`matplotlib`, `seaborn`), and dataset download (`kagglehub`).

```python
import os
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import kagglehub
```

### Step 2: Download the Dataset

`kagglehub` downloads the dataset directly from Kaggle and returns the local folder path where it was saved/cached.

```python
path = kagglehub.dataset_download("mehmettahiraslan/customer-shopping-dataset")
print("Dataset downloaded to folder:", path)
```

**Output:**
```
Downloading to /root/.cache/kagglehub/datasets/mehmettahiraslan/customer-shopping-dataset/2.archive...
Extracting files...
Dataset downloaded to folder: /root/.cache/kagglehub/datasets/mehmettahiraslan/customer-shopping-dataset/versions/2
```

### Step 3: Load the CSV into a DataFrame

Since the downloaded folder may contain more than one file, we search for the `.csv` file and load it into a Pandas DataFrame.

```python
csv_files = [f for f in os.listdir(path) if f.endswith('.csv')]
file_path = os.path.join(path, csv_files[0])
df = pd.read_csv(file_path)
```

### Step 4: Preview the Data

A quick look at the first few rows confirms the dataset loaded correctly and shows the columns we'll be working with.

```python
print("\n--- Dataset Preview ---")
display(df.head())
```

| invoice_no | customer_id | gender | age | category  | quantity | price   | payment_method | invoice_date | shopping_mall  |
|------------|-------------|--------|-----|-----------|----------|---------|-----------------|--------------|----------------|
| I138884    | C241288     | Female | 28  | Clothing  | 5        | 1500.40 | Credit Card     | 5/8/2022     | Kanyon         |
| I317333    | C111565     | Male   | 21  | Shoes     | 3        | 1800.51 | Debit Card      | 12/12/2021   | Forum Istanbul |
| I127801    | C266599     | Male   | 20  | Clothing  | 1        | 300.08  | Cash            | 9/11/2021    | Metrocity      |
| I173702    | C988172     | Female | 66  | Shoes     | 5        | 3000.85 | Credit Card     | 16/05/2021   | Metropol AVM   |
| I337046    | C189076     | Female | 53  | Books     | 4        | 60.60   | Cash            | 24/10/2021   | Kanyon         |

### Step 5: Single-Column GroupBy

Here we group all rows by `category` and calculate the **average price** per category using `.mean()`. This is the simplest form of GroupBy — grouping on one column and aggregating one numeric column.

```python
avg_price = df.groupby('category')['price'].mean()
print(avg_price)
```

**Output — Average Price by Category:**
```
category
Books                45.568621
Clothing            901.084021
Cosmetics           122.448626
Food & Beverage      15.671948
Shoes              1807.388568
Souvenir             34.894345
Technology         3156.935548
Toys                107.733185
Name: price, dtype: float64
```

**Insight:** Technology has by far the highest average price (~$3,157), followed by Shoes (~$1,807) and Clothing (~$901). Food & Beverage has the lowest average price (~$16).

### Step 6: Multi-Column GroupBy

Next, we group by **two** columns — `gender` and `category` — and sum the `price` for each combination. This shows how total spending breaks down across both dimensions at once.

```python
multi_group = df.groupby(['gender', 'category'])['price'].sum().reset_index()
print(multi_group)
```

This produces a DataFrame with one row per (gender, category) pair and the total price summed across all transactions in that group. `.reset_index()` converts the grouped result back into a flat DataFrame instead of a MultiIndex Series, which is easier to read and plot.

**Output — Total Sales by Gender and Category:**
```
    gender         category         price
0   Female            Books     132956.40
1   Female         Clothing   18616663.12
2   Female        Cosmetics    1108432.26
3   Female  Food & Beverage     137873.26
4   Female            Shoes   10746644.02
5   Female         Souvenir     105288.48
6   Female       Technology    9425850.00
7   Female             Toys     658094.08
8     Male            Books      94020.90
9     Male         Clothing   12459021.52
10    Male        Cosmetics     740174.64
11    Male  Food & Beverage      93695.45
12    Male            Shoes    7388692.87
13    Male         Souvenir      69148.35
14    Male       Technology    6346200.00
15    Male             Toys     428610.56
```

**Insight:** Female customers generated the largest total spend in every category, with **Clothing** being the top-grossing combination overall (~$18.6M for Female, ~$12.5M for Male). This is driven more by transaction volume than by price, since Clothing had a relatively low average price (~$901) but by far the highest total revenue.

### Step 7: Visualize the Results

Finally, we plot the average price per category as a horizontal bar chart, sorted from lowest to highest, to make the comparison easy to read at a glance.

```python
plt.figure(figsize=(10, 5))
avg_price.sort_values().plot(kind='barh', color='skyblue')
plt.title('Average Price by Product Category')
plt.xlabel('Average Price ($)')
plt.ylabel('Category')
plt.grid(axis='x', linestyle='--', alpha=0.7)
plt.tight_layout()
plt.show()
```

**Output:**

![Average Price by Product Category](average_price_by_category.png)

The chart clearly shows **Technology**, **Shoes**, and **Clothing** as the three highest-priced categories, while **Food & Beverage**, **Souvenir**, and **Books** sit at the lower end.

---

## Results

| Category         | Average Price ($) |
|-------------------|-------------------|
| Technology        | 3,156.94          |
| Shoes             | 1,807.39          |
| Clothing          | 901.08            |
| Cosmetics         | 122.45            |
| Toys              | 107.73            |
| Books             | 45.57             |
| Souvenir          | 34.89             |
| Food & Beverage   | 15.67             |

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/lavanyasangeeth22/pandas-groupby-retail-analysis
   cd pandas-groupby-retail-analysis
   ```
2. Install dependencies:
   ```bash
   pip install pandas matplotlib seaborn kagglehub
   ```
3. Run the notebook/script (e.g., in Jupyter, VS Code, or Google Colab):
   ```bash
   jupyter notebook groupby_analysis.ipynb
   ```

## License

This project is for educational purposes, based on the publicly available [Customer Shopping Dataset](https://www.kaggle.com/datasets/mehmettahiraslan/customer-shopping-dataset) on Kaggle.
