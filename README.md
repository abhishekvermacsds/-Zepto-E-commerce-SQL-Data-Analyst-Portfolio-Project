# -Zepto-E-commerce-SQL-Data-Analyst-Portfolio-Project


## 📌 Project Overview

This project focuses on analyzing Zepto's e-commerce inventory dataset using **PostgreSQL** to generate meaningful business insights related to product pricing, discounts, inventory availability, stock management, and revenue opportunities.

The project simulates a real-world Data Analyst workflow, starting from raw data ingestion and exploratory data analysis (EDA) to data cleaning and business-driven SQL analysis.

**Objective:** Transform raw inventory data into actionable insights that can help an e-commerce business improve inventory management, pricing strategies, product availability, and business performance.

---

## 🎯 Business Objectives

- Analyze product categories and inventory distribution.
- Identify pricing inconsistencies and invalid records.
- Evaluate discount strategies across product categories.
- Identify high-value products that are out of stock.
- Estimate potential revenue from available inventory.
- Analyze product weight and price-per-gram metrics.
- Identify opportunities for inventory and pricing optimization.

---

## 📂 Dataset Description

**Dataset:** Zepto Inventory Dataset  
**Source:** Kaggle  
**Original Data Source:** Zepto product listings

Each row represents a unique Stock Keeping Unit (SKU).

### Dataset Columns

| Column | Description |
|---|---|
| sku_id | Unique product identifier |
| name | Product name |
| category | Product category |
| mrp | Maximum Retail Price |
| discountPercent | Discount percentage |
| availableQuantity | Available inventory quantity |
| discountedSellingPrice | Final selling price |
| weightInGms | Product weight in grams |
| outOfStock | Stock availability status |
| quantity | Package quantity |

---

## 🛠️ Tech Stack

- **Database:** PostgreSQL
- **SQL Environment:** pgAdmin
- **Data Source:** Kaggle CSV Dataset
- **Version Control:** Git & GitHub
- **Documentation:** Markdown

### SQL Skills Demonstrated

- Database and table creation
- Data import and extraction
- Exploratory Data Analysis (EDA)
- Data cleaning and preprocessing
- Aggregate functions
- GROUP BY and HAVING
- CASE statements
- Subqueries
- Common Table Expressions (CTEs)
- Window functions
- Business intelligence analysis

---

## 🔄 Project Workflow

### 1. Database Creation
- Created a PostgreSQL database.
- Designed the Zepto inventory table.
- Defined appropriate data types and primary keys.

### 2. Data Import
- Imported the Kaggle CSV dataset into PostgreSQL.
- Handled CSV encoding issues.
- Verified successful data loading.

### 3. Exploratory Data Analysis (EDA)
- Calculated total product records.
- Examined sample records.
- Checked missing and NULL values.
- Identified unique product categories.
- Compared in-stock and out-of-stock products.
- Identified duplicate product names and multiple SKUs.

### 4. Data Cleaning
- Identified records with zero MRP or selling prices.
- Removed invalid pricing records.
- Converted prices from paise into Indian Rupees.
- Checked data consistency.

### 5. Business Analysis Using SQL

| Analysis | Business Purpose |
|---|---|
| Top 10 discounted products | Identify best discount opportunities |
| Out-of-stock expensive products | Identify inventory gaps |
| Category-wise estimated revenue | Evaluate revenue potential |
| Products above ₹500 with low discounts | Analyze premium pricing |
| Top 5 categories by average discount | Compare discount strategies |
| Price per gram analysis | Identify value-for-money products |
| Product weight segmentation | Classify inventory |
| Category-wise inventory weight | Understand inventory distribution |

---

## 📊 Key Business Questions

1. What are the top 10 products offering the highest discounts?
2. Which expensive products are currently out of stock?
3. Which product categories generate the highest estimated inventory value?
4. Which products have an MRP above ₹500 but offer minimal discounts?
5. Which categories provide the highest average discounts?
6. Which products offer the lowest price per gram?
7. How is inventory distributed across different weight categories?
8. Which product categories hold the highest total inventory weight?

---

## 💡 Business Value & Expected Insights

The analysis helps answer important business questions:

- **Inventory Optimization:** Identify products requiring stock replenishment.
- **Pricing Strategy:** Understand discount patterns and premium product pricing.
- **Revenue Analysis:** Estimate the value of current inventory.
- **Product Performance:** Compare categories based on pricing and discounts.
- **Stock Management:** Identify potential inventory shortages.
- **Operational Efficiency:** Understand inventory distribution by category and weight.

*Note: Estimated inventory value is not actual sales revenue. It represents the potential value of available inventory based on the selected price and quantity assumptions.*

---

## 📁 Project Structure

```text
Zepto-SQL-Data-Analysis/
│
├── dataset/
│   └── zepto_v2.csv
│
├── sql/
│   └── zepto_SQL_data_analysis.sql
│
├── README.md
│
└── screenshots/
    └── query_results.png
```

---

## 🚀 How to Run This Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/zepto-SQL-data-analysis-project.git
```

### Step 2: Navigate to the Project

```bash
cd zepto-SQL-data-analysis-project
```

### Step 3: Create a PostgreSQL Database

Create a database named:

```sql
CREATE DATABASE zepto_analysis;
```

### Step 4: Create the Table

Execute the table creation SQL script in pgAdmin.

### Step 5: Import the Dataset

Import `zepto_v2.csv` using pgAdmin or PostgreSQL COPY commands.

### Step 6: Execute SQL Queries

Run the SQL file to perform:

- Exploratory Data Analysis
- Data Cleaning
- Business Analysis
- Inventory and Pricing Insights

---

## 📈 Future Enhancements

- Build an interactive **Power BI Dashboard**.
- Perform advanced analysis using Python (Pandas, NumPy, Matplotlib).
- Create category-wise sales and inventory visualizations.
- Develop inventory optimization KPIs.
- Automate data cleaning and reporting.
- Add advanced SQL analysis using CTEs and window functions.

---

## 🎓 Key Learnings

Through this project, I gained practical experience in:

- Working with real-world e-commerce datasets.
- Writing SQL queries to solve business problems.
- Cleaning and transforming raw data.
- Performing exploratory data analysis.
- Translating business requirements into SQL queries.
- Extracting actionable business insights.

---

## 👨‍💻 Author

Abhishek Verma

Aspiring Data Analyst | SQL | PostgreSQL | Python | Power BI | Excel



LinkedIn:https://www.linkedin.com/in/abhishekvermacsds/

---

## 📜 License

This project is available under the MIT License.

---

⭐ If you find this project useful, feel free to star the repository!
