# AWS Certified Data Engineer – Associate (DEA-C01) — Mock Exam 01

**Time:** 60 minutes · **Questions:** 30 (24 multiple choice, 6 multiple response) · **Target:** 80%+

## Instructions
- Set a timer and don't use notes or the internet. Answer every question; there's no penalty for guessing.
- Multiple-response questions say how many to pick and are all-or-nothing.
- For each answer, record your confidence: H (sure), M (narrowed to two), L (guess). This is how weak areas are found.
- When done, give the coach your answer sheet or a line like `1-B-H, 2-AD-M, …` to grade.

## Questions

### Question 1
A payments company ingests card transactions into an Amazon Kinesis Data Streams stream in provisioned mode. Three consumer applications read the full stream by polling with GetRecords. After a fourth consumer, a fraud-scoring application, was added, all consumers began receiving ReadProvisionedThroughputExceeded errors, and end-to-end delay rose above 1 second. Each application must keep reading the full stream, and the fraud-scoring application needs the shortest possible delay.

Which solution will meet these requirements with the LOWEST latency?

- A. Switch the stream from provisioned mode to on-demand capacity mode so that Kinesis manages the shard count.
- B. Configure each consumer to call GetRecords more often with a smaller record limit so that records are fetched sooner.
- C. Register each application as an enhanced fan-out consumer, and have it receive records through SubscribeToShard.
- D. Deliver the stream to Amazon Data Firehose with a 60-second buffer, and have each application read the files in Amazon S3.

---

### Question 2
A manufacturing company stores raw sensor files of about 200 MB each in an Amazon S3 bucket in the S3 Standard storage class. Engineers query each file often during its first 30 days and almost never afterward. A regulation requires every file to be kept for 5 years (1,825 days) after it is created and then deleted. If an old file is requested, the company can wait up to 48 hours to retrieve it.

Which S3 Lifecycle configuration will meet these requirements MOST cost-effectively?

- A. Transition objects to S3 Glacier Deep Archive 30 days after creation, and expire objects 1,825 days after creation.
- B. Transition objects to S3 Standard-IA after 30 days and to S3 Glacier Deep Archive after 365 days, and expire them after 1,825 days.
- C. Transition objects to S3 Intelligent-Tiering 30 days after creation, and expire objects 1,825 days after creation.
- D. Transition objects to S3 Glacier Flexible Retrieval 30 days after creation, and expire objects 1,825 days after creation.

---

### Question 3
A data engineering team runs 40 AWS Glue ETL jobs on different schedules. The on-call engineer must receive an email within minutes whenever any job run fails or times out. The team does not want to write or maintain custom code for this.

Which solution will meet these requirements with the LEAST operational overhead?

- A. Create an AWS Lambda function that calls the Glue GetJobRuns API for each job every 5 minutes and publishes failures to an Amazon SNS topic.
- B. Create an AWS Config custom rule that evaluates each Glue job and sends noncompliant evaluation results to an Amazon SNS topic.
- C. Create an AWS CloudTrail trail that sends events to CloudWatch Logs, and add a metric filter and alarm for Glue GetJobRun API calls.
- D. Create an Amazon EventBridge rule that matches Glue Job State Change events with a state of FAILED or TIMEOUT and targets an Amazon SNS topic.

---

### Question 4
A company's data lake on Amazon S3 is registered with AWS Lake Formation, and a customers table is defined in the AWS Glue Data Catalog. Analysts on the EU team query the table with Amazon Athena and Amazon Redshift Spectrum. They must see only rows where the region column is 'EU' and must never see the national_id column. Other teams need full access to the same table.

Which solution will meet these requirements with the LEAST operational overhead?

- A. Create an Athena view that filters the rows and omits the column, and grant the EU analysts' IAM role access to the view in an IAM policy.
- B. Create a Lake Formation data filter with the row filter region='EU' that excludes national_id, and grant SELECT with the filter to the EU role.
- C. Partition the S3 data by region, and add a bucket policy that allows the EU analysts' role to read only objects under the region=EU/ prefix.
- D. Run a scheduled AWS Glue job that writes EU rows without the national_id column to a separate table, and grant the EU role access to that table.

---

### Question 5
Each month, a retailer receives about 3 million customer reviews as text files in Amazon S3. The company wants to use a foundation model in Amazon Bedrock to extract the product mentioned, the sentiment, and any defect description from each review into JSON. Results are needed within 2 days of the files arriving, and no user waits on any individual response.

Which solution will meet these requirements MOST cost-effectively?

- A. Send each review to an Amazon SQS queue, and have an AWS Lambda function call the Bedrock InvokeModel API on demand for each message.
- B. Write the prompts as JSONL records in Amazon S3, and run an Amazon Bedrock batch inference job that writes the results to S3.
- C. Purchase Provisioned Throughput for the model, and call it from an AWS Glue job that loops over the reviews.
- D. Deploy an open-weight model to an Amazon SageMaker AI real-time endpoint, and invoke it from an Amazon EMR Spark job.

---

### Question 6
A retailer stores product embeddings in an Amazon Aurora PostgreSQL table by using the pgvector extension to power semantic search. The table starts empty and grows by thousands of rows every hour. Searches must return highly relevant results with low query latency, and the DB instance has ample memory. The team does not want to rebuild the index as the data grows.

Which approach will meet these requirements with the LEAST ongoing maintenance?

- A. Create an IVFFlat index with the number of lists based on the current row count, and raise the probes setting at query time.
- B. Store the embeddings without a vector index, and run exact nearest-neighbor queries that sort every row by distance.
- C. Create a GIN index on a text-search vector of the product descriptions, and replace embedding search with full-text search.
- D. Create an HNSW index on the embedding column, and raise the ef_search setting at query time if recall needs to improve.

---

### Question 7
An AWS Lambda function processes records from an Amazon Kinesis Data Streams stream through an event source mapping that uses default settings. The stream has a 7-day retention period. A malformed record makes the function throw an exception, and the IteratorAge metric for one shard has been growing for 2 days while the other shards are healthy. The team must unblock a shard automatically when this happens, keep processing the good records from a failing batch, and keep the full data of any record that still fails, even after it expires from the stream.

Which combination of event source mapping changes will meet these requirements with the LEAST operational overhead? (Select TWO.)

- A. Increase the parallelization factor to 10 so that more batches from the shard are processed at the same time.
- B. Turn on bisect batch on function error so that Lambda splits a failing batch to isolate the bad record.
- C. Set a maximum retry attempts value, and configure an Amazon SQS queue as the on-failure destination to hold the failed records.
- D. Increase the stream's data retention period to 365 days so that failed records are not lost while the function retries.
- E. Set a maximum retry attempts value, and configure an Amazon S3 bucket as the on-failure destination for failed batches.

---

### Question 8
A finance team uses a two-node Amazon Redshift provisioned cluster with on-demand pricing. The team runs queries for a few hours on some days and not at all on others, and the timing cannot be predicted. Month-end close needs more compute for a few days. The company wants to lower cost and does not want to manage cluster sizing or schedules.

Which solution will meet these requirements MOST cost-effectively?

- A. Migrate the data warehouse to Amazon Redshift Serverless, and set a maximum RPU-hours usage limit on the workgroup.
- B. Purchase 1-year reserved nodes for the cluster, and turn on concurrency scaling for the month-end period.
- C. Create a schedule that pauses the cluster every evening and resumes it every morning on business days.
- D. Use elastic resize to reduce the number of nodes, and resize the cluster back up at the start of each month-end.

---

### Question 9
Application logs land in Amazon S3 under paths such as `s3://logs/app/dt=2026-12-29/hour=13/`. The Amazon Athena table over the data has tens of thousands of partitions in the AWS Glue Data Catalog, and query planning has become slow. New hourly data is not visible until an AWS Glue crawler runs every 6 hours. Only Athena queries this table. The company wants new data to be queryable as soon as it lands.

Which solution will meet these requirements with the LEAST operational overhead?

- A. Change the crawler to run every hour, and configure it to crawl new folders only.
- B. Run MSCK REPAIR TABLE from an AWS Lambda function on a schedule after each hourly load completes.
- C. Configure partition projection on the table with a date range for dt and an integer range for hour.
- D. Use S3 event notifications to invoke a Lambda function that runs ALTER TABLE ADD PARTITION for each new path.

---

### Question 10
Every night, a company runs an AWS Glue ETL job that takes about 45 minutes, followed by an Amazon Athena query that builds a summary table. The workflow must wait for each step to finish without custom polling code, retry transient failures automatically with backoff, and notify the on-call team through Amazon SNS if a step still fails. The solution must be serverless.

Which solution will meet these requirements with the LEAST operational overhead?

- A. Create an AWS Step Functions Standard workflow that uses the Glue StartJobRun .sync and Athena StartQueryExecution .sync integrations, with Retry and Catch fields that publish to SNS.
- B. Create an AWS Step Functions Express workflow that uses the Glue StartJobRun .sync and Athena StartQueryExecution .sync integrations, with Retry and Catch fields that publish to SNS.
- C. Use Amazon EventBridge Scheduler to invoke an AWS Lambda function that starts the Glue job, waits for it to complete, runs the Athena query, and publishes errors to SNS.
- D. Create an Amazon MWAA environment with a DAG that uses the Glue and Athena operators and an on-failure callback that publishes to SNS.

---

### Question 11
Account A owns an Amazon S3 bucket whose objects are encrypted with SSE-KMS by using a customer managed key in account A. An AWS Glue job in account B must read the objects. The bucket policy already allows the Glue job's IAM role in account B to call s3:GetObject and s3:ListBucket, but the job fails with an AccessDenied error from AWS KMS.

Which combination of steps will resolve the error in the MOST secure way? (Select TWO.)

- A. In account A, add a statement to the KMS key policy that allows the Glue job's role in account B to use kms:Decrypt on the key.
- B. In account A, re-encrypt the objects with the AWS managed key for Amazon S3 (aws/s3) so that account B can use that key.
- C. In account B, create a KMS alias that points to the key in account A, and grant the Glue job's role access to the alias.
- D. In account B, add a statement to the Glue job role's IAM policy that allows kms:Decrypt on the key's ARN in account A.
- E. In account A, turn on S3 Bucket Keys for the bucket so that account B does not need to call AWS KMS directly.

---

### Question 12
An AWS Glue Spark job joins a 2 TB orders dataset with a 300 GB customers dataset on customer_id. The job takes 4 hours. In the Spark UI, one task in the join stage processes about 40 GB, while most tasks process less than 200 MB. That task handles the customer_id value 'GUEST', which is shared by every guest checkout.

Which change will reduce the job runtime MOST effectively?

- A. Increase the number of G.2X workers so that more executors and memory are available to the join stage.
- B. Use a broadcast join hint so that the customers dataset is sent to every executor instead of being shuffled.
- C. Repartition both datasets on customer_id before the join so that each key's rows are processed together.
- D. Salt the 'GUEST' key with a random suffix in orders, and replicate its customers row once for each suffix.

---

### Question 13
A company uses Amazon Data Firehose to deliver JSON clickstream events to Amazon S3. Analysts query the data with Amazon Athena, and queries scan far more data than needed because the files are JSON. The company wants the data stored in Apache Parquet as it arrives, with as little new infrastructure and code as possible.

Which solution will meet these requirements with the LEAST operational overhead?

- A. Add an AWS Lambda transformation to the Firehose stream that converts each incoming record into Parquet before delivery.
- B. Schedule a nightly AWS Glue ETL job that reads the JSON files and rewrites them as Parquet under a separate prefix.
- C. Turn on record format conversion in the Firehose stream, using an AWS Glue Data Catalog table for the schema.
- D. Run an Athena CTAS query every hour that converts the latest JSON files into new Parquet tables.

---

### Question 14
A company stores order data as Hive-style partitioned Parquet files in an S3 general purpose bucket and queries it with Amazon Athena. New requirements: delete an individual customer's rows on request, apply daily corrections as row-level upserts, and let auditors query the table as it was up to 3 days ago. The team does not want to build or schedule jobs for file compaction or snapshot cleanup.

Which solution will meet these requirements with the LEAST operational overhead?

- A. Keep the Parquet files, and run an AWS Glue job that rewrites each affected partition whenever deletions or corrections arrive.
- B. Move the data into Apache Iceberg tables in an S3 table bucket, and use Athena MERGE INTO and DELETE statements.
- C. Move the data into Apache Iceberg tables in the general purpose bucket, and schedule Athena OPTIMIZE and VACUUM statements.
- D. Turn on S3 Versioning for the bucket, and use S3 Object Lock so that auditors can read earlier versions of the objects.

---

### Question 15
A company runs about 200 Apache Airflow DAGs on a self-managed Airflow cluster on premises. The DAGs use community provider operators and several custom Python plugins. The company wants to move the pipelines to AWS with minimal code changes and without managing Airflow schedulers, workers, or the metadata database.

Which solution will meet these requirements with the LEAST operational overhead?

- A. Install Apache Airflow on Amazon EC2 instances in an Auto Scaling group, and store the DAGs on an Amazon EFS file system.
- B. Rewrite each DAG as an AWS Step Functions state machine, and start the state machines from Amazon EventBridge Scheduler.
- C. Convert each DAG into an AWS Glue workflow with triggers, and package the custom plugins as Glue job libraries.
- D. Create an Amazon MWAA environment, and upload the DAGs, plugins, and a requirements.txt file to its S3 bucket.

---

### Question 16
An AWS Lambda function is invoked by Amazon S3 event notifications. For each uploaded file, it writes rows to an Amazon Aurora PostgreSQL DB cluster. At month-end, thousands of files arrive within minutes, the function scales to hundreds of concurrent executions, and the database runs out of connections. This causes failures in other applications that use the same database. Files can be processed up to 1 hour late.

Which combination of steps will protect the database with the LEAST operational overhead? (Select TWO.)

- A. Configure provisioned concurrency for the function equal to the normal daily peak of concurrent executions.
- B. Set reserved concurrency on the function to a limit that the database can support.
- C. Increase the function's memory to the maximum so that each invocation finishes faster.
- D. Create an Amazon RDS Proxy for the cluster, and have the function connect through the proxy endpoint.
- E. Increase the function's timeout to 15 minutes so that throttled invocations can wait for a free connection.

---

### Question 17
A company's analysts use an Amazon Redshift RA3 cluster for historical sales data. Current order status is stored in an Amazon Aurora PostgreSQL database and changes every few seconds. A few times a week, analysts need to join live order status with the sales tables in Redshift. The company does not want to build or maintain a pipeline that copies the order data.

Which solution will meet these requirements with the LEAST operational overhead?

- A. Create a Redshift external schema that uses federated query to the Aurora PostgreSQL database, and join in SQL.
- B. Export Aurora snapshots to Amazon S3 every night, and query the exported files through a Redshift Spectrum external schema.
- C. Create an AWS DMS task with ongoing replication from Aurora PostgreSQL to Redshift, and join the replicated tables.
- D. Create an AWS Glue job that loads the Aurora order tables into Redshift every hour, and join the loaded tables.

---

### Question 18
Objects were deleted from an Amazon S3 bucket that holds curated data, and the security team could not find out who deleted them. The account has an AWS CloudTrail trail that logs management events only. The team needs to identify the IAM principal behind any future object deletion in this one bucket and query the records with Amazon Athena.

Which solution will meet these requirements MOST cost-effectively?

- A. Search CloudTrail Event history for DeleteObject events filtered by the bucket name whenever a deletion is reported.
- B. Turn on AWS Config recording for S3 buckets, and review the bucket's configuration timeline in AWS Config after each deletion.
- C. Add a data event selector to the existing trail for write events on this bucket only, and query the logs with Athena.
- D. Turn on S3 data events for all buckets in the account on the existing trail, and query the trail logs with Athena.

---

### Question 19
An AWS Glue Spark job reads one day's partition of an AWS Glue Data Catalog table into a DynamicFrame. Each partition has about 40,000 JSON files that average 30 KB. The job is slow, and the Spark UI shows tens of thousands of tasks that each run for only milliseconds. The job already reads only the new partition.

Which change will improve the job's performance MOST cost-effectively?

- A. Increase the number of workers so that more of the small tasks can run in parallel.
- B. Set groupFiles to inPartition and set a groupSize for the read so that each task reads many files.
- C. Turn on job bookmarks so that the job skips files it has already processed in earlier runs.
- D. Change the worker type to G.4X so that each executor has more memory and more vCPUs.

---

### Question 20
A gaming company stores player session records in an Amazon DynamoDB table. Each record should be removed about 90 days after the session's last activity, and every removed record must be archived to Amazon S3 for analytics. The removal must not consume the table's write capacity, and the team wants as little custom code as possible.

Which combination of steps will meet these requirements MOST cost-effectively? (Select TWO.)

- A. Store an expiry time in epoch seconds (last activity plus 90 days) in each item, and turn on Time to Live (TTL) for that attribute.
- B. Schedule an AWS Lambda function each day that scans for items older than 90 days, writes them to S3, and deletes them.
- C. Turn on DynamoDB Streams with old images, and use a Lambda function with an event filter for TTL deletions that writes the items to S3.
- D. Export the table to S3 every day by using DynamoDB export to S3, and then delete the old items with BatchWriteItem calls.
- E. Turn on point-in-time recovery (PITR) so that removed items can be restored from backups whenever analysts need them.

---

### Question 21
A Spark job on an Amazon EMR cluster fails during a large aggregation. The step logs show lost executors with the message "Container killed by YARN for exceeding memory limits", and the YARN logs show that the executors used more physical memory than their container allocation. Memory and disk use on the cluster nodes are otherwise low.

Which change is MOST likely to fix the failures?

- A. Increase spark.executor.memoryOverhead so that each executor container has more memory outside the JVM heap.
- B. Add more core nodes to the cluster so that YARN has more total memory to allocate to containers.
- C. Increase the EBS volume size on the core nodes so that executors can spill more data to disk.
- D. Increase spark.driver.maxResultSize so that the driver can collect larger results from the executors.

---

### Question 22
An AWS Lambda function enriches events by looking up values in a 25 GB set of reference files. The files are replaced once a week. Many concurrent invocations must read the same files with low latency, and the function should not download the files on each invocation.

Which solution will meet these requirements with the LEAST operational overhead?

- A. Package the reference files in Lambda layers, and publish a new layer version each week.
- B. Increase the function's ephemeral storage, and copy the files from Amazon S3 into /tmp at the start of each invocation.
- C. Build the function as a container image that includes the files, and rebuild and deploy the image each week.
- D. Store the files on an Amazon EFS file system, and mount the file system in the function through an EFS access point.

---

### Question 23
A large enterprise has dozens of producer teams that own AWS Glue Data Catalog tables and Amazon Redshift tables. Consumers cannot find the right data or understand what the fields mean in business terms. The company wants business glossary terms and metadata forms on data assets, a self-service way for consumers to request access, approval by the data owner, and access granted automatically after approval.

Which solution will meet these requirements with the LEAST operational overhead?

- A. Add descriptions and custom parameters to the Glue Data Catalog tables, and have consumers email owners, who grant Lake Formation permissions manually.
- B. Publish the assets to Amazon SageMaker Catalog with glossary terms and metadata forms, and have consumers subscribe from their projects for owner approval.
- C. Create Lake Formation LF-Tags for each business term, attach them to the tables, and grant the tags to consumer roles when a manager approves.
- D. Export the Glue Data Catalog metadata to an Amazon Kendra index so that consumers can search for data assets by business terms.

---

### Question 24
An AWS Glue job uses a JDBC connection to read from an Amazon RDS for MySQL DB instance in private subnets and writes the results to Amazon S3. Company policy forbids internet access from these subnets. The job fails to start. The team finds that the security group attached to the Glue connection allows inbound traffic only on port 3306 from the database's security group, and that the subnet's route table has only the local route.

Which combination of steps will allow the job to run in the MOST secure way? (Select TWO.)

- A. Add an inbound rule to the Glue connection's security group that allows all TCP traffic from 0.0.0.0/0.
- B. Attach an internet gateway to the VPC, and add a default route to it in the subnet's route table.
- C. Add an inbound rule to the Glue connection's security group that allows all TCP ports from the same security group.
- D. Create an interface VPC endpoint for Amazon RDS in the subnets so that Glue can reach the database privately.
- E. Create a gateway VPC endpoint for Amazon S3, and associate it with the subnet's route table.

---

### Question 25
A company runs a MySQL database on premises that is connected to AWS through AWS Direct Connect. After a one-time copy of the existing data, the analytics team needs every insert, update, and delete from the database to arrive in an Amazon S3 data lake within minutes. The solution must put minimal load on the source database.

Which solution will meet these requirements with the LEAST operational overhead?

- A. Run an AWS Glue job every 15 minutes that reads the tables over JDBC and uses job bookmarks to pick up only new rows.
- B. Run mysqldump every hour, and use AWS DataSync to copy the dump files from on premises to the S3 bucket.
- C. Create an AWS DMS task with full load and change data capture (CDC) that writes Parquet files to the S3 bucket.
- D. Create an AWS DMS full-load-only task, and use Amazon EventBridge Scheduler to rerun the task every 15 minutes.

---

### Question 26
A company has Amazon QuickSight dashboards that use direct query on Amazon Athena tables. About 300 users open the dashboards each morning, and every visual runs Athena queries that scan large tables. The dashboards are slow and Athena costs are high. The underlying data is updated once a night by an ETL job. The company wants faster dashboards and lower query cost.

Which solution will meet these requirements MOST cost-effectively?

- A. Import the datasets into SPICE, and schedule a daily refresh to run after the nightly ETL job finishes.
- B. Load the tables into an Amazon Redshift provisioned cluster, and point the dashboards at Redshift with direct query.
- C. Add QuickSight row-level security so that each user's visuals query fewer rows from the Athena tables.
- D. Set a per-query data usage control in the Athena workgroup to cancel queries that scan too much data.

---

### Question 27
A company is designing tables in an Amazon Redshift provisioned cluster for a star schema. The sales fact table has 4 billion rows and is joined to a customers table (50 million rows) on customer_id in most queries. Two small dimension tables, stores (2,000 rows) and products (30,000 rows), are also joined often. Most queries filter sales on a range of sale_date.

Which combination of table design choices will improve query performance the MOST? (Select THREE.)

- A. Use DISTSTYLE ALL for the sales table so that every node has a full copy of the fact data.
- B. Use DISTKEY(customer_id) on both the sales table and the customers table.
- C. Use DISTKEY(sale_date) on the sales table so that each day's rows are stored together.
- D. Use DISTSTYLE ALL for the stores table and the products table.
- E. Use DISTSTYLE EVEN for the customers table so that its rows are spread evenly across slices.
- F. Define a sort key on the sales table that begins with the sale_date column.

---

### Question 28
A data team is building a serverless pipeline made of AWS Lambda functions, an AWS Step Functions state machine, and an Amazon DynamoDB table. The team wants to define these resources in a short template, invoke the functions locally for testing, and deploy everything through AWS CloudFormation with one command.

Which solution will meet these requirements with the LEAST development effort?

- A. Write a standard CloudFormation template, and deploy it to each account and Region with CloudFormation StackSets.
- B. Package the functions as application revisions, and deploy them with AWS CodeDeploy deployment groups.
- C. Write AWS Systems Manager Automation runbooks that create the resources, and run them from the console.
- D. Write an AWS SAM template that uses AWS::Serverless resource types, and use sam local invoke and sam deploy.

---

### Question 29
An AWS Glue ETL job runs every hour and reads all files under `s3://raw/orders/`, where new files are added continuously without date-based folders. Each run reprocesses every file, so runtimes keep growing and the target contains duplicate rows. The team wants each run to process only the files that arrived since the previous successful run, with minimal code changes.

Which solution will meet these requirements with the LEAST operational overhead?

- A. Configure the AWS Glue crawler for the source to crawl new folders only, and run it before each job run.
- B. Add a step at the end of the job that moves processed files to an archive prefix by calling the S3 API.
- C. Turn on job bookmarks, and make sure the script sets transformation_ctx on each source and calls job.commit().
- D. Turn on AWS Glue Auto Scaling for the job so that it adds workers automatically as the number of input files grows.

---

### Question 30
A central data team owns an Amazon Redshift RA3 cluster in account A. A marketing team in account B uses Amazon Redshift Serverless. The marketing team needs read-only access to always-current data in one schema of the producer cluster. The company does not want to copy data or build pipelines, and the marketing team must pay for the compute that its own queries use.

Which solution will meet these requirements with the LEAST operational overhead?

- A. Unload the schema's tables to Amazon S3 every hour, and have account B query the files through Redshift Spectrum.
- B. Create a datashare with the schema, authorize it for account B, and create a database from it in account B.
- C. Share a manual snapshot of the producer cluster with account B every day, and restore it into a new Serverless namespace.
- D. Use cross-database queries from the account B workgroup to reference the producer cluster's database by its full name.

---

## Answer sheet
| Q | Answer | Confidence (H/M/L) | Flag |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |
| 6 | | | |
| 7 | | | |
| 8 | | | |
| 9 | | | |
| 10 | | | |
| 11 | | | |
| 12 | | | |
| 13 | | | |
| 14 | | | |
| 15 | | | |
| 16 | | | |
| 17 | | | |
| 18 | | | |
| 19 | | | |
| 20 | | | |
| 21 | | | |
| 22 | | | |
| 23 | | | |
| 24 | | | |
| 25 | | | |
| 26 | | | |
| 27 | | | |
| 28 | | | |
| 29 | | | |
| 30 | | | |
