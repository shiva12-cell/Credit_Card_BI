# Credit Card Weekly Report (Power BI)

This repository contains two interactive Power BI dashboards built to track Credit Card customers and weekly transaction performance. It was completed as part of my data analytics internship.

## Project Structure

```text
.
├── BI_dashboard/
│   ├── CreditCard.pbix                              # Power BI report with both dashboards
│   └── CreditCard_PDF.pdf                           # Exported Power BI report PDF
├── data/
│   ├── CreditCard.csv                               # 10,293 transaction rows
│   └── customer.csv                                 # 10,293 customer rows
├── reports/
│   └── Credit_Card_Weekly_Report_Final.pdf          # Summary report PDF
└── README.md
```

## Dashboards Included

1. **Credit Card Customer Report**
   Tracks key customer metrics with interactive filters for Age Group, Gender, and Income Group (Low, Med, High).

2. **Credit Card Transaction Report**
   Analyzes credit card spending patterns, transaction frequency, and weekly revenue performance with filters for Age Group, Spending Category (`Exp Type`), and Week (`Week_Num`).

## Data and DAX Approach

- **Data tables:**
  - `CreditCard.csv`: transaction and card usage details including card category, annual fees, activation status, acquisition cost, week start date, week number, quarter, year, credit limit, and spend details.
  - `customer.csv`: customer demographics including age, gender, dependents, education level, marital status, state, ZIP code, car/house ownership, and income details.
- **Key DAX calculations:**
  - `Age Group` and `Income Group` (Low, Med, High)
  - `Total Revenue`
  - `week num`
  - `cur_week_revenue` and `previous_week_revenue`
- **Interactivity:** Slicers and dynamic cross-filtering across both report pages so metrics update together by gender, age group, income group, week, and spending category.

## How to View the Dashboard

1. Install Power BI Desktop (Windows).
2. Download this repository or clone it locally.
3. Open `BI_dashboard/CreditCard.pbix` (or view `BI_dashboard/CreditCard_PDF.pdf` directly on GitHub).
4. If Power BI asks to update the CSV source path, point it to the `data/` folder inside this repository (`CreditCard.csv` and `customer.csv`) and click **Refresh**.

## Tools Used

Microsoft Power BI Desktop, DAX, Power Query, CSV.
