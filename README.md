
<div align="center">

# 🛍️ Customer Shopping Behaviour Analysis

*End-to-end retail analytics exploring 3,900 customer purchase records to uncover spending patterns, product preferences, subscription behaviour and customer loyalty.*

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0A66C2?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

</div>

## 1. 📌 Project Overview

This project analyses customer shopping behaviour to understand purchasing patterns, customer preferences and revenue drivers within the retail industry.

Using **Python, PostgreSQL and Power BI**, the project transforms raw customer data into meaningful business insights through data cleaning, feature engineering, SQL analysis and interactive reporting.

The objective is to support informed decisions in customer engagement, product positioning, promotional strategies and loyalty programme development.

### Decision brief · Subscription adoption

**Test an offer with repeat shoppers before rolling it out.** The subscription gap is 5.15 percentage points across 3,900 customers. The groups differ in size, and the data cannot establish which came first, subscribing or purchasing more often.

| Previous purchases | Customers | Subscribers | Subscription rate |
| --- | ---: | ---: | ---: |
| More than five | 3,476 | 958 | 27.56% |
| Five or fewer | 424 | 95 | 22.41% |

[Reproduce the comparison with query 9](sql/customer_behavior_sql_queries.sql). It calculates the gap before rounding. For a follow-up experiment, randomly assign eligible non-subscribers within each group to receive the offer or continue as usual. Compare new subscriptions and margin after offer costs.

## 2. 🎯 Business Questions

- Which customer demographics and product categories generate the most revenue?
- Do subscribed customers spend more than non-subscribers?
- How does discount usage relate to customer spending?
- Which products receive the highest customer ratings?
- How does average spending vary across shipping methods?
- Which customer segments contribute the most revenue?
- Are repeat buyers more likely to subscribe?
- How can purchasing patterns support customer engagement and marketing strategies?

## 3. 📊 Key Findings & Insights

### Headline Metrics

| Total Customers | Total Revenue | Avg. Purchase | Avg. Rating | Subscription Rate | Discount Usage |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **3,900** | **$233.08K** | **$59.76** | **3.75/5** | **27%** | **43%** |

### Revenue & Product Performance

- **Clothing** is the highest-revenue category, generating **$104,264**, followed by Accessories at **$74,200**.
- Clothing and Accessories together contribute approximately **76.6% of total recorded revenue**.
- Male customers account for approximately **67.7% of revenue**, while female customers record a slightly higher average purchase amount.
- The Young Adult segment (18–31 years) generates the highest revenue among the defined age groups, contributing **$62,143**.
- **Gloves, Sandals and Boots** achieve the highest average product review ratings.

### Customer Behaviour & Loyalty

- **73% of customers are non-subscribers**, highlighting an opportunity to investigate subscription adoption.
- Subscribers spend an average of **$59.49**, compared with **$59.87** among non-subscribers.
- **3,116 customers (79.9%)** fall into the Loyal segment under the project's purchase-count-based classification.
- Customers with more than five previous purchases have a subscription rate of **27.56%**, compared with **22.41%** among other customers.

### Discounts & Shopping Preferences

- **1,677 customers** use discounts, with **839** spending above the overall average purchase amount.
- Hats record the highest discount usage rate at **50%**.
- Express shipping customers spend an average of **$60.48**, compared with **$58.46** for Standard shipping customers.

*Figures are derived from the supplied dataset and describe observed purchasing behaviour rather than proven causal relationships.*

## 4. 🖼️ Power BI Dashboard

<div align="center">

![Customer Shopping Behaviour Dashboard](Power%20BI%20Dashboard/dashboard_view.png)

</div>

The interactive Power BI dashboard provides a consolidated view of customer demographics, purchasing behaviour, subscription status and product performance.

**Dashboard Features:**

- Customer count, average purchase amount and average review rating.
- Revenue and customer distribution by product category.
- Revenue and customer distribution by age group.
- Subscription status analysis.
- Interactive filters for gender, category, subscription status and shipping type.

[Explore the Power BI Report (.pbix)](Power%20BI%20Dashboard/customer_behavior_dashboard.pbix)

## 5. 💡 Business Recommendations

| Business Area | Recommended Action |
|---|---|
| Subscription Growth | Investigate targeted membership benefits and personalised subscription campaigns. |
| Customer Loyalty | Develop differentiated engagement strategies for new, returning and frequent customers. |
| Product Strategy | Prioritise high-revenue categories and well-rated products in merchandising decisions. |
| Discount Optimisation | Evaluate promotional effectiveness before expanding discount campaigns. |
| Customer Experience | Monitor product satisfaction and assess customer shipping preferences. |
| Targeted Marketing | Investigate demographic and purchasing patterns while accounting for dataset bias. |

*These recommendations represent opportunities for further investigation, not claims of proven business impact.*

## 6. 🛠️ Tools & Technical Skills

| Technology | Application |
|---|---|
| **Python & Pandas** | Data cleaning, exploration and feature engineering |
| **PostgreSQL** | Relational database management and business analysis |
| **SQLAlchemy** | Python-to-database integration |
| **SQL** | Aggregations, subqueries, CTEs, conditional logic and window functions |
| **Power BI** | Interactive dashboards, KPI reporting and visual storytelling |
| **DAX** | Business measures and KPI calculations |
| **Jupyter Notebook** | Analytical workflow and documentation |
| **Git & GitHub** | Version control and project management |

## 7. ⚙️ Methodology & Workflow

```mermaid
flowchart LR
    A[Raw Dataset] --> B[Python & Pandas]
    B --> C[PostgreSQL]
    C --> D[SQL Analysis]
    D --> E[Power BI]
    E --> F[Business Insights]
```

1. **Data Inspection:** Examined dataset structure, data types, summary statistics and missing values.
2. **Data Cleaning:** Imputed 37 missing review ratings using category-level medians and standardised column names.
3. **Feature Engineering:** Created age groups and numerical purchase-frequency intervals, and removed a redundant promotional field.
4. **Database Integration:** Loaded the transformed dataset into PostgreSQL using SQLAlchemy.
5. **SQL Analysis:** Answered ten business questions using analytical SQL queries.
6. **Dashboard Development:** Created an interactive Power BI report to communicate customer purchasing patterns and business KPIs.
7. **Business Reporting:** Documented key findings, recommendations and analytical limitations.

## 8. 📂 Dataset Overview

| Attribute | Details |
|---|---|
| Dataset | Customer Shopping Behaviour |
| Total Records | 3,900 |
| Unique Customers | 3,900 |
| Original Features | 18 |
| Transformed Features | 19 |
| Product Categories | 4 |
| Distinct Products | 25 |
| Customer Age Range | 18–70 years |
| Purchase Amount Range | $20–$100 |
| Currency | USD |
| Missing Values | 37 review ratings |
| Data Granularity | One recorded purchase per customer |

The dataset includes customer demographics, product information, purchase amounts, review ratings, discount usage, subscription status, payment methods, shipping preferences and historical purchase counts.

## 9. 📁 Repository Structure

```text
Customer-Shopping-Behaviour-Analysis/
│
├── Business Problem/
│   └── Business Problem  Document.pdf
│
├── Data/
│   └── customer_shopping_behavior.csv
│
├── notebook/
│   └── Customer_Shopping_Behavior_Analysis.ipynb
│
├── sql/
│   └── customer_behavior_sql_queries.sql
│
├── Power BI Dashboard/
│   ├── customer_behavior_dashboard.pbix
│   └── dashboard_view.png
│
├── Report/
│   └── Customer Shopping Behavior Analysis.pdf
│
├── Presentation/
│   └── Customer-Shopping-Behavior-Analysis.pptx
│
├── README.md
└── LICENSE
```

## 10. 🚀 How to Run the Project

### Step 1 — Clone the Repository

```bash
git clone https://github.com/giridharreddygoddilla/Customer-Shopping-Behaviour-Analysis.git

cd Customer-Shopping-Behaviour-Analysis
```

### Step 2 — Install Dependencies

```bash
python -m pip install pandas sqlalchemy psycopg2-binary jupyterlab
```

### Step 3 — Execute the Python Notebook

```bash
python -m jupyterlab
```

- Open `notebook/Customer_Shopping_Behavior_Analysis.ipynb`.
- Update the dataset path to reference the CSV inside the `Data/` directory.
- Execute the data cleaning and feature engineering cells.

### Step 4 — Run the PostgreSQL Analysis

- Create a PostgreSQL database named `customer_behavior`.
- Configure the notebook with your own secure database connection credentials.
- Execute the PostgreSQL ingestion cell to create the `customer` table.
- Run the analytical queries in `sql/customer_behavior_sql_queries.sql`.

The MySQL and SQL Server connection examples are optional alternatives.

### Step 5 — Explore the Power BI Dashboard

- Open `Power BI Dashboard/customer_behavior_dashboard.pbix` using Power BI Desktop.
- Update the database connection details if required.
- Refresh the report and explore the interactive filters and visualisations.

## 11. 📑 Project Deliverables

| Deliverable | File |
|---|---|
| Business Problem | [Problem Statement](Business%20Problem/Business%20Problem%20%20Document.pdf) |
| Source Data | [Customer Shopping Dataset](Data/customer_shopping_behavior.csv) |
| Python Analysis | [Jupyter Notebook](notebook/Customer_Shopping_Behavior_Analysis.ipynb) |
| SQL Analysis | [Business Intelligence Queries](sql/customer_behavior_sql_queries.sql) |
| Power BI | [Interactive Dashboard](Power%20BI%20Dashboard/customer_behavior_dashboard.pbix) |
| Business Report | [Detailed Analysis Report](Report/Customer%20Shopping%20Behavior%20Analysis.pdf) |
| Presentation | [Project Presentation](Presentation/Customer-Shopping-Behavior-Analysis.pptx) |

## 12. ⚠️ Limitations & Assumptions

- The dataset does not include transaction dates, product costs or complete customer transaction histories.
- Recorded purchase revenue does not represent gross or net profit.
- Customer loyalty segments are based on previous purchase counts rather than measured retention.
- Missing review ratings are estimated using category-level medians.
- All recorded subscribers received discounts, and no female customers are recorded as subscribers or discount users, indicating potential dataset bias.
- Observed relationships do not establish the causal impact of discounts, subscriptions or marketing activities.

## 13. 📜 License

The project code is available under the [MIT License](LICENSE). Dataset ownership and redistribution permissions remain separate.

---

<div align="center">

### Turning Customer Data into Actionable Business Intelligence

**Developed by Giridhar Reddy Goddilla**

[GitHub Profile](https://github.com/giridharreddygoddilla)

</div>
