# Sales Report & MIS Analysis (2021)

[![GitHub Repo](https://shields.io)](https://github.com/Surendar-Krishnamoorthi/sales_data_analysis)
[![File](https://shields.io)](https://github.com)

## 📊 Project Overview
This repository (`Surendar-Krishnamoorthi/sales_data_analysis`) contains the **2021 Sales Report and Management Information System (MIS) Analysis** (`Sales_Report_MIS_Analysis.xlsx`). The workbook tracks transactional sales records across six major Indian cities, three product categories, and 30 sales representatives throughout the 2021 calendar year, accompanied by summarized MIS tables for executive reporting.

---

## 📁 Dataset Structure
The raw transactional dataset in `Sales_Report_MIS_Analysis.xlsx` follows this schema:

| Column Name | Description |
| :--- | :--- |
| **Date** | Transaction date (`DD-MM-YYYY` format, covering Jan 1, 2021 – Dec 31, 2021) |
| **Month** | Calendar month of the transaction (January – December) |
| **Product** | Specific item sold (`Dell XPS 13`, `iPhone 11 Pro`, `HP Envy x360`, `Apple AirPods Pro`, `OnePlus 8 Pro`, `OnePlus Buds`) |
| **Category** | Product grouping (`Laptop`, `Phone`, `Headphone`) |
| **Sales Rep** | Name of the sales representative who closed the deal (30 unique reps) |
| **City** | Location of the sale (`Cochin`, `Delhi`, `Hyderabad`, `Bangalore`, `Chennai`, `Mumbai`) |
| **No. of Units** | Quantity of units sold in the transaction |
| **Price** | Unit price of the product |
| **Amount** | Total transaction revenue (`No. of Units × Price`) |

---

## 📈 Key Findings & Summary Metrics
**Total Annual Revenue:** **13,776,302**

### 1. Revenue by Product Category
* **Laptop:** 5,975,142 (43.37%)
* **Phone:** 4,951,610 (35.94%)
* **Headphone:** 2,849,550 (20.68%)

### 2. Revenue by Product
* **Dell XPS 13:** 3,485,742
* **iPhone 11 Pro:** 3,269,700
* **HP Envy x360:** 2,489,400
* **Apple AirPods Pro:** 2,198,700
* **OnePlus 8 Pro:** 1,681,910
* **OnePlus Buds:** 650,850

### 3. Revenue by City
* **Cochin:** 2,496,267
* **Delhi:** 2,421,144
* **Hyderabad:** 2,351,772
* **Bangalore:** 2,320,211
* **Chennai:** 2,211,741
* **Mumbai:** 1,975,167

### 4. Monthly Performance Highlights
* **Peak Sales Month:** October (1,320,888)
* **Lowest Sales Month:** December (985,392)

### 5. Top 5 Sales Representatives
1. **Divya:** 544,032
2. **Ananya:** 537,495
3. **Sneha:** 468,449
4. **Arjun:** 462,902
5. **Dev:** 456,730

---

## 🚀 Getting Started
1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Open [`Sales_Report_MIS_Analysis.xlsx`](https://github.com) in Microsoft Excel, LibreOffice Calc, or Google Sheets to explore the raw logs and MIS summary tables.
3. *(Optional)* Load the dataset into Python (`pandas`), SQL, Power BI, or Tableau for custom exploratory data analysis (EDA) and interactive dashboarding.

---

## 👤 Author
* **Surendar Krishnamoorthi** – [@Surendar-Krishnamoorthi](https://github.com/Surendar-Krishnamoorthi)

## 📄 License
This dataset and analysis are provided for educational, portfolio, and analytical demonstration purposes.
