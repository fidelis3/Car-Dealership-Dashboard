# Car Dealership Sales & Service Dashboard (Looker Studio)

A two-page interactive dashboard built in **Google Looker Studio** for a regional manager of a car dealership chain. It gives a quick view of sales performance and service quality (recalls and customer sentiment).

This project is the final assignment of a data visualization course.

## Project Overview

**Scenario:** As a regional manager for a chain of car dealerships, I need a dashboard to understand how my sales and service departments are performing.

**Tool used:** Google Looker Studio (free version), with Google Sheets as the data connector.

**Deliverable:** `Car_sales.pdf`, the exported report (2 pages).

## Dataset

The data comes from the **IBM Accelerator Catalog**. A modified subset was provided with the course lab and loaded into Google Sheets. Four sources were used:

| Source | Used for |
|---|---|
| `sales_by_model` | Profit, quantity sold, dealer ID, model and month |
| `AU_Daily_Sales` | Daily sales data |
| `Car_Recalls` | Recalls by model and affected system |
| `AU_Sentiment` | Customer sentiment (positive, neutral, negative) |

Terms of use: https://developer.ibm.com/terms/ibm-developer-terms-of-use/

## Dashboard Structure

### Page 1: Sales

| Panel | Visual | What it shows |
|---|---|---|
| 1 | Scorecard | Total profit, in millions of USD (1 decimal place) |
| 2 | Scorecard | Total quantity sold |
| 3 | Bar chart | Quantity sold by model |
| 4 | Scorecard | Average quantity sold |
| 5 | Column chart | Profit by Dealer ID, sorted ascending |

### Page 2: Service

| Panel | Visual | What it shows |
|---|---|---|
| 1 | Column chart | Number of recalls per car model |
| 2 | Treemap | Customer sentiment: positive vs neutral vs negative |
| 3 | Combo chart | Quantity sold per month compared with profit |
| 4 | Pivot table with heatmap | Recalls by model and affected system, to spot outliers |

Every chart has a suitable title and axis labels (where axes apply).

## Key Observations

- Total quantity sold is about **58,118 units** and the average quantity sold is about **19.37**.
- Profit across dealers rises steadily from the lowest dealer (ID 1222) to the highest (ID 1288).
- **Beaufort** has the most recalls overall.
- In the heatmap, **Champlain** stands out with a very high number of **Suspension** recalls, which is the clearest outlier.
- Positive sentiment is the largest share of customer reviews.

## Skills Demonstrated

- Connecting Google Sheets data sources to Looker Studio
- Building scorecards, bar and column charts, treemaps, combo charts and heatmap pivot tables
- Formatting metrics (currency, compact numbers, decimal precision)
- Sorting and aggregation (sum and average)
- Designing a clear, readable multi-page dashboard
- Exporting a report as a PDF

## Repository Contents

```
.
├── Car_sales.pdf   # Exported dashboard (Sales and Service pages)
└── README.md
```
PUBLIC LINK TO DATA STUDIO PAGE:https://datastudio.google.com/s/pLAe-Vb8FDI
## How to Recreate

1. Upload the dataset files to Google Drive and open them as Google Sheets.
2. Create a blank report in [Looker Studio](https://lookerstudio.google.com).
3. Add each sheet through the **Google Sheets** connector (keep "Use first row as headers" ticked).
4. Build the Sales and Service pages as described above.
5. Export with **Share → Download report → All pages**.

## Author

Your Name · [GitHub](https://github.com/fidelis3)


