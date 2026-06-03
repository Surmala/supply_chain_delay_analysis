# supply_chain_delay & Performance Analysis
A end- to - end data analytics project analyzing supply chain operational performance -covering delivery delay,SLA breaches ,revenue at risk and category -level-on-time rates -using Dataco Supply chain Dataset

Dataset link:
## Project Structure
``` supply chain analysis /
- supplychain.ipynb  -(EDA and data cleaning)
- reports (EDA visualization output)
- sql (create tables)
```
## Tech Stack 
|Tool| Purpose|
|----|--------|
|Python (Pandas,Numpy) |(Data Wrangling & Feature Engineering)|
|Matplotlib |Exploratory visualizations|
|SQL(planned) |Structured quering on celaned data|
|Power BI(planned)|Dashboard & stakeholder reporting|

## what's been done (phase 1 and phase 2)
###  Phase 1: Data Ingestion & Profiling
- Loaded the raw Dataco daatset (`latin-1` encoding)
- Profiled shaped,dtypes ,null counts,and value distributions
- Identified numerical and categorical column types
- Inspected key fields :`Delivery Status` and `Shipping Mode`


###  Phase 2: Cleaning & Feature Engineering
 - **Column Standardization** -renamed all names for consistency
 - **Data parsing** -converted `order_date` and `ship_date` to datetime.coercing invalid entries
 - **SLA mapping** -defined industry-standard shipping lead times by mode(Same day: 0d, First class :2d, Second class: 3d,Standard class: 5d)
 - **Delay engineering**- calculated `processing_time` ,`delay_days`,`is_late` and `is_sla_breach` (>1day late)
 - **Data Cleaning**- dropped rows with null `order_date` , dropped columns with >60% nulls ,removed duplicates
 - **Revenue at risk** - qunatified total sales tied to late orders as a business impact metric

### EDA Visualizationsn
|Chart| Insight |
|-----|---------|
|Delivery status Distribution|Breakdown of on-time vs late vs advamce deliveries|
|Avg delay by Shipping Mode| Which shipping modes underperform SLA|
|On-time Rate by category |Product categories with worst delivery performance|
|Monthly Order Volume Trend| Seasonality and volume patterns over time |

---
## Key Metricss Computed
- **Late Order rate** -%of orders where `actual_days > scheduled_days`
- **SLA Breach rate** -% of orders more than 1 day late
- **Revenue at Risk**- total sales from late orders as % of total revenue
- **Avg Delay Days** -by shipping mode and product category
---

 ## planned Nest steps
 ### Phase 3-SQL layer
 - load `Supply_chain_cleaned.csv` into a relational database (Mysql)
 - Run `sql_create_tables` to create schema
 - Write analytical queries :late order rates by region ,category,shipping mode ,revenue at risk breakswon, monthly SLA breach trends.


