# Google Cloud BigQuery — Detailed Notes

These notes cover **BigQuery from fundamentals to advanced concepts**, including architecture, SQL, data ingestion, performance optimization, security, cost management, hands-on labs and real-world industry scenarios.

# 1. Introduction to BigQuery

## 1.1 What is BigQuery?

Google BigQuery is a fully managed, serverless, cloud-based enterprise data warehouse provided by Google Cloud Platform (GCP).

It allows organizations to store, process and analyse massive volumes of structured and semi-structured data using SQL.

BigQuery can analyse terabytes and petabytes of data without requiring users to provision or manage servers.

### Example

Consider an e-commerce company like Amazon generating the following data every day.

| Data source | Daily records |
|---|---:|
| Customer orders | 10 million |
| Product searches | 100 million |
| Website clicks | 500 million |
| Payments | 8 million |
| Customer reviews | 1 million |
| Delivery updates | 20 million |

The business wants to answer questions such as:

- Which product generated the highest revenue?
- Which city has the maximum number of orders?
- Which customers are likely to stop purchasing?
- What is the average delivery time?
- Which products have the highest return rate?
- What is the monthly revenue growth?

BigQuery provides a centralized platform for performing these analytical operations.

## 1.2 Key features

| Feature | Description |
|---|---|
| Serverless | No server provisioning or infrastructure management |
| Fully managed | Google manages the underlying infrastructure |
| Scalability | Supports large-scale analytical workloads |
| SQL support | Uses GoogleSQL |
| Columnar storage | Reads relevant columns efficiently |
| Distributed processing | Executes queries across multiple workers |
| Streaming ingestion | Supports near-real-time data ingestion |
| Machine learning | Build models using BigQuery ML |
| Security | IAM, row-level and column-level controls |
| Storage and compute separation | Allows independent management of storage and processing |
| Data recovery | Supports time travel and snapshots |
| Integration | Works with GCS, Dataflow, Pub/Sub and BI tools |

BigQuery supports data warehousing, analytics, machine learning and data engineering within a managed platform. [docs.cloud.google.com](https://docs.cloud.google.com/bigquery/docs/introduction?utm_source=chatgpt.com)

---

# 2. Why do we need BigQuery?

Traditional relational databases are generally designed for transactional workloads.

As the amount of historical data increases, complex analytical queries can consume substantial CPU, memory and disk resources, affecting application performance.

## 2.1 OLTP vs OLAP

### OLTP — Online Transaction Processing

OLTP systems handle day-to-day business transactions.

Examples include:

- Placing an order.
- Updating a customer address.
- Booking a flight.
- Processing a payment.
- Transferring money.

### OLAP — Online Analytical Processing

OLAP systems analyse large volumes of historical data to generate business insights.

Examples include:

- Calculating yearly revenue.
- Analysing customer behaviour.
- Comparing regional sales.
- Forecasting product demand.
- Identifying purchasing trends.

| Parameter | OLTP | OLAP |
|---|---|---|
| Purpose | Business transactions | Business analytics |
| Operations | Frequent CRUD operations | Complex analytical queries |
| Data | Operational data | Historical and aggregated data |
| Query complexity | Generally simple | Complex |
| Typical storage | Row-oriented | Column-oriented |
| Records accessed | Few records | Millions or billions |
| Example | Cloud SQL | BigQuery |
| Users | Applications | Analysts and data engineers |

### Industry architecture

```mermaid
flowchart TD
    A["Customer application"] --> B["Cloud SQL / Spanner"]
    B --> C["Data ingestion pipeline"]
    C --> D["BigQuery"]
    D --> E["Business dashboards"]
    D --> F["Machine learning"]
    D --> G["Business reporting"]
```

The application database handles business transactions, while BigQuery handles analytical workloads.

---

# 3. BigQuery Architecture

BigQuery follows a distributed architecture where storage and compute operate independently.

## 3.1 High-level architecture

```mermaid
flowchart TD
    A["Users and applications"] --> B["Console, SQL, CLI and APIs"]
    B --> C["Query planner and optimizer"]
    C --> D["Dremel distributed execution engine"]
    D --> E["Parallel workers and slots"]
    E --> F["Jupiter network"]
    F --> G["Colossus distributed storage"]
    G --> H["Capacitor columnar format"]
    I["Borg resource management"] --> E
```

## 3.2 Core architectural components

| Component | Responsibility |
|---|---|
| Dremel | Distributed query execution |
| Colossus | Distributed data storage |
| Jupiter | High-speed networking |
| Borg | Infrastructure resource management |
| Capacitor | Columnar data storage format |
| Slots | Virtual computational resources |

### A. Dremel

Dremel is Google's distributed query execution technology.

It breaks complex analytical queries into smaller execution stages that can run in parallel.

Consider the following query.

```sql
SELECT
    city,
    SUM(amount) AS total_revenue
FROM retail.orders
GROUP BY city;
```

Suppose the table contains one billion records.

BigQuery can distribute the work across multiple workers.

```mermaid
flowchart TD
    A["SQL query"] --> B["Query execution plan"]
    B --> C["Worker 1"]
    B --> D["Worker 2"]
    B --> E["Worker 3"]
    B --> F["Worker 4"]
    C --> G["Combine partial aggregations"]
    D --> G
    E --> G
    F --> G
    G --> H["Final result"]
```

Each worker processes part of the data. Intermediate results are combined to generate the final output.

This parallel execution model is known as **Massively Parallel Processing (MPP)**.

### B. Colossus

Colossus is Google's distributed storage infrastructure.

Its responsibilities include:

- Storing large volumes of data.
- Managing data distribution.
- Providing storage redundancy.
- Supporting high-throughput reads.
- Managing underlying storage failures.

Users do not manage individual storage disks.

### C. Jupiter

Jupiter is Google's high-speed data centre networking infrastructure.

Because BigQuery separates storage and compute, workers frequently need to access data across the network.

Jupiter provides the bandwidth required for distributed processing.

### D. Borg

Borg is Google's internal cluster management system.

It manages underlying infrastructure resources and schedules workloads across machines.

Responsibilities include resource allocation, workload scheduling and infrastructure utilization.

### E. Capacitor

Capacitor is BigQuery's internal columnar storage format.

It supports efficient storage and retrieval using techniques such as compression and encoding.

---

# 4. Row-Based vs Column-Based Storage

Consider the following employee table.

| ID | Name | Department | Salary |
|---:|---|---|---:|
| 101 | Rahul | IT | 80000 |
| 102 | Priya | HR | 60000 |
| 103 | Aman | IT | 90000 |
| 104 | Neha | Finance | 75000 |

## 4.1 Row-based storage

Records are stored together by row.

```text
101, Rahul, IT, 80000
102, Priya, HR, 60000
103, Aman, IT, 90000
104, Neha, Finance, 75000
```

This is useful when an application frequently retrieves or updates complete records.

## 4.2 Column-based storage

Values are organized by column.

```text
ID          101, 102, 103, 104
Name        Rahul, Priya, Aman, Neha
Department  IT, HR, IT, Finance
Salary      80000, 60000, 90000, 75000
```

Consider this query.

```sql
SELECT AVG(salary)
FROM retail.employees;
```

BigQuery can read the salary column without scanning all the other columns.

### Advantages

- Reduced data scanning.
- Improved analytical performance.
- Better compression.
- Lower on-demand query costs.
- Efficient aggregation.

### Practical example

Suppose a table contains 100 equally sized columns and occupies 1 TB of logical storage.

| Query | Approximate data scanned |
|---|---:|
| Select all 100 columns | 1 TB |
| Select 10 columns | 100 GB |
| Select 5 columns | 50 GB |
| Select 1 column | 10 GB |

Actual bytes processed depend on column sizes, data types and table organization.

---

# 5. BigQuery Resource Hierarchy

```mermaid
flowchart TD
    A["GCP Organization"] --> B["Folder"]
    B --> C["GCP Project"]
    C --> D["Sales Dataset"]
    C --> E["HR Dataset"]
    D --> F["Orders Table"]
    D --> G["Customers Table"]
    D --> H["Revenue View"]
    E --> I["Employees Table"]
    E --> J["Salary Table"]
```

## 5.1 Project

A project provides a boundary for managing Google Cloud resources, billing, APIs and permissions.

Example project ID:

```text
retail-analytics-prod
```

## 5.2 Dataset

A dataset is a logical container for BigQuery objects.

It is conceptually similar to a schema in a relational database.

Examples:

- sales
- finance
- marketing
- human_resources

A dataset can contain:

- Tables
- Views
- Materialized views
- Stored procedures
- User-defined functions
- Machine learning models

## 5.3 Table

A table stores data in rows and columns.

Example:

```text
retail-analytics-prod.sales.orders
```

The fully qualified naming convention is:

```text
project_id.dataset_id.table_id
```

```sql
SELECT *
FROM `retail-analytics-prod.sales.orders`;
```

## 5.4 Dataset location

A dataset is created in a specific geographic location.

| Location | Identifier |
|---|---|
| Mumbai | asia-south1 |
| Delhi | asia-south2 |
| Singapore | asia-southeast1 |
| US multi-region | US |
| EU multi-region | EU |

Location selection affects data residency, integration, availability of features and pricing.

**Important:** Datasets referenced by a standard BigQuery query must be in the same location. Plan locations before building your data warehouse.

---

# 6. BigQuery Slots

## 6.1 What is a slot?

A slot is a virtual unit of computational capacity used by BigQuery to execute SQL queries.

It represents a combination of resources such as CPU, memory and networking.

BigQuery automatically determines how many slots a query can use based on workload requirements and available capacity. [docs.cloud.google.com](https://docs.cloud.google.com/bigquery/docs/slots?utm_source=chatgpt.com)

### Example

Suppose a query requires 10,000 slot-seconds of processing.

| Average slots utilized | Idealized execution time |
|---:|---:|
| 100 | 100 seconds |
| 200 | 50 seconds |
| 500 | 20 seconds |
| 1,000 | 10 seconds |

Actual performance also depends on parallelism, data skew, shuffle operations and execution dependencies.

## 6.2 Slot reservation

A reservation is a pool of computational capacity assigned to workloads.

For example, an organization can separate workloads as follows.

| Workload | Example reserved capacity |
|---|---:|
| Production dashboards | 500 slots |
| ETL pipelines | 1,000 slots |
| Data science | 300 slots |
| Development | 200 slots |

Reservations help organizations manage capacity and workload isolation.

## 6.3 Slot contention

Slot contention occurs when workloads require more computational resources than are currently available.

Symptoms include:

- Increased query execution time.
- Queries waiting for resources.
- Slow dashboards.
- Delayed data pipelines.

Possible solutions include query optimization, workload scheduling, autoscaling and reservation planning.

---

# 7. BigQuery Data Types

| Data type | Description | Example |
|---|---|---|
| INT64 | Integer | 100 |
| FLOAT64 | Floating-point number | 99.95 |
| NUMERIC | Exact decimal | 1500.75 |
| BIGNUMERIC | High-precision decimal | Large financial values |
| STRING | Text | Bengaluru |
| BOOL | Boolean | TRUE |
| DATE | Calendar date | 2026-12-22 |
| TIME | Time of day | 10:30:00 |
| DATETIME | Date and time without timezone | 2026-12-22 10:30:00 |
| TIMESTAMP | Absolute point in time | 2026-12-22 05:00:00 UTC |
| BYTES | Binary data | Encoded binary |
| ARRAY | Collection of values | [10,20,30] |
| STRUCT | Nested record | Customer address |
| JSON | JSON document | API response |
| GEOGRAPHY | Geographic data | Coordinates |
| INTERVAL | Duration | 5 DAY |

## DATE vs DATETIME vs TIMESTAMP

```sql
SELECT
    CURRENT_DATE('Asia/Kolkata') AS current_date_ist,
    CURRENT_DATETIME('Asia/Kolkata') AS local_datetime,
    CURRENT_TIMESTAMP() AS current_timestamp_utc;
```

Use `NUMERIC` for monetary values when exact decimal arithmetic is required.

---

# 8. Hands-on Lab 1 — Setting up BigQuery

## Step 1. Open Google Cloud Console

Visit [Google Cloud Console](https://console.cloud.google.com/).

## Step 2. Create a project

1. Open the project selector.
2. Click **New Project**.
3. Enter `BigQuery Training`.
4. Create the project.
5. Select the newly created project.

## Step 3. Open BigQuery

1. Search for BigQuery.
2. Open BigQuery Studio.
3. Locate the Explorer panel.
4. Open a SQL query editor.

Direct link — [BigQuery Console](https://console.cloud.google.com/bigquery).

## Step 4. Understand BigQuery Sandbox

BigQuery Sandbox allows you to practise without enabling billing.

| Feature | Sandbox limitation |
|---|---|
| Storage | 10 GiB lifetime allocation |
| Query processing | 1 TiB per month |
| Table expiration | 60 days |
| Streaming ingestion | Unsupported |
| DML operations | Unsupported |
| Billing account | Not required |

Google's current sandbox documentation specifies that deleting data does not restore the lifetime storage allocation. [docs.cloud.google.com](https://docs.cloud.google.com/bigquery/docs/sandbox?utm_source=chatgpt.com)

The following core labs use `CREATE TABLE AS SELECT` so you can practise without relying on DML.

## Step 5. Create a dataset

Run the following SQL in the query editor.

```sql
CREATE SCHEMA IF NOT EXISTS retail
OPTIONS (
    location = 'US',
    description = 'Retail analytics training dataset'
);
```

Use the US location throughout these labs. For an India-based production deployment, evaluate Mumbai or Delhi according to your organization's requirements.

---

# 9. Hands-on Lab 2 — Creating Tables and Sample Data

## 9.1 Create customers table

```sql
CREATE OR REPLACE TABLE retail.customers AS

SELECT * FROM UNNEST([
    STRUCT(
        101 AS customer_id,
        'Rahul' AS customer_name,
        'Bengaluru' AS city,
        'Karnataka' AS state
    ),
    (102, 'Priya', 'Delhi', 'Delhi'),
    (103, 'Aman', 'Mumbai', 'Maharashtra'),
    (104, 'Neha', 'Bengaluru', 'Karnataka'),
    (105, 'Rohit', 'Chennai', 'Tamil Nadu'),
    (106, 'Sneha', 'Pune', 'Maharashtra')
]);
```

## 9.2 Create orders table

```sql
CREATE OR REPLACE TABLE retail.orders AS

SELECT * FROM UNNEST([
    STRUCT(
        1001 AS order_id,
        101 AS customer_id,
        'Laptop' AS product,
        'Electronics' AS category,
        NUMERIC '65000' AS amount,
        DATE '2026-12-01' AS order_date,
        'Delivered' AS status
    ),
    (1002,102,'Mobile','Electronics',
     25000,DATE '2026-12-02','Delivered'),

    (1003,103,'Shoes','Fashion',
     3000,DATE '2026-12-03','Delivered'),

    (1004,101,'Headphones','Electronics',
     2000,DATE '2026-12-04','Delivered'),

    (1005,104,'Laptop','Electronics',
     75000,DATE '2026-12-05','Cancelled'),

    (1006,105,'Watch','Fashion',
     5000,DATE '2026-12-06','Delivered'),

    (1007,102,'Tablet','Electronics',
     30000,DATE '2026-12-07','Delivered'),

    (1008,103,'Shirt','Fashion',
     1500,DATE '2026-12-08','Returned'),

    (1009,104,'Mobile','Electronics',
     40000,DATE '2026-12-09','Delivered'),

    (1010,101,'Keyboard','Electronics',
     3500,DATE '2026-12-10','Delivered')
]);
```

## 9.3 Verify the tables

```sql
SELECT *
FROM retail.customers;
```

```sql
SELECT *
FROM retail.orders
ORDER BY order_id;
```

```sql
SELECT
    COUNT(*) AS total_orders,
    COUNTIF(status = 'Delivered') AS delivered_orders,
    SUM(amount) AS total_order_value,
    SUM(IF(status = 'Delivered', amount, 0))
        AS delivered_revenue
FROM retail.orders;
```

### Expected output

| Total orders | Delivered orders | Total order value | Delivered revenue |
|---:|---:|---:|---:|
| 10 | 8 | ₹2,50,000 | ₹1,73,500 |

For this lab, revenue includes delivered orders only.

---

# 10. BigQuery SQL Operations

## 10.1 SELECT and WHERE

Retrieve delivered orders worth more than ₹20,000.

```sql
SELECT
    order_id,
    product,
    amount
FROM retail.orders
WHERE amount > 20000
  AND status = 'Delivered';
```

## 10.2 GROUP BY

Calculate category-wise revenue.

```sql
SELECT
    category,
    COUNT(*) AS total_orders,
    SUM(amount) AS revenue
FROM retail.orders
WHERE status = 'Delivered'
GROUP BY category
ORDER BY revenue DESC;
```

Expected output:

| Category | Orders | Revenue |
|---|---:|---:|
| Electronics | 6 | ₹1,65,500 |
| Fashion | 2 | ₹8,000 |

## 10.3 HAVING

Find categories generating revenue greater than ₹50,000.

```sql
SELECT
    category,
    SUM(amount) AS revenue
FROM retail.orders
WHERE status = 'Delivered'
GROUP BY category
HAVING SUM(amount) > 50000;
```

### WHERE vs HAVING vs QUALIFY

| Clause | Purpose |
|---|---|
| WHERE | Filters rows before aggregation |
| HAVING | Filters aggregated results |
| QUALIFY | Filters window function results |

## 10.4 CASE WHEN

Classify orders based on order value.

```sql
SELECT
    order_id,
    amount,
    CASE
        WHEN amount >= 50000 THEN 'Premium'
        WHEN amount >= 10000 THEN 'Medium'
        ELSE 'Low'
    END AS order_category
FROM retail.orders;
```

## 10.5 SAFE_CAST

`SAFE_CAST` handles invalid runtime conversions by returning NULL.

```sql
SELECT
    SAFE_CAST('100' AS INT64) AS valid_value,
    SAFE_CAST('ABC' AS INT64) AS invalid_value;
```

| valid_value | invalid_value |
|---:|---|
| 100 | NULL |

This is particularly useful when processing raw CSV files containing invalid records.

## 10.6 SAFE_DIVIDE

```sql
SELECT SAFE_DIVIDE(100, 0) AS result;
```

Returns NULL instead of raising a division-by-zero error.

---

# 11. Joins in BigQuery

Joins combine records from multiple tables using related columns.

| Join type | Description |
|---|---|
| INNER JOIN | Matching records from both tables |
| LEFT JOIN | All left records and matching right records |
| RIGHT JOIN | All right records and matching left records |
| FULL OUTER JOIN | All records from both tables |
| CROSS JOIN | Every possible combination |
| SELF JOIN | A table joined with itself |

## 11.1 INNER JOIN

Calculate city-wise revenue.

```sql
SELECT
    c.city,
    COUNT(o.order_id) AS total_orders,
    SUM(o.amount) AS revenue
FROM retail.customers c
INNER JOIN retail.orders o
    ON c.customer_id = o.customer_id
WHERE o.status = 'Delivered'
GROUP BY c.city
ORDER BY revenue DESC;
```

Expected output:

| City | Orders | Revenue |
|---|---:|---:|
| Bengaluru | 4 | ₹1,10,500 |
| Delhi | 2 | ₹55,000 |
| Chennai | 1 | ₹5,000 |
| Mumbai | 1 | ₹3,000 |

## 11.2 LEFT JOIN

Find customers who have never placed an order.

```sql
SELECT
    c.customer_id,
    c.customer_name
FROM retail.customers c
LEFT JOIN retail.orders o
    ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

Expected output:

| Customer ID | Customer |
|---:|---|
| 106 | Sneha |

### Industry use case

Marketing teams can use this result to identify registered customers who have never completed a purchase.

---

# 12. Common Table Expressions — CTEs

A CTE creates a named intermediate result within a SQL statement.

CTEs improve query organization and readability.

```sql
WITH customer_revenue AS (
    SELECT
        customer_id,
        SUM(amount) AS total_revenue
    FROM retail.orders
    WHERE status = 'Delivered'
    GROUP BY customer_id
)

SELECT
    c.customer_name,
    r.total_revenue
FROM customer_revenue r
JOIN retail.customers c
    ON r.customer_id = c.customer_id
ORDER BY r.total_revenue DESC;
```

A CTE is not guaranteed to be physically materialized. BigQuery may evaluate a CTE multiple times depending on the execution plan.

---

# 13. Window Functions

Window functions perform calculations across related rows while preserving individual records.

Common functions include:

| Function | Purpose |
|---|---|
| ROW_NUMBER | Assign sequential row numbers |
| RANK | Assign ranks with gaps |
| DENSE_RANK | Assign ranks without gaps |
| LAG | Access a preceding row |
| LEAD | Access a following row |
| SUM OVER | Running totals |
| AVG OVER | Moving averages |
| FIRST_VALUE | First value in a window |
| LAST_VALUE | Last value in a window |

## 13.1 Find highest-value order per customer

```sql
SELECT
    customer_id,
    order_id,
    product,
    amount,
    ROW_NUMBER() OVER (
        PARTITION BY customer_id
        ORDER BY amount DESC, order_id
    ) AS row_num
FROM retail.orders
WHERE status = 'Delivered'
QUALIFY row_num = 1;
```

### Explanation

- `PARTITION BY` creates a separate logical group for each customer.
- `ORDER BY` sorts orders by amount.
- `ROW_NUMBER` assigns a sequential number.
- `QUALIFY` retains the first record from each group.

## 13.2 Running revenue

```sql
SELECT
    order_date,
    order_id,
    amount,
    SUM(amount) OVER (
        ORDER BY order_date, order_id
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS running_revenue
FROM retail.orders
WHERE status = 'Delivered'
ORDER BY order_date, order_id;
```

## 13.3 Compare revenue with the previous day

```sql
WITH daily_sales AS (
    SELECT
        order_date,
        SUM(amount) AS revenue
    FROM retail.orders
    WHERE status = 'Delivered'
    GROUP BY order_date
)

SELECT
    order_date,
    revenue,
    LAG(revenue) OVER (
        ORDER BY order_date
    ) AS previous_sales_day_revenue
FROM daily_sales
ORDER BY order_date;
```

This compares consecutive available sales dates. Use a calendar table if you need to include dates with zero sales.

---

# 14. Nested and Repeated Data

BigQuery supports nested and repeated fields through `STRUCT` and `ARRAY`.

This is particularly useful when processing API data, JSON documents and hierarchical business records.

## 14.1 STRUCT

A STRUCT groups multiple related fields into a single record.

```sql
SELECT
    101 AS customer_id,
    STRUCT(
        'Bengaluru' AS city,
        'Karnataka' AS state,
        560076 AS pincode
    ) AS address;
```

Access nested fields using dot notation.

```sql
WITH customers AS (
    SELECT
        101 AS customer_id,
        STRUCT(
            'Bengaluru' AS city,
            'Karnataka' AS state
        ) AS address
)

SELECT
    customer_id,
    address.city,
    address.state
FROM customers;
```

## 14.2 ARRAY

An ARRAY stores multiple values of the same type.

```sql
SELECT
    101 AS customer_id,
    ['Laptop', 'Mouse', 'Keyboard'] AS products;
```

## 14.3 ARRAY of STRUCT

A single order can contain multiple products.

```sql
CREATE OR REPLACE TABLE retail.nested_orders AS

SELECT
    1001 AS order_id,
    'Rahul' AS customer_name,
    [
        STRUCT(
            'Laptop' AS product,
            1 AS quantity,
            65000 AS price
        ),
        ('Mouse', 2, 500),
        ('Keyboard', 1, 2000)
    ] AS items;
```

## 14.4 UNNEST

`UNNEST` converts array elements into individual rows.

```sql
SELECT
    o.order_id,
    o.customer_name,
    item.product,
    item.quantity,
    item.price,
    item.quantity * item.price AS total
FROM retail.nested_orders o
CROSS JOIN UNNEST(o.items) AS item;
```

Expected output:

| Order ID | Customer | Product | Quantity | Total |
|---:|---|---|---:|---:|
| 1001 | Rahul | Laptop | 1 | 65000 |
| 1001 | Rahul | Mouse | 2 | 1000 |
| 1001 | Rahul | Keyboard | 1 | 2000 |

Nested data can reduce the need for repeated joins between closely related entities.

---

# 15. Types of Tables in BigQuery

| Table type | Purpose |
|---|---|
| Native table | Data stored in BigQuery-managed storage |
| External table | Query data stored outside BigQuery |
| BigLake table | Governed access to external data |
| Temporary table | Intermediate processing |
| Partitioned table | Organize data into partitions |
| Clustered table | Organize data blocks using selected columns |
| Snapshot table | Preserve a historical table state |
| Clone table | Writable copy sharing unchanged underlying data |

## 15.1 Native table

```sql
CREATE TABLE IF NOT EXISTS retail.products (
    product_id INT64,
    product_name STRING,
    price NUMERIC,
    category STRING
);
```

Native tables are generally preferred for frequently queried analytical workloads.

## 15.2 External table

An external table allows BigQuery to query data stored outside its native storage, such as Cloud Storage.

```sql
CREATE OR REPLACE EXTERNAL TABLE retail.external_orders
OPTIONS (
    format = 'CSV',
    uris = ['gs://your-bucket/orders/*.csv'],
    skip_leading_rows = 1
);
```

Replace the bucket path with an accessible Cloud Storage location compatible with your dataset.

External tables are useful for data exploration, although performance can differ from native tables. [docs.cloud.google.com](https://docs.cloud.google.com/bigquery/docs/external-tables?utm_source=chatgpt.com)

## 15.3 Native vs external tables

| Feature | Native table | External table |
|---|---|---|
| Storage | BigQuery | External storage |
| Query performance | Generally faster | Depends on source |
| Data loading | Required | Can query in place |
| DML | Supported | Generally read-only |
| Suitable for | Frequent analytics | Data lake exploration |

---

# 16. Partitioning in BigQuery

Partitioning divides a large table into smaller logical segments based on a partitioning column or ingestion time.

## 16.1 Why partitioning is required

Suppose an orders table contains 365 days of data.

Each day contains approximately 10 GB.

Total table size is approximately 3,650 GB.

The business requests yesterday's orders.

Without effective partitioning, BigQuery may scan the relevant columns across the whole table.

With daily partitioning, BigQuery can skip unrelated partitions.

```mermaid
flowchart TD
    A["Orders table"] --> B["1 December"]
    A --> C["2 December"]
    A --> D["3 December"]
    A --> E["4 December"]
    F["Query for 3 December"] --> D
```

This process is called **partition pruning**.

## 16.2 Types of partitioning

| Type | Description | Example |
|---|---|---|
| Time-unit column | DATE, DATETIME or TIMESTAMP column | order_date |
| Ingestion time | Time when data enters BigQuery | _PARTITIONTIME |
| Integer range | Numeric ranges | customer_id |

BigQuery supports hourly, daily, monthly and yearly time partitioning where compatible with the partitioning field. [docs.cloud.google.com](https://docs.cloud.google.com/bigquery/docs/partitioned-tables?utm_source=chatgpt.com)

## 16.3 Create a partitioned table

```sql
CREATE OR REPLACE TABLE retail.orders_partitioned
PARTITION BY order_date
OPTIONS (
    require_partition_filter = TRUE
)
AS
SELECT *
FROM retail.orders;
```

## 16.4 Query a partition

```sql
SELECT
    order_id,
    product,
    amount
FROM retail.orders_partitioned
WHERE order_date = DATE '2026-12-03';
```

## 16.5 Query a date range

```sql
SELECT
    order_date,
    SUM(amount) AS revenue
FROM retail.orders_partitioned
WHERE order_date BETWEEN
    DATE '2026-12-01'
    AND DATE '2026-12-05'
  AND status = 'Delivered'
GROUP BY order_date;
```

Because we enabled `require_partition_filter`, queries without an eligible partition filter will fail.

## 16.6 Ingestion-time partitioning

```sql
CREATE TABLE retail.application_logs (
    log_id INT64,
    message STRING,
    severity STRING
)
PARTITION BY _PARTITIONDATE;
```

Query:

```sql
SELECT *
FROM retail.application_logs
WHERE _PARTITIONDATE = CURRENT_DATE();
```

## 16.7 Integer-range partitioning

```sql
CREATE TABLE retail.customer_ranges (
    customer_id INT64,
    customer_name STRING
)
PARTITION BY RANGE_BUCKET(
    customer_id,
    GENERATE_ARRAY(0, 100000, 10000)
);
```

This creates numeric ranges such as 0–9,999 and 10,000–19,999.

---

# 17. Clustering in BigQuery

Clustering organizes table storage blocks according to selected column values.

When queries filter on clustered columns, BigQuery can skip unnecessary storage blocks.

This is called **block pruning**.

## 17.1 Example

Suppose a table contains orders from multiple customers.

Frequently executed queries include:

```sql
SELECT *
FROM retail.orders
WHERE customer_id = 101;
```

Clustering by `customer_id` may reduce the amount of data processed for large tables.

## 17.2 Create a clustered table

```sql
CREATE OR REPLACE TABLE retail.orders_clustered
CLUSTER BY customer_id, category
AS
SELECT *
FROM retail.orders;
```

## 17.3 Combine partitioning and clustering

```sql
CREATE OR REPLACE TABLE retail.orders_optimized
PARTITION BY order_date
CLUSTER BY customer_id, category
AS
SELECT *
FROM retail.orders;
```

Query:

```sql
SELECT
    order_id,
    product,
    amount
FROM retail.orders_optimized
WHERE order_date BETWEEN
    DATE '2026-12-01'
    AND DATE '2026-12-10'
  AND customer_id = 101;
```

BigQuery can first eliminate unrelated partitions and then eliminate unrelated storage blocks.

BigQuery supports up to four clustering columns. Column order matters, especially for filters on leading clustering columns. [docs.cloud.google.com](https://docs.cloud.google.com/bigquery/docs/clustered-tables?utm_source=chatgpt.com)

## 17.4 Partitioning vs clustering

| Parameter | Partitioning | Clustering |
|---|---|---|
| Organization | Logical partitions | Storage blocks |
| Optimization | Partition pruning | Block pruning |
| Columns | One partitioning expression | Up to four columns |
| Common use | Date ranges | Customer, product or account filters |
| Pre-query cost estimation | More predictable | Can be less precise |
| Combined usage | Supported | Supported |

**Interview tip:** For a large e-commerce orders table, start by evaluating partitioning on `order_date` and clustering on `customer_id` and `product_id`, based on actual query patterns.

The small training table demonstrates syntax. A much larger dataset is required to observe meaningful performance improvements.

---

# 18. Data Ingestion into BigQuery

BigQuery supports batch ingestion, streaming ingestion and querying external sources.

```mermaid
flowchart TD
    A["CSV, JSON and Parquet files"] --> B["Cloud Storage"]
    B --> C["BigQuery load jobs"]
    D["Applications and events"] --> E["Pub/Sub"]
    E --> F["Dataflow"]
    F --> G["BigQuery"]
    C --> G
    H["Operational databases"] --> I["Datastream"]
    I --> G
    G --> J["Looker Studio"]
```

## 18.1 Batch ingestion

Data is collected and loaded at scheduled intervals.

Examples:

- Daily sales reports.
- Monthly payroll files.
- Hourly application exports.
- Historical database migration.

Supported file formats include CSV, newline-delimited JSON, Avro, Parquet and ORC. [docs.cloud.google.com](https://docs.cloud.google.com/bigquery/docs/loading-data?utm_source=chatgpt.com)

## 18.2 Streaming ingestion

Data is continuously ingested as events are generated.

Examples:

- Live payment transactions.
- Website clickstream data.
- IoT sensor readings.
- Application monitoring events.
- Fraud detection events.

BigQuery Storage Write API supports streaming and batch writes. Exactly-once delivery can be implemented using application-created streams and offsets. [docs.cloud.google.com](https://docs.cloud.google.com/bigquery/docs/write-api-grpc?utm_source=chatgpt.com)

## 18.3 Batch vs streaming

| Parameter | Batch | Streaming |
|---|---|---|
| Frequency | Scheduled | Continuous |
| Latency | Minutes or hours | Typically seconds |
| Complexity | Lower | Higher |
| Example | Daily sales | Live transactions |
| Services | GCS, load jobs | Pub/Sub, Dataflow, Storage Write API |

---

# 19. Hands-on Lab 3 — GCS to BigQuery

This lab requires Cloud Storage access and may require billing-enabled resources.

## Step 1. Create a CSV file

Save the following data as `employees.csv`.

```csv
employee_id,employee_name,department,salary,city
101,Rahul,IT,80000,Bengaluru
102,Priya,HR,60000,Delhi
103,Aman,IT,90000,Mumbai
104,Neha,Finance,75000,Bengaluru
105,Rohit,Sales,65000,Chennai
106,Sneha,IT,95000,Pune
```

## Step 2. Create a Cloud Storage bucket

1. Open Cloud Storage.
2. Select **Buckets**.
3. Click **Create**.
4. Enter a globally unique bucket name.
5. Choose the US multi-region to match the training dataset.
6. Select Standard storage.
7. Keep public access prevention enabled.
8. Create the bucket.

## Step 3. Upload the file

Create an `input` folder and upload the CSV file.

Example path:

```text
gs://your-unique-bucket/input/employees.csv
```

## Step 4. Load data using BigQuery Console

1. Open BigQuery.
2. Select the `retail` dataset.
3. Click **Create table**.
4. Select Google Cloud Storage as the source.
5. Browse to the uploaded file.
6. Select CSV format.
7. Enter `employees` as the destination table.
8. Enable schema auto-detection.
9. Set header rows to skip to 1.
10. Create the table.

## Step 5. Alternative SQL-based loading

```sql
LOAD DATA OVERWRITE retail.employees
(
    employee_id INT64,
    employee_name STRING,
    department STRING,
    salary NUMERIC,
    city STRING
)
FROM FILES (
    format = 'CSV',
    uris = [
        'gs://your-unique-bucket/input/employees.csv'
    ],
    skip_leading_rows = 1
);
```

`OVERWRITE` replaces existing destination data. Use a dedicated training table.

## Step 6. Validate data

```sql
SELECT
    department,
    COUNT(*) AS employee_count,
    AVG(salary) AS average_salary,
    MAX(salary) AS highest_salary
FROM retail.employees
GROUP BY department;
```

---

# 20. DDL, DML and MERGE Operations

## 20.1 SQL command categories

| Category | Commands |
|---|---|
| DDL | CREATE, ALTER, DROP, TRUNCATE |
| DML | INSERT, UPDATE, DELETE, MERGE |
| DQL | SELECT |
| DCL | GRANT, REVOKE |
| Transaction control | BEGIN, COMMIT, ROLLBACK |

The following DML exercises require a billing-enabled BigQuery project.

Create a separate practice table.

```sql
CREATE OR REPLACE TABLE retail.employee_dml AS
SELECT
    101 AS employee_id,
    'Rahul' AS employee_name,
    NUMERIC '80000' AS salary;
```

## 20.2 INSERT

```sql
INSERT INTO retail.employee_dml
    (employee_id, employee_name, salary)
VALUES
    (102, 'Priya', 60000),
    (103, 'Aman', 90000);
```

## 20.3 UPDATE

```sql
UPDATE retail.employee_dml
SET salary = salary * 1.10
WHERE employee_id = 101;
```

## 20.4 DELETE

```sql
DELETE FROM retail.employee_dml
WHERE employee_id = 103;
```

## 20.5 MERGE — Upsert operation

MERGE combines insert, update and optional delete operations within a single statement.

### Business scenario

An organization receives an employee file every day.

- Existing employees may have updated salaries.
- New employees must be inserted.
- Existing unchanged employees should remain available.

Create the incremental source table.

```sql
CREATE OR REPLACE TABLE retail.employee_updates AS

SELECT * FROM UNNEST([
    STRUCT(
        101 AS employee_id,
        'Rahul' AS employee_name,
        NUMERIC '95000' AS salary
    ),
    (104, 'Neha', 75000)
]);
```

Execute MERGE.

```sql
MERGE retail.employee_dml AS target
USING retail.employee_updates AS source

ON target.employee_id = source.employee_id

WHEN MATCHED THEN
    UPDATE SET
        employee_name = source.employee_name,
        salary = source.salary

WHEN NOT MATCHED THEN
    INSERT (
        employee_id,
        employee_name,
        salary
    )
    VALUES (
        source.employee_id,
        source.employee_name,
        source.salary
    );
```

Validate:

```sql
SELECT *
FROM retail.employee_dml
ORDER BY employee_id;
```

Expected output:

| Employee ID | Name | Salary |
|---:|---|---:|
| 101 | Rahul | 95000 |
| 102 | Priya | 60000 |
| 104 | Neha | 75000 |

Deduplicate incoming data before MERGE when multiple source records could match the same target row for an update. [docs.cloud.google.com](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/dml-syntax?utm_source=chatgpt.com)

---

# 21. Views and Materialized Views

## 21.1 Logical view

A logical view stores a SQL query definition.

```sql
CREATE OR REPLACE VIEW retail.delivered_orders AS
SELECT
    order_id,
    customer_id,
    product,
    amount,
    order_date
FROM retail.orders
WHERE status = 'Delivered';
```

Query the view:

```sql
SELECT *
FROM retail.delivered_orders;
```

### Use cases

- Simplifying complex queries.
- Reusing business logic.
- Providing controlled access.
- Hiding unnecessary columns.

## 21.2 Materialized view

A materialized view stores precomputed query results and can reduce repeated computation.

```sql
CREATE MATERIALIZED VIEW
    retail.mv_category_revenue
AS
SELECT
    category,
    SUM(amount) AS revenue,
    COUNT(*) AS total_orders
FROM retail.orders
WHERE status = 'Delivered'
GROUP BY category;
```

```sql
SELECT *
FROM retail.mv_category_revenue;
```

BigQuery can automatically refresh materialized views and use eligible materialized views to optimize queries. Supported SQL patterns and refresh behaviour have restrictions. [docs.cloud.google.com](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro?utm_source=chatgpt.com)

## 21.3 Comparison

| Feature | Logical view | Materialized view |
|---|---|---|
| Stores SQL definition | Yes | Yes |
| Stores computed data | No | Yes |
| Additional result storage | No | Yes |
| Query performance | Depends on underlying query | Often faster |
| Refresh | Evaluated at query time | Managed refresh |
| SQL flexibility | High | More restricted |
| Best use | Reusable business logic | Repeated aggregations |

---

# 22. Stored Procedures and UDFs

## 22.1 Stored procedure

A stored procedure is a reusable collection of SQL statements.

```sql
CREATE OR REPLACE PROCEDURE
retail.get_customer_orders(
    input_customer_id INT64
)
BEGIN

    SELECT
        order_id,
        product,
        amount,
        status
    FROM retail.orders
    WHERE customer_id = input_customer_id;

END;
```

Execute:

```sql
CALL retail.get_customer_orders(101);
```

## 22.2 User-defined function

A UDF allows users to create reusable functions.

```sql
CREATE OR REPLACE FUNCTION
retail.calculate_gst(amount NUMERIC)
RETURNS NUMERIC
AS (
    ROUND(amount * NUMERIC '0.18', 2)
);
```

Execute:

```sql
SELECT
    product,
    amount,
    retail.calculate_gst(amount) AS gst
FROM retail.orders;
```

The 18% rate is an illustrative training assumption.

## 22.3 Stored procedure vs UDF

| Parameter | Stored procedure | UDF |
|---|---|---|
| Execution | CALL | SQL expression |
| Purpose | Multi-step processing | Reusable calculation |
| Multiple statements | Supported | SQL UDF uses an expression |
| Data modification | Supported | SQL UDF cannot perform DML |
| Example | Daily ETL pipeline | Tax calculation |

---

# 23. BigQuery Time Travel

Time travel allows users to access earlier versions of BigQuery table data.

The default time travel window is seven days and can be configured between two and seven days. [docs.cloud.google.com](https://docs.cloud.google.com/bigquery/docs/time-travel?utm_source=chatgpt.com)

## 23.1 Query historical data

```sql
SELECT *
FROM retail.orders
FOR SYSTEM_TIME AS OF
    TIMESTAMP_SUB(
        CURRENT_TIMESTAMP(),
        INTERVAL 1 HOUR
    );
```

The table must have existed at the requested timestamp.

## 23.2 Restore historical data into a new table

```sql
CREATE TABLE retail.orders_recovered AS

SELECT *
FROM retail.orders
FOR SYSTEM_TIME AS OF
    TIMESTAMP_SUB(
        CURRENT_TIMESTAMP(),
        INTERVAL 1 HOUR
    );
```

## 23.3 Table snapshot

```sql
CREATE SNAPSHOT TABLE retail.orders_snapshot
CLONE retail.orders;
```

A snapshot preserves a read-only point-in-time version of a table.

## 23.4 Table clone

```sql
CREATE TABLE retail.orders_clone
CLONE retail.orders;
```

A clone is a writable copy that initially shares unchanged underlying storage with the source.

| Feature | Time travel | Snapshot | Clone |
|---|---|---|---|
| Historical access | Yes | Yes | Yes |
| Writable copy | No | No | Yes |
| Retention | Configured window | Until expiration/deletion | Until expiration/deletion |
| Common use | Recovery | Backup | Testing |

---

# 24. BigQuery Security and IAM

BigQuery provides multiple layers of access control.

```mermaid
flowchart TD
    A["User or service account"] --> B["Project IAM"]
    B --> C["Dataset permissions"]
    C --> D["Table and view permissions"]
    D --> E["Row-level security"]
    D --> F["Column-level security"]
    E --> G["Permitted data"]
    F --> G
```

## 24.1 Common IAM roles

| Role | Role ID | Purpose |
|---|---|---|
| BigQuery Admin | roles/bigquery.admin | Broad BigQuery administration |
| Data Viewer | roles/bigquery.dataViewer | Read data |
| Data Editor | roles/bigquery.dataEditor | Modify data and tables |
| Data Owner | roles/bigquery.dataOwner | Manage data resources and access |
| Job User | roles/bigquery.jobUser | Create query and other jobs |
| Metadata Viewer | roles/bigquery.metadataViewer | View metadata |
| BigQuery User | roles/bigquery.user | Run jobs and create datasets |

A typical analyst requires `BigQuery Job User` on the execution project and `BigQuery Data Viewer` on the permitted dataset. [docs.cloud.google.com](https://docs.cloud.google.com/bigquery/docs/access-control?utm_source=chatgpt.com)

## 24.2 Row-level security

Suppose a company has separate teams for Karnataka and Maharashtra.

Employees should only access their respective state's customer data.

```sql
CREATE ROW ACCESS POLICY karnataka_access
ON retail.customers

GRANT TO (
    'group:karnataka-team@example.com'
)

FILTER USING (
    state = 'Karnataka'
);
```

Replace the example group with a real authorized Google group before executing.

## 24.3 Column-level security

Sensitive columns may include:

- Salary
- PAN number
- Aadhaar number
- Phone number
- Bank account number

Column-level access can be managed using policy tags and corresponding permissions.

## 24.4 Dynamic data masking

Data masking allows users to see restricted representations of sensitive values.

| Original data | Example masked data |
|---|---|
| 9876543210 | XXXXXX3210 |
| rahul@example.com | r***@example.com |
| ABCDE1234F | XXXXX1234X |

## 24.5 Authorized views

Authorized views allow users to access approved query results without granting direct access to the underlying source tables.

This is useful when sharing restricted data with business departments or external partners.

---

# 25. BigQuery Pricing and Cost Management

BigQuery costs commonly include:

- Data storage.
- Query processing.
- Capacity reservations.
- Streaming ingestion.
- Data transfer.
- Additional services and features.

## 25.1 On-demand pricing

Under on-demand pricing, query charges are based on the amount of billable data processed.

### Illustrative example

Assume a query rate of $6.25 per TiB for calculation purposes.

| Data processed | Illustrative cost |
|---|---:|
| 1 TiB | $6.25 |
| 5 TiB | $31.25 |
| 10 TiB | $62.50 |
| 100 TiB | $625 |

Actual prices depend on location and applicable pricing terms. Google provides a monthly free allowance of 1 TiB for eligible on-demand query processing. [Google Cloud](https://cloud.google.com/bigquery/pricing?utm_source=chatgpt.com)

Check [BigQuery pricing](https://cloud.google.com/bigquery/pricing) before estimating production costs.

## 25.2 Capacity-based pricing

Capacity-based pricing charges for computational capacity measured in slot-hours.

BigQuery offers editions including:

- Standard
- Enterprise
- Enterprise Plus

Capacity-based pricing is useful for organizations with sustained workloads or specific requirements for capacity management.

## 25.3 Storage pricing

BigQuery supports logical and physical storage billing models.

| Storage model | Billing basis |
|---|---|
| Logical storage | Logical data size |
| Physical storage | Compressed physical storage, including applicable retained data |

Eligible data that remains unmodified for 90 consecutive days can receive long-term storage pricing.

## 25.4 Cost optimization techniques

1. Select only required columns.
2. Use partition filters.
3. Use clustering.
4. Avoid unnecessary joins.
5. Pre-aggregate frequently queried results.
6. Use materialized views where suitable.
7. Configure table expiration for temporary data.
8. Configure maximum bytes billed.
9. Monitor expensive queries.
10. Evaluate reservations for predictable workloads.

---

# 26. BigQuery Performance Optimization

## 26.1 Avoid unnecessary SELECT *

Inefficient:

```sql
SELECT *
FROM retail.orders;
```

Optimized:

```sql
SELECT
    order_id,
    amount
FROM retail.orders;
```

## 26.2 LIMIT does not guarantee reduced scanning

```sql
SELECT *
FROM retail.orders
LIMIT 10;
```

Although only ten rows are returned, BigQuery may still scan all selected columns across the table.

Use the table preview feature when you simply want to inspect sample records.

## 26.3 Aggregate before joining

```sql
WITH customer_sales AS (
    SELECT
        customer_id,
        SUM(amount) AS revenue
    FROM retail.orders
    WHERE status = 'Delivered'
    GROUP BY customer_id
)

SELECT
    c.customer_name,
    s.revenue
FROM customer_sales s
JOIN retail.customers c
    ON s.customer_id = c.customer_id;
```

Pre-aggregation can reduce the amount of intermediate data exchanged between workers.

## 26.4 Use approximate aggregation

For analytical workloads where approximate results are acceptable:

```sql
SELECT
    APPROX_COUNT_DISTINCT(customer_id)
        AS approximate_customers
FROM retail.orders;
```

## 26.5 Avoid unnecessary self-joins

Window functions can frequently replace expensive self-joins.

## 26.6 Understand shuffle

Shuffle is the redistribution of intermediate data between distributed workers.

It commonly occurs during:

- GROUP BY operations.
- Large joins.
- DISTINCT operations.
- Certain window functions.

Excessive shuffle can increase execution time and resource consumption.

## 26.7 Understand data skew

Data skew occurs when data is distributed unevenly among workers.

For example:

| Customer ID | Records |
|---|---:|
| 101 | 1,000 |
| 102 | 2,000 |
| 103 | 10,000,000 |
| 104 | 1,500 |

A worker handling customer 103 may take significantly longer.

Possible solutions include pre-aggregation, separating unusually large keys and redesigning the query.

Google recommends reducing unnecessary data processing and reviewing query execution plans when optimizing workloads. [docs.cloud.google.com](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-compute?utm_source=chatgpt.com)

---

# 27. BigQuery Monitoring and INFORMATION_SCHEMA

`INFORMATION_SCHEMA` provides metadata about BigQuery resources and jobs.

## 27.1 List tables

```sql
SELECT
    table_name,
    table_type,
    creation_time
FROM retail.INFORMATION_SCHEMA.TABLES;
```

## 27.2 Check table columns

```sql
SELECT
    table_name,
    column_name,
    data_type,
    is_nullable
FROM retail.INFORMATION_SCHEMA.COLUMNS
WHERE table_name = 'orders'
ORDER BY ordinal_position;
```

## 27.3 Check partition details

```sql
SELECT
    table_name,
    partition_id,
    total_rows,
    total_logical_bytes
FROM retail.INFORMATION_SCHEMA.PARTITIONS
WHERE table_name = 'orders_partitioned'
ORDER BY partition_id;
```

## 27.4 Identify expensive queries

Run this query in the US processing location with appropriate project-level job metadata permissions.

```sql
SELECT
    user_email,
    job_id,
    creation_time,
    ROUND(
        total_bytes_billed / POW(1024, 3),
        2
    ) AS billed_gib,
    total_slot_ms,
    TIMESTAMP_DIFF(
        end_time,
        start_time,
        SECOND
    ) AS execution_seconds,
    query
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time >= TIMESTAMP_SUB(
    CURRENT_TIMESTAMP(),
    INTERVAL 7 DAY
)
AND job_type = 'QUERY'
AND statement_type != 'SCRIPT'
ORDER BY total_bytes_billed DESC
LIMIT 20;
```

## 27.5 Important monitoring metrics

| Metric | Meaning |
|---|---|
| total_bytes_processed | Data processed |
| total_bytes_billed | Billable query bytes |
| total_slot_ms | Computational resources consumed |
| creation_time | Job submission time |
| start_time | Execution start |
| end_time | Execution completion |
| cache_hit | Whether cached results were used |
| error_result | Job failure information |

The JOBS metadata views help investigate resource consumption, query history and execution problems. [docs.cloud.google.com](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs?utm_source=chatgpt.com)

---

# 28. BigQuery and Medallion Architecture

BigQuery can implement Bronze, Silver and Gold layers, similar to a Databricks lakehouse pipeline.

```mermaid
flowchart TD
    A["Cloud Storage and APIs"] --> B["Bronze dataset"]
    B --> C["Data quality checks"]
    C --> D["Silver clean tables"]
    C --> E["Rejected records"]
    D --> F["Gold business aggregations"]
    F --> G["Looker Studio dashboards"]
    F --> H["BigQuery ML"]
```

| Layer | Purpose | Example |
|---|---|---|
| Bronze | Raw data ingestion | bronze.orders_raw |
| Silver | Cleansing and transformation | silver.orders_clean |
| Rejected | Invalid records | silver.orders_rejected |
| Gold | Business aggregations | gold.daily_revenue |

# 29. End-to-End Industry Project — Retail Analytics

## Business requirement

A retail organization receives order files containing valid, invalid and duplicate records.

The requirement is to:

1. Ingest raw orders.
2. Add audit columns.
3. Validate records.
4. Identify duplicate orders.
5. Separate clean and rejected records.
6. Calculate business KPIs.
7. Create a dashboard.

## Step 1. Create datasets

```sql
CREATE SCHEMA IF NOT EXISTS bronze
OPTIONS(location = 'US');

CREATE SCHEMA IF NOT EXISTS silver
OPTIONS(location = 'US');

CREATE SCHEMA IF NOT EXISTS gold
OPTIONS(location = 'US');
```

## Step 2. Create Bronze table

```sql
CREATE OR REPLACE TABLE bronze.orders_raw AS

SELECT
    *,
    CURRENT_TIMESTAMP() AS ingestion_timestamp,
    'orders.csv' AS source_file

FROM UNNEST([
    STRUCT(
        '1001' AS order_id,
        '101' AS customer_id,
        'Bengaluru' AS city,
        '5000' AS amount,
        '2026-12-01' AS order_date,
        1 AS source_row
    ),

    ('1002','102','Delhi',
     '3000','2026-12-01',2),

    ('1003','103','Mumbai',
     '-500','2026-12-02',3),

    ('1004',NULL,'Chennai',
     '2000','2026-12-02',4),

    ('1005','105','Pune',
     'ABC','2026-12-03',5),

    ('1001','101','Bengaluru',
     '5000','2026-12-01',6),

    ('1006','106','Delhi',
     '7000','2026-12-03',7),

    ('1007','107','Mumbai',
     '4000','2026-12-04',8)
]);
```

All incoming business columns are initially stored as strings to preserve invalid raw values.

## Step 3. Define data quality rules

| Rule | Validation |
|---|---|
| Order ID | Must be a valid positive integer |
| Customer ID | Must be a valid positive integer |
| Amount | Must be numeric |
| Amount | Must be greater than zero |
| Order date | Must be a valid date |
| City | Must not be empty |
| Duplicate | Retain first occurrence per order |

## Step 4. Perform data quality checks

```sql
CREATE OR REPLACE VIEW silver.orders_validated AS

WITH typed_orders AS (

    SELECT
        *,
        SAFE_CAST(order_id AS INT64)
            AS parsed_order_id,

        SAFE_CAST(customer_id AS INT64)
            AS parsed_customer_id,

        SAFE_CAST(amount AS NUMERIC)
            AS parsed_amount,

        SAFE_CAST(order_date AS DATE)
            AS parsed_order_date

    FROM bronze.orders_raw
),

ranked_orders AS (

    SELECT
        *,
        ROW_NUMBER() OVER (
            PARTITION BY parsed_order_id
            ORDER BY source_row
        ) AS row_num

    FROM typed_orders
)

SELECT
    *,
    CASE
        WHEN parsed_order_id IS NULL
          OR parsed_order_id <= 0
            THEN 'Invalid Order ID'

        WHEN parsed_customer_id IS NULL
          OR parsed_customer_id <= 0
            THEN 'Invalid Customer ID'

        WHEN parsed_amount IS NULL
            THEN 'Invalid Amount'

        WHEN parsed_amount <= 0
            THEN 'Non-positive Amount'

        WHEN parsed_order_date IS NULL
            THEN 'Invalid Date'

        WHEN NULLIF(TRIM(city), '') IS NULL
            THEN 'Missing City'

        WHEN row_num > 1
            THEN 'Duplicate Order'

        ELSE 'VALID'
    END AS validation_status

FROM ranked_orders;
```

## Step 5. Create Silver clean table

```sql
CREATE OR REPLACE TABLE silver.orders_clean
PARTITION BY order_date
CLUSTER BY city
AS

SELECT
    parsed_order_id AS order_id,
    parsed_customer_id AS customer_id,
    TRIM(city) AS city,
    parsed_amount AS amount,
    parsed_order_date AS order_date,
    ingestion_timestamp,
    source_file,
    CURRENT_TIMESTAMP() AS processed_timestamp

FROM silver.orders_validated
WHERE validation_status = 'VALID';
```

## Step 6. Create rejected table

```sql
CREATE OR REPLACE TABLE silver.orders_rejected AS

SELECT *
FROM silver.orders_validated
WHERE validation_status != 'VALID';
```

## Step 7. Analyse rejected records

```sql
SELECT
    validation_status,
    COUNT(*) AS rejected_records
FROM silver.orders_rejected
GROUP BY validation_status;
```

Expected output:

| Rejection reason | Count |
|---|---:|
| Invalid Customer ID | 1 |
| Invalid Amount | 1 |
| Non-positive Amount | 1 |
| Duplicate Order | 1 |

## Step 8. Create Gold table

```sql
CREATE OR REPLACE TABLE gold.daily_city_revenue
PARTITION BY order_date
CLUSTER BY city
AS

SELECT
    order_date,
    city,
    COUNT(*) AS total_orders,
    COUNT(DISTINCT customer_id)
        AS unique_customers,
    SUM(amount) AS total_revenue,
    ROUND(AVG(amount), 2)
        AS average_order_value

FROM silver.orders_clean
GROUP BY order_date, city;
```

## Step 9. Validate the pipeline

```sql
SELECT
    (SELECT COUNT(*)
     FROM bronze.orders_raw) AS bronze_count,

    (SELECT COUNT(*)
     FROM silver.orders_clean) AS clean_count,

    (SELECT COUNT(*)
     FROM silver.orders_rejected) AS rejected_count,

    (SELECT SUM(total_revenue)
     FROM gold.daily_city_revenue) AS revenue;
```

Expected output:

| Bronze | Clean | Rejected | Revenue |
|---:|---:|---:|---:|
| 8 | 4 | 4 | ₹19,000 |

## Step 10. Calculate data quality percentage

```sql
SELECT
    COUNT(*) AS total_records,

    COUNTIF(validation_status = 'VALID')
        AS valid_records,

    COUNTIF(validation_status != 'VALID')
        AS rejected_records,

    ROUND(
        100 * SAFE_DIVIDE(
            COUNTIF(validation_status = 'VALID'),
            COUNT(*)
        ),
        2
    ) AS data_quality_percentage

FROM silver.orders_validated;
```

Expected data quality percentage is **50%**.

This training pipeline uses full-table refreshes and retains the first occurrence of an order. A production implementation should define incremental ingestion, late-arriving corrections, deduplication precedence and retry handling.

---

# 30. BigQuery Integration with Looker Studio

Looker Studio is a business intelligence and visualization platform.

## Dashboard creation steps

1. Open [Looker Studio](https://lookerstudio.google.com/).
2. Create a blank report.
3. Select BigQuery as the connector.
4. Authorize access.
5. Select your GCP project.
6. Select the `gold` dataset.
7. Select `daily_city_revenue`.
8. Add the data source to the report.
9. Create dashboard visualizations.

## Recommended dashboard

| Visualization | Metric |
|---|---|
| Scorecard | Total revenue |
| Scorecard | Total orders |
| Scorecard | Average order value |
| Bar chart | City-wise revenue |
| Time-series chart | Daily revenue |
| Pie chart | City-wise order distribution |
| Date filter | Order date |
| Dropdown | City |

For overall average order value, use `SUM(total_revenue) / SUM(total_orders)` to avoid incorrect averages of daily averages.

---

# 31. BigQuery ML

BigQuery ML allows users to create and execute machine learning models using SQL.

## Common use cases

- Customer churn prediction.
- Sales forecasting.
- Fraud detection.
- Customer segmentation.
- Product recommendations.
- Demand forecasting.

## Example — Linear regression

The following is a syntax demonstration requiring suitable training data and access to BigQuery ML.

```sql
CREATE OR REPLACE MODEL retail.salary_model

OPTIONS (
    model_type = 'linear_reg',
    input_label_cols = ['salary']
) AS

SELECT
    department,
    city,
    salary
FROM retail.employees;
```

Evaluate the model:

```sql
SELECT *
FROM ML.EVALUATE(
    MODEL retail.salary_model,
    (
        SELECT
            department,
            city,
            salary
        FROM retail.employees
    )
);
```

Predict salary:

```sql
SELECT *
FROM ML.PREDICT(
    MODEL retail.salary_model,
    (
        SELECT
            'IT' AS department,
            'Bengaluru' AS city
    )
);
```

The six-row employee dataset is insufficient for meaningful model training or evaluation. Production models require representative training data and separate evaluation data.

---

# 32. BigQuery Integration with Other GCP Services

| GCP service | Integration with BigQuery |
|---|---|
| Cloud Storage | File ingestion and data lake |
| Pub/Sub | Event streaming |
| Dataflow | Batch and streaming transformations |
| Dataproc | Spark-based data processing |
| Cloud Composer | Apache Airflow orchestration |
| Dataform | SQL transformations and dependencies |
| Datastream | Change data capture |
| Cloud Run | Application and API integration |
| Cloud Scheduler | Scheduled workflow triggering |
| Looker Studio | Reporting and dashboards |
| Vertex AI | Advanced machine learning |
| Cloud Logging | Audit and operational logs |
| Cloud Monitoring | Metrics and alerts |
| Cloud KMS | Customer-managed encryption keys |

---

# 33. BigQuery vs Other Data Platforms

## 33.1 BigQuery vs Cloud SQL vs Spanner

| Feature | BigQuery | Cloud SQL | Spanner |
|---|---|---|---|
| Primary purpose | Analytics | Relational applications | Distributed transactional applications |
| Workload | OLAP | OLTP | OLTP |
| Scaling | Distributed analytical compute | Instance-based | Horizontal |
| Frequent row updates | Less suitable | Suitable | Suitable |
| Large aggregations | Excellent | Limited by instance resources | Workload dependent |
| Example | Sales analytics | Employee portal | Global banking application |

## 33.2 BigQuery vs Databricks vs Snowflake

| Feature | BigQuery | Databricks | Snowflake |
|---|---|---|---|
| Core orientation | Cloud data warehouse | Lakehouse and data engineering | Cloud data platform |
| Processing | Google distributed SQL engine | Spark and Photon | Virtual warehouses |
| Primary languages | SQL, Python integration | Python, SQL, Scala | SQL and Snowpark |
| Storage | BigQuery-managed and external | Delta Lake and other formats | Managed and external |
| Machine learning | BigQuery ML | MLflow and ML tools | Snowpark ML |
| Compute management | Serverless and reservations | Serverless and clusters | Virtual warehouses and serverless features |
| Typical strength | Serverless analytics | Engineering and ML pipelines | Enterprise SQL analytics |

## 33.3 AWS to GCP service mapping

| AWS service | Closest GCP equivalent |
|---|---|
| Amazon Redshift | BigQuery |
| Amazon S3 | Cloud Storage |
| Amazon Athena | BigQuery external tables |
| AWS Glue ETL | Dataflow / Dataproc |
| Amazon Kinesis Data Streams | Pub/Sub |
| AWS Lambda | Cloud Run functions |
| Amazon MWAA | Cloud Composer |
| Amazon QuickSight | Looker Studio |
| AWS DMS | Datastream |
| Amazon SageMaker | Vertex AI |

These mappings describe comparable use cases. The services differ in architecture and feature coverage.

---

# 34. Frequently Asked BigQuery Interview Questions

### Q1. Why is BigQuery called serverless?

Google manages infrastructure provisioning, maintenance and distributed execution. Users focus on data, SQL and workload configuration.

### Q2. Can BigQuery be used as an application database?

BigQuery supports DML and transactions, but high-frequency, low-latency transactional applications generally benefit from databases such as Cloud SQL or Spanner.

### Q3. What is a slot?

A virtual unit of computational capacity used to execute BigQuery workloads.

### Q4. What is partition pruning?

The process of eliminating irrelevant partitions before reading data.

### Q5. What is block pruning?

The process of skipping storage blocks based on clustered column metadata and query filters.

### Q6. Does LIMIT reduce BigQuery cost?

It does not guarantee lower bytes processed. Column selection and effective partition filters are more reliable optimization techniques.

### Q7. How do you remove duplicate records?

```sql
SELECT *
FROM bronze.orders_raw
QUALIFY ROW_NUMBER() OVER (
    PARTITION BY order_id
    ORDER BY source_row DESC
) = 1;
```

This example retains the latest source row.

### Q8. How do you implement incremental loading?

- Identify new and modified records.
- Load records into staging.
- Validate and deduplicate records.
- Execute MERGE.
- Update the processing watermark after success.
- Record audit metrics.

### Q9. How do you optimize a slow BigQuery query?

Investigate:

- Bytes processed.
- Partition pruning.
- Clustering effectiveness.
- Execution stages.
- Shuffle volume.
- Data skew.
- Join cardinality.
- Slot contention.
- Repeated computation.

### Q10. How would you recover accidentally modified data?

Use time travel to access the historical table state and restore it into a separate table. Validate the recovered records before replacing production data.

### Q11. What is the difference between a logical view and a materialized view?

A logical view stores the query definition. A materialized view additionally stores computed results to improve eligible query performance.

### Q12. What happens when two source records match the same target record during MERGE?

An update or delete MERGE can fail when multiple source rows match a target row. Deduplicate the source using a deterministic business rule.

### Q13. How do you handle malformed CSV records?

Load raw values into staging, use `SAFE_CAST`, apply validation rules and route invalid records into a rejection table.

### Q14. How do you reduce BigQuery costs for a frequently refreshed dashboard?

Use aggregated tables, partition filters, eligible materialized views, appropriate caching and BI Engine where suitable.

### Q15. How would you design a production real-time analytics pipeline?

Use Pub/Sub for event ingestion, Dataflow for transformation and validation, BigQuery for analytical storage, and Looker Studio for reporting. Include monitoring, duplicate handling, retries and a rejected-event destination.

---

# 35. Recommended Training Schedule

| Session | Topics | Duration |
|---|---|---:|
| 1 | Introduction, OLTP vs OLAP, architecture | 2 hours |
| 2 | Resource hierarchy, tables and data types | 2 hours |
| 3 | SQL, joins, CTEs and window functions | 3 hours |
| 4 | Nested data, ARRAY, STRUCT and UNNEST | 2 hours |
| 5 | GCS ingestion and external tables | 2 hours |
| 6 | Partitioning, clustering and optimization | 3 hours |
| 7 | MERGE, views, procedures and time travel | 2 hours |
| 8 | IAM, governance and security | 2 hours |
| 9 | Pricing, monitoring and troubleshooting | 2 hours |
| 10 | Streaming, orchestration and integrations | 2 hours |
| 11 | End-to-end retail analytics project | 3 hours |
| 12 | BigQuery ML and interview preparation | 2 hours |
| **Total** | **Theory and practical training** | **27 hours** |

**Practical note:** The SQL examples are designed for GoogleSQL and have not been executed against a live GCP project. The expected outputs are calculated from the supplied sample data. Billing-dependent exercises are identified separately.
