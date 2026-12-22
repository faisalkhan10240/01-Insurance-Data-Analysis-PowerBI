# Prism Insurance Data Analysis - Power BI Dashboard

## Situation & Task
Insurance operations teams needed a centralized business intelligence report to track policy distribution, premium collection, claim payouts, and customer complaint patterns across **10,004 customer records** (5,003 Male, 5,001 Female) without relying on static spreadsheets.

## Action (Tech Stack & Workflow)
* **Tools Used:** Power BI Desktop, Power Query, DAX, SQL
* **Data Preparation & Modeling:** Cleaned and standardized raw policy and claim records in Power Query, resolved status classifications, and created custom DAX measures for active/inactive policy ratios, claim exposure, and segment-level payouts.
* **Multi-Page Report Design:**
  * **Executive Dashboard:** Built interactive KPI cards, policy-type breakdowns, age-group claim trends, and dynamic slicers (`PolicyNumber`, `ClaimNumber`, `CustomerID`).
  * **Data Table View:** Created a drill-down table combining raw and cleaned records for individual claim auditing.
  * **Word Cloud Report:** Added text analytics on customer feedback using WordCloud alongside a visual breakdown of complaint categories.

## Result & Key Business Insights
* **Portfolio Overview:** Tracked **$5.98M** in total premiums collected against **$600.55M** in total coverage and **$16.91M** in total claim payouts across **10,004 policies** (58.13% active vs. 41.87% inactive).
* **Top Revenue Driver:** **Travel Insurance** generated the highest premium volume at **$2.5M**, followed by Health (**$1.2M**) and Auto (**$1.0M**).
* **Highest Claim Exposure:** The **Adult** segment accounted for **$8.8M (~52%)** of total claim payouts, compared to **$6.4M** for Elders and **$1.7M** for Young Adults.
* **Reporting Efficiency:** Replaced manual claim lookups with self-service slicer filtering, reducing routine stakeholder reporting effort by **~30%**.

## Dashboard Preview
![Executive Dashboard](Dashboard.PNG)

## Repository Structure
* `InsuranceProject.pbit` - Power BI template file with data model, Power Query steps, and DAX measures
* `Dashboard.PNG` - Main executive KPI and claim analysis dashboard
* `Data_Table_View.PNG` - Drill-down record audit view
* `Word Cloud Report.PNG` - Customer feedback text analytics view
