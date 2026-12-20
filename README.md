# Credit Card Weekly Report (Power BI)

This repository contains two interactive Power BI dashboards built to track Credit Card customers and weekly transaction performance. It was completed as part of my data analytics internship.

## Project Structure

```
.
├── data/
│   ├── CreditCard.csv                               # 10,293 transaction rows
│   └── customer.csv                                 # 10,293 customer rows
├── dashboard/
│   └── CreditCard.pbix                              # Power BI report with both dashboards
├── reports/
│   └── Credit_Card_Weekly_Report.pptx               # 5-slide summary presentation
├── docs/
│   └── Credit_Card_Weekly_Report_Overview.pdf       # Project brief and requirements
└── README.md
```

## Dashboards Included

1. Credit Card Customer Report
   Tracks key customer metrics with interactive filters for Gender (Male/Female), Age Group, and Income Group (Low, Med, High).

2. Credit Card Transaction Report
   Analyzes credit card spending patterns, transaction frequency, and weekly revenue performance with filters for Gender, Week, and Spending Category.

## Data and DAX Approach

- Data tables:
  - `CreditCard.csv`: transaction and card usage details including card category, annual fees, activation status, acquisition cost, week start date, week number, quarter, year, credit limit, and spend details.
  - `customer.csv`: customer demographics including age, gender, dependents, education level, marital status, state, zipcode, car/house ownership, and income details.
- Key DAX calculations required for the report:
  - `Age Group` and `Income Group` (Low, Med, High)
  - `Total Revenue`
  - `week num`
  - `cur_week_revenue` and `previous_week_revenue`
- Interactivity: Slicers, drill-through views, and dynamic filters across both report pages so metrics update together by gender, age group, income group, week, and spending category.

## How to View the Dashboard

1. Install Power BI Desktop (Windows).
2. Download this repository or clone it locally.
3. Open `dashboard/CreditCard.pbix`.
4. If Power BI asks to update the CSV source path, point it to the `data/` folder inside this repository (`CreditCard.csv` and `customer.csv`) and click Refresh.

## Tools Used

Microsoft Power BI Desktop, DAX, Power Query, CSV.
