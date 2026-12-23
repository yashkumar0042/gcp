# Google Cloud Dataflow – Detailed Notes

**GCP Associate Cloud Engineer (ACE) | Theory + Architecture + Practical Labs**

## 1. What is Dataflow?

Google Cloud Dataflow is a fully managed, serverless data processing service used to process large volumes of data in both **batch and real-time streaming modes**.

It allows organizations to build data pipelines that read data from different sources, perform transformations and store processed data in destinations such as BigQuery, Cloud Storage and Bigtable.

Dataflow is built on the **Apache Beam** programming model. Google manages the underlying infrastructure, worker provisioning, scaling and resource management. [docs.cloud.google.com](https://docs.cloud.google.com/dataflow/docs/overview?utm_source=chatgpt.com)

### Real-world example

Consider an e-commerce company like Amazon receiving millions of orders every day.

The company wants to:

- Remove invalid orders.
- Identify duplicate transactions.
- Calculate total sales per city.
- Identify suspicious transactions.
- Generate real-time sales dashboards.
- Store processed data for historical analysis.

Dataflow can perform these transformations automatically.

## 2. Dataflow Architecture

```mermaid
flowchart TD
    A[Cloud Storage] --> D
    B[Pub/Sub] --> D
    C[Databases] --> D
    D[Dataflow Pipeline]
    D --> E[Data Validation]
    E --> F[Data Cleaning]
    F --> G[Transformation and Aggregation]
    G --> H[BigQuery]
    G --> I[Cloud Storage]
    G --> J[Bigtable]
    H --> K[Looker Dashboard]
```

### Architecture components

| Component | Responsibility |
|---|---|
| Source | Provides input data |
| Apache Beam | Defines processing logic |
| Dataflow Runner | Executes the Beam pipeline on GCP |
| Worker VMs | Perform actual data processing |
| Transformations | Clean, filter and aggregate data |
| Sink | Stores processed data |
| Cloud Monitoring | Monitors performance |
| Cloud Logging | Stores execution logs |

## 3. Why do we need Dataflow?

Suppose an organization receives 5 TB of transaction data daily.

Using a traditional server requires engineers to provision machines, configure processing frameworks, manage failures and manually increase capacity during peak workloads.

Dataflow automates much of this infrastructure management.

### Key features

| Feature | Description |
|---|---|
| Serverless | Google manages processing infrastructure |
| Autoscaling | Automatically adjusts worker capacity |
| Batch processing | Processes finite datasets |
| Stream processing | Processes continuously arriving records |
| Fault tolerance | Retries failed processing operations |
| Parallel processing | Distributes workloads across workers |
| Managed execution | Reduces infrastructure administration |
| Google Cloud integration | Connects with GCS, BigQuery and Pub/Sub |
| Templates | Runs predefined pipelines with minimal coding |

---

# 4. Batch Processing vs Streaming Processing

## 4.1 Batch Processing

Batch processing means collecting a finite amount of data and processing it together.

The pipeline finishes after processing all available input.

### Example

A bank generates transaction files throughout the day. At midnight, Dataflow processes these files and generates daily financial reports.

```mermaid
flowchart LR
    A[Daily CSV Files] --> B[Cloud Storage]
    B --> C[Dataflow Batch Job]
    C --> D[BigQuery]
    D --> E[Daily Report]
```

### Use cases

- Daily sales reports
- Monthly salary processing
- Historical data migration
- Log file processing
- Data warehouse loading
- Bulk CSV to JSON conversion

## 4.2 Streaming Processing

Streaming processing means continuously processing data as it arrives.

A streaming pipeline generally remains active until explicitly stopped or until it fails.

### Example

A payment application wants to detect suspicious transactions immediately after a customer makes a payment.

```mermaid
flowchart LR
    A[Payment Application] --> B[Pub/Sub]
    B --> C[Dataflow Streaming]
    C --> D[Fraud Detection]
    D --> E[BigQuery]
    D --> F[Alert System]
```

### Use cases

- Real-time fraud detection
- IoT sensor monitoring
- Live stock market analysis
- Website clickstream analysis
- Real-time application logs
- Live delivery tracking

### Batch vs Streaming comparison

| Parameter | Batch | Streaming |
|---|---|---|
| Data type | Bounded | Unbounded |
| Execution | Periodic or on demand | Continuous |
| Latency | Usually minutes or hours | Typically seconds or lower |
| Common source | Cloud Storage | Pub/Sub |
| Job completion | Finishes automatically | Usually stopped manually |
| Example | Daily sales report | Live sales dashboard |
| Billing duration | During execution | While running and consuming resources |

---

# 5. Apache Beam

Apache Beam is an open-source programming model used to define data processing pipelines.

Apache Beam defines what processing should happen, while Dataflow provides the managed environment that executes that processing.

### Supported SDKs

- Python
- Java
- Go

### Apache Beam architecture

```mermaid
flowchart TD
    A[Apache Beam Pipeline]
    A --> B[Direct Runner]
    A --> C[Dataflow Runner]
    A --> D[Apache Flink Runner]
    A --> E[Apache Spark Runner]
    B --> F[Local Execution]
    C --> G[Google Cloud]
```

### Important Apache Beam components

| Component | Description |
|---|---|
| Pipeline | Complete data processing workflow |
| PCollection | Distributed collection of data |
| PTransform | Operation performed on data |
| Runner | Execution environment |
| I/O Connector | Reads or writes data |
| ParDo | Performs custom processing on elements |
| DoFn | Defines processing logic for ParDo |

## 5.1 PCollection

A PCollection represents a distributed collection of records inside an Apache Beam pipeline.

It can contain bounded or unbounded data.

Example input:

```text
Rahul,5000
Amit,3000
Rahul,2000
Priya,4000
```

Each record can be processed independently across multiple workers.

## 5.2 PTransform

A PTransform performs an operation on an input PCollection and generates an output collection.

### Common transformations

| Transformation | Purpose |
|---|---|
| Map | Modify each record |
| FlatMap | Generate zero or multiple records |
| Filter | Remove unwanted records |
| GroupByKey | Group records by key |
| CombinePerKey | Aggregate values for each key |
| Count | Count elements |
| Distinct | Remove duplicate elements |
| Flatten | Combine multiple collections |
| ParDo | Execute custom business logic |

### Python example

```python
import apache_beam as beam

with beam.Pipeline() as pipeline:

    result = (
        pipeline
        | "Create Data" >> beam.Create([
            ("Rahul", 5000),
            ("Amit", 3000),
            ("Rahul", 2000),
            ("Priya", 4000)
        ])
        | "Calculate Sales" >> beam.CombinePerKey(sum)
        | "Display Results" >> beam.Map(print)
    )
```

### Expected output

```text
('Rahul', 7000)
('Amit', 3000)
('Priya', 4000)
```

The output order can vary because processing happens in parallel.

This example uses the local Direct Runner. To execute on Google Cloud, configure the Dataflow Runner.

---

# 6. ETL using Dataflow

ETL stands for Extract, Transform and Load.

| Stage | Description | Example |
|---|---|---|
| Extract | Read source data | Read CSV from GCS |
| Transform | Apply business logic | Remove invalid transactions |
| Load | Store processed data | Write into BigQuery |

### Example input

| Order ID | Customer | Amount | City |
|---|---|---:|---|
| 101 | Rahul | 5000 | Delhi |
| 102 | Amit | -500 | Mumbai |
| 103 | Priya | 3000 | Bengaluru |
| 101 | Rahul | 5000 | Delhi |
| 104 | Neha | 2000 | Delhi |

### Transformation rules

- Remove negative transaction amounts.
- Remove duplicate order IDs.
- Reject missing customer names.
- Calculate total sales per city.

### Expected output

| City | Total sales |
|---|---:|
| Delhi | 7000 |
| Bengaluru | 3000 |

### Production architecture

```mermaid
flowchart TD
    A[Raw CSV in Cloud Storage]
    A --> B[Dataflow]
    B --> C{Valid Record?}
    C -->|Yes| D[Remove Duplicates]
    C -->|No| E[Rejected Records Bucket]
    D --> F[Aggregate Sales]
    F --> G[BigQuery]
    G --> H[Looker Dashboard]
```

Keeping rejected records separately allows engineers to investigate and reprocess failed data.

---

# 7. Dataflow Workers and Autoscaling

## 7.1 What is a worker?

A worker is a compute instance that executes processing tasks assigned by Dataflow.

When a Dataflow job starts, Google provisions worker resources based on the pipeline configuration and workload.

For example, a 100 GB dataset might be distributed across five workers for parallel processing.

## 7.2 Horizontal Autoscaling

Horizontal autoscaling automatically increases or decreases the number of workers according to processing requirements.

Dataflow considers factors such as CPU utilization, available parallelism, remaining work and processing throughput. [docs.cloud.google.com](https://docs.cloud.google.com/dataflow/docs/horizontal-autoscaling?utm_source=chatgpt.com)

### Example

| Time | Incoming workload | Illustrative workers |
|---|---:|---:|
| 9 AM | 1,000 events/sec | 2 |
| 12 PM | 10,000 events/sec | 5 |
| 3 PM | 50,000 events/sec | 15 |
| 10 PM | 500 events/sec | 2 |

### Worker configuration

```bash
--num-workers=2
--max-workers=10
--worker-machine-type=n2-standard-2
```

| Parameter | Meaning |
|---|---|
| num-workers | Initial number of workers |
| max-workers | Maximum allowed workers |
| worker-machine-type | VM machine configuration |

These are supported options when launching classic templates. [docs.cloud.google.com](https://docs.cloud.google.com/sdk/gcloud/reference/dataflow/jobs/run?utm_source=chatgpt.com)

## 7.3 Dataflow Shuffle

Shuffle is the redistribution of data between workers during operations such as grouping, joining and aggregation.

For example:

| Worker | Input |
|---|---|
| Worker 1 | Delhi, 5000 |
| Worker 2 | Mumbai, 3000 |
| Worker 3 | Delhi, 2000 |

To calculate city-wise sales, records belonging to Delhi must be brought together.

After shuffle:

| City | Aggregated amount |
|---|---:|
| Delhi | 7000 |
| Mumbai | 3000 |

Dataflow Shuffle provides managed shuffle processing for batch pipelines.

## 7.4 Streaming Engine

Streaming Engine moves portions of streaming pipeline processing, including state management and data shuffling, from worker VMs into the managed Dataflow service.

Benefits include:

- Reduced worker resource requirements
- Improved scalability
- More flexible worker scaling
- Managed streaming state

---

# 8. Important Streaming Concepts

## 8.1 Windowing

Streaming data continuously arrives and has no predefined end.

Suppose management asks for total sales every five minutes. Dataflow needs to divide the continuous stream into smaller time intervals.

This technique is called **windowing**.

### Types of windows

| Window | Description | Example |
|---|---|---|
| Fixed/Tumbling | Non-overlapping intervals | Sales every 5 minutes |
| Sliding/Hopping | Overlapping intervals | Last 10 minutes of sales every 5 minutes |
| Session | Groups activity separated by inactivity | Website user sessions |
| Global | Places all elements in one logical window | Custom trigger-based processing |

### Fixed window example

| Window | Total sales |
|---|---:|
| 10:00–10:05 | ₹5,000 |
| 10:05–10:10 | ₹8,000 |
| 10:10–10:15 | ₹12,000 |

### Sliding window example

Window size is 10 minutes, sliding every 5 minutes.

| Window | Duration |
|---|---|
| Window 1 | 10:00–10:10 |
| Window 2 | 10:05–10:15 |
| Window 3 | 10:10–10:20 |

A transaction at 10:07 belongs to both Window 1 and Window 2.

### Session window example

A customer visits a shopping website at 10 AM, performs several activities and leaves at 10:10 AM.

The customer returns at 11 AM.

With a 30-minute inactivity threshold, these activities belong to two separate sessions.

## 8.2 Event Time vs Processing Time

| Concept | Meaning |
|---|---|
| Event time | When the actual event occurred |
| Processing time | When Dataflow processed the event |

Example:

- Transaction occurred at 10:00 AM.
- Network delay occurred.
- Dataflow processed it at 10:05 AM.

Event time is 10:00 AM, while processing time is 10:05 AM.

## 8.3 Watermark

A watermark is an estimate of how far processing has progressed in event time.

It helps Dataflow determine when most or all expected records for a time window have arrived.

## 8.4 Late Data

A record is considered late when it belongs to a window whose end has already been passed by the watermark.

Apache Beam allows developers to configure how long late records can still be accepted.

## 8.5 Triggers

Triggers determine when aggregated results should be emitted.

For example:

- Every five minutes.
- After receiving 1,000 records.
- When the watermark passes the window end.
- When additional late records arrive.

These concepts allow streaming pipelines to balance result accuracy and processing latency. [docs.cloud.google.com](https://docs.cloud.google.com/dataflow/docs/concepts/streaming-pipelines?utm_source=chatgpt.com)

## 8.6 Exactly-once vs At-least-once

| Feature | Exactly-once | At-least-once |
|---|---|---|
| Processing guarantee | Prevents duplicate effects within guaranteed processing boundaries | Duplicate processing is possible |
| Performance overhead | Generally higher | Potentially lower |
| Use case | Financial aggregation | Application telemetry |
| Dataflow default | Yes | Optional for streaming |

Exactly-once processing does not automatically prevent duplicate external API calls or duplicate business records already present in the source. External writes should support safe retries. [docs.cloud.google.com](https://docs.cloud.google.com/dataflow/docs/overview?utm_source=chatgpt.com)

---

# 9. Dataflow Templates

Dataflow templates are reusable, predefined pipelines that allow users to execute processing jobs by providing runtime parameters.

They are particularly important for the ACE examination because administrators can launch pipelines without writing Apache Beam code.

### Common Dataflow templates

| Template | Use case |
|---|---|
| Word Count | Count occurrences of words |
| Cloud Storage to BigQuery | Load files into BigQuery |
| Pub/Sub to BigQuery | Real-time data ingestion |
| Pub/Sub to Cloud Storage | Archive streaming messages |
| BigQuery to Cloud Storage | Export BigQuery data |
| JDBC to BigQuery | Load relational database data |

### Classic vs Flex Templates

| Feature | Classic Template | Flex Template |
|---|---|---|
| Packaging | Serialized pipeline graph | Container image and specification |
| Pipeline graph | Created during template creation | Created during launch |
| Custom dependencies | Less flexible | More flexible |
| Runtime customization | Limited | Extensive |
| Container support | No custom launcher container required | Container-based |
| CLI command | `gcloud dataflow jobs run` | `gcloud dataflow flex-template run` |

---

# 10. Dataflow IAM and Security

Dataflow uses different identities for job submission, infrastructure management and data processing.

## Important IAM roles

| IAM role | Purpose |
|---|---|
| `roles/dataflow.admin` | Manage Dataflow resources |
| `roles/dataflow.developer` | Create and manage Dataflow jobs |
| `roles/dataflow.viewer` | View jobs |
| `roles/dataflow.worker` | Execute worker tasks |
| `roles/iam.serviceAccountUser` | Allow job submitter to use a service account |
| `roles/storage.objectViewer` | Read GCS objects |
| `roles/storage.objectAdmin` | Manage GCS objects |
| `roles/bigquery.dataEditor` | Write BigQuery data |
| `roles/pubsub.subscriber` | Consume Pub/Sub messages |

## Dataflow service agent

Google-managed identity responsible for infrastructure operations.

```text
service-PROJECT_NUMBER@dataflow-service-producer-prod.iam.gserviceaccount.com
```

## Worker service account

Identity used by worker VMs to access source and destination resources.

The default worker identity is generally the Compute Engine default service account.

```text
PROJECT_NUMBER-compute@developer.gserviceaccount.com
```

Google recommends using a dedicated user-managed worker service account. The job submitter also needs permission to act as that account. [docs.cloud.google.com](https://docs.cloud.google.com/dataflow/docs/concepts/security-and-permissions?hl=en\&utm_source=chatgpt.com)

### Security best practices

- Follow least privilege.
- Use dedicated worker service accounts.
- Avoid unnecessary public IP addresses.
- Configure Private Google Access for private workers accessing Google APIs.
- Use Cloud KMS when customer-managed encryption is required.
- Restrict access to temporary storage.
- Enable appropriate audit logging.

---

# 11. Practical Lab 1 – Dataflow Batch Processing

## Objective

Read a text file from Cloud Storage, count individual words using a Google-provided Dataflow template and store the results in Cloud Storage.

```mermaid
flowchart LR
    A[Input Text File] --> B[Cloud Storage]
    B --> C[Dataflow Word Count]
    C --> D[Output Files in GCS]
```

**Prerequisites:** A billing-enabled project, permissions to create the lab resources and a usable VPC network. Dataflow workers and storage incur charges.

## Method 1 – Google Cloud Console

### Step 1. Enable APIs

Navigate to **APIs & Services → Library**.

Enable:

- Dataflow API
- Compute Engine API
- Cloud Storage API
- IAM API

### Step 2. Create a Cloud Storage bucket

Navigate to **Cloud Storage → Buckets → Create**.

| Setting | Value |
|---|---|
| Bucket name | `your-project-id-dataflow-lab` |
| Location type | Region |
| Region | `us-central1` |
| Storage class | Standard |
| Access control | Uniform |
| Public access prevention | Enforced |

Choose a globally unique bucket name.

### Step 3. Create an input file

Create a file named `input.txt`.

```text
google cloud dataflow
google cloud
dataflow apache beam
google dataflow
```

Upload it inside the bucket under the `input/` prefix.

### Step 4. Create a worker service account

Navigate to **IAM & Admin → Service Accounts → Create service account**.

| Setting | Value |
|---|---|
| Name | dataflow-worker |
| Project role | Dataflow Worker |
| Bucket-level role | Storage Object Admin |

Grant yourself Service Account User on the worker account if required.

### Step 5. Create a Dataflow job

Navigate to **Dataflow → Jobs → Create job from template**.

Configure the following.

| Parameter | Value |
|---|---|
| Job name | `wordcount-lab` |
| Regional endpoint | `us-central1` |
| Template | Word Count |
| Input file | `gs://YOUR_BUCKET/input/input.txt` |
| Output prefix | `gs://YOUR_BUCKET/output/result` |
| Temporary location | `gs://YOUR_BUCKET/temp/` |
| Worker service account | `dataflow-worker@PROJECT_ID.iam.gserviceaccount.com` |
| Maximum workers | 2 |

Click **Run job**.

### Step 6. Monitor execution

Open **Dataflow → Jobs → wordcount-lab**.

Observe:

- Execution graph
- Job status
- Worker utilization
- Processing stages
- Job logs
- Execution duration

### Step 7. Verify output

After the job reaches **Succeeded**, open the Cloud Storage `output/` location.

Expected combined output across the generated files:

```text
google: 3
cloud: 2
dataflow: 3
apache: 1
beam: 1
```

The Word Count template may generate multiple output files because processing is distributed. [docs.cloud.google.com](https://docs.cloud.google.com/dataflow/docs/sample-template?utm_source=chatgpt.com)

---

## Method 2 – Google Cloud CLI

Run the following commands in Cloud Shell. This is an alternative way to complete the same lab.

### Step 1. Configure environment variables

```bash
export PROJECT_ID="$(gcloud config get-value project)"
export REGION="us-central1"
export BUCKET="${PROJECT_ID}-df-$(date +%s)"
export JOB_NAME="wordcount-$(date +%s)"
export SA_NAME="dataflow-worker"
export SA_EMAIL="${SA_NAME}@${PROJECT_ID}.iam.gserviceaccount.com"

echo "$PROJECT_ID"
echo "$BUCKET"
```

### Step 2. Enable APIs

```bash
gcloud services enable \
  dataflow.googleapis.com \
  compute.googleapis.com \
  storage.googleapis.com \
  iam.googleapis.com
```

### Step 3. Create a bucket

```bash
gcloud storage buckets create "gs://${BUCKET}" \
  --location="${REGION}" \
  --uniform-bucket-level-access \
  --public-access-prevention
```

### Step 4. Create and upload sample data

```bash
cat > input.txt <<'EOF'
google cloud dataflow
google cloud
dataflow apache beam
google dataflow
EOF
```

```bash
gcloud storage cp input.txt \
  "gs://${BUCKET}/input/input.txt"
```

Verify the uploaded file.

```bash
gcloud storage cat \
  "gs://${BUCKET}/input/input.txt"
```

### Step 5. Create a service account

Skip creation if the service account already exists.

```bash
gcloud iam service-accounts create "${SA_NAME}" \
  --display-name="Dataflow Worker"
```

### Step 6. Assign permissions

```bash
gcloud projects add-iam-policy-binding "${PROJECT_ID}" \
  --member="serviceAccount:${SA_EMAIL}" \
  --role="roles/dataflow.worker"
```

```bash
gcloud storage buckets add-iam-policy-binding \
  "gs://${BUCKET}" \
  --member="serviceAccount:${SA_EMAIL}" \
  --role="roles/storage.objectAdmin"
```

If your Cloud Shell user needs permission to use this worker account:

```bash
gcloud iam service-accounts add-iam-policy-binding \
  "${SA_EMAIL}" \
  --member="user:$(gcloud config get-value account)" \
  --role="roles/iam.serviceAccountUser"
```

### Step 7. Execute the Dataflow job

```bash
gcloud dataflow jobs run "${JOB_NAME}" \
  --gcs-location="gs://dataflow-templates/latest/Word_Count" \
  --region="${REGION}" \
  --service-account-email="${SA_EMAIL}" \
  --staging-location="gs://${BUCKET}/temp" \
  --num-workers=1 \
  --max-workers=2 \
  --parameters="inputFile=gs://${BUCKET}/input/input.txt,output=gs://${BUCKET}/output/result"
```

The command follows Google's classic Word Count template example and supported CLI options. [docs.cloud.google.com](https://docs.cloud.google.com/dataflow/docs/sample-template?utm_source=chatgpt.com)

### Step 8. List jobs

```bash
gcloud dataflow jobs list \
  --region="${REGION}"
```

### Step 9. Get job details

```bash
JOB_ID=$(gcloud dataflow jobs list \
  --region="${REGION}" \
  --filter="name=${JOB_NAME}" \
  --format="value(id)" \
  --limit=1)
```

```bash
gcloud dataflow jobs describe "${JOB_ID}" \
  --region="${REGION}"
```

Check the job state.

```bash
gcloud dataflow jobs describe "${JOB_ID}" \
  --region="${REGION}" \
  --format="value(currentState)"
```

Expected terminal state:

```text
JOB_STATE_DONE
```

### Step 10. Verify output

```bash
gcloud storage ls "gs://${BUCKET}/output/"
```

```bash
gcloud storage cat \
  "gs://${BUCKET}/output/result*" | sort
```

### Step 11. Cleanup

After verifying the results, remove the dedicated lab bucket and its contents.

```bash
gcloud storage rm --recursive "gs://${BUCKET}"
```

Remove the worker role and service account only if you created them exclusively for this lab.

```bash
gcloud projects remove-iam-policy-binding "${PROJECT_ID}" \
  --member="serviceAccount:${SA_EMAIL}" \
  --role="roles/dataflow.worker"
```

```bash
gcloud iam service-accounts delete "${SA_EMAIL}"
```

The commands are documentation-based and have not been executed in your GCP project.

---

# 12. Monitoring Dataflow Jobs

Dataflow integrates with Cloud Monitoring and Cloud Logging.

Navigate to **Google Cloud Console → Dataflow → Jobs → Select job**.

### Important monitoring metrics

| Metric | Meaning |
|---|---|
| Job status | Current execution state |
| CPU utilization | Worker CPU consumption |
| Worker count | Number of active workers |
| Throughput | Records processed per unit of time |
| System latency | Delay experienced by pipeline elements |
| Data freshness | How far output event time is behind current time |
| Backlog bytes | Amount of pending data |
| Element count | Number of processed elements |

Cloud Monitoring can generate alerts for failed jobs and excessive streaming lag. [docs.cloud.google.com](https://docs.cloud.google.com/dataflow/docs/guides/using-cloud-monitoring?utm_source=chatgpt.com)

## Common job states

| State | Meaning |
|---|---|
| Pending | Waiting for execution |
| Running | Processing data |
| Done | Successfully completed |
| Failed | Execution failed |
| Cancelled | Job stopped through cancellation |
| Draining | Finishing buffered streaming data |
| Drained | Graceful streaming shutdown completed |
| Updated | Replaced by an updated job |

## Common troubleshooting scenarios

| Problem | Possible cause | Resolution |
|---|---|---|
| Permission denied | Missing worker permissions | Review worker IAM roles |
| Workers fail to start | CPU quota exhausted | Check regional quotas |
| Job is slow | Insufficient parallelism | Inspect processing stages |
| Growing backlog | Input exceeds processing rate | Review scaling and bottlenecks |
| GCS access failure | Missing bucket permissions | Grant required object access |
| BigQuery write failure | Schema mismatch | Validate input schema |
| Private workers cannot access APIs | Network configuration issue | Verify Private Google Access |
| One worker overloaded | Hot key or data skew | Redistribute aggregation keys |

Increasing data freshness delays together with growing backlog can indicate a stalled streaming pipeline. [docs.cloud.google.com](https://docs.cloud.google.com/dataflow/docs/guides/troubleshoot-slow-streaming-jobs?utm_source=chatgpt.com)

---

# 13. Cancel vs Drain

This is an important ACE exam topic.

## Cancel

Cancellation stops processing as quickly as possible. Buffered or in-flight data may remain unprocessed.

```bash
gcloud dataflow jobs cancel JOB_ID \
  --region=us-central1
```

## Drain

Draining stops accepting new streaming data while allowing buffered data to finish processing.

```bash
gcloud dataflow jobs drain JOB_ID \
  --region=us-central1
```

| Feature | Cancel | Drain |
|---|---|---|
| Batch support | Yes | No |
| Streaming support | Yes | Yes |
| Processes buffered data | No guarantee | Yes |
| Shutdown | Rapid | Graceful |
| In-flight data loss risk | Higher | Lower |
| Use case | Faulty job | Planned maintenance |

Draining closes active windows early, which can produce partial aggregation results. [docs.cloud.google.com](https://docs.cloud.google.com/dataflow/docs/guides/stopping-a-pipeline?utm_source=chatgpt.com)

---

# 14. Dataflow vs Other GCP Services

| Service | Primary purpose | Example |
|---|---|---|
| Dataflow | Batch and streaming processing | Transform millions of transactions |
| Dataproc | Managed Spark and Hadoop workloads | Migrate existing Spark jobs |
| BigQuery | Analytical data warehouse | Analyze historical sales |
| Pub/Sub | Messaging and event delivery | Receive application events |
| Cloud Composer | Workflow orchestration | Schedule dependent data pipelines |
| Cloud Run functions | Event-driven functions | Process a file upload event |
| Cloud Storage | Object storage | Store raw CSV files |
| Cloud Data Fusion | Visual data integration | Build graphical ETL pipelines |
| Storage Transfer Service | Bulk data transfer | Transfer files from AWS S3 to GCS |

### Dataflow vs Dataproc

| Parameter | Dataflow | Dataproc |
|---|---|---|
| Framework | Apache Beam | Spark and Hadoop ecosystem |
| Infrastructure | Serverless managed processing | Managed clusters or serverless Spark |
| Existing Spark migration | Usually requires rewriting | Strong fit |
| Streaming | Native Beam streaming | Spark streaming options |
| Best suited for | Managed Beam pipelines | Existing Spark/Hadoop applications |

### When should you choose Dataflow?

Choose Dataflow when:

- Data requires complex transformations.
- Both batch and streaming processing are required.
- Infrastructure management should be minimized.
- Real-time aggregation is required.
- Data needs validation before loading into BigQuery.

For a straightforward CSV load into BigQuery without additional transformations, a native BigQuery load job is often simpler.

---

# 15. Dataflow Pricing and Cost Optimization

Dataflow costs can include:

- Worker vCPU consumption
- Worker memory consumption
- Persistent disk usage
- Dataflow Shuffle
- Streaming Engine
- Network data transfer
- Associated Cloud Storage and BigQuery usage

### Cost optimization techniques

1. Configure appropriate maximum worker limits.
2. Enable autoscaling where suitable.
3. Stop unused streaming pipelines.
4. Keep resources in compatible nearby regions.
5. Filter unnecessary records early.
6. Avoid unnecessary shuffle operations.
7. Use appropriate worker machine types.
8. Remove unused temporary files.
9. Use batch processing when real-time results are unnecessary.

---

# 16. GCP ACE Practice Questions

### Q1. A company needs to process millions of IoT events continuously and store aggregated results in BigQuery. Which architecture should it use?

**Answer:** Pub/Sub → Dataflow → BigQuery.

Pub/Sub receives events, Dataflow processes them and BigQuery stores analytical results.

### Q2. A company has an existing Apache Spark application and wants to migrate it to GCP with minimal code changes.

**Answer:** Dataproc.

### Q3. A company wants to process daily CSV files from Cloud Storage, remove invalid records and load clean records into BigQuery.

**Answer:** Dataflow batch pipeline.

### Q4. An administrator wants to stop a streaming pipeline while allowing existing buffered records to finish processing.

**Answer:** Drain the Dataflow job.

### Q5. A Dataflow job starts successfully but cannot read objects from Cloud Storage.

**Answer:** Verify the worker service account's Cloud Storage permissions.

### Q6. Which programming model is used by Dataflow?

**Answer:** Apache Beam.

### Q7. Which feature automatically increases processing capacity during high workloads?

**Answer:** Horizontal Autoscaling.

### Q8. Which window should be used to calculate sales every five minutes without overlapping intervals?

**Answer:** Fixed or tumbling window.

### Q9. Which window should be used to calculate sales for the previous 30 minutes every five minutes?

**Answer:** Sliding window.

### Q10. A company wants to execute a predefined Dataflow pipeline without writing application code.

**Answer:** Use a Google-provided Dataflow template.

### Q11. A company wants to schedule multiple Dataflow jobs with dependencies and retries using Apache Airflow.

**Answer:** Cloud Composer.

### Q12. A company wants to transfer 20 TB of files from AWS S3 to Cloud Storage without transforming their contents.

**Answer:** Storage Transfer Service.

---

# 17. Official Google Cloud References

| Topic | Documentation |
|---|---|
| Dataflow overview | [Read documentation](https://cloud.google.com/dataflow/docs/overview) |
| Apache Beam | [Programming guide](https://beam.apache.org/documentation/programming-guide/) |
| Streaming concepts | [Streaming pipelines](https://cloud.google.com/dataflow/docs/concepts/streaming-pipelines) |
| Dataflow templates | [Template catalog](https://cloud.google.com/dataflow/docs/guides/templates/provided-templates) |
| Word Count lab | [Official practical lab](https://cloud.google.com/dataflow/docs/sample-template) |
| Autoscaling | [Horizontal autoscaling](https://cloud.google.com/dataflow/docs/horizontal-autoscaling) |
| IAM and security | [Security and permissions](https://cloud.google.com/dataflow/docs/concepts/security-and-permissions) |
| Monitoring | [Cloud Monitoring integration](https://cloud.google.com/dataflow/docs/guides/using-cloud-monitoring) |
| Stop a pipeline | [Cancel and drain](https://cloud.google.com/dataflow/docs/guides/stopping-a-pipeline) |
| Pricing | [Dataflow pricing](https://cloud.google.com/dataflow/pricing) |

**ACE exam focus:** Prioritize service selection, launching templates, reviewing job status, worker IAM permissions, autoscaling, batch versus streaming and cancel versus drain.
