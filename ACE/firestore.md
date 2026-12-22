# Google Cloud Firestore — Detailed Notes

These notes cover **Firestore from fundamentals to advanced concepts**, including NoSQL databases, architecture, data modelling, CRUD operations, Python integration, indexing, transactions, security, pricing, performance optimization and an end-to-end industry project.

---

# 1. Introduction to Firestore

## 1.1 What is Firestore?

Cloud Firestore, also known as Firestore, is a fully managed, serverless, scalable, document-oriented NoSQL database provided by Google Cloud Platform (GCP).

It is designed to store, retrieve and synchronize application data with low latency.

Firestore is commonly used for developing modern web applications, mobile applications, real-time applications and serverless backends.

Unlike relational databases, Firestore organizes data into **collections and documents**.

### Real-world example

Consider an e-commerce application like Amazon.

The application needs to maintain:

- Customer profiles.
- Product information.
- Shopping carts.
- Wishlists.
- Customer orders.
- Delivery status.
- Product reviews.
- Customer notifications.

Whenever a customer adds a product to their shopping cart, the application needs to store that information immediately.

Firestore can serve as the operational database for such application workloads.

## 1.2 Key features of Firestore

| Feature | Description |
|---|---|
| Serverless | No database server provisioning |
| Fully managed | Google manages infrastructure and maintenance |
| NoSQL | Flexible document-based data storage |
| Real-time synchronization | Applications receive updates when data changes |
| Automatic scaling | Automatically handles changing workloads |
| Strong consistency | Reads reflect completed writes by default |
| ACID transactions | Supports atomic and consistent operations |
| Offline support | Supported client SDKs can cache data locally |
| High availability | Supports regional and multi-region deployments |
| Automatic indexing | Standard edition automatically creates many single-field indexes |
| Security | IAM and Firebase Security Rules |
| SDK support | Python, Java, JavaScript, Go and others |
| Flexible schema | Documents can have different fields |

---

# 2. Why Do We Need Firestore?

Traditional relational databases require a predefined schema and typically organize data into related tables.

Modern applications often require:

- Frequently changing data structures.
- Real-time updates.
- Rapid application development.
- High scalability.
- Low-latency data access.
- Mobile and web synchronization.
- Flexible hierarchical data.

Firestore provides these capabilities through a document-oriented data model.

## 2.1 Traditional database example

Suppose we store customer information in a relational database.

**Customers table**

| Customer ID | Name | Email |
|---|---|---|
| 101 | Rahul | rahul@example.com |
| 102 | Priya | priya@example.com |

**Address table**

| Address ID | Customer ID | City | State |
|---|---|---|---|
| 1 | 101 | Bengaluru | Karnataka |
| 2 | 102 | Delhi | Delhi |

To retrieve customer and address information together, we generally perform a JOIN.

```sql
SELECT
    c.customer_id,
    c.name,
    c.email,
    a.city,
    a.state
FROM customers c
JOIN address a
    ON c.customer_id = a.customer_id;
```

## 2.2 Firestore example

Firestore can store related customer information inside a single document.

```json
{
  "customer_id": 101,
  "name": "Rahul",
  "email": "rahul@example.com",
  "address": {
    "city": "Bengaluru",
    "state": "Karnataka",
    "pincode": "560076"
  },
  "active": true
}
```

The application can retrieve the entire customer profile using one document read.

This approach is particularly useful when related information is frequently accessed together.

---

# 3. SQL vs NoSQL Databases

## 3.1 What is SQL?

SQL databases organize data into structured tables containing rows and columns.

Examples:

- MySQL
- PostgreSQL
- Oracle
- SQL Server
- Cloud SQL
- Spanner

## 3.2 What is NoSQL?

NoSQL databases support alternative data models such as documents, key-value pairs, wide-column families and graphs.

Examples:

- Firestore
- MongoDB
- DynamoDB
- Bigtable
- Cassandra
- Redis

## 3.3 SQL vs NoSQL comparison

| Parameter | SQL | NoSQL |
|---|---|---|
| Data structure | Tables | Documents, keys, graphs, etc. |
| Schema | Generally predefined | Often flexible |
| Relationships | Foreign keys and joins | Embedding and references |
| Scaling | Depends on database | Often designed for horizontal scaling |
| Query language | SQL | Database-specific APIs or query languages |
| Complex joins | Commonly supported | Varies by database |
| Transactions | Commonly supported | Depends on database |
| Example | Cloud SQL | Firestore |

## 3.4 Types of NoSQL databases

| Type | Data model | Examples | Use case |
|---|---|---|---|
| Key-value | Key and value | Redis, DynamoDB | Sessions and caching |
| Document | JSON-like documents | Firestore, MongoDB | Customer profiles |
| Wide-column | Column families | Bigtable, Cassandra | IoT and telemetry |
| Graph | Nodes and relationships | Neo4j | Social networks |

Firestore belongs to the **Document Database** category.

---

# 4. Firestore Architecture

## 4.1 High-level architecture

```mermaid
flowchart TD
    A["Web application"] --> D["Firebase Client SDK"]
    B["Mobile application"] --> D
    C["Backend application"] --> E["Server Client SDK"]
    D --> F["Firebase Authentication and Security Rules"]
    E --> G["Google Cloud IAM"]
    F --> H["Cloud Firestore"]
    G --> H
    H --> I["Document storage"]
    H --> J["Indexes"]
    H --> K["Real-time listeners"]
    H --> L["Distributed replicas"]
```

## 4.2 Architectural components

### A. Client SDK

Client SDKs allow applications to interact with Firestore.

Supported platforms include:

- Android
- iOS
- JavaScript
- Flutter

Client SDKs support capabilities such as real-time listeners and offline data access.

### B. Server SDK

Server SDKs allow trusted backend applications to interact with Firestore.

Common languages include:

- Python
- Java
- Node.js
- Go
- C#
- PHP
- Ruby

Examples of backend applications:

- Spring Boot applications.
- Python Flask APIs.
- Cloud Run services.
- Cloud Run functions.
- Scheduled data processing jobs.

### C. Authentication and authorization

Firestore supports two important authorization mechanisms.

| Access method | Authorization mechanism |
|---|---|
| Web application using Firebase SDK | Firebase Security Rules |
| Mobile application using Firebase SDK | Firebase Security Rules |
| Python server application | Google Cloud IAM |
| Java backend application | Google Cloud IAM |
| Cloud Run service account | Google Cloud IAM |

**Important:** Server client libraries bypass Firebase Security Rules and use IAM permissions. This distinction is critical when designing secure applications. [firebase.google.com](https://firebase.google.com/docs/firestore/security/get-started?utm_source=chatgpt.com)

### D. Distributed storage

Firestore automatically distributes and replicates data across underlying infrastructure.

Google manages:

- Storage allocation.
- Data replication.
- Infrastructure maintenance.
- Failure recovery.
- Automatic scaling.

### E. Indexing engine

Firestore uses indexes to locate documents efficiently.

Indexes allow Firestore to retrieve matching data without scanning every document for typical indexed queries.

### F. Real-time synchronization engine

Firestore maintains active listeners for supported queries and documents.

When relevant data changes, connected applications receive updated results.

---

# 5. Firestore Editions and Database Modes

Firestore has different editions and compatibility options.

## 5.1 Standard edition and Enterprise edition

| Feature | Standard edition | Enterprise edition |
|---|---|---|
| Primary focus | General application development | Advanced enterprise workloads |
| Firestore Native mode | Supported | Supported |
| MongoDB compatibility | No | Available |
| Query capabilities | Core operations | Advanced capabilities depending on mode |
| Indexing | Automatic single-field indexes by default | More explicit index management |
| Pricing | Operation-based model | Enterprise billing model |

## 5.2 Firestore Native mode

Designed for applications using Firestore APIs and SDKs.

Features include:

- Collections and documents.
- Real-time listeners.
- Offline synchronization through supported client SDKs.
- Firebase integration.
- Transactions.
- Security Rules.

## 5.3 Firestore in Datastore mode

Designed for workloads using the Google Cloud Datastore API.

It supports the Datastore data model, including entities, kinds and properties.

## 5.4 Firestore with MongoDB compatibility

Provides MongoDB-compatible application access using Enterprise edition.

It is useful when organizations want to migrate compatible MongoDB workloads to Google-managed infrastructure.

Google maintains separate feature and API compatibility information for these editions and modes. [firebase.google.com](https://firebase.google.com/docs/firestore/editions?utm_source=chatgpt.com)

**For all practical labs in these notes, we will use Firestore Standard edition in Native mode.**

---

# 6. Firestore Data Model

Understanding the data model is the most important part of learning Firestore.

Firestore organizes data using:

1. Database
2. Collections
3. Documents
4. Fields
5. Subcollections

## 6.1 Resource hierarchy

```mermaid
flowchart TD
    A["GCP Project"] --> B["Firestore Database"]
    B --> C["Customers Collection"]
    B --> D["Products Collection"]
    B --> E["Orders Collection"]
    C --> F["Customer 101"]
    C --> G["Customer 102"]
    F --> H["Name, Email and Address"]
    F --> I["Orders Subcollection"]
    I --> J["Order 1001"]
    I --> K["Order 1002"]
```

## 6.2 Database

A database is the top-level container for Firestore data.

The default database is identified as:

```text
(default)
```

A GCP project can contain multiple Firestore databases.

For example:

```text
(default)
development
testing
production
```

Organizations commonly use separate GCP projects for stronger development, testing and production isolation.

## 6.3 Collection

A collection is a group of documents.

Examples:

```text
customers
employees
products
orders
payments
```

A collection is conceptually similar to a table in a relational database.

Collections do not directly contain fields. They contain documents.

## 6.4 Document

A document is an individual record containing fields and values.

Example path:

```text
customers/C101
```

Document data:

```json
{
  "name": "Rahul",
  "age": 28,
  "city": "Bengaluru",
  "salary": 85000,
  "active": true
}
```

A document is conceptually similar to a row in a relational database.

A Firestore Standard edition document has a maximum size of **1 MiB**.

## 6.5 Fields

Fields are individual key-value pairs inside a document.

| Field | Value | Type |
|---|---|---|
| name | Rahul | String |
| age | 28 | Integer |
| active | true | Boolean |
| salary | 85000 | Integer |
| city | Bengaluru | String |

## 6.6 Subcollection

A subcollection is a collection located underneath a document.

Example:

```text
customers/C101/orders/O1001
```

Here:

| Component | Type |
|---|---|
| customers | Collection |
| C101 | Document |
| orders | Subcollection |
| O1001 | Document |

Firestore paths alternate between collections and documents. [firebase.google.com](https://firebase.google.com/docs/firestore/data-model?utm_source=chatgpt.com)

### Important behaviour

Deleting a parent document does not automatically delete documents stored inside its subcollections.

For example, deleting:

```text
customers/C101
```

does not automatically delete:

```text
customers/C101/orders/O1001
```

This must be handled separately.

---

# 7. Firestore vs Relational Database Terminology

| Relational database | Firestore |
|---|---|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| Primary key | Document ID |
| Nested object | Map |
| Child table | Subcollection |
| Foreign key | Reference or stored ID |
| JOIN | Usually handled through data modelling or application logic |
| INSERT | Create or set |
| UPDATE | Update |
| DELETE | Delete |
| SELECT | Get or query |

---

# 8. Firestore Supported Data Types

| Data type | Description | Example |
|---|---|---|
| String | Text information | Rahul |
| Integer | Whole number | 100 |
| Double | Floating-point number | 99.95 |
| Boolean | True or false | true |
| Timestamp | Date and time | Server timestamp |
| Null | Missing value | null |
| Array | List of values | ["Java", "Python"] |
| Map | Nested data | Address details |
| Reference | Reference to a document | customers/C101 |
| GeoPoint | Geographic coordinates | Latitude and longitude |
| Bytes | Binary information | Encoded data |
| Vector | Numerical embeddings | Similarity search |

## Example document

```json
{
  "employee_id": "E101",
  "name": "Rahul",
  "age": 29,
  "salary": 85000,
  "active": true,
  "skills": [
    "Python",
    "GCP",
    "Terraform"
  ],
  "address": {
    "city": "Bengaluru",
    "state": "Karnataka",
    "pincode": "560076"
  },
  "manager": null
}
```

### Important considerations

- Arrays can contain multiple supported value types.
- Arrays cannot directly contain another array.
- Maps support nested fields.
- Large files should generally be stored in Cloud Storage.
- Store file references or URLs in Firestore.
- Monetary values are commonly stored as integer minor units, such as paise, to avoid floating-point precision errors.

---

# 9. Schema-Less Architecture

Firestore uses a flexible schema.

Documents within the same collection can contain different fields.

### Employee 101

```json
{
  "name": "Rahul",
  "department": "IT",
  "salary": 80000
}
```

### Employee 102

```json
{
  "name": "Priya",
  "department": "HR",
  "salary": 60000,
  "experience": 5,
  "location": "Delhi"
}
```

Both documents can exist inside the same collection.

## Advantages

- Easy schema evolution.
- Faster development.
- Flexible application requirements.
- Easier handling of semi-structured data.

## Disadvantages

- Inconsistent field names.
- Inconsistent data types.
- Missing mandatory fields.
- More application-level validation.
- Potentially complicated queries.

### Industry best practice

Although Firestore supports flexible schemas, production applications should define and validate a consistent logical schema.

---

# 10. Hands-on Lab 1 — Create a Firestore Database

## Objective

Create a Firestore database and manually perform document operations.

## Step 1. Open Google Cloud Console

Visit [Google Cloud Console](https://console.cloud.google.com/).

## Step 2. Create a project

1. Open the project selector.
2. Click **New Project**.
3. Enter the project name `Firestore Training`.
4. Click **Create**.
5. Select the newly created project.

## Step 3. Open Firestore

Search for **Firestore** in the GCP console.

Direct link — [Firestore Console](https://console.cloud.google.com/firestore).

## Step 4. Create database

Use the following configuration for the training environment.

| Configuration | Value |
|---|---|
| Database ID | (default) |
| Edition | Standard |
| Mode | Native |
| Location type | Regional |
| Location | asia-south1 — Mumbai |
| Security | Restrictive or production rules |
| Encryption | Google-managed encryption |

Click **Create Database**.

Choose the database location carefully. An existing database's location cannot be changed in place. [firebase.google.com](https://firebase.google.com/docs/firestore/locations?utm_source=chatgpt.com)

## Step 5. Create a collection

1. Open the Firestore database.
2. Select the data explorer.
3. Click **Start collection** or **Add collection**.
4. Enter the collection ID.

```text
employees
```

## Step 6. Create a document

Document ID:

```text
E101
```

Add the following fields.

| Field name | Type | Value |
|---|---|---|
| name | String | Rahul |
| department | String | IT |
| salary | Number | 80000 |
| city | String | Bengaluru |
| experience | Number | 5 |
| active | Boolean | true |

Click **Save**.

## Step 7. Create additional documents

| Document ID | Name | Department | Salary | City | Experience |
|---|---|---|---:|---|---:|
| E102 | Priya | HR | 60000 | Delhi | 4 |
| E103 | Aman | IT | 90000 | Mumbai | 6 |
| E104 | Neha | Finance | 75000 | Bengaluru | 5 |
| E105 | Rohit | Sales | 65000 | Chennai | 3 |

Set `active` to true for each document.

---

# 11. Hands-on Lab 2 — Connect Firestore Using Python

## Objective

Connect a Python application to Firestore and perform CRUD operations.

## 11.1 Prerequisites

- GCP project.
- Firestore database.
- Python 3.
- Google Cloud CLI.
- Appropriate IAM permissions.

You can use Google Cloud Shell for this lab.

## Step 1. Open Cloud Shell

Click the **Activate Cloud Shell** icon in the Google Cloud Console.

Verify the active project.

```bash
gcloud config get-value project
```

Set the correct project.

```bash
gcloud config set project YOUR_PROJECT_ID
```

## Step 2. Enable Firestore API

```bash
gcloud services enable firestore.googleapis.com
```

## Step 3. Create a Python environment

```bash
mkdir -p firestore-lab
cd firestore-lab

python3 -m venv .venv

source .venv/bin/activate
```

## Step 4. Install the Firestore library

```bash
python -m pip install --upgrade google-cloud-firestore
```

## Step 5. Authentication

Cloud Shell normally provides credentials automatically after authorization.

When working from a local development machine, configure Application Default Credentials.

```bash
gcloud auth application-default login
```

## Step 6. Configure the project ID

```bash
export GOOGLE_CLOUD_PROJECT="$(gcloud config get-value project)"
```

## Step 7. Create a Python connection script

Create a file named `connection.py`.

```python
import os

from google.cloud import firestore

project_id = os.environ["GOOGLE_CLOUD_PROJECT"]

db = firestore.Client(
    project=project_id,
    database="(default)"
)

collections = list(db.collections())

print("Firestore connection successful")

for collection in collections:
    print(collection.id)
```

Execute:

```bash
python connection.py
```

Expected output:

```text
Firestore connection successful
employees
```

The API request verifies that the application can access Firestore.

---

# 12. CRUD Operations in Firestore

CRUD stands for:

- Create
- Read
- Update
- Delete

Use the following initialization at the beginning of each independent Python program.

```python
import os

from google.cloud import firestore
from google.cloud.firestore_v1.base_query import FieldFilter

db = firestore.Client(
    project=os.environ["GOOGLE_CLOUD_PROJECT"]
)
```

## 12.1 CREATE — Insert a document

```python
employee = {
    "name": "Rahul",
    "department": "IT",
    "salary": 80000,
    "city": "Bengaluru",
    "experience": 5,
    "active": True
}

db.collection("employees").document("E101").set(employee)

print("Employee saved successfully")
```

### Explanation

| Code | Purpose |
|---|---|
| db.collection("employees") | References the collection |
| document("E101") | References a specific document |
| set(employee) | Creates or replaces the document |

## 12.2 Insert with automatic document ID

```python
employee = {
    "name": "Sneha",
    "department": "Engineering",
    "salary": 95000
}

update_time, doc_ref = db.collection(
    "employees"
).add(employee)

print("Generated document ID:", doc_ref.id)
```

Firestore generates a unique, scattered document ID.

## 12.3 READ — Retrieve a specific document

```python
doc_ref = db.collection("employees").document("E101")

doc = doc_ref.get()

if doc.exists:
    print(doc.to_dict())
else:
    print("Employee not found")
```

Expected output:

```python
{
    "name": "Rahul",
    "department": "IT",
    "salary": 80000,
    "city": "Bengaluru",
    "experience": 5,
    "active": True
}
```

## 12.4 Read all documents

```python
employees = db.collection("employees").stream()

for employee in employees:
    print(employee.id, employee.to_dict())
```

Firestore charges applicable document reads even when the application only prints part of each document.

Avoid unrestricted collection reads on large production datasets.

## 12.5 UPDATE — Modify existing document

```python
db.collection("employees").document("E101").update({
    "salary": 90000,
    "experience": 6
})

print("Employee updated successfully")
```

Only the specified fields are modified.

## 12.6 DELETE — Remove a document

Create a temporary training document.

```python
temp_ref = db.collection("employees").document("TEMP001")

temp_ref.set({
    "name": "Temporary Employee"
})

temp_ref.delete()

print("Temporary document deleted")
```

## 12.7 Difference between set(), add(), create() and update()

| Method | Behaviour |
|---|---|
| set() | Creates or replaces a document |
| set(merge=True) | Creates or merges specified fields |
| add() | Creates a document with an automatic ID by default |
| create() | Creates a document and fails if it already exists |
| update() | Updates fields and fails if the document does not exist |
| get() | Retrieves a document |
| delete() | Deletes a document |

### Merge example

```python
db.collection("employees").document("E101").set(
    {
        "designation": "Senior Engineer"
    },
    merge=True
)
```

Existing fields remain available.

---

# 13. Firestore Query Operations

Firestore Standard edition Native mode uses SDK-based queries for typical application access.

## 13.1 Prepare sample data

Run this script before practising queries.

```python
employees = {
    "E101": {
        "name": "Rahul",
        "department": "IT",
        "salary": 80000,
        "city": "Bengaluru",
        "experience": 5,
        "skills": ["Python", "GCP"]
    },
    "E102": {
        "name": "Priya",
        "department": "HR",
        "salary": 60000,
        "city": "Delhi",
        "experience": 4,
        "skills": ["Recruitment"]
    },
    "E103": {
        "name": "Aman",
        "department": "IT",
        "salary": 90000,
        "city": "Mumbai",
        "experience": 6,
        "skills": ["Java", "AWS"]
    },
    "E104": {
        "name": "Neha",
        "department": "Finance",
        "salary": 75000,
        "city": "Bengaluru",
        "experience": 5,
        "skills": ["Excel", "SQL"]
    },
    "E105": {
        "name": "Rohit",
        "department": "Sales",
        "salary": 65000,
        "city": "Chennai",
        "experience": 3,
        "skills": ["Marketing"]
    }
}

batch = db.batch()

for employee_id, data in employees.items():

    ref = db.collection(
        "employee_lab"
    ).document(employee_id)

    batch.set(ref, data)

batch.commit()

print("Sample data loaded")
```

## 13.2 Equality filter

SQL equivalent:

```sql
SELECT *
FROM employees
WHERE department = 'IT';
```

Firestore:

```python
query = db.collection("employee_lab").where(
    filter=FieldFilter("department", "==", "IT")
)

for doc in query.stream():
    print(doc.id, doc.to_dict())
```

Expected result:

| Employee | Department | Salary |
|---|---|---:|
| Rahul | IT | 80000 |
| Aman | IT | 90000 |

## 13.3 Greater-than filter

```python
query = db.collection("employee_lab").where(
    filter=FieldFilter("salary", ">", 75000)
)

for doc in query.stream():
    print(doc.to_dict())
```

## 13.4 Multiple conditions

```python
query = (
    db.collection("employee_lab")
    .where(
        filter=FieldFilter("department", "==", "IT")
    )
    .where(
        filter=FieldFilter("salary", ">", 80000)
    )
)

for doc in query.stream():
    print(doc.to_dict())
```

Expected result:

```text
Aman — 90000
```

This query may require a composite index.

## 13.5 IN operator

```python
query = db.collection("employee_lab").where(
    filter=FieldFilter(
        "city",
        "in",
        ["Bengaluru", "Delhi"]
    )
)

for doc in query.stream():
    print(doc.to_dict())
```

## 13.6 Array contains

Find employees who know Python.

```python
query = db.collection("employee_lab").where(
    filter=FieldFilter(
        "skills",
        "array_contains",
        "Python"
    )
)

for doc in query.stream():
    print(doc.to_dict())
```

## 13.7 ORDER BY

```python
query = db.collection("employee_lab").order_by(
    "salary",
    direction=firestore.Query.DESCENDING
)

for doc in query.stream():
    print(doc.to_dict())
```

## 13.8 LIMIT

Find the top three highest-paid employees.

```python
query = (
    db.collection("employee_lab")
    .order_by(
        "salary",
        direction=firestore.Query.DESCENDING
    )
    .limit(3)
)

for doc in query.stream():
    print(doc.to_dict())
```

Expected output:

| Employee | Salary |
|---|---:|
| Aman | 90000 |
| Rahul | 80000 |
| Neha | 75000 |

## 13.9 Supported query operators

| Operator | Meaning |
|---|---|
| == | Equal |
| != | Not equal |
| > | Greater than |
| >= | Greater than or equal |
| < | Less than |
| <= | Less than or equal |
| in | Matches one of several values |
| not-in | Excludes specified values |
| array_contains | Array contains a value |
| array_contains_any | Array contains any specified value |

Firestore imposes restrictions on certain combinations of operators and disjunctions. [firebase.google.com](https://firebase.google.com/docs/firestore/query-data/queries?utm_source=chatgpt.com)

---

# 14. Firestore Indexing

## 14.1 What is an index?

An index is an additional data structure that helps a database locate information efficiently.

Consider a book containing 1,000 pages.

Without an index, you may need to search through many pages to find a particular topic.

With an index, you can directly locate the relevant pages.

Firestore uses indexes to efficiently execute supported queries.

## 14.2 Types of indexes

### A. Single-field index

A single-field index is created on an individual document field.

Example:

```python
query = db.collection("employee_lab").where(
    filter=FieldFilter("salary", ">", 70000)
)
```

Standard edition automatically maintains many single-field indexes.

### B. Composite index

A composite index combines multiple fields.

Example:

```python
query = (
    db.collection("employee_lab")
    .where(
        filter=FieldFilter("department", "==", "IT")
    )
    .order_by(
        "salary",
        direction=firestore.Query.DESCENDING
    )
)
```

This query can require an index containing:

| Field | Index order |
|---|---|
| department | Ascending |
| salary | Descending |

### C. Vector index

Vector indexes support nearest-neighbour searches over numerical embeddings.

Use cases include:

- Semantic product search.
- Similar document retrieval.
- Recommendation systems.

## 14.3 Create a composite index

1. Open Firestore.
2. Select **Indexes**.
3. Select **Composite indexes**.
4. Click **Create index**.
5. Enter collection ID `employee_lab`.
6. Add the `department` field in ascending order.
7. Add the `salary` field in descending order.
8. Select collection query scope.
9. Create the index.
10. Wait for the index to become ready.

When an index is missing, Firestore often returns an error containing a link to create the required index. [firebase.google.com](https://firebase.google.com/docs/firestore/query-data/index-overview?utm_source=chatgpt.com)

## 14.4 Indexing disadvantages

Every additional index can increase:

- Storage consumption.
- Write latency.
- Index maintenance.
- Overall cost.

Unnecessary indexing should be avoided for large text fields and fields that are never queried.

---

# 15. Nested Objects, Arrays and Subcollections

## 15.1 Nested map

Store an employee address inside a document.

```python
ref = db.collection("employee_lab").document("E101")

ref.update({
    "address": {
        "city": "Bengaluru",
        "state": "Karnataka",
        "pincode": "560076"
    }
})
```

Update only the nested city field.

```python
ref.update({
    "address.city": "Mysuru"
})
```

Dot notation preserves other nested address fields.

## 15.2 Array operations

### Add a value to an array

```python
ref.update({
    "skills": firestore.ArrayUnion(["Terraform"])
})
```

### Remove a value

```python
ref.update({
    "skills": firestore.ArrayRemove(["GCP"])
})
```

### Increment a numeric value

```python
ref.update({
    "salary": firestore.Increment(5000)
})
```

### Add server timestamp

```python
ref.update({
    "updated_at": firestore.SERVER_TIMESTAMP
})
```

### Remove an individual field

```python
ref.update({
    "experience": firestore.DELETE_FIELD
})
```

## 15.3 Create a subcollection

```python
customer_ref = db.collection(
    "customers"
).document("C101")

customer_ref.set({
    "name": "Rahul",
    "city": "Bengaluru"
})

customer_ref.collection(
    "orders"
).document("O1001").set({
    "product": "Laptop",
    "amount": 65000,
    "status": "Delivered"
})
```

Document path:

```text
customers/C101/orders/O1001
```

## 15.4 Read subcollection documents

```python
orders = (
    db.collection("customers")
    .document("C101")
    .collection("orders")
    .stream()
)

for order in orders:
    print(order.id, order.to_dict())
```

## 15.5 Collection group query

Suppose multiple customers have an `orders` subcollection.

```text
customers/C101/orders/O1001
customers/C102/orders/O1002
customers/C103/orders/O1003
```

Retrieve delivered orders across all collections named `orders`.

```python
query = db.collection_group("orders").where(
    filter=FieldFilter(
        "status",
        "==",
        "Delivered"
    )
)

for order in query.stream():
    print(order.reference.path)
    print(order.to_dict())
```

Filtered collection group queries require appropriate collection group indexes.

### Nested map vs subcollection

| Feature | Nested map | Subcollection |
|---|---|---|
| Stored inside parent document | Yes | No |
| Counts toward parent document size | Yes | No |
| Read with parent | Yes | No |
| Independent querying | Limited to parent queries | Supported |
| Suitable for | Address, preferences | Orders, messages, reviews |
| Growing data | Less suitable | More suitable |

---

# 16. Firestore Data Modelling

Data modelling determines how information should be organized based on application access patterns.

## 16.1 Embedding

Store related data inside the same document.

```json
{
  "order_id": "O1001",
  "customer": {
    "id": "C101",
    "name": "Rahul"
  },
  "shipping_address": {
    "city": "Bengaluru",
    "pincode": "560076"
  },
  "total": 65000
}
```

### Advantages

- Fewer document reads.
- Simple retrieval.
- Useful for order-time snapshots.

### Disadvantages

- Duplicate data.
- Increasing document size.
- Additional updates when shared information changes.

## 16.2 Referencing

Store a customer ID inside an order document.

```json
{
  "order_id": "O1001",
  "customer_id": "C101",
  "amount": 65000
}
```

Customer details are maintained separately.

```text
customers/C101
```

The application retrieves the customer when required.

## 16.3 Denormalization

Denormalization intentionally duplicates selected information to improve read performance.

Example:

```json
{
  "order_id": "O1001",
  "customer_id": "C101",
  "customer_name": "Rahul",
  "product_id": "P101",
  "product_name": "Laptop",
  "amount": 65000
}
```

The order history page can display customer and product details without issuing additional reads.

## 16.4 Industry example — E-commerce data model

```mermaid
flowchart TD
    A["Firestore Database"] --> B["customers"]
    A --> C["products"]
    A --> D["orders"]
    A --> E["payments"]
    B --> F["C101"]
    F --> G["cart"]
    F --> H["wishlist"]
    C --> I["P101"]
    I --> J["reviews"]
    D --> K["O1001"]
    K --> L["order_items"]
    E --> M["PAY1001"]
```

### Recommended design decisions

| Requirement | Recommended approach |
|---|---|
| Customer address | Nested map |
| Customer preferences | Nested map |
| Customer skills | Small array |
| Product reviews | Subcollection |
| Chat messages | Subcollection |
| Product information | Top-level collection |
| Orders across customers | Top-level collection |
| Historical order price | Embedded snapshot |
| Product images | Cloud Storage references |

**Golden rule:** Design Firestore collections according to how the application reads and writes data.

---

# 17. Firestore Transactions

## 17.1 What is a transaction?

A transaction is a group of database operations that either succeed together or fail together.

Firestore supports ACID transactions.

| Property | Description |
|---|---|
| Atomicity | All operations succeed or all fail |
| Consistency | Transaction preserves the constraints implemented by the application |
| Isolation | Concurrent transactions behave consistently |
| Durability | Committed changes persist |

## 17.2 Real-world banking example

Suppose Rahul transfers ₹2,000 to Priya.

Initial balances:

| Customer | Balance |
|---|---:|
| Rahul | ₹10,000 |
| Priya | ₹5,000 |

Expected balances:

| Customer | Balance |
|---|---:|
| Rahul | ₹8,000 |
| Priya | ₹7,000 |

If the debit succeeds and the credit fails, the database becomes inconsistent.

A transaction prevents partial completion.

## 17.3 Hands-on transaction lab

This is a simplified training example using integer rupee values.

### Step 1. Create accounts

```python
accounts = db.collection("training_accounts")

accounts.document("A101").set({
    "name": "Rahul",
    "balance": 10000
})

accounts.document("A102").set({
    "name": "Priya",
    "balance": 5000
})
```

### Step 2. Execute transaction

```python
transaction = db.transaction()

sender_ref = accounts.document("A101")
receiver_ref = accounts.document("A102")


@firestore.transactional
def transfer_money(
    transaction,
    sender_ref,
    receiver_ref,
    amount
):

    if amount <= 0:
        raise ValueError("Amount must be positive")

    if sender_ref.path == receiver_ref.path:
        raise ValueError("Accounts must be different")

    sender = sender_ref.get(
        transaction=transaction
    )

    receiver = receiver_ref.get(
        transaction=transaction
    )

    if not sender.exists or not receiver.exists:
        raise ValueError("Account does not exist")

    sender_balance = sender.get("balance")
    receiver_balance = receiver.get("balance")

    if sender_balance < amount:
        raise ValueError("Insufficient balance")

    transaction.update(
        sender_ref,
        {"balance": sender_balance - amount}
    )

    transaction.update(
        receiver_ref,
        {"balance": receiver_balance + amount}
    )

    return "Transfer successful"


result = transfer_money(
    transaction,
    sender_ref,
    receiver_ref,
    2000
)

print(result)
```

### Step 3. Verify balances

```python
for account in accounts.stream():
    print(account.id, account.to_dict())
```

Expected result:

```text
A101  Rahul  8000
A102  Priya  7000
```

## 17.4 Important transaction rules

- Perform transaction reads before writes.
- Firestore can automatically retry transactions.
- Transaction callbacks may run multiple times.
- Avoid sending emails or external payment requests inside transaction callbacks.
- Client transactions fail when the client is offline.
- Design production operations to handle duplicate requests using idempotency keys.

Firestore automatically manages transaction conflict handling and retries within configured limits. [firebase.google.com](https://firebase.google.com/docs/firestore/manage-data/transactions?utm_source=chatgpt.com)

---

# 18. Batched Writes

Batched writes allow multiple write operations to execute atomically without requiring transactional reads.

## Example

An organization wants to create three employee documents together.

```python
batch = db.batch()

employees = db.collection("batch_employees")

batch.set(
    employees.document("E201"),
    {
        "name": "Amit",
        "salary": 70000
    }
)

batch.set(
    employees.document("E202"),
    {
        "name": "Ravi",
        "salary": 75000
    }
)

batch.set(
    employees.document("E203"),
    {
        "name": "Pooja",
        "salary": 85000
    }
)

batch.commit()

print("All records inserted successfully")
```

If any write operation fails, the atomic batch fails.

## Transactions vs batched writes

| Feature | Transaction | Batched write |
|---|---|---|
| Atomic operations | Yes | Yes |
| Reads inside operation | Yes | No |
| Conditional updates based on reads | Yes | No |
| Automatic conflict retry | Yes, within limits | No equivalent read-conflict mechanism |
| Offline execution | No | Supported by applicable client SDKs |
| Use case | Inventory management | Multiple independent writes |

---

# 19. Real-Time Listeners

One of Firestore's most useful capabilities is real-time data synchronization.

## 19.1 Traditional polling

An application repeatedly requests updated information from a database.

For example, a delivery application checks the order status every five seconds.

This can lead to unnecessary requests.

## 19.2 Firestore real-time listener

An application registers a listener on a document or query.

Whenever relevant data changes, Firestore delivers updated results.

```mermaid
sequenceDiagram
    participant U as Customer App
    participant F as Firestore
    participant D as Delivery App
    U->>F: Register order listener
    F-->>U: Current order status
    D->>F: Update to Shipped
    F-->>U: Shipped
    D->>F: Update to Delivered
    F-->>U: Delivered
```

## 19.3 Python real-time listener lab

Create `listener.py`.

```python
import os
import time

from google.cloud import firestore

db = firestore.Client(
    project=os.environ["GOOGLE_CLOUD_PROJECT"]
)

doc_ref = db.collection(
    "live_orders"
).document("O1001")


def on_snapshot(
    doc_snapshot,
    changes,
    read_time
):
    for doc in doc_snapshot:
        print(
            "Updated order:",
            doc.to_dict(),
            flush=True
        )


watch = doc_ref.on_snapshot(on_snapshot)

print("Listening for order updates...")

try:
    while True:
        time.sleep(1)

except KeyboardInterrupt:
    watch.unsubscribe()

    print("Listener stopped")
```

Execute:

```bash
python listener.py
```

Open another Cloud Shell terminal or use the Firestore console.

Create or update the document:

```python
db.collection("live_orders").document("O1001").set({
    "product": "Laptop",
    "status": "Order Placed"
})
```

Update the status:

```python
db.collection("live_orders").document("O1001").update({
    "status": "Shipped"
})
```

Update again:

```python
db.collection("live_orders").document("O1001").update({
    "status": "Delivered"
})
```

The listener receives the changes automatically.

### Industry use cases

- WhatsApp-style messaging.
- Food delivery tracking.
- Live order updates.
- Multiplayer application state.
- Real-time notifications.
- Collaborative applications.

Real-time listeners can generate billable document reads as matching data changes. Detach listeners when they are no longer needed. [firebase.google.com](https://firebase.google.com/docs/firestore/query-data/listen?utm_source=chatgpt.com)

---

# 20. Offline Data Synchronization

Firestore client SDKs support offline access on Android, Apple platforms and web applications.

## How it works

1. The application reads data from Firestore.
2. The SDK maintains a local cache.
3. Internet connectivity is lost.
4. The user continues working with cached information.
5. Supported local writes are queued.
6. Internet connectivity returns.
7. Firestore synchronizes pending changes.

```mermaid
flowchart TD
    A["Mobile application"] --> B["Local Firestore cache"]
    B --> C{"Internet available?"}
    C -->|Yes| D["Synchronize with Firestore"]
    C -->|No| E["Queue supported writes"]
    E --> F["Connectivity restored"]
    F --> D
```

### Example

A field sales employee visits a remote village without internet connectivity.

The employee enters customer information into a mobile application.

The data is stored locally and synchronized when connectivity returns.

### Important points

- Persistent offline caching is enabled by default on Android and Apple platforms.
- Web persistent caching requires explicit configuration.
- Multiple changes to the same document generally follow last-write-wins synchronization.
- Server-side Python SDKs do not provide the same offline persistence behaviour. [firebase.google.com](https://firebase.google.com/docs/firestore/manage-data/enable-offline?utm_source=chatgpt.com)


---

# 21. Firestore Security and IAM

Firestore security is an important interview and production topic.

## 21.1 Google Cloud IAM roles

| Role | Role ID | Purpose |
|---|---|---|
| Datastore Owner | roles/datastore.owner | Broad administrative access |
| Datastore User | roles/datastore.user | Application data read/write access |
| Datastore Viewer | roles/datastore.viewer | Read-only access |
| Datastore Index Admin | roles/datastore.indexAdmin | Manage indexes |
| Datastore Import Export Admin | roles/datastore.importExportAdmin | Manage import and export operations |

The role names contain `datastore` because Firestore shares underlying IAM permission naming with Datastore.

## 21.2 Firebase Security Rules

Security Rules control access from Firebase mobile and web clients.

### Scenario 1. Deny all client access

```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    match /{document=**} {
      allow read, write: if false;
    }

  }
}
```

This is suitable when the database is accessed exclusively through trusted backend services using IAM.

### Scenario 2. Allow users to access their own profile

```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    match /users/{userId} {

      allow read: if request.auth != null
                  && request.auth.uid == userId;

      allow create, update:
          if request.auth != null
          && request.auth.uid == userId
          && request.resource.data.keys()
              .hasOnly(['name', 'city']);

      allow delete: if false;

    }

  }
}
```

### Scenario 3. Allow customers to read their own orders

```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    match /orders/{orderId} {

      allow read: if request.auth != null
                  && resource.data.customer_id
                     == request.auth.uid;

      allow write: if false;
    }

  }
}
```

In this example, a trusted backend creates and modifies orders.

### Important concept

**Firestore Security Rules are not query filters.**

If a user is only permitted to access their own orders, the client query must constrain results to that user's ID. Firestore rejects queries that could return unauthorized documents. [firebase.google.com](https://firebase.google.com/docs/firestore/security/rules-query?utm_source=chatgpt.com)

## 21.3 Security best practices

- Implement least privilege.
- Use service accounts for backend workloads.
- Avoid hardcoded service account keys.
- Use Application Default Credentials.
- Validate client-submitted fields.
- Protect sensitive fields from unauthorized updates.
- Restrict administrative access.
- Use separate development and production projects.
- Test Security Rules using the Firestore emulator.
- Enable appropriate audit logging.

---

# 22. Firestore Pricing

Firestore pricing depends on the selected edition, database location and resource usage.

Standard edition charges commonly include:

- Document reads.
- Document writes.
- Document deletes.
- Index entry reads for applicable queries.
- Data storage.
- Network transfer.
- Backup and recovery features.

## 22.1 Free quota

Firestore Standard edition provides the following free quota for one eligible database per project.

| Resource | Free quota |
|---|---:|
| Stored data | 1 GiB |
| Document reads | 50,000 per day |
| Document writes | 20,000 per day |
| Document deletes | 20,000 per day |
| Outbound data transfer | 10 GiB per month |

Daily quotas reset around midnight Pacific time. Certain features, including backups, point-in-time recovery and TTL deletes, require billing. [firebase.google.com](https://firebase.google.com/docs/firestore/quotas?utm_source=chatgpt.com)

## 22.2 Pricing calculation example

Suppose an application has:

- 10,000 daily active users.
- Each user reads 20 documents.
- Each user writes 5 documents.
- Each user deletes 1 document.

| Operation | Calculation | Daily operations |
|---|---|---:|
| Reads | 10,000 × 20 | 200,000 |
| Writes | 10,000 × 5 | 50,000 |
| Deletes | 10,000 × 1 | 10,000 |

Assuming the complete daily free quota is available:

| Operation | Total | Free | Billable |
|---|---:|---:|---:|
| Reads | 200,000 | 50,000 | 150,000 |
| Writes | 50,000 | 20,000 | 30,000 |
| Deletes | 10,000 | 20,000 | 0 |

Additional index reads, storage and network charges may apply.

Use the [Firestore pricing page](https://cloud.google.com/firestore/pricing) for location-specific pricing.

## 22.3 Important cost considerations

### Example 1 — Reading a collection

If a query returns 1,000 documents, the application generally incurs 1,000 document reads, plus any applicable index entry charges.

### Example 2 — Empty query

A query returning zero results can still incur a minimum charge of one document read.

### Example 3 — Real-time listeners

A listener initially retrieves matching documents and can incur additional reads as results change.

### Example 4 — Pagination

Using offsets can incur charges for skipped documents.

Cursor-based pagination is generally more efficient.

---

# 23. Pagination in Firestore

Suppose an application contains one million products.

Retrieving all products simultaneously would create performance and cost problems.

Pagination retrieves a small number of documents at a time.

## 23.1 First page

```python
collection = db.collection("employee_lab")

first_query = (
    collection
    .order_by("salary")
    .limit(2)
)

first_page = list(first_query.stream())

for doc in first_page:
    print(doc.id, doc.to_dict())
```

## 23.2 Next page

```python
if first_page:

    last_document = first_page[-1]

    next_query = (
        collection
        .order_by("salary")
        .start_after(last_document)
        .limit(2)
    )

    for doc in next_query.stream():
        print(doc.id, doc.to_dict())
```

### Benefits

- Reduced document reads.
- Faster application response.
- Lower memory consumption.
- Improved user experience.
- Better cost management.

---

# 24. Firestore Limitations and Quotas

Important Standard edition limits include:

| Resource | Limit |
|---|---:|
| Maximum document size | 1 MiB |
| Maximum subcollection depth | 100 |
| Maximum field name size | 1,500 bytes |
| Maximum document ID size | 1,500 bytes |
| Maximum map or array nesting depth | 20 |
| Maximum API request size | 10 MiB |
| Maximum transaction duration | 270 seconds |
| Transaction idle timeout | 60 seconds |
| Maximum index entries per document | 40,000 |
| Maximum indexed field value size | 1,500 bytes |

Values larger than the indexed field value limit can be truncated in indexes, potentially producing inconsistent query results involving those values.

Consult the [official Firestore quotas](https://firebase.google.com/docs/firestore/quotas) before production design. [firebase.google.com](https://firebase.google.com/docs/firestore/quotas?utm_source=chatgpt.com)

---

# 25. Firestore Performance Optimization

## 25.1 Avoid sequential document IDs

Potentially problematic at high write rates:

```text
Order000001
Order000002
Order000003
Order000004
```

Sequential document IDs can concentrate writes in a narrow key range, creating hotspots.

Use automatically generated document IDs where suitable.

```python
doc_ref = db.collection("orders").document()

print(doc_ref.id)
```

## 25.2 Avoid large documents

A document containing thousands of growing order records will eventually face document size and update contention problems.

Use subcollections or separate collections for continuously growing data.

## 25.3 Reduce unnecessary indexes

Disable unnecessary indexing for:

- Large descriptions.
- Raw JSON payloads.
- Large arrays that are never queried.
- Unqueried timestamp fields.
- Large unqueried maps.

## 25.4 Avoid excessive updates to a single document

Suppose an e-commerce platform stores the total number of orders in one document.

```json
{
  "total_orders": 1000000
}
```

Thousands of concurrent updates to this document can cause contention.

Consider distributed counters.

## 25.5 Distributed counters

Instead of maintaining one counter, distribute increments across multiple documents.

```mermaid
flowchart TD
    A["Incoming counter updates"] --> B["Shard 1"]
    A --> C["Shard 2"]
    A --> D["Shard 3"]
    A --> E["Shard 4"]
    B --> F["Aggregate total"]
    C --> F
    D --> F
    E --> F
```

Each incoming operation updates one shard.

The total is calculated by summing the shards.

## 25.6 Follow the 500/50/5 rule

Google recommends gradually increasing traffic to new collections or narrow document ranges.

- Start at approximately 500 operations per second.
- Increase traffic by 50%.
- Wait five minutes between increases.

| Time | Recommended approximate operations/sec |
|---|---:|
| 0 minutes | 500 |
| 5 minutes | 750 |
| 10 minutes | 1,125 |
| 15 minutes | 1,688 |
| 20 minutes | 2,531 |

This is a workload ramp-up recommendation rather than a fixed database throughput limit. [firebase.google.com](https://firebase.google.com/docs/firestore/best-practices?utm_source=chatgpt.com)

---

# 26. Firestore Backup and Disaster Recovery

Firestore provides multiple mechanisms for protecting data.

## 26.1 Managed backups

Managed backups preserve database data and indexes at scheduled points in time.

Common schedules include daily and weekly backups.

## 26.2 Point-in-time recovery — PITR

PITR helps recover from accidental changes and deletions.

When enabled, Firestore can retain historical versions for up to seven days.

## 26.3 Managed export to Cloud Storage

Example command:

```bash
gcloud firestore export \
    gs://YOUR_BACKUP_BUCKET/firestore-backups/export-001
```

Export selected collections:

```bash
gcloud firestore export \
    gs://YOUR_BACKUP_BUCKET/firestore-backups/export-002 \
    --collection-ids=employees,products
```

Import into an isolated recovery database or project:

```bash
gcloud firestore import \
    gs://YOUR_BACKUP_BUCKET/firestore-backups/export-002 \
    --database=RECOVERY_DATABASE_ID
```

Managed exports and imports require appropriate IAM permissions, compatible storage locations and billing.

Validate recovery using an isolated environment because importing can overwrite documents with matching IDs.

---

# 27. Firestore Integration with Other GCP Services

```mermaid
flowchart TD
    A["Web and mobile applications"] --> B["Firebase Authentication"]
    B --> C["Cloud Firestore"]
    D["Cloud Run APIs"] --> C
    C --> E["Eventarc"]
    E --> F["Cloud Run functions"]
    F --> G["Notifications"]
    F --> H["Pub/Sub"]
    C --> I["Analytics export pipeline"]
    I --> J["BigQuery"]
    J --> K["Looker Studio"]
    D --> L["Cloud Storage"]
```

| GCP service | Integration use case |
|---|---|
| Cloud Run | Backend REST APIs |
| Cloud Run functions | Event-driven processing |
| Eventarc | Route database change events |
| Cloud Storage | Store images and documents |
| Firebase Authentication | User authentication |
| Pub/Sub | Asynchronous messaging |
| BigQuery | Historical analytics |
| Looker Studio | Reporting dashboards |
| Cloud Logging | Application and audit logs |
| Cloud Monitoring | Performance monitoring |
| Secret Manager | Application secrets |
| Cloud Scheduler | Scheduled processing |

---

# 28. Firestore vs BigQuery vs Cloud SQL vs Bigtable

This is one of the most important topics for GCP interviews and cloud architect certification.

| Feature | Firestore | BigQuery | Cloud SQL | Bigtable |
|---|---|---|---|---|
| Database type | Document NoSQL | Data warehouse | Relational | Wide-column NoSQL |
| Primary workload | Operational applications | OLAP | OLTP | High-throughput operational data |
| Data model | Documents | Columnar tables | Relational tables | Row keys and column families |
| Complex joins | Limited in Core operations | Excellent | Excellent | No native relational joins |
| Real-time listeners | Yes | No equivalent client listeners | No equivalent client listeners | No equivalent client listeners |
| Offline mobile support | Yes | No | No | No |
| Scaling | Automatic | Serverless analytical scaling | Instance-based | Distributed clusters |
| Main use case | Mobile applications | Analytics | Business applications | IoT and telemetry |

## When to choose which database?

| Business requirement | Recommended service |
|---|---|
| Chat application | Firestore |
| Shopping cart | Firestore |
| Customer profile | Firestore |
| Real-time delivery status | Firestore |
| Monthly sales analytics | BigQuery |
| Data warehouse | BigQuery |
| Traditional ERP application | Cloud SQL |
| Globally distributed relational application | Spanner |
| Massive IoT time-series ingestion | Bigtable |
| In-memory caching | Memorystore |
| Images and videos | Cloud Storage |

---

# 29. Firestore vs AWS DynamoDB

Since both are managed NoSQL databases, they are frequently compared during cloud interviews.

| Feature | Firestore | DynamoDB |
|---|---|---|
| Cloud provider | GCP | AWS |
| Data model | Document | Key-value and document |
| Organization | Collections and documents | Tables and items |
| Primary identifier | Document path | Partition key and optional sort key |
| Secondary indexes | Single-field and composite | GSI and LSI |
| Real-time client listeners | Built-in | Requires additional integration |
| Change processing | Eventarc triggers | DynamoDB Streams |
| Offline mobile SDK | Native Firebase capability | Additional tooling |
| Transactions | Supported | Supported |
| Maximum item/document size | 1 MiB in Standard | 400 KiB |
| Scaling | Managed automatically | On-demand or provisioned |
| Application security | IAM and Security Rules | IAM and application authorization |

---

# 30. End-to-End Industry Project — E-commerce Order Management

## 30.1 Business requirement

Develop a backend database for an e-commerce application.

The application must:

1. Maintain customer information.
2. Maintain product inventory.
3. Place customer orders.
4. Validate available stock.
5. Prevent negative inventory.
6. Update inventory atomically.
7. Track order status.
8. Retrieve customer order history.
9. Handle duplicate order requests.
10. Support downstream analytics.

## 30.2 Solution architecture

```mermaid
flowchart TD
    A["Customer application"] --> B["Cloud Run REST API"]
    B --> C["Validate customer and product"]
    C --> D["Firestore transaction"]
    D --> E["Update product inventory"]
    D --> F["Create order document"]
    F --> G["Eventarc"]
    G --> H["Notification service"]
    G --> I["Analytics pipeline"]
    I --> J["BigQuery"]
    J --> K["Looker Studio"]
```

## 30.3 Database design

| Collection | Document ID | Purpose |
|---|---|---|
| shop_customers | C101 | Customer information |
| shop_products | P101 | Product and inventory |
| shop_orders | O1001 | Order information |

## Step 1. Create project script

Create a file named `retail_project.py`.

```python
import os

from google.cloud import firestore
from google.cloud.firestore_v1.base_query import FieldFilter

db = firestore.Client(
    project=os.environ["GOOGLE_CLOUD_PROJECT"]
)

customers = db.collection("shop_customers")
products = db.collection("shop_products")
orders = db.collection("shop_orders")
```

## Step 2. Insert sample data

Append the following code.

```python
customer_data = {
    "C101": {
        "name": "Rahul",
        "city": "Bengaluru",
        "active": True
    },
    "C102": {
        "name": "Priya",
        "city": "Delhi",
        "active": True
    }
}

product_data = {
    "P101": {
        "name": "Laptop",
        "price_inr": 65000,
        "stock": 10
    },
    "P102": {
        "name": "Mobile",
        "price_inr": 25000,
        "stock": 20
    },
    "P103": {
        "name": "Headphones",
        "price_inr": 2000,
        "stock": 50
    }
}

for customer_id, data in customer_data.items():

    ref = customers.document(customer_id)

    if not ref.get().exists:
        ref.create(data)

for product_id, data in product_data.items():

    ref = products.document(product_id)

    if not ref.get().exists:
        ref.create(data)

print("Sample data initialized")
```

## Step 3. Create transactional order function

```python
@firestore.transactional
def place_order(
    transaction,
    order_id,
    customer_id,
    product_id,
    quantity
):

    if type(quantity) is not int or quantity <= 0:
        raise ValueError("Invalid quantity")

    customer_ref = customers.document(customer_id)
    product_ref = products.document(product_id)
    order_ref = orders.document(order_id)

    existing_order = order_ref.get(
        transaction=transaction
    )

    if existing_order.exists:

        existing = existing_order.to_dict()

        if (
            existing["customer_id"] != customer_id
            or existing["product_id"] != product_id
            or existing["quantity"] != quantity
        ):
            raise ValueError("Order ID conflict")

        return "Order already processed"

    customer = customer_ref.get(
        transaction=transaction
    )

    product = product_ref.get(
        transaction=transaction
    )

    if not customer.exists:
        raise ValueError("Customer not found")

    if not customer.get("active"):
        raise ValueError("Customer inactive")

    if not product.exists:
        raise ValueError("Product not found")

    product_info = product.to_dict()

    available_stock = product_info["stock"]

    if available_stock < quantity:
        raise ValueError("Insufficient inventory")

    total_amount = (
        product_info["price_inr"] * quantity
    )

    transaction.update(
        product_ref,
        {
            "stock": available_stock - quantity,
            "updated_at": firestore.SERVER_TIMESTAMP
        }
    )

    transaction.create(
        order_ref,
        {
            "customer_id": customer_id,
            "customer_name": customer.get("name"),
            "city": customer.get("city"),
            "product_id": product_id,
            "product_name": product_info["name"],
            "unit_price_inr": product_info["price_inr"],
            "quantity": quantity,
            "total_amount_inr": total_amount,
            "status": "PLACED",
            "created_at": firestore.SERVER_TIMESTAMP
        }
    )

    return "Order placed successfully"
```

### Explanation

The transaction:

- Validates the quantity.
- Checks whether the order already exists.
- Validates the customer.
- Validates the product.
- Checks available stock.
- Calculates the total amount.
- Decreases inventory.
- Creates the order document.
- Commits both changes atomically.

## Step 4. Place customer orders

```python
sample_orders = [
    ("O1001", "C101", "P101", 2),
    ("O1002", "C102", "P102", 1),
    ("O1003", "C101", "P103", 3)
]

for order in sample_orders:

    result = place_order(
        db.transaction(),
        *order
    )

    print(order[0], result)
```

## Step 5. Execute the project

```bash
python retail_project.py
```

Expected first-run output:

```text
Sample data initialized
O1001 Order placed successfully
O1002 Order placed successfully
O1003 Order placed successfully
```

## Step 6. Validate inventory

```python
for product in products.stream():

    data = product.to_dict()

    print(
        data["name"],
        data["stock"]
    )
```

Expected result:

| Product | Initial stock | Ordered | Remaining |
|---|---:|---:|---:|
| Laptop | 10 | 2 | 8 |
| Mobile | 20 | 1 | 19 |
| Headphones | 50 | 3 | 47 |

## Step 7. Retrieve customer order history

```python
query = orders.where(
    filter=FieldFilter(
        "customer_id",
        "==",
        "C101"
    )
)

for order in query.stream():

    data = order.to_dict()

    print(
        order.id,
        data["product_name"],
        data["quantity"],
        data["total_amount_inr"]
    )
```

Expected output:

| Order ID | Product | Quantity | Amount |
|---|---|---:|---:|
| O1001 | Laptop | 2 | ₹1,30,000 |
| O1003 | Headphones | 3 | ₹6,000 |

## Step 8. Calculate order value

```python
total_order_value = 0

for order in orders.stream():

    data = order.to_dict()

    total_order_value += data["total_amount_inr"]

print("Total order value:", total_order_value)
```

Expected output:

```text
Total order value: 161000
```

This is the placed order value. Recognized revenue should follow the organization's payment and fulfilment rules.

For large-scale historical analytics, export the data to BigQuery.

## Step 9. Update order status

```python
orders.document("O1001").update({
    "status": "SHIPPED",
    "updated_at": firestore.SERVER_TIMESTAMP
})
```

```python
orders.document("O1001").update({
    "status": "DELIVERED",
    "updated_at": firestore.SERVER_TIMESTAMP
})
```

## Step 10. Test insufficient inventory

```python
try:

    result = place_order(
        db.transaction(),
        "O1004",
        "C101",
        "P101",
        100
    )

    print(result)

except ValueError as error:

    print("Order rejected:", error)
```

Expected output:

```text
Order rejected: Insufficient inventory
```

## Step 11. Test duplicate order handling

```python
result = place_order(
    db.transaction(),
    "O1001",
    "C101",
    "P101",
    2
)

print(result)
```

Expected output:

```text
Order already processed
```

The inventory remains unchanged.

## Project validation summary

| Test case | Expected result |
|---|---|
| Valid order | Order created |
| Invalid customer | Rejected |
| Invalid product | Rejected |
| Negative quantity | Rejected |
| Insufficient inventory | Rejected |
| Duplicate order | No duplicate inventory deduction |
| Successful transaction | Order and inventory updated together |
| Total orders | 3 |
| Total order value | ₹1,61,000 |

---

# 31. Frequently Asked Firestore Interview Questions

## Q1. What is Firestore?

Firestore is a fully managed, serverless, document-oriented NoSQL database provided by Google Cloud. It supports scalable operational workloads, real-time synchronization, transactions and flexible data modelling.

## Q2. What is the difference between a collection and a document?

A collection groups documents. A document stores actual data as fields and values.

## Q3. What is the maximum size of a Firestore document?

The maximum document size in Firestore Standard edition is 1 MiB.

## Q4. Does Firestore support joins?

Firestore Core operations do not support traditional relational JOIN queries. Applications commonly use embedding, denormalization, references or additional document reads.

## Q5. Does Firestore support ACID transactions?

Yes. Firestore supports atomic transactions involving multiple documents.

## Q6. What happens when a parent document is deleted?

Its subcollection documents remain available until explicitly deleted.

## Q7. What is the difference between set() and update()?

`set()` creates or replaces a document. `update()` modifies specified fields and requires the document to exist.

## Q8. What is a composite index?

A composite index combines multiple fields to support queries involving certain combinations of filtering and sorting.

## Q9. What is a hotspot?

A hotspot occurs when excessive traffic is concentrated on a single document or narrow document key range, potentially increasing latency and contention.

## Q10. How do you prevent overselling inventory?

Use a transaction to read stock, validate the requested quantity, decrease inventory and create the order atomically.

## Q11. How do you prevent duplicate orders?

Use a unique idempotency key as the order identifier and verify its existence within the transaction.

## Q12. How do you reduce Firestore costs?

- Avoid unnecessary reads.
- Use pagination.
- Detach unused listeners.
- Reduce unnecessary indexes.
- Cache frequently accessed information where appropriate.
- Avoid repeatedly reading entire collections.
- Use BigQuery for large analytical workloads.

## Q13. What is the difference between IAM and Security Rules?

IAM controls trusted server access and Google Cloud identities. Firebase Security Rules control supported mobile and web client requests.

## Q14. How would you store millions of chat messages?

Use separate message documents within a conversation subcollection, apply pagination, use timestamps for ordering and avoid storing the entire chat history in a single document.

## Q15. When should you avoid Firestore?

Consider another database when the primary requirement involves:

- Complex relational joins.
- Large-scale historical analytics.
- Frequent full-table aggregations.
- Very large individual records.
- Highly relational business applications.
- Specialized high-throughput time-series workloads.

---

# 32. Recommended Training Schedule

| Session | Topics | Duration |
|---|---|---:|
| 1 | NoSQL fundamentals and Firestore introduction | 1.5 hours |
| 2 | Architecture, editions and data model | 1.5 hours |
| 3 | Database creation and console operations | 1 hour |
| 4 | Python integration and CRUD operations | 2 hours |
| 5 | Queries, indexing and pagination | 2 hours |
| 6 | Nested documents and data modelling | 1.5 hours |
| 7 | Transactions and batched writes | 2 hours |
| 8 | Real-time listeners and offline synchronization | 1.5 hours |
| 9 | Security Rules and IAM | 2 hours |
| 10 | Pricing, optimization and disaster recovery | 1.5 hours |
| 11 | End-to-end retail industry project | 3 hours |
| 12 | Architecture scenarios and interview preparation | 1.5 hours |
| **Total** | **Theory and practical training** | **21 hours** |

## Official learning resources

- [Firestore documentation](https://firebase.google.com/docs/firestore)
- [Firestore data model](https://firebase.google.com/docs/firestore/data-model)
- [Firestore quickstart](https://firebase.google.com/docs/firestore/quickstart)
- [Firestore best practices](https://firebase.google.com/docs/firestore/best-practices)
- [Firestore transactions](https://firebase.google.com/docs/firestore/manage-data/transactions)
- [Firestore pricing](https://cloud.google.com/firestore/pricing)
- [Firestore quotas](https://firebase.google.com/docs/firestore/quotas)

**Training note:** The practical exercises use Python and Firestore Standard edition in Native mode. The code and expected outputs are provided for classroom practice and have not been executed against a live GCP project.
