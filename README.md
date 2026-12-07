# Customer-Profit-Analysis-KPMG-Data-Analytics-Dataset
Excel data cleaning and Power BI dashboard analyzing customer profit for a bicycle retailer (KPMG practice dataset).
# Customer Profit Analysis: KPMG Data Analytics Dataset

Data cleaning in Excel, then an interactive Power BI dashboard, for **Sprocket Central Pty Ltd**, a fictional Australian bicycle and accessories company.

> Independent portfolio project using KPMG's publicly available, fictional Data Analytics practice dataset. I did not take part in the KPMG program; this is my own analysis. The data files are not included in this repository.

![Power BI dashboard](images/dashboard.png)

## Business problem

Sprocket Central wants to grow its customer base. The marketing team needs to know:

1. Where does the profit currently come from (age, wealth segment, industry, state, brand, season)?
2. Which of the **1,000 new prospective customers** should be targeted first?

## Data

| Table | Rows | Contents |
|---|---|---|
| Transactions | 20,000 | Orders: brand, product line, list price, standard cost, date, online/offline, status |
| CustomerDemographic | 4,000 | Gender, DOB, job title and industry, wealth segment, tenure |
| CustomerAddress | 3,999 | Address, state, postcode, property valuation |
| NewCustomerList | 1,000 | Prospective customers to be scored |

## Data quality issues found and fixed (Excel)

| Issue | Where | Fix |
|---|---|---|
| Inconsistent gender labels (`F`, `Femal`, `M`, `U`) | CustomerDemographic | Standardised to Female / Male / Unknown |
| State written two ways (`New South Wales` vs `NSW`, `Victoria` vs `VIC`) | CustomerAddress | Standardised to NSW / VIC / QLD |
| Missing brand, product line, class, size, cost (197 rows) | Transactions | Flagged; excluded from brand-level analysis |
| Missing online_order flag (360 rows) | Transactions | Flagged |
| Missing DOB and tenure (87 rows) | CustomerDemographic | Flagged; excluded from age analysis |
| Missing job industry (656 rows) and job title (506 rows) | CustomerDemographic | Labelled "Not specified" |
| Junk values in the `default` column | CustomerDemographic | Column dropped |
| Dates stored as serial numbers | Transactions | Converted to dates |
| No profit column | Transactions | Added `Profit = list_price - standard_cost` |
| No age fields | CustomerDemographic | Added `Age` and `Age Category` (10-year bands) |

## Method

1. **Excel:** cleaned and standardised all four tables, added calculated columns, built PivotTables for profit by age band, industry, wealth segment, state, brand and month .
2. **Power BI:** loaded the cleaned tables, related them on `customer_id`, built a two-page report (`KPMG_Summary.pbix`).
   - **Dashboard page:** KPI cards (profit, revenue, cost, customers) and profit by age category, brand, wealth segment, industry, state and month, with a brand slicer.
   - **Customer Selection page:** the new-customer list filtered by industry, wealth segment and state.

## Key findings

- **Total profit: about $11.15M** on about $22.16M revenue (20,000 transactions, 3,494 distinct customers).
- **Brand:** WeareA2B leads with about $2.75M, then Solex (about $2.41M) and Trek Bicycles (about $1.84M).
- **Seasonality:** October is the strongest month (about $1.00M), followed by August and July.
- **Wealth segment:** Mass Customers contribute the most total profit (about $5.6M), but average profit per transaction is nearly identical across segments (about $553 to $562).
- **Ages 41-50, Manufacturing and Financial Services, and NSW** lead on total profit.

## Recommendation

Prioritise new customers who are in the top age bands, work in Manufacturing or Financial Services, and live in NSW. Mass and Affluent customers drive volume, so the segment should not be used alone to rank prospects.

## Repository structure

```
kpmg-customer-analytics/
├── README.md
├── powerbi/        KPMG_Summary.pbix (optional)
└── images/         dashboard.png
```

## Tools

Excel (Power Query, PivotTables, formulas) · Power BI (data modelling, DAX measures, visuals, slicers)

## Author

**Abiodun Ogunleye**, Data Analyst · [LinkedIn](https://www.linkedin.com/in/abiodun-michael-ogunleye-7351a823b)
