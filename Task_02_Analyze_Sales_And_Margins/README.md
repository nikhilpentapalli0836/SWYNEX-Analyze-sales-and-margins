# Retail Sales and Margin Analysis

### SWYNEX Technologies | Data Analyst Internship | Task 02

![Excel](https://img.shields.io/badge/Microsoft-Excel-217346)
![Power Query](https://img.shields.io/badge/Power_Query-Data_Transformation-blue)
![Data Analytics](https://img.shields.io/badge/Domain-Data_Analytics-orange)
![Status](https://img.shields.io/badge/Status-Analysis_Completed-brightgreen)

## 1. Project Overview

This project was developed as part of Task 02 of my Data Analyst Internship at SWYNEX Technologies.

The primary objective is to transform cleaned retail transaction data into meaningful business insights by analyzing sales performance, profitability, regional trends, product categories and return rates using Microsoft Excel and Power Query.

The project demonstrates an end-to-end data analytics workflow, including data transformation, KPI calculation, data aggregation, visualization, validation testing and business reporting.

## 2. Project Objectives

- Analyze retail sales and profitability.
- Calculate key financial and operational KPIs.
- Identify monthly sales and return trends.
- Compare regional and product category performance.
- Develop a refreshable Power Query workflow.
- Handle empty datasets and zero-denominator scenarios.
- Present actionable, data-driven business recommendations.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data analysis and reporting |
| Power Query | ETL and data transformation |
| Power Query M Language | Custom calculations and conditional logic |
| Excel Charts | Data visualization |
| CSV | Input data and validation files |
| GitHub | Project documentation and portfolio presentation |

## 4. Dataset Overview

The project uses the cleaned retail transaction dataset generated during Task 01.

| Dataset attribute | Value |
|---|---:|
| Original raw records | 525 |
| Exact duplicates removed | 25 |
| Quarantined records | 17 |
| Valid transactions analyzed | 483 |
| Analysis period | January–May 2026 |
| Regions | 4 |
| Product categories | 4 |
| Detailed analysis records | 79 |

### Dataset Fields

| Column | Description |
|---|---|
| order_id | Unique transaction identifier |
| date | Transaction date |
| region | Sales region |
| category | Product category |
| quantity | Number of units |
| unit_price | Selling price per unit |
| unit_cost | Cost per unit |
| returned | Return indicator: 0 or 1 |
| sales_amount | Calculated sales amount |

## 5. Project Workflow

```mermaid
flowchart TD
    A[Cleaned Retail Dataset] --> B[Power Query Import]
    B --> C[Data Transformation]
    C --> D[Financial KPI Calculations]
    D --> E[Monthly Analysis]
    D --> F[Regional Analysis]
    D --> G[Category Analysis]
    D --> H[Detailed Analysis]
    E --> I[Business Reporting]
    F --> I
    G --> I
    H --> I
    I --> J[Excel Charts and Summary]
    J --> K[Validation Testing]
    K --> L[Final Deliverables]
```

## 6. KPI Calculations

The following business metrics were calculated using Power Query.

| KPI | Calculation |
|---|---|
| Net Sales | Quantity × Unit Price, excluding returns |
| Total Cost | Quantity × Unit Cost, excluding returns |
| Gross Profit | Net Sales − Total Cost |
| Gross Profit Margin | Gross Profit ÷ Net Sales × 100 |
| Total Transactions | Count of transaction records |
| Total Returns | Sum of return flags |
| Return Rate | Total Returns ÷ Total Transactions × 100 |

### Zero-Denominator Handling

Profit margin and return rate are returned as null when their respective denominators are zero. These values appear as blank cells in Excel, representing undefined ratios rather than zero percentages.

## 7. Power Query Architecture

| Query | Purpose | Output records |
|---|---|---:|
| Cleaned_Data | Cleaned source dataset | 483 |
| Sales_Analysis | Transaction-level KPI calculations | 483 |
| Monthly_Analysis | Monthly performance | 5 |
| Category_Analysis | Category-wise performance | 4 |
| Regional_Analysis | Region-wise performance | 4 |
| Detailed_Analysis | Month, region and category aggregation | 79 |
| Submission_Analysis | Required seven-column output | 79 |
| Overall_Summary | Consolidated business KPIs | 8 |

## 8. Overall Business Performance

| Key Performance Indicator | Result |
|---|---:|
| Total Transactions | 483 |
| Returned Transactions | 39 |
| Non-Returned Transactions | 444 |
| Total Net Sales | 699,180.00 |
| Total Cost | 454,517.12 |
| Total Gross Profit | 244,662.88 |
| Gross Profit Margin | 34.99% |
| Return Rate | 8.07% |

## 9. Monthly Sales Analysis

| Month | Net Sales | Gross Profit | Profit Margin | Return Rate |
|---|---:|---:|---:|---:|
| January | 122,380 | 43,818.59 | 35.81% | 8.33% |
| February | 138,590 | 51,457.25 | 37.13% | 11.70% |
| March | 150,400 | 49,831.21 | 33.13% | 6.52% |
| April | 140,890 | 47,995.62 | 34.07% | 10.00% |
| May | 146,920 | 51,560.21 | 35.09% | 3.96% |

### Key Findings

- March recorded the highest net sales of 150,400.
- February achieved the highest monthly profit margin of 37.13%.
- May generated the highest monthly gross profit of 51,560.21.
- May recorded the lowest monthly return rate of 3.96%.

## 10. Regional Performance Analysis

| Region | Net Sales | Gross Profit | Profit Margin | Return Rate |
|---|---:|---:|---:|---:|
| West | 195,320 | 67,471.98 | 34.54% | 6.54% |
| East | 183,530 | 65,032.88 | 35.43% | 7.30% |
| North | 177,930 | 64,348.53 | 36.17% | 8.73% |
| South | 142,400 | 47,809.49 | 33.57% | 9.73% |

### Key Findings

- West generated the highest net sales and gross profit.
- North achieved the highest regional profit margin.
- South recorded the lowest net sales and highest regional return rate.

## 11. Category Performance Analysis

| Category | Net Sales | Gross Profit | Profit Margin | Return Rate |
|---|---:|---:|---:|---:|
| Home | 190,450 | 68,606.18 | 36.02% | 6.40% |
| Electronics | 180,580 | 64,139.99 | 35.52% | 10.08% |
| Office | 172,420 | 58,465.05 | 33.91% | 6.03% |
| Accessories | 155,730 | 53,451.66 | 34.32% | 9.73% |

### Key Findings

- Home was the highest revenue-generating and most profitable category.
- Electronics recorded the highest category return rate.
- Office achieved the lowest category return rate.
- Accessories generated the lowest net sales.

## 12. Data Visualization

Four business performance charts were developed in Microsoft Excel:

- Monthly Net Sales Trend
- Category-wise Gross Profit
- Regional Sales Performance
- Monthly Return Rate

![Retail Sales Analysis Charts](Screenshots/09_Analysis_Charts.webp)

## 13. Validation and Testing

Three validation scenarios were executed to evaluate the accuracy and reliability of the Power Query workflow.

| Test ID | Test scenario | Observed result | Status |
|---|---|---|---|
| TC-01 | Normal Input | 483 transactions and expected financial KPIs | PASS |
| TC-02 | Empty Input | Zero totals and undefined percentage values | PASS |
| TC-03 | Zero-Denominator Constraint | Two returned transactions, zero sales, undefined margin and 100% return rate | PASS |

### Normal Input Test

The original cleaned dataset was processed successfully, and all expected financial and operational metrics were obtained.

![Normal Input](Screenshots/10_Validation_Normal_Input.webp)

### Empty Input Test

The workflow successfully processed a header-only dataset. All transaction counts and financial totals returned zero, while undefined ratios remained blank.

![Empty Input](Screenshots/11_Validation_Empty_Input.webp)

### Constraint Violation Test

A synthetic dataset containing two returned transactions was processed successfully. Net sales, cost and gross profit returned zero. Profit margin remained undefined, and return rate was calculated as 100%.

This test validates zero-denominator handling rather than invalid-record rejection.

![Constraint Violation](Screenshots/12_Validation_Constraint_Violation.webp)

## 14. Business Recommendations

- Investigate the factors contributing to strong sales performance in the West region.
- Review sales strategies and return patterns in the South region.
- Investigate the higher return rate in the Electronics category.
- Evaluate opportunities to improve Accessories category sales.
- Monitor monthly profitability and return rates through regular KPI reporting.
- Examine the factors associated with the strong profit margin recorded in February.

## 15. Repository Structure

```text
SWYNEX-Analyze-Sales-and-Margins/
│
├── Input/
│   └── cleaned-data.csv
│
├── Output/
│   ├── Retail_Sales_and_Margin_Analysis.xlsx
│   └── Business_Findings_Task02.docx
│
├── Validation/
│   ├── validation-template.csv
│   ├── test-empty.csv
│   └── test-constraint.csv
│
├── Screenshots/
│   ├── 01_Sales_Analysis_Calculations.webp
│   ├── 02_Monthly_Analysis.webp
│   ├── 03_Category_Analysis.webp
│   ├── 04_Regional_Analysis.webp
│   ├── 05_Detailed_Analysis.webp
│   ├── 06_Submission_Analysis.webp
│   ├── 07_Overall_Summary.webp
│   ├── 08_Official_Analysis_Template.webp
│   ├── 09_Analysis_Charts.webp
│   ├── 10_Validation_Normal_Input.webp
│   ├── 11_Validation_Empty_Input.webp
│   └── 12_Validation_Constraint_Violation.webp
│
└── README.md
```

## 16. How to Run the Project

1. Clone or download this repository.
2. Open `Retail_Sales_and_Margin_Analysis.xlsx` using Microsoft Excel.
3. Navigate to Data → Queries & Connections.
4. Open the Cleaned_Data query.
5. Update the source path to the downloaded cleaned CSV file.
6. Select Close & Load.
7. Click Data → Refresh All.
8. Explore the analysis worksheets, KPI summary and charts.

Microsoft Excel with Power Query support is required to refresh the analysis.

## 17. Project Deliverables

- Retail Sales and Margin Analysis workbook
- Completed analysis template
- Monthly, regional and category summaries
- Detailed profitability analysis
- Overall business KPI summary
- Excel charts
- Validation test evidence
- Business findings and recommendations
- GitHub project documentation

## 18. Skills Demonstrated

- Data Analytics
- ETL and Data Transformation
- Microsoft Excel
- Power Query and M Language
- Data Aggregation
- Financial KPI Analysis
- Sales and Profitability Analysis
- Data Validation and Quality Assurance
- Business Intelligence Reporting
- Data Visualization
- Analytical Thinking
- Technical Documentation

## 19. Limitations

The analysis covers the supplied five-month retail dataset. Returned transactions are excluded from net sales and cost calculations. Undefined ratios are represented as blank values.

The findings describe patterns within the dataset and do not establish the underlying causes of sales performance or product returns.

## 20. Conclusion

This project demonstrates how cleaned retail transaction data can be transformed into meaningful business insights using Microsoft Excel and Power Query.

Through structured data transformation, financial KPI calculations, grouped analysis, visualization and validation testing, the project delivers a reproducible approach to evaluating retail sales performance and profitability.

## 21. Acknowledgement

This project was completed as part of the Data Analyst Internship program at SWYNEX Technologies.

**Task:** 02 – Analyze Sales and Margins

**Domain:** Data Analytics

**Tools:** Microsoft Excel and Power Query

**Project Status:** Analysis and Validation Completed

---

#DataAnalytics #Excel #PowerQuery #BusinessIntelligence #DataVisualization #SalesAnalysis #SWYNEX #Internship