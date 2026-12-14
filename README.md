# 🛍️ Power BI Project 2 – Myntra E-Commerce Sales & Inventory Dashboard

### Power BI, Power Query Data Modeling, DAX Measures & Interactive Business Reporting

> An end-to-end Microsoft Power BI project designed to analyse Myntra e-commerce sales, order volume, and inventory distribution across categories, brands, and regions through an interactive executive dashboard.

---

## 👨‍💻 Author

**Jash Dolar**  
GitHub: [@JashDolar09](https://github.com/JashDolar09)

---

## 🎥 Project Explanation Video

A walkthrough video demonstrating the Power Query transformations, data modeling, DAX formulas, report visuals, and slicer interactions will be linked below.

- **Video Walkthrough:** *https://drive.google.com/file/d/1cdg9wfm7GvSx9I3A8cGDxngPWGS4CaLk/view?usp=sharing*

---

## 📌 Project Overview

This project focuses on transforming raw e-commerce retail records into an actionable analytical report using **Microsoft Power BI Desktop**. It covers multi-table Power Query transformations, column unpivoting, query merging, custom DAX calculations, and dynamic visual filtering.

### Core Power BI Skills Applied

- **📂 Data Import & Integration:** Connect and combine raw CSV/Excel retail datasets in Power BI Desktop.
- **🔄 Power Query Transformations:** Perform query merging, column unpivoting, data type enforcement, and null/duplicate handling.
- **🧮 DAX Measures:** Build dynamic business KPIs including `Total Orders`, `Total Revenue`, and `Total Inventory`.
- **📊 KPI Cards & Visual Analytics:** Present high-level executive metrics alongside category, brand, and regional breakdowns.
- **🎛️ Interactive Filtering:** Configure slicers and cross-filtering interactions across visuals for self-service exploration.
- **🎨 UI/UX Dashboard Design:** Apply consistent typography, color hierarchy, card layouts, and clean axis formatting.

---

## 📋 Project Information

| Attribute | Details |
| :--- | :--- |
| **Project Name** | Power BI Project 2 – Myntra E-Commerce Dashboard |
| **BI Tool** | Microsoft Power BI Desktop |
| **Report File** | `Myntra_Dashboard.pbix` |
| **Data Preparation** | Power Query Editor (M Language) |
| **Calculations** | DAX (Data Analysis Expressions) |
| **Domain** | Retail & E-Commerce Analytics |
| **Repository** | `JashDolar09/Power_BI_Project_2` |

---

## 📊 Dashboard Structure & Key Metrics

### Key Performance Indicators (KPIs)

1. **Total Orders** – Tracks overall customer order volume across the selected period and filters.
2. **Total Revenue** – Measures gross e-commerce sales revenue generated across categories and brands.
3. **Total Inventory** – Monitors available stock levels to evaluate supply-demand alignment.

### Analytical Visuals & Interactions

- **Category & Sub-Category Performance:** Compares revenue and order contribution across fashion and lifestyle categories.
- **Brand-Level Breakdown:** Highlights top-performing brands by revenue and order share.
- **Inventory vs. Sales Comparison:** Evaluates stock availability against order demand to spot overstocked or fast-moving items.
- **Interactive Slicers:** Enables dynamic filtering by category, brand, time period, and regional segments.

---

## 🔄 Power Query – Data Cleaning & Transformation Pipeline

Before loading data into the Power BI model, the following steps were executed in **Power Query Editor**:

1. **Data Profiling:** Enabled *Column Quality*, *Column Distribution*, and *Column Profile* to audit completeness and anomalies.
2. **Header & Schema Standardization:** Promoted headers and standardized column names for business readability.
3. **Data Type Assignment:** Converted date fields to `Date`, monetary columns to `Decimal Number`, and count/stock fields to `Whole Number`.
4. **Unpivoting Columns:** Restructured wide attribute/metric columns into normalized tabular format for flexible slicing.
5. **Query Merging:** Joined lookup and transactional tables using key identifiers to build a clean relational model.
6. **Data Hygiene:** Filtered out invalid/blank entries and trimmed whitespace across text attributes.

---

## 🧮 DAX Measures Created

**1. Total Orders**

```dax
Total Orders = DISTINCTCOUNT('Orders'[Order_ID])
```

**2. Total Revenue**

```dax
Total Revenue = SUM('Orders'[Revenue])
```

**3. Total Inventory**

```dax
Total Inventory = SUM('Inventory'[Stock_Quantity])
```

> **Note:** Table and column names correspond to the cleaned schema inside `Myntra_Dashboard.pbix`.

---

## 📁 Repository Structure

```text
Power_BI_Project_2/
│
├── Dataset/                  # Raw and cleaned e-commerce source files
├── ScreenShoot/              # Dashboard and Power Query visual captures
├── Myntra_Dashboard.pbix     # Main Power BI Desktop report file
└── README.md                 # Project documentation
```

---

## 📸 Output Screenshots

Visual captures of the Power Query steps, data model, and completed dashboard pages are stored in the `ScreenShoot/` directory:

1. **Dashboard Overview** – Full report layout displaying KPI cards, slicers, and comparative charts.
2. **Power Query Applied Steps** – Query merge, unpivot, and data type transformation workflow.
3. **Filtered Views** – Interactive cross-filtering across product categories and brands.

---

## 🎯 Key Takeaways & Learning Outcomes

- Mastered multi-table preparation in **Power Query** using **Merge Queries** and **Unpivot Columns**.
- Built reusable **DAX measures** (`Total Orders`, `Total Revenue`, `Total Inventory`) for accurate executive reporting.
- Designed an intuitive, clutter-free **Power BI dashboard** tailored for e-commerce decision-making.

---

## 🚀 Version History

1. **Initial Commit** – Uploaded `Myntra_Dashboard.pbix` and raw dataset files.
2. **Documentation & Visuals** – Added dashboard screenshots and structured `README.md` documentation.