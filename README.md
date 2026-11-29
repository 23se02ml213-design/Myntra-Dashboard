<div align="center">

# 🛍️ Myntra Sales & Product Dashboard
### *A 2-Page Interactive Power BI Report for Orders, Revenue, Brand, Category & Inventory Analysis*

[![Power BI](https://img.shields.io/badge/Microsoft-Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Pages](https://img.shields.io/badge/Report%20Pages-2-2E7D32?style=for-the-badge&logo=powerbi&logoColor=white)](https://powerbi.microsoft.com/)
[![Visuals](https://img.shields.io/badge/Visuals-KPI%20%7C%20DONUT%20%7C%20BAR%20%7C%20TABLE-FF6F00?style=for-the-badge&logo=powerbi&logoColor=white)](https://powerbi.microsoft.com/)
[![Model](https://img.shields.io/badge/Model-6%20Tables-E91E63?style=for-the-badge&logo=powerbi&logoColor=white)](https://powerbi.microsoft.com/)
[![Orders](https://img.shields.io/badge/Orders-12%2C032-14134F?style=for-the-badge&logo=powerbi&logoColor=white)](https://powerbi.microsoft.com/)

<br/>

> *"Every order is a customer's choice — a dashboard shows what they are choosing."*

</div>

---

## 📋 Table of Contents

- [📌 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [🏗️ Project Structure](#️-project-structure)
- [🗂️ Data Model](#️-data-model)
- [🔄 Dashboard Workflow](#-dashboard-workflow)
- [🧾 Page-by-Page Explanation](#-page-by-page-explanation)
- [🖥️ Dashboard Screenshots](#️-dashboard-screenshots)
- [🛠️ Tech Stack](#️-tech-stack)
- [📈 Results & Insights](#-results--insights)
- [⚠️ Known Issues](#️-known-issues)
- [🏆 Advantages](#-advantages)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)
- [🎥 Explanation Video](#-explanation-video)

---

## 📌 Overview

**Myntra Sales & Product Dashboard** is a Power BI project that turns e-commerce order, product and inventory data into a clean, interactive 2-page report. It answers the questions an online fashion store manager asks every day: *How many orders did we get? How much revenue did we earn? Which brands, categories and city tiers drive the business? What stock do we hold?*

The report has **two pages**:

- **Sales Overview (Page 1)** — order & revenue KPIs, brand / category / city-tier slicers, and orders by category, brand and city tier
- **Product Analysis (Page 2)** — product distribution, size-wise inventory, brand & city-tier revenue, top products table and order status split

> 📅 **Data as of:** 30-Apr-2025

This project is designed to:
- Summarise **Total Orders** and **Total Revenue** in KPI cards
- Compare **orders across categories, brands and city tiers**
- Show **revenue by brand and by city tier** (in ₹ Crore)
- Track **inventory by size** (XS, S, M, L, XL)
- Show the **product mix** of the 2,500-product catalogue
- Analyse **order status** — Delivered, Shipped, Returned, Cancelled
- Let users **filter Page 1** by Brand, Category and City Tier using list slicers

---

## 🎯 Problem Statement

> **Objective:** Build a Power BI dashboard that gives Myntra-style e-commerce management an instant view of sales, product mix and inventory — what sells, which brands earn the most, and where the orders come from — without opening the raw data.

| 📂 Category | 🧩 Visual | 🔍 Description |
|-------------|-----------|----------------|
| KPI Summary | 2 Cards | Total Orders, Total Revenue |
| Filtering | 3 Slicers | Brand, Category, City_Tier (checkbox list) |
| Category Analysis | Column Chart | Orders by Category |
| Brand Analysis | Bar Charts | Orders by Brand, Brand Performance (Revenue) |
| Location Analysis | Donut + Column | Orders by City Tier, City Tier Analysis (Revenue) |
| Product & Stock | Donut + Column | Product Distribution, Size-Wise Inventory |
| Order Health | Donut Chart | Order Status Distribution |
| Detail View | Table | Top Products by Revenue (product, brand, category, orders, revenue) |

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 🔢 **KPI Cards** | Headline numbers: **12K** orders (**12,032**), **₹76M** revenue, **2,500** products |
| ☑️ **List Slicers** | *Brand*, *Category* and *City_Tier* checkbox slicers with *Select all* |
| 🍩 **Donut Charts** | Orders by City Tier, Product Distribution and Order Status Distribution |
| 📊 **Bar & Column Charts** | Orders by Category, Orders by Brand, Brand Revenue, City Tier Revenue, Size-wise Inventory |
| 🏷️ **Brand Grouping** | Top brands shown by name; smaller brands combined into **Others** using a `Brand Group` column |
| 📦 **Inventory Unpivot** | Size columns unpivoted in Power Query into a `Size` field for the inventory chart |
| 📄 **Top Products Table** | Product-level table with brand, category, orders and revenue |
| 🧭 **Sidebar Menu** | Left icon menu — Page 1, Page 2 and Filters — with the current page highlighted |
| 🎨 **Branded Layout** | Dark navy header, Myntra logo, *"Data as of"* date and white rounded cards |

---

## 🏗️ Project Structure

```
📦 myntra-sales-dashboard/
│
├── 📄 mynta_dashboard_v2.pbix         ← Main Power BI report (entry point)
│
├── 🖼️ images/
│   ├── page1_sales_overview.png       ← Screenshot – Page 1
│   └── page2_product_analysis.png     ← Screenshot – Page 2
│
└── 📄 README.md                       ← Project documentation
```

**Pages inside `mynta_dashboard_v2.pbix`:**

```
📄 Page 1 : Sales Overview      ← KPI cards, 3 slicers, orders by category / brand / city tier
📄 Page 2 : Product Analysis    ← Product mix, inventory, brand & tier revenue, top products, order status
```

---

## 🗂️ Data Model

The model has **6 tables** — an orders table, two catalogue tables, an unpivoted inventory table, a calendar and a separate measure table.

```
┌──────────────────────────┐        ┌──────────────────────────┐
│  myntra_product_catalog  │        │    myntra_web_catalog    │
└────────────┬─────────────┘        └──────────────────────────┘
             │
             ▼
┌──────────────────────────┐        ┌──────────────────────────┐
│   myntra_Orders_Master   │◄───────│        Calendar          │
└────────────┬─────────────┘        └──────────────────────────┘
             │
             ▼
┌──────────────────────────┐        ┌──────────────────────────┐
│    Inventory_Unpivot     │        │   📐 measure_tables      │  ← All DAX measures
└──────────────────────────┘        └──────────────────────────┘
```

| Table | Key Fields Used | Used For |
|-------|-----------------|----------|
| `myntra_Orders_Master` | `Product_Name`, `Brand_Name`, `Brand Group`, `Category`, `City_Tier`, `Order_Status` | Slicers, order & revenue charts, top products table |
| `myntra_product_catalog` | `Category Group` | Product Distribution donut |
| `Inventory_Unpivot` | `Size` | Size-Wise Inventory chart |
| `myntra_web_catalog` | — | Extra product catalogue data |
| `Calendar` | Date fields | Date table for time analysis |
| `measure_tables` | — | Holds all DAX measures |

**DAX measures in `measure_tables`:**

| Measure | Meaning |
|---------|---------|
| `Total Orders` | Count of orders |
| `Total Revenue` | Sum of order revenue (₹) |
| `Revenue Cr` | Revenue shown in ₹ Crore |
| `Total Products` | Number of products in the catalogue |
| `Total Inventory` | Total stock units by size |

---

## 🔄 Dashboard Workflow

```
Load Myntra Data (Orders, Product Catalog, Web Catalog, Inventory)
      │
      ▼
┌──────────────────────────────┐
│   Power Query                │  ← Clean data, unpivot size columns, add Brand / Category groups
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│   Data Model                 │  ← Orders + Catalog + Inventory + Calendar + Measure table
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│   DAX Measures               │  ← Total Orders, Total Revenue, Revenue Cr, Products, Inventory
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│   Page 1 — Sales Overview    │  ← KPIs, slicers, orders by category / brand / city tier
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│   Page 2 — Product Analysis  │  ← Product mix, inventory, revenue, top products, order status
└─────────────┬────────────────┘
              │
              ▼
     Insights Ready ✅
```

---

## 🧾 Page-by-Page Explanation

### 🏠 Page 1 — `Sales Overview`

#### 🔢 KPI Cards

| Card | Value | Meaning |
|------|-------|---------|
| **Total Orders** | 12K | Total number of orders placed |
| **Total Revenue** | ₹ 76M | Total revenue from all orders |

#### 🎛️ Slicers

| Slicer | Field | Purpose |
|--------|-------|---------|
| **Brand** | `Brand_Name` | Adidas, Campus, H&M, HRX, Levis, Nike … (default: *All*) |
| **Category** | `Category` | Dresses, Face Wash, Handbags, Heels, Jeans, Kids Wear, Lipstick, Perfume … |
| **City_Tier** | `City_Tier` | Tier 1, Tier 2, Tier 3 |

#### 📊 Charts

| Chart | Axis / Legend | Value | Insight |
|-------|---------------|-------|---------|
| **Orders by City Tier** | `City_Tier` | `Total Orders` | **Tier 2** cities place about half of all orders |
| **Orders by Category** | `Category` | `Total Orders` | **Kids Wear** (~1.6K) leads, then **School Shoes** (~1.5K) |
| **Orders by Brand** | `Brand Group` | `Total Orders` | **Nike** (1.3K) is the top named brand; smaller brands together make **Others** (4.8K) |

---

### 📦 Page 2 — `Product Analysis`

#### 📊 Visuals

| Visual | Type | Fields | Insight |
|--------|------|--------|---------|
| **Product Distribution** | Donut + Card | `Category Group`, `Total Products` | **2,500** products — Kids Wear 13.28%, School Shoes 12.16%, Face Wash 8.8%, Lipstick 7.8%, Others 57.96% |
| **Size-Wise Inventory** | Column Chart | `Size`, `Total Inventory` | **M** size has the most stock (0.50M units), XS and XL the least (0.25M) |
| **Brand Performance (Revenue)** | Bar Chart | `Brand Group`, `Revenue Cr` | **Puma** (₹0.85 Cr) earns the most among named brands, then Nike (₹0.82 Cr) |
| **City Tier Analysis (Revenue)** | Column Chart | `City_Tier`, `Revenue Cr` | **Tier 2** brings ₹3.88 Cr, Tier 1 ₹2.83 Cr, Tier 3 ₹0.93 Cr |
| **Top 10 Products by Revenue** | Table | `Product_Name`, `Brand_Name`, `Category`, `Total Orders`, `Total Revenue` | Product-level revenue list |
| **Order Status Distribution** | Donut + Card | `Order_Status`, `Total Orders` | **12,032** orders split almost equally — Delivered, Returned and Shipped 25.26% each, Cancelled 24.23% |

---

## 🖥️ Dashboard Screenshots

<div align="center">

### 🏠 Page 1 — Sales Overview
<img src="<img width="1326" height="737" alt="page 1 sales overview" src="https://github.com/user-attachments/assets/f2b93353-4cd7-4277-b24f-91677f3949cb" />
 />

*KPI cards, Brand / Category / City Tier slicers, and orders by city tier, category and brand*

<br/>

### 📦 Page 2 — Product Analysis
<img src="<<img width="1323" height="740" alt="page 2 product analysis" src="https://github.com/user-attachments/assets/f65d81ad-0c3c-468a-ba8e-eca7dc6864f2" />
 />

*Product distribution, size-wise inventory, brand & city-tier revenue, top products and order status*

</div>

```
Sample Output — City Tier Analysis (Revenue)
+----------+--------------+
| Tier     |  Revenue     |
+----------+--------------+
| Tier 2   |  ₹ 3.88 Cr   |
| Tier 1   |  ₹ 2.83 Cr   |
| Tier 3   |  ₹ 0.93 Cr   |
+----------+--------------+
| Total    |  ₹ 7.64 Cr   |
+----------+--------------+

Sample Output — Brand Performance (Revenue)
+----------+--------------+
| Brand    |  Revenue     |
+----------+--------------+
| Others   |  ₹ 3.02 Cr   |
| Puma     |  ₹ 0.85 Cr   |
| Nike     |  ₹ 0.82 Cr   |
| Zara     |  ₹ 0.76 Cr   |
| H&M      |  ₹ 0.76 Cr   |
| Levi's   |  ₹ 0.72 Cr   |
| Adidas   |  ₹ 0.71 Cr   |
+----------+--------------+
```

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| 📊 **Microsoft Power BI Desktop** | Latest | Building the 2-page report |
| 🗃️ **Myntra Dataset** | Excel / CSV | Orders, product catalogue, web catalogue and inventory data |
| 🔧 **Power Query** | Built-in | Cleaning data, unpivoting size columns, creating group columns |
| 📐 **DAX** | Built-in | Total Orders, Total Revenue, Revenue Cr, Total Products, Total Inventory |
| 🎛️ **Visuals** | Built-in | Card, List Slicer, Donut, Clustered Column, Clustered Bar, Table |
| 🎨 **Custom Theme & Icons** | — | Navy theme, Myntra logo, sidebar icons |

---

## 📈 Results & Insights

After opening the dashboard, the following insights are visible:

- 🛒 **Overall Performance** — **12,032** orders produced about **₹76M (₹7.64 Cr)** in revenue, roughly **₹6,350 per order**
- 🏙️ **Top City Tier** — **Tier 2** cities lead in both orders and revenue (**₹3.88 Cr**), ahead of Tier 1 (**₹2.83 Cr**); Tier 3 is smallest (**₹0.93 Cr**)
- 👕 **Top Category** — **Kids Wear** and **School Shoes** get the most orders
- 🏷️ **Brands** — **Nike** has the most orders (1.3K) and **Puma** the most revenue (₹0.85 Cr) among named brands; the long tail of smaller brands (**Others**) adds up to ~40% of orders
- 📦 **Inventory** — **Medium (M)** size holds the most stock (0.50M units); **XS** and **XL** the least
- 🔁 **Order Status** — Only about **25%** of orders are Delivered, while **Returned (25.26%)** and **Cancelled (24.23%)** together make up almost half — a key area to watch
- 🗂️ **Catalogue** — **2,500** products, with Kids Wear (13.28%) and School Shoes (12.16%) as the largest named groups

---

## ⚠️ Known Issues

| Issue | Detail |
|-------|--------|
| 📥 **Power BI Desktop needed** | The `.pbix` file opens only in Power BI Desktop (Windows) |
| 🧪 **Practice dataset** | The data is a sample dataset made for learning — it is **not** official Myntra data |
| 📄 **"Top 10" table** | The *Top 10 Products by Revenue* table shows more than 10 rows and is sorted from **lowest** revenue upward, so the top sellers are not shown first |
| 🔢 **Data label format** | *Size-Wise Inventory* labels show as *"0.50,MK"*, and *Orders by Category* labels round to *1K / 2K* |
| 🧭 **Sidebar is visual only** | Page 1 / Page 2 / Filters icons are not linked to page navigation — pages are switched with the page tabs |
| 🎛️ **Slicers only on Page 1** | Page 2 has no slicers, so its visuals cannot be filtered on the page itself |
| 🏷️ **Brand name mismatch** | The slicer shows *"Levis"* while the charts show *"Levi's"* |
| 📝 **Page names** | Pages are named *Page 1* and *Page 2* instead of *Sales Overview* and *Product Analysis* |

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🎓 **Beginner Friendly** | Small model and clear visuals, easy to understand and recreate |
| 👀 **At-a-Glance Insights** | Sales on one page, products and inventory on the other |
| 🎛️ **Interactive** | Checkbox slicers update every visual on the Sales Overview page |
| 🧹 **Good Data Prep** | Unpivoted inventory, brand grouping and a separate measure table |
| 🧪 **Extensible** | Easy to add a monthly trend (Calendar table), return-rate analysis or a discount view |
| 📖 **Readable Design** | Consistent cards, colours and a branded header |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```
MIT License — Free to use, modify, and distribute with attribution.
```

> ℹ️ *Myntra name and logo are used only for a learning/portfolio project. This project is not affiliated with or endorsed by Myntra.*

---

## 👤 Author

<div align="center">

### Priya Vadsak

[![GitHub](https://img.shields.io/badge/GitHub-23se02ml213--design-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/23se02ml213-design)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/priya-vadsak-4347294300/)

> *"Every great dashboard starts with a good question — and ends with a clear answer."*

**🎓 Role:** Power BI Learner \
**📍 Location:** India \
**🛠️ Skills:** Power BI, DAX, Data Analysis, Python

</div>

---

## 🙏 Acknowledgements

Special thanks to the following resources and communities that made this project possible:

- 📚 [Microsoft Power BI Documentation](https://learn.microsoft.com/power-bi/) — Official reference for visuals and reports
- 📐 [DAX Guide](https://dax.guide/) — Reference for DAX functions
- 🔍 [W3Schools](https://www.w3schools.com/) — Beginner reference
- 🧠 [GeeksForGeeks](https://www.geeksforgeeks.org/) — Concept explanations
- 💬 [Stack Overflow Community](https://stackoverflow.com/) — Problem-solving support

---

## 🎥 Explanation Video

A complete walkthrough of this dashboard — data, visuals, slicers and insights — is available here:


🔗 **Link:** https://drive.google.com/file/d/1ht242az39hqdxGK1391CZUMiKVzojFgf/view?usp=sharing

---

<div align="center">

*Made with ❤️ and ☕ — Last updated: November 2026*

</div>
