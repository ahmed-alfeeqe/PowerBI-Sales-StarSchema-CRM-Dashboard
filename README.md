<p align="center">
  <img src="assets/banner.png" alt="Multi-Schema Sales, Star Schema & CRM Power BI Dashboard" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI Desktop" />
  <img src="https://img.shields.io/badge/Version-v4%20Verified-2DD4BF?style=for-the-badge" alt="Version v4" />
  <img src="https://img.shields.io/badge/Data%20Modeling-Star%20Schema%20%7C%201%3A1%20%7C%20M%3AM-5B9BD5?style=for-the-badge" alt="Data Modeling" />
  <img src="https://img.shields.io/badge/Theme-Dark%20Navy--Teal-0B1D2E?style=for-the-badge" alt="Custom Dark Theme" />
  <img src="https://img.shields.io/badge/License-MIT-2E9E6B?style=for-the-badge" alt="MIT License" />
</p>

# Power BI — Multi-Schema Sales, Star Schema & CRM Relationships Dashboard (v4)

A 5-page **Power BI** analytics and data-modeling suite styled with a custom **Dark Navy-Teal** theme (`1280×800`) spanning **4 semantic models, 24 DAX measures, and 19 relationships**. It combines multi-market sales analytics (**Global Superstore**, **US Taxed Product Sales**, and **Egypt Branch Sales**) alongside relational data-modeling patterns (**Star Schema**, **One-to-One**, and **Many-to-Many via Bridge Dimension**).

---

## Dashboard Pages & KPIs

| # | Page | Scope & Key Highlights | KPI Cards | Interactive Dropdown Slicers | Visuals |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **1** | **Executive Overview** | Superstore Sales 2014–2017: \$2,297,201 sales · 5,009 orders · \$286,397 profit | Total Sales, Total Profit, Profit Margin, Total Orders, Avg Order Value | `Year`, `Region`, `Category`, `Segment` | Sales by Year (Column), Sales by Category (Donut), Profit by Region (Bar), Sales by Month `2014–2017` (`Year-Month` Line), Profit by Sub-Category (Bar) |
| **2** | **Product & Customer** | Product mix, loss-making sub-categories (Tables, Bookcases, Supplies) & 5.9% return rate (296 returned orders) | Total Quantity, Avg Discount, Return Rate, Total Customers, Returned Orders | `Segment`, `Ship Mode`, `Category`, `Year` | Sales by Sub-Category (Bar), Sales by Segment (Donut), Sales by Ship Mode (Donut), Sales vs Profit by Category (Column), **Top Products by Sales** (Ranked Table) |
| **3** | **US Product Sales** | 120 rows · \$140,278 sales · \$9,402 tax · \$149,679 after tax · Furniture profit \$244 | US Total Sales, US Total Profit, US Tax Amount, US Sales after Tax, US Profit Margin | `Region`, `Category`, `City` | US Sales by Region (Column), US Sales by Category (Donut), US Profit by Sales Lead (Bar), US Products Detail Table |
| **4** | **Egypt Sales — Star Schema** | 100 orders · Total 3,702,300 *(currency not labelled in source)* · Electronics is the largest category | EG Total Sales, EG Orders, EG Avg Order Value, EG Total Quantity | `Year`, `Branch`, `Segment`, `Category` | EG Sales by Category (Column), EG Sales by Branch (Bar), EG Sales by Month `2025–2026` (`Year-Month` Line), EG Sales by Segment (Donut), EG Sales by Rep (Table) |
| **5** | **CRM & Employees — Relationships** | 1-to-1 (`EmployeeInfo` ↔ `EmployeeAddress`) & bridged Many-to-Many (`CRM` ↔ `Sales` via `Dim_Customer_M2M`); `Channel` filters interactions only | Employees, CRM Interactions, M2M Sales Total | `Channel`, `Customer` | M2M Sales by Customer (Column), Interactions by Channel (Donut), CRM Interactions Table (with `InteractionDate`), Employees 1-to-1 Table (`Name`, `City`), Customer M2M Summary Table, Sales Transactions M2M Table (with `TransactionDate`) |

> **Additional Model Measures:** `Avg Ship Days` (`Fact_Orders`) and `EG Customers` (`Fact_Sales_EG`) are also available in the semantic model for ad-hoc exploration.

---

## Data Modeling Architecture

This workbook demonstrates four semantic models inside a single Power BI Desktop file:

```mermaid
flowchart LR
    subgraph Superstore["1. Superstore Star Schema"]
        DD["Dim_Date (Year-Month)"] --> FO["Fact_Orders"]
        DP["Dim_Product (Product Key)"] --> FO
        DC["Dim_Customer"] --> FO
        DG["Dim_Geography (City+State+Postal)"] --> FO
        DR["Dim_Region"] --> FO
        DS["Dim_ShipMode"] --> FO
    end

    subgraph US["2. US Product Sales Model"]
        DTR["Dim_TaxRate"] --> FUS["Fact_US_Sales"]
        DUP["Dim_US_Product"] --> FUS
        DUL["Dim_US_Location (City)"] --> FUS
        DSL["Dim_SalesLead"] --> FUS
    end

    subgraph Egypt["3. Egypt Sales Star Schema"]
        DCE["Dim_Calendar_EG (Year-Month)"] --> FEG["Fact_Sales_EG"]
        DPE["Dim_Product_EG"] --> FEG
        DCUE["Dim_Customer_EG"] --> FEG
        DBE["Dim_Branch_EG"] --> FEG
        DSRE["Dim_SalesRep_EG"] --> FEG
    end

    subgraph CRM["4. 1-to-1 & Many-to-Many Bridge"]
        EI["EmployeeInfo"] <-->|"1 : 1"| EA["EmployeeAddress"]
        FCRM["Fact_CRM_Interactions (InteractionDate)"] ---|"Many : 1"| DCM["Dim_Customer_M2M (Bridge)"]
        DCM ---|"1 : Many"| FTX["Fact_Sales_Tx_M2M (TransactionDate)"]
    end
```

---

## v4 Data Model & Dashboard Enhancements

Key data-engineering and visual fixes verified in **v4**:

- **Filter-Responsive `Return Rate`:** Fixed `Returned Orders` filter propagation so slicing by year works accurately (e.g., 2014 now reports **5.5%** instead of 30.5%; overall **296 returned orders / 5.9%**).
- **Unique Surrogate Keys:**
  - Created unique **`Product Key`** to resolve non-unique `Product ID` values (`1,862` IDs across `1,894` product rows) and re-bound relationships to `Product Key`.
  - Created composite **`Geography Key`** (`City + State + Postal Code`) so multi-zip cities like New York and Los Angeles retain distinct postal granularity.
- **True `Year-Month` Time Series:** Replaced aggregated month-name line charts (which previously merged Jan–Jun across 2025 & 2026 in Egypt and across 2014–2017 in Superstore) with chronological **`Year-Month`** trends.
- **Privacy & Model Hygiene:** Permanently removed `Address` from the model and Employees visual, and hid `NationalID` and surrogate/foreign keys from Report View.
- **Enriched Model & UX:**
  - Added `InteractionDate` and `TransactionDate` to CRM & M2M Sales tables, plus new measures **`Avg Ship Days`** and **`EG Customers`**.
  - Styled all slicers as dark-theme **Dropdown** controls with light text and filled empty filter slots (`Segment`, `Year`, `Category`, `City`).
  - Added value-based sorting across all charts/tables and renamed `Top Products` to **`Top Products by Sales`** (sorted descending).
- **Verified Totals:** Superstore **\$2,297,201** · US **\$140,278** · Egypt **3,702,300**.

---

## Design System & Custom Theme

The custom JSON theme is included in [`theme/Week14-Dark-Navy-Teal.json`](theme/Week14-Dark-Navy-Teal.json) alongside the gradient canvas [`assets/page_bg.png`](assets/page_bg.png).

| Role | Color | Hex |
| :--- | :--- | :--- |
| Canvas Background | Deep Navy | `#0B1D2E` |
| Visual Card Surface | Slate Navy | `#162E47` |
| Card Border / Grid | Steel Slate | `#2E4A63` |
| Primary Accent | Bright Teal | `#2DD4BF` |
| Secondary Accent | Warm Amber | `#F2A33C` |
| Tertiary Accent | Sky Blue | `#5B9BD5` |
| Table Header / Accent | Deep Teal | `#0E7C7B` |
| Alert / Negative | Coral Red | `#E4572E` |
| Positive / Good | Emerald Green | `#2E9E6B` |

---

## Repository Structure

```text
PowerBI-Sales-StarSchema-CRM-Dashboard/
├── assets/
│   ├── banner.png                         # Repository hero banner
│   └── page_bg.png                        # Custom 1280x800 dark gradient canvas
├── dashboard/
│   └── Week14_PowerBI_Dashboard_v4.pbix   # Verified v4 Power BI Desktop workbook
├── theme/
│   └── Week14-Dark-Navy-Teal.json         # Power BI custom dark theme JSON
├── .gitignore
├── LICENSE
└── README.md
```

---

## How to Open & Optional Manual Tweaks

1. Clone or download this repository:
   ```bash
   git clone https://github.com/ahmed-alfeeqe/PowerBI-Sales-StarSchema-CRM-Dashboard.git
   ```
2. Open [`dashboard/Week14_PowerBI_Dashboard_v4.pbix`](dashboard/Week14_PowerBI_Dashboard_v4.pbix) in **Microsoft Power BI Desktop**.
3. **Notes:**
   - All datasets are **embedded** inside the `.pbix` (clicking *Refresh* will not pull external Excel files).
   - Optional finishing touches inside Power BI Desktop UI: arrange tables visually in **Model View**, enable **Sync slicers** for `Category` between Pages 1 & 2, and optionally apply a **Top 10** visual filter on `Top Products by Sales`.

---

## Author

**Ahmed Alfeqi** — Data Analyst & BI Specialist  
GitHub: [@ahmed-alfeeqe](https://github.com/ahmed-alfeeqe) · Portfolio: [ahmedalfeqi.is-a.dev](https://ahmedalfeqi.is-a.dev)
