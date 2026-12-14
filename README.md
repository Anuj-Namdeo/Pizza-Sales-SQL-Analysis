# Pizza Sales Analysis Using SQL

### Extracting Business Insights from Transactional Sales Data Using MySQL

**Author:** Anuj Namdeo  
**GitHub:** [Anuj-Namdeo](https://github.com/Anuj-Namdeo)

---

## Overview

This project focuses on analysing pizza-restaurant sales data using SQL to identify meaningful business insights and understand sales performance.

Using relational database concepts and advanced SQL queries, the project investigates revenue generation, customer ordering patterns, product performance, category-wise sales, and time-based demand.

The objective is to transform raw transactional records into structured information that can support business analysis and operational decision-making.

## Project Objectives

- Analyse overall sales and revenue performance.
- Identify the most frequently ordered pizza products.
- Determine revenue contribution across product categories.
- Examine order distribution by time of day.
- Identify top-performing products based on revenue.
- Analyse product combinations using self-joins.
- Perform cumulative revenue and ranking analysis.
- Explore hypothetical promotional pricing scenarios.

## Technology Stack

| Technology | Application |
|---|---|
| MySQL | Relational database management |
| SQL | Data extraction and analysis |
| MySQL Workbench | Query execution and database management |
| Aggregate Functions | Sales and revenue calculations |
| Joins | Multi-table data integration |
| CTEs | Structured analytical queries |
| Window Functions | Ranking and cumulative analysis |

## Database Structure

The project works with four main relational tables:

| Table | Description |
|---|---|
| `orders` | Order identifiers, dates and times |
| `order_details` | Individual items and quantities within orders |
| `pizzas` | Pizza sizes, identifiers and prices |
| `pizza_types` | Pizza names, categories and ingredients |

### Database Relationship

```text
       ORDERS
          |
          | order_id
          |
    ORDER_DETAILS
       /      \
      /        \
  pizza_id   pizza_id
    /            \
 PIZZAS ---------
    |
    | pizza_type_id
    |
 PIZZA_TYPES
```

## SQL Analysis Performed

### 1. Basic Sales Analysis

- Total number of orders.
- Total quantity of pizzas sold.
- Overall revenue generation.
- Average number of pizzas ordered per day.

### 2. Product Performance Analysis

- Most frequently ordered pizza types.
- Top five pizzas based on revenue.
- Most popular pizza sizes.
- Category-wise sales distribution.

### 3. Time-Based Analysis

- Hourly order distribution.
- Daily sales trends.
- Identification of peak ordering periods.

### 4. Revenue Analysis

- Category-wise revenue contribution.
- Product-level revenue comparison.
- Cumulative revenue using SQL window functions.

### 5. Advanced SQL Analysis

- Ranking products within categories.
- Common Table Expressions (CTEs).
- Subqueries and conditional logic.
- Self-joins for identifying frequently purchased pizza combinations.
- Hypothetical discount analysis using CASE statements.

## Key Findings

The analysed dataset produced the following results:

| Metric | Result |
|---|---:|
| Total Orders | 21,350 |
| Total Revenue | $817,860.05 |
| Average Pizzas Ordered Per Day | Approximately 138 |
| Most Popular Size | Large |
| Highest-Priced Pizza | The Greek Pizza ($35.95) |
| Leading Category by Quantity | Classic |

Additional observations:

- Classic Deluxe is among the most frequently ordered pizza types.
- Thai Chicken, Barbecue Chicken, and California Chicken are among the leading revenue-generating products.
- Lunch hours around 12 PM and 1 PM show strong order activity.
- Self-join analysis identifies frequently purchased pizza combinations.

## Analytical Workflow

```text
       Raw Sales Data
              |
              v
      Database Loading
              |
              v
       Data Exploration
              |
              v
       SQL Joins & Queries
              |
              v
       Sales Aggregation
              |
              v
      Product Performance
              |
              v
       Revenue Analysis
              |
              v
      Advanced SQL Analysis
              |
              v
       Business Insights
```

## Repository Structure

```text
Pizza-Sales-SQL-Analysis/
│
├── README.md
│
└── pizza-sales-sql-analysis-main/
    ├── Dataset Files
    ├── SQL Query Files
    └── Supporting Project Files
```

## How to Run the Project

### Prerequisites

- MySQL Server
- MySQL Workbench
- Project dataset files

### Step 1: Clone the Repository

```bash
git clone https://github.com/Anuj-Namdeo/Pizza-Sales-SQL-Analysis.git
```

### Step 2: Navigate to the Project

```bash
cd Pizza-Sales-SQL-Analysis
```

### Step 3: Import the Dataset

- Open MySQL Workbench.
- Create or select a database.
- Import the supplied dataset.
- Verify that all four relational tables are available.

### Step 4: Execute SQL Queries

Open the SQL scripts provided in the project and execute the queries in the appropriate order.

Review the outputs to understand sales trends, product performance, and revenue distribution.

## Skills Demonstrated

- Relational Database Management
- SQL Query Development
- Data Aggregation
- Multi-table Joins
- Subqueries and CTEs
- Window Functions
- Self-Joins
- Business Intelligence
- Revenue Analysis
- Data-Driven Decision Making

## Future Improvements

- Develop an interactive Power BI dashboard.
- Perform deeper customer and ordering-pattern analysis if customer-level data becomes available.
- Explore product recommendation opportunities.
- Analyse weekday versus weekend sales.
- Optimise query execution using indexing and execution plans.
- Extend promotional analysis with additional business assumptions.

---

**Developed by Anuj Namdeo**  
[GitHub Profile](https://github.com/Anuj-Namdeo)
