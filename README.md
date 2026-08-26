 🛒 Zepto E-commerce SQL Data Analyst Portfolio Project

This is a complete, real-world data analyst portfolio project based on an e-commerce inventory dataset scraped from **Zepto** — one of India’s fastest-growing quick-commerce startups.

This project simulates real analyst workflows, from raw data exploration and data cleaning to business-focused SQL analysis and insight generation.

---

 📌 Project Overview

The goal of this project is to simulate how data analysts in the **e-commerce and retail industry** work behind the scenes to use SQL for:

* ✅ Setting up a messy, real-world e-commerce inventory database
* ✅ Performing Exploratory Data Analysis (EDA) to understand product categories, availability, and pricing inconsistencies
* ✅ Implementing data cleaning to handle null values and remove invalid entries
* ✅ Converting pricing values from **paise to Indian rupees (₹)**
* ✅ Writing business-driven SQL queries to derive insights around pricing, inventory, stock availability, revenue, and product performance

---

 📁 Dataset Overview

The dataset was sourced from **Kaggle** and was originally scraped from Zepto's product listings.

It mimics what you would typically encounter in a real-world e-commerce inventory system.

Each row represents a unique **SKU (Stock Keeping Unit)** for a product.

Duplicate product names may exist because the same product can appear multiple times with different package sizes, weights, discounts, or categories — similar to how real-world catalog data is structured.

📋 Columns

* **sku_id:** Unique identifier for each product entry (Synthetic Primary Key)
* **name:** Product name as it appears on the app
* **category:** Product category such as Fruits, Snacks, Beverages, etc.
* **mrp:** Maximum Retail Price, originally stored in paise and converted to ₹
* **discountPercent:** Discount applied on MRP
* **discountedSellingPrice:** Final selling price after discount, converted to ₹
* **availableQuantity:** Units available in inventory
* **weightInGms:** Product weight in grams
* **outOfStock:** Boolean flag indicating stock availability
* **quantity:** Number of units per package

---

 🛠️ Project Workflow

Here's a step-by-step breakdown of what we do in this project:

 1. 🗄️ Database & Table Creation

We start by creating a SQL table with appropriate data types:

```sql
CREATE TABLE zepto (
    sku_id SERIAL PRIMARY KEY,
    category VARCHAR(120),
    name VARCHAR(150) NOT NULL,
    mrp NUMERIC(8,2),
    discountPercent NUMERIC(5,2),
    availableQuantity INTEGER,
    discountedSellingPrice NUMERIC(8,2),
    weightInGms INTEGER,
    outOfStock BOOLEAN,
    quantity INTEGER
);
```

---

 2. 📥 Data Import

The CSV dataset is imported into the SQL database using the database import functionality.

The imported data is then prepared for further exploration and analysis.

---

 3. 🔍 Data Exploration

The dataset is explored to understand its structure, quality, and business characteristics.

Key exploration activities include:

* Counted the total number of records in the dataset
* Viewed a sample of the dataset to understand its structure and content
* Checked for NULL values across all columns
* Identified distinct product categories available in the dataset
* Compared in-stock vs out-of-stock product counts
* Detected products appearing multiple times, representing different SKUs

---

4. 🧹 Data Cleaning

Data quality issues are identified and addressed before performing business analysis.

Key cleaning activities include:

* Identified and removed rows where **MRP** or **discounted selling price** was zero
* Converted **MRP** from paise to rupees
* Converted **discounted selling price** from paise to rupees
* Standardized pricing values for consistency and readability
* Checked for missing and invalid values

---

5 📊 Business Insights

The SQL analysis generates several business-focused insights from the Zepto inventory dataset.

Key analysis includes:

* Found the **top 10 best-value products** based on discount percentage
* Identified **high-MRP products that are currently out of stock**
* Estimated **potential revenue** for each product category
* Filtered expensive products with **MRP > ₹500** and minimal discount
* Ranked the **top 5 categories** offering the highest average discounts
* Calculated **price per gram** to identify value-for-money products
* Grouped products based on weight into **Low, Medium, and Bulk** categories
* Measured **total inventory weight** per product category

---



