
# Executive Business Performance Dashboard

## Project Overview

An end-to-end business intelligence and business
analysis project designed to improve organisational
performance visibility through interactive dashboards,
structured requirements analysis and KPI-based reporting.

The project explores the business requirements of a
men's casual wear manufacturing organisation operating
through a distributor, wholesaler and retailer network.

The proposed solution provides centralised visibility
into sales performance, inventory levels, revenue
trends and target achievement using Microsoft Power BI.

The dashboard is implemented using sample data
for demonstration and analytical purposes.

---

## Business Problem

Traditional manufacturing and distribution businesses
often face challenges related to fragmented data,
manual reporting and limited performance visibility.

The key business challenges addressed in the
requirements analysis include:

- Limited visibility into sales and revenue
- Fragmented inventory tracking
- Lack of centralised performance reporting
- Difficulty monitoring distributor performance
- Limited KPI-based decision-making
- Operational inefficiencies
- Inadequate tracking of business targets

---

## Project Objectives

- Develop a centralised executive reporting dashboard.
- Enable data-driven business decision-making.
- Monitor revenue and sales performance.
- Provide visibility into inventory value.
- Track target achievement.
- Analyse regional and distributor performance.
- Translate business requirements into analytical solutions.
- Support scalable business intelligence reporting.

---

## Project Deliverables

| Deliverable | Description |
|---|---|
| Business Requirements Document | Detailed business requirements and project scope |
| Requirement Analysis Presentation | Business challenges, objectives and proposed solution |
| Power BI Dashboard | Interactive executive and sales performance reports |
| Sample Excel Dataset | Sales, inventory and target data |

---

## Business Requirements Analysis

The Business Requirements Document covers:

- Business background and context
- Business problem statement
- Business objectives
- Stakeholder identification
- Scope definition
- Functional requirements
- Non-functional requirements
- Assumptions and constraints
- Risks and mitigation strategies
- Success metrics and acceptance criteria
- Implementation planning

The requirements describe a proposed broader
business analytics system. The implemented
dashboard represents an initial reporting prototype.

---

## Stakeholder Analysis

| Stakeholder | Reporting Requirements |
|---|---|
| Business Owner / Managing Director | Executive performance and business growth |
| Sales Head | Revenue, targets and distributor performance |
| Operations Manager | Inventory and operational visibility |
| Sales Team | Regional sales and achievement tracking |
| Finance Team | Revenue and financial reporting |
| Production Planning Team | Inventory visibility and planning support |

---

## Dataset

The project uses a sample Excel dataset
containing three analytical tables.

### Sales Fact Table

Contains sales transaction information.

| Column | Description |
|---|---|
| Order_ID | Unique order identifier |
| Order_Date | Date of the sales transaction |
| Region | Geographical sales region |
| Distributor | Distributor identifier |
| Product_Category | Product classification |
| Quantity_Sold | Number of units sold |
| Unit_Price | Selling price per unit |
| Sales_Amount | Transaction revenue |

### Inventory Table

Contains product-level inventory information.

| Column | Description |
|---|---|
| Product_Category | Product classification |
| Stock_In_Hand | Available inventory quantity |
| Stock_Value | Monetary value of inventory |
| Stock_Age_Days | Inventory age in days |

### Targets Table

Contains regional business performance targets.

| Column | Description |
|---|---|
| Month | Target reporting period |
| Region | Geographical sales region |
| Target_Amount | Expected sales revenue |

### Sample Dataset Summary

| Table | Records |
|---|---:|
| Sales_Fact | 12 |
| Inventory | 3 |
| Targets | 12 |

The dataset is intended to demonstrate business
intelligence functionality rather than represent
actual organisational performance.

---

## Dashboard Architecture

```text
Business Requirements
          |
          v
Stakeholder and KPI Analysis
          |
          v
Sample Excel Data
          |
          v
Power BI Data Model
          |
          v
Calculated Measures and KPIs
          |
          v
Interactive Visualisations
          |
          v
Executive Summary and Sales Reporting
          |
          v
Business Performance Insights
```

---

## Dashboard Pages

### 1. Executive Summary

Provides an overview of key business
performance indicators.

Implemented dashboard components include:

- Total revenue
- Total quantity sold
- Inventory value
- Target achievement percentage
- Revenue trends by month
- Revenue by product category
- Revenue by distributor

Interactive filters include:

- Order date
- Region
- Product category
- Distributor

### 2. Sales Performance

Provides a focused view of sales performance
across regions and distribution channels.

Implemented components include:

- Target achievement percentage
- Distributor-wise revenue table
- Regional revenue distribution
- Monthly performance filtering
- Regional filtering
- Product category filtering

---

## Key Performance Indicators

| KPI | Business Purpose |
|---|---|
| Total Revenue | Measures overall sales revenue |
| Total Quantity | Tracks total units sold |
| Inventory Value | Measures the monetary value of stock |
| Achievement Percentage | Compares actual revenue against sales targets |
| Regional Revenue | Evaluates geographical sales performance |
| Distributor Revenue | Evaluates distributor-level performance |

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Interactive dashboard development |
| DAX | Analytical measures and KPI calculations |
| Microsoft Excel | Sample data preparation and storage |
| Data Modelling | Organisation of analytical tables |
| Microsoft Word | Business requirements documentation |
| Microsoft PowerPoint | Requirement analysis presentation |
| Data Visualisation | Executive and operational reporting |

---

## Analytical Methodology

### 1. Business Requirement Identification

Identify business challenges, stakeholder
expectations and reporting requirements.

### 2. KPI Definition

Define measurable business indicators related
to sales, revenue, inventory and targets.

### 3. Data Preparation

Organise sample sales, inventory and target
information into structured Excel tables.

### 4. Dashboard Development

Develop interactive Power BI reports using
calculated measures, charts, tables and filters.

### 5. Business Performance Analysis

Analyse revenue trends, distributor performance,
inventory value and target achievement.

---

## Project Structure

```text
Executive Business Performance Dashboard/
|
|-- Business_Requirements_Document_BRD_Rana.docx
|
|-- Business Performance Visibility &
|   Growth Enablement - Requirement Analysis.pptx
|
|-- Executive Business Performance Dashboard
|   (Sample Data).pbix
|
|-- Sample_Dashboard_Data.xlsx
|
|-- README.md
```

The dashboard, sample dataset and supporting
documentation are available in the downloadable
project archive.

---

## Installation and Usage

1. Install Microsoft Power BI Desktop.

2. Download and extract the project archive.

3. Open the Power BI dashboard file.

4. Inspect the sample Excel dataset.

5. Update the Excel data source connection
   if required.

6. Refresh the dataset.

7. Explore the Executive Summary and Sales
   Performance report pages.

8. Use the available filters to investigate
   business performance.

---

## Business Applications

This project demonstrates how business
intelligence can support:

- Executive decision-making
- Sales performance monitoring
- Revenue trend analysis
- Distributor performance evaluation
- Inventory visibility
- Business target tracking
- Manufacturing analytics
- Distribution network analysis
- Management reporting

---

## Key Learning Outcomes

- Business requirements gathering
- Stakeholder analysis
- Functional requirement documentation
- Non-functional requirement documentation
- Business process analysis
- KPI identification and definition
- Data modelling
- DAX-based analytical calculations
- Interactive dashboard development
- Executive reporting
- Data-driven decision-making

---

## Limitations

- The dashboard uses a small sample dataset.
- Production-level data integration is not implemented.
- Automated data refresh has not been established.
- Advanced predictive analytics is outside the
  scope of the current implementation.
- Operational and financial KPIs proposed in the
  requirements document are not all implemented.
- Production-level security, role-based access
  and system performance require further validation.

The project is an initial business intelligence
prototype and should not be interpreted as a
production-deployed enterprise solution.

---

## Future Enhancements

- Implement a scalable data warehouse.
- Develop a dimensional data model with
  dedicated date, product and region dimensions.
- Automate data ingestion and transformation.
- Integrate SQL databases and cloud data services.
- Implement automated dashboard refresh.
- Introduce role-level security.
- Develop inventory aging and turnover reports.
- Implement gross margin and profitability analysis.
- Add order fulfillment and delivery performance KPIs.
- Integrate machine learning for sales forecasting.
- Implement demand prediction and anomaly detection.

---

## Author

Rana Nandy

Bachelor of Technology in Computer Science and Engineering

SRM Institute of Science and Technology (SRMIST)

Technical Interests:

Artificial Intelligence, Machine Learning,
Data Engineering, Business Intelligence
and Business Analytics.
