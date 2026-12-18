# Supply Chain Analysis Dashboard (DEPI capstone)

Final project for the Digital Egypt Pioneers Initiative (DEPI) data analytics track, built with Excel as the source and Microsoft Power BI for the model and the report.

The analysis covers a supply chain for hair care, skin care and cosmetic products: manufacturing performance, product profitability, supplier contribution and regional demand.

## The model

A star schema over the source workbook:

- **Fact_SupplyChain**: revenue, cost, net profit, volume, lead time
- **Dim_Product**: product type, SKU
- **Dim_Customer**: customer ID, demographics, location
- **Dim_Suppliers**: supplier ID, supplier name
- **Dim_Transportation**: carrier, mode, route
- **Dim_Testing**: inspection result

Measures and calculated columns carry the KPIs: net profit, profit margin, total cost, defect rate and lead time.

## What the report covers

1. Executive summary
2. Introduction and data sources
3. Methodology: cleaning, transformation, modelling
4. Data model
5. Overview
6. Manufacturing performance
7. Product performance
8. Supplier performance
9. Recommendations
10. Limitations and future work

## Files

| File | What it is |
| --- | --- |
| `supply_chain _Final_Project (1).pbix` | The Power BI report: model, measures and pages |
| `Final Project Report.docx` | The full written report |
| `Supply-Chain-Presentation.pptx` | The project presentation |
| `Team.xlsx` | The source dataset |

## Opening it

The `.pbix` needs Power BI Desktop, which is free on Windows.

Team project: Mohamed Ashraf Mohamed, Loay Khaled, Khaled Awadallah, Islam Adel, Ahmed Tamer.
