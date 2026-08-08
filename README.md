# 🛒 Blinkit Sales Analytics Dashboard

## 📊 Project Overview

This project analyzes Blinkit's grocery sales data to understand sales performance, outlet characteristics, item categories, fat content, ratings, and outlet-level performance.

The project combines **SQL analysis and Power BI dashboarding** to transform raw grocery data into meaningful business insights.

The dashboard provides an interactive view of:

- Total Sales
- Average Sales
- Number of Items
- Average Rating
- Sales by Item Type
- Sales by Fat Content
- Sales by Outlet Location
- Sales by Outlet Size
- Sales by Outlet Establishment Year
- Outlet Type performance
- Item visibility and rating analysis

---

## 🖥️ Dashboard Preview

![Blinkit Sales Analytics Dashboard](Dasboard_image/Screenshot%202026-08-09%20001300.png)

---

## 🎯 Business Questions

This project focuses on answering questions such as:

- What are the overall sales and average sales?
- Which item categories generate the highest sales?
- How does Low Fat vs Regular content contribute to sales?
- Which outlet locations perform best?
- Which outlet sizes contribute the most to total sales?
- How have sales changed based on outlet establishment year?
- Which outlet types generate the highest sales?
- How do ratings and item visibility vary across outlet types?

---

## 📌 Key KPIs

| KPI | Value |
|---|---:|
| 💰 Total Sales | $1.20M |
| 📈 Average Sales | $141 |
| 📦 Number of Items | 8,523 |
| ⭐ Average Rating | 3.9 |

---

## 🔍 Key Insights

### 1. Sales Performance

The dashboard records approximately **$1.20M in total sales**, with an average sales value of around **$141 per item**.

### 2. Item Performance

Item types are compared based on total sales to identify the strongest-performing product categories.

The dashboard shows categories such as:

- Fruits and Vegetables
- Snack Foods
- Household
- Frozen Foods
- Dairy
- Canned
- Baking Goods
- Health and other categories

### 3. Fat Content

Sales are divided between:

- Low Fat
- Regular

This helps identify how different fat-content categories contribute to overall sales.

### 4. Outlet Size

Outlet performance is analyzed across:

- Small
- Medium
- High

This helps identify which outlet size contributes the most to total sales.

### 5. Outlet Location

Sales are compared across:

- Tier 1
- Tier 2
- Tier 3

The dashboard makes it easy to identify which location tier contributes the highest sales.

### 6. Outlet Type

Different outlet types are compared using:

- Total Sales
- Average Sales
- Number of Items
- Average Rating
- Item Visibility

This provides a broader view of outlet-level performance.

### 7. Outlet Establishment

Sales are analyzed by outlet establishment year to understand how sales performance changes across different outlet generations.

---

## 🧹 Data Cleaning

Before analysis, the `Item_Fat_Content` field was standardized.

Different values such as:

- `LF`
- `low fat`
- `Low Fat`
- `reg`
- `Regular`

can represent the same categories.

The SQL cleaning process standardizes these values into:

- `Low Fat`
- `Regular`

This improves consistency during filtering, aggregation, and visualization.

Example:

```sql
UPDATE blinkit_data
SET Item_Fat_Content =
    CASE
        WHEN Item_Fat_Content IN ('LF', 'low fat') THEN 'Low Fat'
        WHEN Item_Fat_Content = 'reg' THEN 'Regular'
        ELSE Item_Fat_Content
    END;
