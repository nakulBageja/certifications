# DEA-C01 Mock Exam 01 — Answer key

Exam guide basis: DEA-C01 exam guide v1.2 (skill numbers as published on the guide's domain pages, checked 29 Dec 2026).
Scoring: multiple-response items are all-or-nothing. Unanswered = wrong.

## Quick key
| Q | Answer | Type | Difficulty | Domain | Task | Skill |
|---|---|---|---|---|---|---|
| 1 | C | MC | Medium | 1 | 1.1 | 1.1.10 |
| 2 | A | MC | Easy | 2 | 2.3 | 2.3.2 |
| 3 | D | MC | Easy | 3 | 3.3 | 3.3.3 |
| 4 | B | MC | Medium | 4 | 4.2 | 4.2.4 |
| 5 | B | MC | Easy | 1 | 1.2 | 1.2.10 |
| 6 | D | MC | Medium | 2 | 2.1 | 2.1.8 |
| 7 | B, E | MR (2) | Hard | 1 | 1.1 | 1.1.7 |
| 8 | A | MC | Medium | 3 | 3.2 | 3.2.5 |
| 9 | C | MC | Medium | 2 | 2.2 | 2.2.4 |
| 10 | A | MC | Medium | 1 | 1.3 | 1.3.1 |
| 11 | A, D | MR (2) | Hard | 4 | 4.3 | 4.3.3 |
| 12 | D | MC | Hard | 3 | 3.4 | 3.4.5 |
| 13 | C | MC | Easy | 1 | 1.2 | 1.2.6 |
| 14 | B | MC | Medium | 2 | 2.1 | 2.1.7 |
| 15 | D | MC | Easy | 3 | 3.1 | 3.1.1 |
| 16 | B, D | MR (2) | Medium | 1 | 1.4 | 1.4.2 |
| 17 | A | MC | Easy | 2 | 2.1 | 2.1.5 |
| 18 | C | MC | Medium | 4 | 4.4 | 4.4.1 |
| 19 | B | MC | Medium | 1 | 1.2 | 1.2.7 |
| 20 | A, C | MR (2) | Hard | 2 | 2.3 | 2.3.4 |
| 21 | A | MC | Hard | 3 | 3.3 | 3.3.6 |
| 22 | D | MC | Easy | 1 | 1.4 | 1.4.7 |
| 23 | B | MC | Medium | 2 | 2.2 | 2.2.6 |
| 24 | C, E | MR (2) | Hard | 4 | 4.1 | 4.1.1 |
| 25 | C | MC | Medium | 1 | 1.1 | 1.1.1 |
| 26 | A | MC | Medium | 3 | 3.2 | 3.2.1 |
| 27 | B, D, F | MR (3) | Medium | 2 | 2.4 | 2.4.1 |
| 28 | D | MC | Easy | 1 | 1.4 | 1.4.6 |
| 29 | C | MC | Easy | 3 | 3.1 | 3.1.4 |
| 30 | B | MC | Medium | 4 | 4.5 | 4.5.1 |

## Explanations

### Question 1 — Answer: C
`Domain 1 · Task 1.1 · Skill 1.1.10 · Medium · Kinesis Data Streams (enhanced fan-out)`

**Why C is correct:** An enhanced fan-out consumer gets its own read throughput of up to 2 MB/s per shard, so it doesn't compete with the other consumers. Kinesis pushes records to it over HTTP/2 (SubscribeToShard), with a typical delay of about 70 ms whether one consumer or five are reading. Polling consumers share 2 MB/s per shard. Their delay is about 200 ms with one consumer and rises to about 1,000 ms with five, which is what this company is seeing.
**Why the others are wrong:**
- A — On-demand mode manages capacity for you, but polling consumers still share each shard's read throughput and still have polling delay. It gives neither dedicated throughput nor the lowest latency.
- B — Each shard supports only 5 GetRecords calls per second, shared by all polling consumers. Polling more often makes the throttling worse.
- D — Firehose buffering adds at least the buffer interval, and reading files from S3 adds more. This has the highest latency of the four options.
**Remember:** Several consumers on one stream plus "dedicated throughput" or "lowest latency" means enhanced fan-out. A stream can have up to 20 registered enhanced fan-out consumers (50 in On-demand Advantage mode).
**Read:** Amazon Kinesis Data Streams Developer Guide → Develop enhanced fan-out consumers with dedicated throughput.

### Question 2 — Answer: A
`Domain 2 · Task 2.3 · Skill 2.3.2 (also 2.3.3) · Easy · S3 Lifecycle, S3 Glacier Deep Archive`

**Why A is correct:** The access pattern is known (hot for 30 days, cold afterwards), and a 48-hour retrieval is acceptable. S3 Glacier Deep Archive is the lowest-cost storage class. Standard retrievals finish within 12 hours and bulk retrievals within 48 hours. Its 180-day minimum storage duration doesn't matter because the files stay for 5 years. The files are large, so the per-object archive overhead (about 40 KB of metadata) is negligible. A lifecycle rule can move objects straight from S3 Standard to Deep Archive. The expiration action, counted from creation, deletes them at 1,825 days.
**Why the others are wrong:**
- B — It keeps the files in Standard-IA for 335 days for no reason. Standard-IA costs far more per GB than Deep Archive.
- C — Intelligent-Tiering adds a per-object monitoring charge. It moves objects to cheaper tiers only after they go unaccessed, and it reaches the Deep Archive Access tier only if you opt in. That costs more than sending a known-cold object straight to Deep Archive.
- D — Glacier Flexible Retrieval costs more than Deep Archive, and the company doesn't need its faster retrieval.
**Remember:** If the access pattern is known and retrieval can wait 12–48 hours, transition straight to Deep Archive and add an expiration action. Use Intelligent-Tiering only when the access pattern is unknown or changing.
**Read:** Amazon S3 User Guide → Managing the lifecycle of objects (transitions, expiration); Understanding Amazon S3 storage classes.

### Question 3 — Answer: D
`Domain 3 · Task 3.3 · Skill 3.3.3 · Easy · EventBridge, Glue, SNS`

**Why D is correct:** AWS Glue sends a `Glue Job State Change` event to EventBridge for the SUCCEEDED, FAILED, TIMEOUT and STOPPED states. One rule that matches FAILED and TIMEOUT for all jobs, targeting an SNS topic with an email subscription, needs no code. It fires within moments of the state change.
**Why the others are wrong:**
- A — It works, but it is custom polling code that the team must deploy, scale and maintain.
- B — AWS Config records and evaluates resource configuration. It doesn't track job runs, so a failed run doesn't make the job noncompliant.
- C — GetJobRun is a read API call that someone makes to check a run. The calls don't indicate failures.
**Remember:** "Alert when a Glue job, crawler or Step Functions execution changes state" means an EventBridge rule on the service's state-change event, targeting SNS.
**Read:** AWS Glue Developer Guide → Automating AWS Glue with EventBridge.

### Question 4 — Answer: B
`Domain 4 · Task 4.2 · Skill 4.2.4 · Medium · Lake Formation (data filters), Athena, Redshift Spectrum`

**Why B is correct:** A Lake Formation data filter combines a row filter expression with column inclusion or exclusion, which gives cell-level security. You grant SELECT with the filter to the EU role. Integrated engines such as Athena and Redshift Spectrum enforce the same filter, and other teams keep their unfiltered grant on the same table. There is one control, one copy of the data, and nothing to schedule.
**Why the others are wrong:**
- A — Redshift Spectrum doesn't use Athena views. Also, once Lake Formation governs the table, IAM policies alone don't control what a principal can see in it.
- C — A prefix-based bucket policy can limit rows only if the data is partitioned that way, and it can't hide a column. Lake Formation-registered locations are accessed through Lake Formation in any case.
- D — It works, but it adds a scheduled job, a second copy of the data, and a delay before new data reaches the copy.
**Remember:** Row-level, column-level or cell-level rules on a data lake table across several engines means Lake Formation data filters (and LF-Tags when there are many tables).
**Read:** AWS Lake Formation Developer Guide → Data filtering and cell-level security in Lake Formation.

### Question 5 — Answer: B
`Domain 1 · Task 1.2 · Skill 1.2.10 · Easy · Amazon Bedrock (batch inference), S3`

**Why B is correct:** Bedrock batch inference takes prompts as JSONL files in S3, processes them asynchronously, and writes the results to S3. For supported models it is priced 50% below on-demand inference. You don't write any throttling or retry code. A 2-day window with no user waiting is exactly the use case.
**Why the others are wrong:**
- A — Every call is billed at the full on-demand price, and you must manage quotas, throttling and retries across 3 million requests.
- C — Provisioned Throughput is a fixed hourly commitment, so it's expensive for a monthly burst. Batch inference also isn't supported on provisioned models.
- D — You pay for endpoint instances and you host, scale and patch the model yourself, which costs more and adds operational work.
**Remember:** Large offline LLM extraction, classification or summarisation over S3 data means Bedrock batch inference. Bedrock also has a discounted Flex service tier for latency-tolerant on-demand calls, but batch is the purpose-built option for bulk jobs.
**Read:** Amazon Bedrock User Guide → Process multiple prompts with batch inference.

### Question 6 — Answer: D
`Domain 2 · Task 2.1 · Skill 2.1.8 · Medium · Aurora PostgreSQL (pgvector), HNSW, IVFFlat`

**Why D is correct:** HNSW is a graph-based index with a better speed–recall trade-off than IVFFlat. It has no training step, so you can create it on an empty table and it stays good as rows are added. It costs more memory and takes longer to build, and the stem says memory is ample. `hnsw.ef_search` raises recall at query time.
**Why the others are wrong:**
- A — IVFFlat clusters vectors into lists from the data present when the index is built. pgvector advises creating it after the table has data and sizing lists from the row count. On an empty or fast-growing table, recall degrades until you rebuild the index, which is the maintenance the team wants to avoid.
- B — Exact search gives perfect recall, but latency grows with every row because each query scans the whole table.
- C — Full-text search matches keywords, not meaning, so it doesn't meet the semantic search requirement.
**Remember:** HNSW gives high recall, fast queries and no training step, at the cost of more memory. IVF uses less memory and builds faster, but needs data to train on and its recall depends on lists and probes.
**Read:** pgvector documentation → Indexing → HNSW and IVFFlat (pgvector is supported on Aurora PostgreSQL and RDS for PostgreSQL).

### Question 7 — Answer: B, E
`Domain 1 · Task 1.1 · Skill 1.1.7 · Hard · Lambda event source mapping, Kinesis Data Streams, S3`

**Why B and E are correct:** With default settings, Lambda retries a failing batch until the records expire, which blocks the shard for up to the full retention period. Bisect batch on function error (B) keeps splitting the failing batch so the good records get processed and the bad record is isolated, and splitting doesn't use up the retry quota. A maximum retry attempts value (E) makes Lambda give up on the isolated record and move on, which unblocks the shard. An S3 on-failure destination stores the whole invocation record, payload included, so the data survives after it expires from the stream.
**Why the others are wrong:**
- A — A higher parallelization factor processes more batches per shard concurrently, but records with the same partition key still go to the same batch. The bad batch keeps retrying forever and isn't kept anywhere.
- C — SQS and SNS on-failure destinations receive only metadata (shard ID and sequence numbers), not the records. Once the records expire from the stream, the data is gone.
- D — With unlimited retries, a longer retention period keeps the shard blocked for longer.
**Remember:** For a poison record in Kinesis or DynamoDB Streams, use bisect, bounded retries or record age, and an on-failure destination. Choose S3 when the payload must be kept, because SQS and SNS get metadata only. (Partial batch responses with ReportBatchItemFailures are another fix.)
**Read:** AWS Lambda Developer Guide → Kinesis Data Streams → Retain discarded batch records (on-failure destinations).

### Question 8 — Answer: A
`Domain 3 · Task 3.2 · Skill 3.2.5 · Medium · Redshift Serverless, Redshift provisioned`

**Why A is correct:** Redshift Serverless bills compute in RPU-hours only while queries run, and it scales up for month-end without any resizing. Storage is billed separately. A maximum RPU-hours usage limit caps spend. Unpredictable, intermittent use is the classic serverless case.
**Why the others are wrong:**
- B — Reserved nodes are billed for every hour of the term whether the cluster is used or not, so they suit steady 24×7 use. Concurrency scaling handles bursts of concurrent queries; it doesn't cut idle cost.
- C — A fixed schedule doesn't fit unpredictable use. The cluster runs idle on quiet days and is paused when someone needs it.
- D — The cluster still bills while idle, and someone has to resize it by hand, which the company doesn't want.
**Remember:** Steady, predictable 24×7 load suits provisioned with reserved nodes. Spiky, intermittent or unpredictable load suits Serverless, with usage limits to cap cost.
**Read:** Amazon Redshift Management Guide → Amazon Redshift Serverless → Billing for compute capacity; Usage limits.

### Question 9 — Answer: C
`Domain 2 · Task 2.2 · Skill 2.2.4 · Medium · Athena (partition projection), Glue Data Catalog, Glue crawlers`

**Why C is correct:** With partition projection, Athena works out the partition values and S3 locations from table properties (here a date range for `dt` and an integer range for `hour`). It doesn't read partition metadata from the catalog, which removes slow partition lookups on heavily partitioned tables. New hourly prefixes can be queried as soon as data lands. There is nothing to run or maintain. Projection only works in Athena, which is fine here.
**Why the others are wrong:**
- A — Data still waits up to an hour, the crawler still costs money, and the catalog keeps growing, so query planning stays slow.
- B — MSCK REPAIR TABLE scans the table's prefixes and gets slower as partitions grow. It needs a scheduled function, and the catalog keeps growing.
- D — It is custom code, and partition metadata still piles up in the catalog, so planning stays slow.
**Remember:** Predictable, time-based or high-cardinality partition paths, read only by Athena, mean partition projection. MSCK REPAIR TABLE works only for Hive-style `key=value` paths, and it slows down at scale.
**Read:** Amazon Athena User Guide → Partition projection with Amazon Athena.

### Question 10 — Answer: A
`Domain 1 · Task 1.3 · Skill 1.3.1 (also 1.3.3, 1.3.4) · Medium · Step Functions, Glue, Athena, SNS`

**Why A is correct:** A Standard workflow can run for up to a year. It supports the Run a Job (`.sync`) pattern, so Step Functions waits for the Glue job and the Athena query to finish without polling code. Retry fields add backoff, and Catch fields route a final failure to an SNS Publish task. It is fully serverless and you get each run's execution history.
**Why the others are wrong:**
- B — Express workflows run for at most 5 minutes and don't support the `.sync` or `.waitForTaskToken` patterns, so they can't wait for a 45-minute job.
- C — A Lambda function runs for at most 15 minutes, so it can't wait for a 45-minute job. You would also write the orchestration code yourself.
- D — MWAA is an always-on environment that you size and pay for. It isn't serverless and is too much for a two-step pipeline.
**Remember:** Long-running steps with waiting, retries and alerts mean a Step Functions Standard workflow with `.sync` integrations and Retry/Catch. Express is for short, high-volume event processing.
**Read:** AWS Step Functions Developer Guide → Choosing workflow type; Discover service integration patterns (Run a Job .sync).

### Question 11 — Answer: A, D
`Domain 4 · Task 4.3 · Skill 4.3.3 · Hard · KMS, S3, IAM, Glue`

**Why A and D are correct:** Cross-account use of a KMS key needs permission on both sides. The key policy in the owning account must allow the external principal (A), and the external account must give its own principal that permission through an IAM policy on the key ARN (D). Naming the specific role in the key policy, rather than the whole account, is the least-privilege choice.
**Why the others are wrong:**
- B — The key policy of an AWS managed key (aws/s3) can't be changed, so it can't be shared with another account. This makes cross-account access impossible.
- C — An alias must be in the same account and Region as its key, and an alias grants no permissions on its own.
- E — S3 Bucket Keys reduce the number of KMS requests and their cost, but the reader still needs kms:Decrypt on the key.
**Remember:** Cross-account SSE-KMS reads need three things: a bucket policy, a key policy that allows the external principal, and an IAM policy in the reading account. It only works with a customer managed key.
**Read:** AWS KMS Developer Guide → Allowing users in other accounts to use a KMS key.

### Question 12 — Answer: D
`Domain 3 · Task 3.4 · Skill 3.4.5 · Hard · Glue (Spark), data skew`

**Why D is correct:** In a shuffle join, every row with the same key goes to the same partition, so all 40 GB of 'GUEST' rows land on one task. Adding a random suffix (salt) to the hot key spreads those rows over N partitions. Replicating the matching customers row once per suffix keeps the join correct. The work then runs in parallel instead of in one 4-hour task.
**Why the others are wrong:**
- A — More workers can't split a single task. The one hot partition still runs on one executor.
- B — A 300 GB dataset is far too large to broadcast; Spark caps broadcast tables at 8 GB, and it wouldn't fit in executor memory anyway.
- C — Repartitioning on the skewed key puts all 'GUEST' rows in one partition again, which is the same skew.
**Remember:** One task is much slower than the rest, on one key value, so the data is skewed. The fixes are to salt the hot key, process the hot key separately, or broadcast the smaller side if it is small. On Spark 3 (Glue 3.0 and later, EMR), adaptive query execution's skew-join handling can split oversized sort-merge-join partitions automatically. Check that first, and salt when skew remains.
**Read:** AWS Glue Developer Guide → Monitoring jobs using the Apache Spark web UI; Apache Spark SQL performance tuning → Adaptive query execution (skew join).

### Question 13 — Answer: C
`Domain 1 · Task 1.2 · Skill 1.2.6 · Easy · Data Firehose (record format conversion), Glue Data Catalog, Athena`

**Why C is correct:** Firehose can convert incoming JSON to Apache Parquet or ORC before it writes to S3, using the schema from a Glue Data Catalog table. It is a setting on the existing stream, with no new jobs or code, and the data is converted as it arrives.
**Why the others are wrong:**
- A — A Firehose Lambda transformation returns individual transformed records that Firehose then concatenates into files. It isn't how you produce columnar Parquet files; that is what record format conversion is for.
- B — It works, but it adds a job to run and maintain, and the data stays in JSON until the next night.
- D — Hourly CTAS queries add scheduling, table sprawl and delay.
**Remember:** Firehose plus "Parquet or ORC" means record format conversion with a Glue table schema. The input must be JSON, so convert other formats with a Lambda transformation first.
**Read:** Amazon Data Firehose Developer Guide → Convert input data format.

### Question 14 — Answer: B
`Domain 2 · Task 2.1 · Skill 2.1.7 · Medium · S3 Tables, Apache Iceberg, Athena`

**Why B is correct:** Apache Iceberg supports row-level DELETE and MERGE INTO, ACID commits and time travel. An S3 table bucket (S3 Tables) stores Iceberg tables and runs compaction and snapshot management automatically by default. Snapshot management keeps snapshots for 120 hours by default (configurable), which covers the 3-day audit window. Once the table bucket is integrated with AWS analytics services, Athena can run DDL, DML and queries on S3 tables.
**Why the others are wrong:**
- A — Rewriting whole partitions is heavy custom work, and it gives no time travel.
- C — Iceberg in a general purpose bucket works, but you must schedule and run OPTIMIZE (compaction) and VACUUM (snapshot expiry) yourself, which the team wants to avoid.
- D — Versioning works on whole objects, not rows. Object Lock blocks deletion, which conflicts with deletion requests.
**Remember:** Row-level upserts and deletes plus time travel mean Iceberg. Add "no maintenance jobs" and the answer is S3 Tables, which does managed compaction and snapshot expiry.
**Read:** Amazon S3 User Guide → S3 Tables → Maintenance for tables; Querying Amazon S3 tables with Athena.

### Question 15 — Answer: D
`Domain 3 · Task 3.1 · Skill 3.1.1 · Easy · Amazon MWAA`

**Why D is correct:** Amazon MWAA runs Apache Airflow as a managed service: AWS runs the schedulers, workers, web server and metadata database. Existing DAGs, plugins and provider packages carry over with minimal change. You place them in the environment's S3 bucket and list Python dependencies in requirements.txt.
**Why the others are wrong:**
- A — You still manage Airflow yourself, including the scheduler, workers, metadata database, upgrades and scaling.
- B — Rewriting 200 DAGs as state machines is a large code change.
- C — Glue workflows orchestrate only Glue jobs and crawlers, and converting the DAGs is a rewrite.
**Remember:** "Existing Airflow DAGs" or "needs Airflow operators" with no infrastructure to manage means MWAA.
**Read:** Amazon MWAA User Guide → Working with DAGs; Installing Python dependencies; Custom plugins.

### Question 16 — Answer: B, D
`Domain 1 · Task 1.4 · Skill 1.4.2 · Medium · Lambda (reserved concurrency), RDS Proxy, Aurora PostgreSQL`

**Why B and D are correct:** Reserved concurrency (B) caps how many copies of the function run at once, which bounds the load on the database. S3 invokes Lambda asynchronously, so throttled events are kept and retried for up to the maximum event age (6 hours by default), which is well within the 1-hour tolerance. RDS Proxy (D) pools and reuses database connections, so many function instances share a small number of connections.
**Why the others are wrong:**
- A — Provisioned concurrency keeps environments warm to avoid cold starts. It doesn't cap scaling, because the function can still burst beyond it.
- C — More memory makes each invocation faster, but hundreds of concurrent connections still open during the burst.
- E — A longer timeout doesn't reduce concurrency, and it can hold connections open longer.
**Remember:** Lambda overwhelming a relational database means RDS Proxy plus a concurrency cap (reserved concurrency, or maximum concurrency on an SQS event source). Provisioned concurrency is about cold starts, not limits.
**Read:** AWS Lambda Developer Guide → Configuring reserved concurrency; Asynchronous invocation (retries and maximum event age); Amazon RDS User Guide → Amazon RDS Proxy.

### Question 17 — Answer: A
`Domain 2 · Task 2.1 · Skill 2.1.5 · Easy · Redshift federated query, Aurora PostgreSQL`

**Why A is correct:** Redshift federated query lets you create an external schema over Amazon RDS or Aurora PostgreSQL and MySQL databases. You then query the live tables in place and join them with local Redshift tables, with nothing copied and no pipeline. Occasional queries on constantly changing data are the intended use.
**Why the others are wrong:**
- B — Nightly exports are up to a day stale, and the export is a pipeline to run.
- C — DMS replication copies the data and adds a replication instance and task to operate.
- D — An hourly Glue load copies the data, is up to an hour stale, and is a pipeline to maintain.
**Remember:** Live operational data in RDS or Aurora (PostgreSQL or MySQL), queried from Redshift, means federated query. Data in S3 means Spectrum. Another Redshift cluster means data sharing.
**Read:** Amazon Redshift Database Developer Guide → Querying data with federated queries in Amazon Redshift.

### Question 18 — Answer: C
`Domain 4 · Task 4.4 · Skill 4.4.1 · Medium · CloudTrail (data events), S3, Athena`

**Why C is correct:** Object-level calls such as DeleteObject and DeleteObjects are CloudTrail data events, and trails don't log data events by default. An advanced event selector can limit logging to write events on this one bucket's ARN. Each event records the IAM principal, and the trail's S3 logs can be queried with Athena. Limiting the selector to one bucket and to writes keeps the per-event data event charge low.
**Why the others are wrong:**
- A — Event history shows management events only, for the last 90 days, so DeleteObject never appears there.
- B — AWS Config records changes to the bucket's configuration, not object deletions or who made them.
- D — It works, but logging data events for every bucket costs far more than this requirement needs.
**Remember:** "Who read, wrote or deleted this object?" means CloudTrail data events, which are opt-in and can be scoped with advanced event selectors. Management events, which are logged by default, cover control-plane calls only. (S3 server access logs also record requesters, but they are delivered on a best-effort basis.)
**Read:** AWS CloudTrail User Guide → Logging data events; Working with CloudTrail Event history.

### Question 19 — Answer: B
`Domain 1 · Task 1.2 · Skill 1.2.7 · Medium · Glue (file grouping), S3`

**Why B is correct:** With `groupFiles` set to `inPartition`, a Glue DynamicFrame reads many small files into each in-memory partition. `groupSize` sets the target group size; if you leave it out, Glue picks one. Tens of thousands of millisecond-long tasks become a few hundred properly sized ones, so the job runs faster on the same workers. Glue turns grouping on automatically only above 50,000 input files, and this job has about 40,000, so you have to set it. Grouping works for CSV, JSON, XML, Ion and grokLog, but not for Parquet, ORC or Avro.
**Why the others are wrong:**
- A — More workers cost more, and the per-task scheduling overhead is still the bottleneck.
- C — The job already reads only the new partition, so bookmarks don't reduce the number of files per run.
- D — Bigger workers cost more without reducing the task count.
**Remember:** Many small files in Glue with tiny tasks means file grouping (`groupFiles`/`groupSize`). For a longer-term fix, compact files upstream, for example with larger Firehose buffers.
**Read:** AWS Glue Developer Guide → Reading input files in larger groups.

### Question 20 — Answer: A, C
`Domain 2 · Task 2.3 · Skill 2.3.4 · Hard · DynamoDB TTL, DynamoDB Streams, Lambda, S3`

**Why A and C are correct:** TTL (A) deletes items whose epoch-seconds timestamp has passed, at no write-capacity cost, typically within a few days of expiry. With Streams on (C), each TTL deletion appears as a stream record with `userIdentity.type = "Service"` and `principalId = "dynamodb.amazonaws.com"`. A Lambda event filter on those fields invokes the function only for TTL deletions, and the old image gives it the full item to write to S3. You aren't charged for GetRecords calls when Lambda reads a DynamoDB stream.
**Why the others are wrong:**
- B — Scans consume read capacity and the deletes consume write capacity, and it is custom code to maintain.
- D — Daily full exports cost money and repeat the same data, and BatchWriteItem deletes consume write capacity.
- E — PITR keeps restore points for at most 35 days and restores into a new table. It isn't an archive and isn't queryable in S3.
**Remember:** "Expire items for free and archive what expires" means TTL plus Streams plus a Lambda function filtered on the TTL service identity.
**Read:** Amazon DynamoDB Developer Guide → DynamoDB Streams and Time to Live.

### Question 21 — Answer: A
`Domain 3 · Task 3.3 · Skill 3.3.6 · Hard · Amazon EMR, Spark, YARN`

**Why A is correct:** YARN kills a container when its physical memory, meaning the JVM heap plus off-heap memory, exceeds what the container was allocated. The error message itself suggests boosting the memory overhead setting. Raising `spark.executor.memoryOverhead` makes each executor container bigger in the off-heap area where these jobs run out. Other documented fixes are raising executor memory, using fewer cores per executor, or using more partitions so that each task holds less data.
**Why the others are wrong:**
- B — YARN enforces the limit per container. Adding nodes adds containers of the same size, so each executor still exceeds its own limit.
- C — Disk space doesn't change the container's memory limit.
- D — `spark.driver.maxResultSize` limits results collected to the driver. The failing containers here are executors.
**Remember:** "Container killed by YARN for exceeding memory limits" means more memory per executor: raise memoryOverhead or executor memory, use fewer cores per executor, or use more partitions. Adding nodes doesn't help.
**Read:** Amazon EMR Release Guide → Spark → Configure Spark; AWS Knowledge Center → "Container killed by YARN for exceeding memory limits" in Spark on Amazon EMR.

### Question 22 — Answer: D
`Domain 1 · Task 1.4 · Skill 1.4.7 · Easy · Lambda, Amazon EFS`

**Why D is correct:** Lambda can mount an Amazon EFS file system through an access point. The function must be connected to the VPC that has the mount targets. All concurrent invocations read the same files, with no per-invocation download and no 10 GB size limit. The weekly refresh is just a matter of replacing files on EFS.
**Why the others are wrong:**
- A — Layers are limited to 250 MB unzipped in total across the function and its layers.
- B — /tmp is at most 10,240 MB, which is too small. It is private to each execution environment, and copying into it on every invocation is exactly what the requirement rules out.
- C — Container images are limited to 10 GB, and rebuilding the image every week adds deployment work.
**Remember:** Large, shared or frequently changing files for Lambda mean EFS. Use /tmp for scratch space up to 10 GB per environment, and layers for small, static dependencies.
**Read:** AWS Lambda Developer Guide → Configuring file system access for Lambda functions; Lambda quotas.

### Question 23 — Answer: B
`Domain 2 · Task 2.2 · Skill 2.2.6 · Medium · Amazon SageMaker Catalog, Glue Data Catalog, Redshift, Lake Formation`

**Why B is correct:** Amazon SageMaker Catalog, part of SageMaker Unified Studio, is AWS's business data catalog. Producers curate assets with business names, descriptions, glossary terms and metadata forms, then publish them. Consumers search and subscribe with a justification, and the owner approves or rejects the request. For managed assets such as Glue tables and Redshift tables and views, SageMaker Unified Studio grants access to the subscribing project automatically.
**Why the others are wrong:**
- A — The Glue Data Catalog is a technical catalog, and an email-and-manual-grant process doesn't scale.
- C — LF-Tags control access but offer no business glossary, discovery or request-and-approval workflow.
- D — Kendra adds search but no access request, approval or grants.
**Remember:** A technical catalog (schemas, partitions) means the Glue Data Catalog. A business catalog (glossary, metadata forms, publish/subscribe with approval) means SageMaker Catalog.
**Read:** Amazon SageMaker Unified Studio User Guide → Amazon SageMaker Catalog → Data discovery, subscription, and consumption.

### Question 24 — Answer: C, E
`Domain 4 · Task 4.1 · Skill 4.1.1 · Hard · Glue connections, VPC security groups, VPC endpoints`

**Why C and E are correct:** Glue requires the connection's security group to have a self-referencing inbound rule for all TCP ports so that the job's network interfaces can talk to each other (C). The rule's source is the group itself, so nothing outside the group is opened. The job runs inside the subnet and must reach S3, and with no internet access allowed that means an S3 gateway endpoint in the subnet's route table (E). If outbound rules are restricted, also allow HTTPS to the S3 prefix list.
**Why the others are wrong:**
- A — Opening all TCP ports to 0.0.0.0/0 is the least secure way to satisfy the check.
- B — An internet gateway breaks the no-internet policy. Glue network interfaces don't get public IP addresses anyway, so it wouldn't reach S3.
- D — The Amazon RDS interface endpoint is for the RDS management API, not for database connections. The JDBC traffic already flows inside the VPC.
**Remember:** A Glue connection in a VPC needs a self-referencing all-TCP inbound rule plus a path to S3 (a gateway endpoint, or NAT if internet access is allowed).
**Read:** AWS Glue Developer Guide → Setting up Amazon VPC for JDBC connections to Amazon RDS data stores; Amazon VPC endpoints for Amazon S3.

### Question 25 — Answer: C
`Domain 1 · Task 1.1 · Skill 1.1.1 · Medium · AWS DMS (full load + CDC), S3`

**Why C is correct:** A DMS full-load-and-CDC task copies the existing data once. It then reads the MySQL binary log (binlog_format = ROW on the source) and writes each insert, update and delete to S3 within minutes, with an operation column on each change record. Reading the log puts much less load on the database than repeatedly querying tables. Parquet output is ready for Athena.
**Why the others are wrong:**
- A — JDBC job bookmarks track new rows by key columns that only increase. They miss updates and deletes, and every run queries the source.
- B — Hourly full dumps load the database heavily, are an hour stale, and don't produce change records.
- D — Repeated full loads put the heaviest load on the source and still don't produce change records.
**Remember:** Ongoing inserts, updates and deletes from a relational database with low source impact mean DMS full load plus CDC (log-based). For a different engine on the target, add SCT or DMS Schema Conversion.
**Read:** AWS DMS User Guide → Using a MySQL-compatible database as a source (binary logging); Using Amazon S3 as a target.

### Question 26 — Answer: A
`Domain 3 · Task 3.2 · Skill 3.2.1 · Medium · Amazon QuickSight (SPICE), Athena`

**Why A is correct:** SPICE is QuickSight's in-memory engine, so visuals respond quickly without waiting for Athena. Data in SPICE can be reused any number of times at no extra cost. Athena is queried only when the dataset is created and when it refreshes. The data changes nightly, so one scheduled refresh after the ETL job replaces hundreds of morning queries. Incremental refresh is also available for SQL sources in Enterprise edition.
**Why the others are wrong:**
- B — A provisioned cluster adds a large fixed cost and an ETL load, and direct query still runs a query for every visual.
- C — Row-level security is an access control. Athena still scans the underlying files for every visual.
- D — Cancelling large queries would break the dashboards rather than make them faster.
**Remember:** Many dashboard viewers on data that changes on a schedule means SPICE with a scheduled or incremental refresh. Direct query is for data that must be live.
**Read:** Amazon QuickSight User Guide → Importing data into SPICE; Refreshing SPICE data. (Current AWS docs call the BI service Amazon Quick Sight. The exam guide still says QuickSight.)

### Question 27 — Answer: B, D, F
`Domain 2 · Task 2.4 · Skill 2.4.1 · Medium · Amazon Redshift (distribution styles, sort keys)`

**Why B, D and F are correct:** A shared DISTKEY on customer_id (B) puts matching sales and customers rows on the same slice, so the largest and most frequent join needs no data redistribution. DISTSTYLE ALL on small, often-joined dimensions (D) puts a copy on every node, so those joins are always local and cheap to store. A sort key that starts with sale_date (F) lets zone maps skip blocks outside the queried date range.
**Why the others are wrong:**
- A — Copying a 4-billion-row fact table to every node multiplies storage and slows loads. ALL is for small tables.
- C — With a date DISTKEY, a date-range query lands on a few slices, which is skewed work, and the customer join is no longer co-located.
- E — EVEN on customers means the sales–customers join must redistribute data on every query.
**Remember:** DISTKEY goes on the large join column of the fact table and its biggest dimension. ALL is for small dimensions. The sort key goes on the most common range filter. Never use a filter column such as a date as the DISTKEY. AUTO distribution and automatic table optimization can make these choices, but the exam tests the rules.
**Read:** Amazon Redshift Database Developer Guide → Working with data distribution styles; Working with sort keys.

### Question 28 — Answer: D
`Domain 1 · Task 1.4 · Skill 1.4.6 · Easy · AWS SAM, CloudFormation`

**Why D is correct:** AWS SAM templates use shorthand resource types such as `AWS::Serverless::Function`, `AWS::Serverless::StateMachine` and `AWS::Serverless::SimpleTable`, which expand into CloudFormation. `sam local invoke` runs functions locally, and `sam build` followed by `sam deploy` packages the stack and deploys it through CloudFormation.
**Why the others are wrong:**
- A — StackSets deploy one template to many accounts and Regions. They offer no shorthand syntax and no local testing.
- B — CodeDeploy deploys application revisions. It doesn't define infrastructure such as tables and state machines.
- C — Systems Manager Automation runbooks are for operational tasks, not for repeatable, versioned infrastructure templates.
**Remember:** Serverless pipelines defined in a short template, with local testing and CloudFormation deployment, mean AWS SAM.
**Read:** AWS SAM Developer Guide → AWS SAM template anatomy; sam local invoke; sam deploy.

### Question 29 — Answer: C
`Domain 3 · Task 3.1 · Skill 3.1.4 · Easy · AWS Glue (job bookmarks)`

**Why C is correct:** Job bookmarks store state between runs, so a job reads only the S3 files added since the last committed run. You turn them on with the job's bookmark option, and the script must set `transformation_ctx` on each source and call `job.commit()` to save the state. It is a small change to the script.
**Why the others are wrong:**
- A — Crawlers update the Data Catalog, not the job's input. The job would still read every file. Without date folders, "crawl new folders only" doesn't apply.
- B — It works, but it is custom file-moving logic that can fail halfway through and leave duplicates or lost files.
- D — Auto Scaling makes the job faster but still reprocesses every file and creates duplicates.
**Remember:** "Process only new data on each Glue run" means job bookmarks (transformation_ctx plus job.commit()).
**Read:** AWS Glue Developer Guide → Tracking processed data using job bookmarks.

### Question 30 — Answer: B
`Domain 4 · Task 4.5 · Skill 4.5.1 · Medium · Redshift data sharing, Redshift Serverless`

**Why B is correct:** Redshift data sharing gives live, transactionally consistent, read-only access to producer data with no copy. It works between RA3 clusters and Serverless, across accounts and across Regions. The producer creates a datashare, adds the schema, grants it to account B and authorizes it. Account B associates the datashare and creates a database from it. Queries run on the consumer's compute, so marketing pays for its own queries.
**Why the others are wrong:**
- A — Unloading copies the data, is up to an hour stale, and is a pipeline to maintain.
- C — Daily snapshot restores copy the whole cluster and are a day stale.
- D — Cross-database queries work across databases in one cluster or namespace (or a database created from a datashare). They can't reach a database in another account's cluster.
**Remember:** Live Redshift-to-Redshift access across clusters, accounts or Regions with no copy, where the consumer pays for compute, means data sharing.
**Read:** Amazon Redshift Database Developer Guide → Sharing data across clusters → Sharing data across AWS accounts.

## Blueprint coverage
| Domain | Weight | Questions | Tasks covered |
|---|---|---|---|
| 1 — Data Ingestion and Transformation | 34% | 10 | 1.1 (3), 1.2 (3), 1.3 (1), 1.4 (3) |
| 2 — Data Store Management | 26% | 8 | 2.1 (3), 2.2 (2), 2.3 (2), 2.4 (1) |
| 3 — Data Operations and Support | 22% | 7 | 3.1 (2), 3.2 (2), 3.3 (2), 3.4 (1) |
| 4 — Data Security and Governance | 18% | 5 | 4.1 (1), 4.2 (1), 4.3 (1), 4.4 (1), 4.5 (1) |
| **Total** | 100% | **30** | All 17 task statements |

| Task | Questions (skill) |
|---|---|
| 1.1 Perform data ingestion | Q1 (1.1.10), Q7 (1.1.7), Q25 (1.1.1) |
| 1.2 Transform and process data | Q5 (1.2.10), Q13 (1.2.6), Q19 (1.2.7) |
| 1.3 Orchestrate data pipelines | Q10 (1.3.1) |
| 1.4 Apply programming concepts | Q16 (1.4.2), Q22 (1.4.7), Q28 (1.4.6) |
| 2.1 Choose a data store | Q6 (2.1.8), Q14 (2.1.7), Q17 (2.1.5) |
| 2.2 Data cataloging systems | Q9 (2.2.4), Q23 (2.2.6) |
| 2.3 Lifecycle of data | Q2 (2.3.2), Q20 (2.3.4) |
| 2.4 Data models and schema evolution | Q27 (2.4.1) |
| 3.1 Automate data processing | Q15 (3.1.1), Q29 (3.1.4) |
| 3.2 Analyze data | Q8 (3.2.5), Q26 (3.2.1) |
| 3.3 Maintain and monitor pipelines | Q3 (3.3.3), Q21 (3.3.6) |
| 3.4 Ensure data quality | Q12 (3.4.5) |
| 4.1 Authentication | Q24 (4.1.1) |
| 4.2 Authorization | Q4 (4.2.4) |
| 4.3 Encryption and masking | Q11 (4.3.3) |
| 4.4 Prepare logs for audit | Q18 (4.4.1) |
| 4.5 Data privacy and governance | Q30 (4.5.1) |

Mix: 24 multiple choice, 6 multiple response (20%). Difficulty: 9 easy, 15 medium, 6 hard.

Not covered in this mock (candidates for mock 02): COPY/UNLOAD (2.3.1), DMS Schema Conversion/SCT (2.4.3), Bedrock knowledge bases (2.4.6), Glue Data Quality and DataBrew rules (3.4.1–3.4.3), Macie PII discovery (4.5.2), Secrets Manager rotation (4.1.3), Athena SQL window functions (3.2.6), MSK, S3 event triggers (1.1.6).

## Scoring sheet
| Domain | Questions | Correct | % | Exam weight |
|---|---|---|---|---|
| 1 — Ingestion and Transformation | 10 (Q1, 5, 7, 10, 13, 16, 19, 22, 25, 28) | | | 34% |
| 2 — Data Store Management | 8 (Q2, 6, 9, 14, 17, 20, 23, 27) | | | 26% |
| 3 — Operations and Support | 7 (Q3, 8, 12, 15, 21, 26, 29) | | | 22% |
| 4 — Security and Governance | 5 (Q4, 11, 18, 24, 30) | | | 18% |
| **Total** | **30** | | | |

## Currency notes (facts checked on 29 Dec 2026)
- **CloudTrail Lake** is still in the exam guide (skill 4.4.3), but AWS closed it to new customers on 31 May 2026. Existing customers can keep using it. On the exam, still treat it as "SQL over CloudTrail events with no infrastructure to manage". For a new account, use trails with Athena.
- **QuickSight** is called Amazon Quick Sight in current AWS documentation. The exam guide still says Amazon QuickSight.
- **Bedrock** now has Standard, Flex, Priority and Reserved service tiers. Both Flex and batch inference are discounted against Standard, and batch inference remains the purpose-built option for bulk offline jobs.
