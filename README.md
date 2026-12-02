<p align="center">
  <img src="assets/banner.png" alt="Enterprise Sales, Star Schema & CRM Power BI Dashboard" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI Desktop" />
  <img src="https://img.shields.io/badge/Data%20Modeling-Star%20Schema%20%7C%201%3A1%20%7C%20M%3AM-2DD4BF?style=for-the-badge" alt="Data Modeling" />
  <img src="https://img.shields.io/badge/Theme-Dark%20Navy--Teal-0B1D2E?style=for-the-badge" alt="Custom Dark Theme" />
  <img src="https://img.shields.io/badge/Pages-5%20Interactive%20Views-5B9BD5?style=for-the-badge" alt="5 Pages" />
  <img src="https://img.shields.io/badge/License-MIT-2E9E6B?style=for-the-badge" alt="MIT License" />
</p>

# Power BI — Enterprise Sales, Star Schema & CRM Relationships Dashboard

An executive 5-page **Power BI** analytics and data-modeling suite designed with a custom **Dark Navy-Teal** theme (`1280×800` pixel-aligned grid). It combines multi-market sales performance (**Global Superstore**, **US Taxed Product Sales**, and **Egypt Branch Sales**) alongside practical relational modeling patterns (**Star Schema**, **One-to-One**, and **Many-to-Many via Bridge Dimension**).

---

## Dashboard Pages & KPIs

| # | Page | Scope | KPI Cards | Interactive Dropdown Slicers | Visuals |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **1** | **Executive Overview** | Superstore Sales (2014–2017: \$2.30M sales, 5,009 orders, \$286,397 profit) | Total Sales, Total Profit, Profit Margin, Total Orders, Avg Order Value | `Year`, `Region`, `Category` | Sales by Year (Column), Sales by Category (Donut), Profit by Region (Bar), Sales by Month (Line), Profit by Sub-Category (Bar) |
| **2** | **Product & Customer** | Product mix, customer segments, shipping & return analytics | Total Quantity, Avg Discount, Return Rate, Total Customers, Returned Orders | `Segment`, `Ship Mode`, `Category` | Sales by Sub-Category (Bar), Sales by Segment (Donut), Sales by Ship Mode (Donut), Sales vs Profit by Category (Clustered Column), Top Products (Ranked Table) |
| **3** | **US Product Sales** | Regional sales, tax impact & sales lead accountability (120 rows, \$140,278 sales) | US Total Sales, US Total Profit, US Tax Amount, US Sales after Tax, US Profit Margin | `Region`, `Category`, `Sales Lead` | US Sales by Region (Column), US Sales by Category (Donut), US Profit by Sales Lead (Bar), US Products Detail Table |
| **4** | **Egypt Sales — Star Schema** | Egyptian retail branch performance (100 orders, 3,702,300 EGP) | EG Total Sales, EG Orders, EG Avg Order Value, EG Total Quantity | `Year`, `Branch`, `Segment` | EG Sales by Category (Column), EG Sales by Branch (Bar), EG Sales by Month (Line), EG Sales by Segment (Donut), EG Sales by Rep (Table) |
| **5** | **CRM & Employees — Relationships** | Relational modeling patterns: 1-to-1 & bridged Many-to-Many | Employees, CRM Interactions, M2M Sales Total | `Channel`, `Customer` | M2M Sales by Customer (Column), Interactions by Channel (Donut), CRM Interactions Table, Employees 1-to-1 Table, Customer M2M Summary Table, Sales Transactions (M2M) Table |

---

## Data Modeling Architecture

This workbook demonstrates four distinct semantic models inside a single Power BI Desktop report:

```mermaid
flowchart LR
    subgraph Superstore["1. Superstore Star Schema"]
        DD["Dim_Date"] --> FO["Fact_Orders"]
        DP["Dim_Product"] --> FO
        DC["Dim_Customer"] --> FO
        DG["Dim_Geography"] --> FO
        DS["Dim_ShipMode"] --> FO
    end

    subgraph US["2. US Product Sales Model"]
        DTR["Dim_TaxRate"] --> FUS["Fact_US_Sales"]
        DUP["Dim_US_Product"] --> FUS
        DSL["Dim_SalesLead"] --> FUS
    end

    subgraph Egypt["3. Egypt Sales Star Schema"]
        DCE["Dim_Calendar_EG"] --> FEG["Fact_Sales_EG"]
        DPE["Dim_Product_EG"] --> FEG
        DCUE["Dim_Customer_EG"] --> FEG
        DBE["Dim_Branch_EG"] --> FEG
        DSRE["Dim_SalesRep_EG"] --> FEG
    end

    subgraph CRM["4. 1-to-1 & Many-to-Many Bridge"]
        EI["EmployeeInfo"] <-->|"1 : 1"| EA["EmployeeAddress"]
        FCRM["Fact_CRM_Interactions"] ---|"Many : 1"| DCM["Dim_Customer_M2M (Bridge)"]
        DCM ---|"1 : Many"| FTX["Fact_Sales_Tx_M2M"]
    end
```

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
| Negative / Alert | Coral Red | `#E4572E` |
| Positive / Good | Emerald Green | `#2E9E6B` |

---

## Quality Review & Polish Applied

Before publishing, the `.pbix` report layout and custom theme underwent a full structural audit:

- **Pixel-Aligned 1280×800 Grid:** Uniform `20px` outer margins (`x=20..1260`, `y=6..780`), eliminating card collisions, flush right-edge overflow, and uneven vertical dead space across all 5 pages.
- **Accessible Dark-Theme Dropdown Slicers:** All 14 slicers converted to compact `Dropdown` mode with `Select All`, dark background (`#0E2236`), light text (`#E8EEF4`), and duplicate slicer headers disabled. Added `Category` and `Sales Lead` slicers on Page 3.
- **Consistent Cross-Filtering & Sorting:** Unified Page 1 `Region` slicer to `Dim_Geography.Region`, resolved duplicate visual container ID on Page 5, set `Sales by Year` to `Categorical` ascending, and added explicit `OrderBy` rules across all charts and ranked tables (`Top Products`, `US Products`, `EG Sales by Rep`, `Customer M2M Summary`, `Sales Transactions`).
- **Visual Consistency & Dark Table Totals:** Unified all part-to-whole visuals to `donutChart`, replaced partial sub-category rainbow coloring with cohesive teal bars, styled dark-theme `Totals` rows (`#0E4D5C`) and dark hover tooltips, and verified `ZIP_STORED` `DataModel` integrity.

---

## Repository Structure

```text
PowerBI-Sales-StarSchema-CRM-Dashboard/
├── assets/
│   ├── banner.png                         # Repository hero banner
│   └── page_bg.png                        # Custom 1280x800 dark gradient canvas
├── dashboard/
│   └── Week14_PowerBI_Dashboard.pbix      # Reviewed 5-page Power BI Desktop workbook
├── theme/
│   └── Week14-Dark-Navy-Teal.json         # Reusable Power BI custom dark theme JSON
├── .gitignore
├── LICENSE
└── README.md
```

---

## How to Open & Use

1. Clone or download this repository:
   ```bash
   git clone https://github.com/ahmed-alfeeqe/PowerBI-Sales-StarSchema-CRM-Dashboard.git
   ```
2. Open [`dashboard/Week14_PowerBI_Dashboard.pbix`](dashboard/Week14_PowerBI_Dashboard.pbix) in **Microsoft Power BI Desktop** (recommended: copy to a local folder outside OneDrive / Windows Controlled Folder Access if saving edits).
3. *(Optional)* Import [`theme/Week14-Dark-Navy-Teal.json`](theme/Week14-Dark-Navy-Teal.json) via **View → Themes → Browse for themes** in any other Power BI project.

---

## Author

**Ahmed Alfeeqe** — Data Analyst & BI Developer  
GitHub: [@ahmed-alfeeqe](https://github.com/ahmed-alfeeqe)
