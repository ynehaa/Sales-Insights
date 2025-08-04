# 📊 Sales Insights Analysis using SQL

This project presents an in-depth analysis of global sales data using **SQL Server**. The dataset, sourced from **Kaggle**, is used to derive actionable insights across products, regions, and time. The analysis also includes **RFM-based customer segmentation**, identifying key customer groups such as loyal, potential churners, and lost customers.

---

## 📁 Dataset

- **Source**: ***Sales Data – Kaggle*** 
- **Table Used**: `sales_data_sample`  
- Contains information on **orders**, **sales**, **product lines**, **countries**, **customers**, and **order dates**

---

## 🎯 Objectives

- Perform **exploratory data analysis (EDA)** to uncover key business insights
- Analyze sales trends across **years**, **product lines**, **countries**, and **deal sizes**
- Identify **best-performing months** and **top-selling products**
- Apply **RFM (Recency, Frequency, Monetary)** segmentation to categorize customers
- Discover **product bundling** patterns from multi-item orders

---

## 🛠️ Tools & Technologies

- **SQL Server**
- **SSMS (SQL Server Management Studio)**
- **Kaggle** (for dataset)

---

## 📈 Key Insights

- Top **product lines**, **countries**, and **deal sizes** contributing to revenue
- Best sales months for each year (2003–2005) and top products sold during those periods
- Most frequent **product combinations** purchased together
- Identified customer groups using **RFM analysis** for targeted retention strategies

---

## 🔍 Sample SQL Queries


---
```sql
 -- 1. Revenue by Product Line


SELECT PRODUCTLINE, SUM(SALES) AS Revenue
FROM sales_data_sample
GROUP BY PRODUCTLINE
ORDER BY Revenue DESC;

-- 2. Best Sales Month in 2005

SELECT MONTH_ID, SUM(SALES) AS Revenue, COUNT(ORDERNUMBER) AS Frequency
FROM sales_data_sample
WHERE YEAR_ID = 2005
GROUP BY MONTH_ID
ORDER BY Revenue DESC;

-- 3. RFM Segmentation (Snippet)

SELECT CUSTOMERNAME, rfm_recency, rfm_frequency, rfm_monetary,
       rfm_recency + rfm_frequency + rfm_monetary AS rfm_cell,
       CAST(rfm_recency AS VARCHAR) + 
       CAST(rfm_frequency AS VARCHAR) + 
       CAST(rfm_monetary AS VARCHAR) AS rfm_cell_string
FROM #rfm;
---
```

🧠 RFM Segment Examples
| Segment            | RFM Scores Example |
| ------------------ | ------------------ |
| Loyal Customers    | 433, 434, 444      |
| Slipping Away      | 133, 143, 244      |
| Lost Customers     | 111, 123, 114      |
| New Customers      | 311, 411           |
| Potential Churners | 222, 233           |
| Active Customers   | 333, 322, 321      |


## 📚 Learning Outcomes

- Performed complex data queries using **JOINs**, **CTEs**, and **window functions**
- Implemented **RFM segmentation** for behavior-based customer classification
- Enhanced understanding of **sales performance analysis** using SQL
- Practiced **clean**, **structured**, and **optimized SQL scripting**

