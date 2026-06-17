# Customer Shopping Behavior Analysis

## Overview

This project is an end-to-end Data Analytics case study focused on understanding customer shopping behavior and purchasing patterns. Using Python, MySQL, and Power BI, the project transforms raw transactional data into actionable business insights through data cleaning, exploratory analysis, SQL querying, and interactive dashboard visualization.

The objective is to identify trends in customer spending, product preferences, subscription behavior, discount usage, and customer loyalty to support data-driven business decisions.

---

## Dataset

**Dataset Size**

* Rows: 3,900
* Columns: 18

**Key Features**

* Customer Demographics (Age, Gender, Location)
* Subscription Status
* Product Category and Item Purchased
* Purchase Amount
* Review Rating
* Discount Applied
* Previous Purchases
* Shipping Type
* Frequency of Purchases
* Season and Color Preferences

---

## Tools & Technologies

| Tool                                        | Purpose                                 |
| ------------------------------------------- | --------------------------------------- |
| Python (Pandas, NumPy, Matplotlib, Seaborn) | Data Cleaning & EDA                     |
| MySQL                                       | Business Analysis & SQL Queries         |
| Power BI                                    | Dashboard Development                   |
| Gamma                                       | Presentation Creation                   |
| Jupyter Notebook                            | Data Analysis Workflow                  |
| GitHub                                      | Project Documentation & Version Control |

---

## Project Workflow

### 1. Data Loading & Exploration

* Imported dataset using Pandas
* Performed initial inspection using:

  * `df.info()`
  * `df.describe()`
  * Missing value analysis

### 2. Data Cleaning

* Handled missing values in Review Rating
* Standardized column names using snake_case
* Removed redundant fields
* Checked for data consistency and duplicates

### 3. Feature Engineering

Created new features:

* `age_group`
* `purchase_frequency_days`

### 4. SQL Analysis (MySQL)

Performed business-focused analysis including:

* Revenue by Gender
* Subscriber vs Non-Subscriber Analysis
* Top Rated Products
* Customer Segmentation
* Shipping Type Comparison
* Revenue by Age Group
* Discount Usage Analysis
* Repeat Buyer Analysis
* Top Products by Category

### 5. Dashboard Development

Built an interactive Power BI dashboard to visualize:

* Revenue Metrics
* Customer Segments
* Subscription Insights
* Product Performance
* Age Group Analysis
* Discount Impact
* Shipping Preferences

### 6. Reporting & Presentation

* Business insights documented in a report
* Executive presentation created using Gamma

---

## Dashboard Highlights

The Power BI dashboard provides:

* Total Revenue Overview
* Customer Segmentation Analysis
* Subscription Behavior Analysis
* Product Performance Tracking
* Revenue by Demographics
* Discount and Shipping Insights
* Interactive Filters and Drill-down Capabilities

---

## Key Findings

* Non-subscribers spent more per transaction compared to subscribers.
* Loyal customers represented the largest customer segment.
* Certain products showed strong dependency on discounts.
* Express shipping customers had slightly higher average spending.
* Customer purchasing behavior varied significantly across age groups.
* Top-rated products can be leveraged for targeted marketing campaigns.

---

## Business Recommendations

1. Increase subscription adoption through exclusive benefits.
2. Strengthen customer loyalty programs.
3. Optimize discount strategies to protect profit margins.
4. Promote high-performing and highly rated products.
5. Target marketing campaigns toward high-revenue customer segments.

---

## How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/customer-shopping-behavior-analysis.git
cd customer-shopping-behavior-analysis
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy pymysql
```

### Run Python Analysis

```bash
jupyter notebook
```

Open and execute:

```bash
customer_behavior_analysis.ipynb
```

### Connect to MySQL

1. Create a MySQL database.
2. Import the cleaned dataset.
3. Execute SQL queries from:

```sql
sql_queries.sql
```

### Open Power BI Dashboard

Open:

```text
Customer_Shopping_Behavior_Dashboard.pbix
```

to explore interactive insights.

---

## Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── data/
│   ├── raw_data.csv
│   └── cleaned_data.csv
│
├── notebooks/
│   └── customer_behavior_analysis.ipynb
│
├── sql/
│   └── sql_queries.sql
│
├── dashboard/
│   └── Customer_Shopping_Behavior_Dashboard.pbix
│
├── report/
│   └── Project_Report.pdf
│
├── presentation/
│   └── Project_Presentation.pdf
│
└── README.md
```

---

**Author:** Sambit Sinha
**Role:** Aspiring Data Analyst | Python | SQL | Power BI
