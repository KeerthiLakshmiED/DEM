<img width="440" height="280" alt="Screenshot 2026-08-28 141714" src="https://github.com/user-attachments/assets/d49aa18c-bf47-4876-bb7b-c4eccfe8478a" />
<img width="437" height="246" alt="Screenshot 2026-08-28 141729" src="https://github.com/user-attachments/assets/7c5980cf-caf2-4f40-9f56-88a6480e21a5" />
<img width="440" height="280" alt="Screenshot 2026-08-28 141714" src="https://github.com/user-attachments/assets/9d42d213-8ecb-4e98-978b-f87a7abafaaf" />
# 📊 Sales Data Analysis

## 📝 Project Overview

This project contains a Python Jupyter Notebook for **exploring, analyzing, and visualizing sales data** from a Superstore-style dataset. 📈

The notebook performs basic **Exploratory Data Analysis (EDA)**, including data inspection, date processing, delivery-time calculation, missing-value checking, category-wise sales analysis, and data visualization. 🔍

## 📂 Dataset

The project uses the `samplesuperstore.csv` dataset.

📌 **Dataset Size:**

* 📄 Records: **10,194**
* 📊 Initial Columns: **21**
* ➕ Columns after analysis: **22**

### 📋 Important Columns

* 🆔 Order ID
* 📅 Order Date
* 🚚 Ship Date
* 🚛 Ship Mode
* 👤 Customer ID
* 👤 Customer Name
* 👥 Segment
* 🌍 Country/Region
* 🏙️ City
* 📍 State/Province
* 🗺️ Region
* 🏷️ Product ID
* 📦 Category
* 📦 Sub-Category
* 🛍️ Product Name
* 💰 Sales
* 🔢 Quantity
* 🏷️ Discount
* 💵 Profit

An additional column is created:

* 🚚 **Delivery Days** – the number of days between Order Date and Ship Date.

## 🛠️ Technologies Used

* 🐍 **Python**
* 📓 **Jupyter Notebook / Google Colab**
* 🐼 **Pandas**
* 🔢 **NumPy**
* 📊 **Matplotlib**
* 📈 **Seaborn**

## 🔍 Analysis Performed

### 1️⃣ Data Loading

The sales dataset is loaded into a Pandas DataFrame for analysis.

### 2️⃣ Data Inspection

The notebook uses:

* `head()` – to view sample records
* `info()` – to inspect columns and data types
* `shape` – to determine dataset dimensions
* `describe()` – to obtain statistical summaries

### 3️⃣ 📅 Date Processing

The `Order Date` and `Ship Date` columns are converted into datetime format.

### 4️⃣ 🚚 Delivery Time Calculation

Delivery time is calculated using:

```python
df['Delivery Days'] = (df['Ship Date'] - df['Order Date']).dt.days
```

### 5️⃣ 📊 Category Analysis

The dataset contains three product categories:

* 🪑 Furniture
* 📎 Office Supplies
* 💻 Technology

### 💰 Total Sales by Category

| Category           |  Total Sales |
| ------------------ | -----------: |
| 🪑 Furniture       | 754,747.7613 |
| 📎 Office Supplies | 731,893.3140 |
| 💻 Technology      | 839,893.2790 |

🏆 **Technology** has the highest total sales among the three categories.

### 6️⃣ 🧹 Missing Value Check

The notebook checks all columns for missing values.

✅ The results show **0 missing values across all columns**, including the calculated `Delivery Days` column.

### 7️⃣ 📈 Data Visualizations

The notebook includes:

* 📊 **Bar Chart:** Sales by Category
* 📉 **Histogram:** Distribution of Sales values

## 📌 Key Dataset Statistics

* 📄 Number of records: **10,194**
* 📊 Initial number of columns: **21**
* ➕ Columns after adding Delivery Days: **22**
* 💰 Average Sales: approximately **228.23**
* 🔢 Average Quantity: approximately **3.79**
* 🏷️ Average Discount: approximately **0.155**
* 💵 Average Profit: approximately **28.67**
* 📉 Minimum Profit: approximately **-6,599.98**
* 📈 Maximum Profit: approximately **8,399.98**

## ▶️ How to Run

### ☁️ Using Google Colab

1. Open `Sales.ipynb` in Google Colab.
2. 📤 Upload `samplesuperstore.csv`.
3. Make sure the CSV file is available at:

```text
/content/samplesuperstore.csv
```

4. ▶️ Run the notebook cells from top to bottom.

### 💻 Using Jupyter Notebook Locally

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Then:

1. 📂 Place `samplesuperstore.csv` in the appropriate location.
2. ✏️ Update the CSV path in the notebook if necessary.
3. 📓 Open `Sales.ipynb` using Jupyter Notebook or JupyterLab.
4. ▶️ Run the cells sequentially.

## 📁 Project Structure

```text
Sales-Analysis/
│
├── 📓 Sales.ipynb
├── 📊 samplesuperstore.csv
└── 📖 README.md
```

## 🎯 Conclusion

This project demonstrates **basic sales data analysis using Python**. It covers data loading, data inspection, date processing, delivery-day calculation, missing-value checking, category-wise sales analysis, and data visualization. 🚀
