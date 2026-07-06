# Superstore Sales Analysis 📊

An exploratory data analysis (EDA) project on the Superstore dataset, uncovering sales trends, regional performance, profitability insights, and product-level patterns across 4 years of retail data using Python.

---

## 📊 Key Findings

| Metric | Value |
|--------|-------|
| Total Sales | $2.3M |
| Total Profit | ~$286K |
| Profit Margin | 12.47% |
| Best Region | West |
| Worst Sub-Category | Tables (-$17K loss) |
| Peak Period | Q4 (Oct–Dec) |

---

## 🛠️ Tech Stack

- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook
- **Dataset:** Superstore Sales Dataset (Kaggle)

---

## 📁 Dataset

**Sample Superstore Dataset**
- 9,994 orders | 21 columns | 2014–2017
- Features: Order Date, Ship Mode, Segment, Region, Category, Sub-Category, Sales, Quantity, Discount, Profit

---

## 🔍 Project Workflow

1. **Data Loading & Cleaning** — loaded CSV, parsed dates, checked for nulls and duplicates
2. **Exploratory Data Analysis** — summary statistics, data types, shape inspection
3. **Sales & Profit Analysis** — total revenue, profit margin, category-level breakdown
4. **Regional Analysis** — compared sales and profit across West, East, Central, South
5. **Time Series Analysis** — monthly and quarterly sales trends (2014–2017)
6. **Sub-Category Deep Dive** — identified top performers and loss-making products
7. **Customer Segment Analysis** — compared Consumer, Corporate, and Home Office segments
8. **Correlation Analysis** — heatmap of discount vs. profit relationship

---

## 📈 Visualizations

- Sales and profit by Category (bar charts)
- Regional performance comparison
- Monthly sales trend line chart
- Quarterly revenue breakdown
- Sub-category profit bar chart (highlighting losses)
- Discount vs. Profit scatter plot
- Correlation heatmap

---

## 💡 Business Insights

- **West region** drives the highest sales and profit — strongest market
- **Tables sub-category** loses $17K — high discounting erodes all margin
- **Q4 is peak season** — sales spike in October–December every year
- **Technology** is the most profitable category despite lower volume
- **Heavy discounts (>40%)** consistently result in negative profit — discount strategy needs revision
- **Consumer segment** accounts for the largest share of total revenue

---

## 🚀 How to Run

1. Clone the repository
```bash
git clone https://github.com/Akshay0721/superstore-sales-analysis.git
cd superstore-sales-analysis
```

2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn
```

3. Launch Jupyter Notebook
```bash
jupyter notebook superstore_analysis.ipynb
```

4. Run all cells in order

---

## 👤 Author

**Akshay Kumar Pillalamarri**
- 📧 apillala@uab.edu
- 💼 [LinkedIn](https://www.linkedin.com/in/akshaykumar-pillalamarri-60a9311a9/)
- 🐙 [GitHub](https://github.com/Akshay0721)
