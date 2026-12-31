# DEA-C01 Mock 01 — Results (31 Dec 2026)

## Summary
Score **13/30 (43%)**. Weighted by exam domain: 43%. On the 27 questions you answered: 48%.

**Readiness: not ready.** Domain 2 (Data Store Management, 26% of the exam) is the main gap at 1/8. Running out of time cost 3 questions, but it isn't the main problem: with all 3 right you would still be at 53%.

Three patterns explain most of the misses:
1. **You overrode hard constraints in the stem (5 misses: Q8, Q14, Q17, Q18, Q20).** The option you chose works, but it breaks a requirement the stem states:
   - Q8: "timing cannot be predicted", so not reserved nodes.
   - Q14: "no scheduled compaction jobs", so not Iceberg in a general purpose bucket.
   - Q17: "no pipeline that copies data", so not DMS.
   - Q18: "this one bucket", so not all buckets.
   - Q20: "must not consume write capacity", so not BatchWriteItem.
2. **You picked "add capacity" over the purpose-built feature (Q1, Q8, Q19).** In each case the stem describes a specific bottleneck, and the fix is the feature built for it, not more resources:
   - Q1: on-demand mode instead of enhanced fan-out.
   - Q8: reserved nodes plus concurrency scaling instead of Serverless.
   - Q19: more workers instead of file grouping.
3. **Feature gaps on limits and newer topics (Q6, Q9, Q22, Q23):** vector index types, partition projection, Lambda storage limits, and SageMaker Catalog.

Confidence calibration: when you marked H you were right 7 times out of 12. The 5 confident-wrong answers are the beliefs to fix first. On 3 of your 4 multiple-response misses you got one of the two right, but these questions are all-or-nothing.

## By domain
| Domain | Weight | Score | % | Misconceptions (wrong, H) | Gaps (wrong, M/L) | Fragile (right, L) | Unanswered |
|---|---|---|---|---|---|---|---|
| 1 Ingestion and Transformation | 34% | 5/10 | 50% | Q1, Q19, Q22 | Q16, Q28 | Q7 | — |
| 2 Data Store Management | 26% | 1/8 | **13%** | Q9, Q17 | Q6, Q14, Q20, Q23 | — | Q27 |
| 3 Operations and Support | 22% | 5/7 | 71% | — | Q8 | Q12, Q21 | Q29 |
| 4 Security and Governance | 18% | 2/5 | 40% | — | Q18, Q24 | — | Q30 |
| **Total** | | **13/30** | **43%** | 5 | 9 | 3 | 3 |

Domain 3 looks like a pass, but 2 of its 5 correct answers were guesses, so it is closer to 57%.

**Strengths (right and sure):**
- S3 Lifecycle (Q2)
- EventBridge alerts for Glue jobs (Q3)
- Bedrock batch inference (Q5)
- Cross-account KMS (Q11)
- MWAA (Q15)
- DMS change data capture (Q25)
- QuickSight SPICE (Q26)

## Weak areas (ranked)
1. **Choosing and accessing data stores (Tasks 2.1, 2.4).** Missed Q6, Q14 and Q17; Q27 unanswered.
   - Q17 (confident): you treated replication with DMS as the default way to use another database's data from Redshift. Federated query reads it in place.
   - Q14: you knew Iceberg was the answer, but missed that S3 Tables removes the maintenance jobs.
2. **Catalogs and partitions (Task 2.2).** Missed Q9 and Q23.
   - Q9 (confident): you believed crawlers are the way to keep partitions current. When there are tens of thousands of partitions and only Athena reads the table, use partition projection.
   - Q23: you confused LF-Tags, which control access, with a business catalog that has a glossary and a subscribe-and-approve flow (SageMaker Catalog).
3. **Lambda configuration and serverless deployment (Task 1.4).** Missed Q16, Q22 and Q28, so 0 of 3.
   - Q22 (confident): you put 25 GB of files in Lambda layers. Layers allow only 250 MB unzipped in total.
   - Q16: you confused provisioned concurrency (fixes cold starts) with reserved concurrency (caps how many run at once).
   - Q28: you didn't recognise SAM's local testing and one-command deploy.
4. **Performance: find the bottleneck, don't add capacity (Tasks 1.1, 1.2, 3.3, 3.4).**
   - Missed Q1 (confident): extra consumers on a stream need enhanced fan-out.
   - Missed Q19 (confident): many small files in Glue need file grouping.
   - Guessed correctly on Q7 (Lambda stream error handling), Q12 (data skew) and Q21 (YARN memory).
5. **Security networking and audit (Tasks 4.1, 4.4, 4.5).** Missed Q18 and Q24; Q30 unanswered.
   - Q24: you thought the RDS interface endpoint carries database traffic. It only serves the RDS management API; the job needed an S3 gateway endpoint.
   - Q18: you logged data events for all buckets when one bucket was enough.
6. **Exam technique: pacing.** You ran out of time with 3 questions left, and Q28 looks rushed.

## Question review
| Q | Your answer | Correct | Confidence | Class | Cause | Topic |
|---|---|---|---|---|---|---|
| 1 | A | C | H | Misconception | Feature gap | Kinesis enhanced fan-out |
| 2 | A | A | H | Strength | — | S3 Lifecycle → Deep Archive |
| 3 | D | D | H | Strength | — | EventBridge Glue state-change alerts |
| 4 | B | B | M | Shaky | — | Lake Formation data filters |
| 5 | B | B | H | Strength | — | Bedrock batch inference |
| 6 | B | D | L | Gap | Feature gap | Vector indexes: HNSW vs IVFFlat |
| 7 | B, E | B, E | L | Fragile | — | Lambda stream error handling |
| 8 | B | A | L | Gap | Service confusion (cost model) | Redshift Serverless vs provisioned |
| 9 | A | C | H | Misconception | Feature gap | Athena partition projection |
| 10 | A | A | M | Shaky | — | Step Functions Standard vs Express |
| 11 | A, D | A, D | H | Strength | — | Cross-account KMS |
| 12 | D | D | L | Fragile | — | Data skew (salting) |
| 13 | C | C | M | Shaky | — | Firehose record format conversion |
| 14 | C | B | M | Gap | Overrode constraint (no scheduled jobs) | Iceberg on S3 Tables |
| 15 | D | D | H | Strength | — | MWAA |
| 16 | A, D | B, D | L | Gap | Service confusion (provisioned vs reserved) | Lambda concurrency + RDS Proxy |
| 17 | C | A | H | Misconception | Overrode constraint (no copy pipeline) | Redshift federated query |
| 18 | D | C | M | Gap | Overrode constraint (one bucket, cost) | CloudTrail data events |
| 19 | A | B | H | Misconception | Feature gap | Glue file grouping |
| 20 | A, D | A, C | M | Gap | Overrode constraint (no write capacity) | DynamoDB TTL + Streams |
| 21 | A | A | L | Fragile | — | EMR YARN memoryOverhead |
| 22 | A | D | H | Misconception | Feature gap (limits) | Lambda + EFS |
| 23 | C | B | L | Gap | Service confusion | SageMaker Catalog vs LF-Tags |
| 24 | C, D | C, E | L | Gap | Service confusion | Glue VPC: S3 gateway endpoint |
| 25 | C | C | H | Strength | — | DMS full load + CDC |
| 26 | A | A | H | Strength | — | QuickSight SPICE |
| 27 | — | B, D, F | — | Unanswered | Time | Redshift distribution and sort keys |
| 28 | A | D | — | Wrong (no confidence) | Likely rushed | AWS SAM |
| 29 | — | C | — | Unanswered | Time | Glue job bookmarks |
| 30 | — | B | — | Unanswered | Time | Redshift data sharing |

The full explanations for every question are in `DEA-C01-mock-01-answer-key.md`. Read those for Q27, Q29 and Q30 too.

## Your question: Step Functions Standard vs Express

| | Standard | Express |
|---|---|---|
| Maximum duration | 1 year | 5 minutes |
| Execution guarantee | Exactly once | At least once (asynchronous) / at most once (synchronous) |
| Wait for a job (`.sync`) or callback (`.waitForTaskToken`) | Yes | No (request-response only) |
| Execution history | Kept by the service for 90 days and visible in the console | Only if you send it to CloudWatch Logs |
| Priced by | State transitions | Number of executions + duration + memory |
| Start rate | Lower | Very high (event-scale) |
| Use for | ETL orchestration, long jobs, human approval, auditable runs | High-volume, short event processing: stream records, IoT, API backends |

Rule: if any step runs longer than 5 minutes or must wait for a Glue, EMR or Athena job, use Standard. If you run millions of short executions, use Express. You can combine them: a Standard parent can call an Express child for a high-volume step.

## Study plan

I don't have your exam date or weekly hours yet, so the schedule below assumes about 6–8 hours a week. Do the labs in a **personal sandbox account only** (not a work or production account), and create an AWS Budgets alert (for example, $10) before you start.

### 1. Choosing and accessing data stores (Tasks 2.1, 2.4)
**Master**
- Redshift remote access:

  | Where the data is | Use |
  |---|---|
  | S3 | Spectrum |
  | Live RDS or Aurora (PostgreSQL/MySQL), queried in place | Federated query |
  | Another Redshift cluster or workgroup | Data sharing |
  | Managed continuous replication from Aurora, RDS or DynamoDB, with no pipeline to run | Zero-ETL integration |
  | Transformations, other source engines, or S3 targets | DMS |

- Iceberg: row-level MERGE and DELETE, time travel, schema evolution. In a general purpose bucket you run OPTIMIZE and VACUUM yourself; S3 Tables runs compaction and snapshot expiry for you.
- Vector indexes:
  - HNSW: no training step, high recall, more memory, slower build.
  - IVFFlat: build after the data is loaded, less memory, faster build, recall depends on lists and probes.
- Redshift table design:
  - DISTKEY on the join column of the fact table and its biggest dimension.
  - ALL for small dimensions.
  - Sort key on the most common range filter.
  - Never use a filter column as the DISTKEY.
- **Fix:** before choosing a copy or replication option, check whether the stem forbids copying.

**Read** (AWS docs, service guide → topic)
- Redshift Database Developer Guide → Querying data with federated queries; Amazon Redshift Spectrum; Sharing data across clusters; Working with data distribution styles; Working with sort keys.
- Amazon S3 User Guide → S3 Tables → Maintenance for tables.
- Athena User Guide → Using Apache Iceberg tables.
- pgvector README → Indexing (HNSW, IVFFlat).

**Do** (45 min, a few cents)
1. In Athena, create an Iceberg table, then run INSERT, MERGE INTO and DELETE.
2. Query an earlier version with `FOR TIMESTAMP AS OF`.
3. Repeat in an S3 table bucket and look at its maintenance settings.
4. **Teardown:** drop the tables, delete the table bucket, and empty and delete the S3 bucket.

**Drill**

D1.1 A company stores 5 years of clickstream data as Parquet in Amazon S3, catalogued in the AWS Glue Data Catalog. Analysts occasionally join it with tables in an Amazon Redshift RA3 cluster. The company does not want to load the clickstream data into Redshift.

Which solution meets these requirements with the LEAST operational overhead?
- A. Run COPY commands to load the Parquet files into Redshift tables each night.
- B. Create an external schema that references the Glue database, and query the data with Redshift Spectrum.
- C. Create a federated query external schema that points to the S3 bucket.
- D. Create a datashare in the cluster that includes the S3 location.

<details><summary>Answer</summary>B. Spectrum queries S3 data in place through an external schema backed by the Glue Data Catalog. A loads the data, which the company doesn't want. Federated query (C) is for RDS and Aurora databases, not S3. Datashares (D) share Redshift objects, not S3 locations.</details>

D1.2 An Amazon Aurora MySQL database runs an order system. Analysts need the order data in Amazon Redshift within minutes of each change. Heavy analytical queries must not run against Aurora, and the team does not want to build or operate a replication pipeline.

Which solution meets these requirements?
- A. Create a Redshift federated query external schema over the Aurora database.
- B. Create an Aurora zero-ETL integration with Amazon Redshift.
- C. Create an AWS DMS task with ongoing replication from Aurora to Redshift.
- D. Export Aurora snapshots to S3 nightly, and query them with Redshift Spectrum.

<details><summary>Answer</summary>B. Zero-ETL replicates changes into Redshift within seconds to minutes, and AWS manages it. A runs every query against Aurora. C is a replication pipeline that you operate. D is a day out of date.</details>

D1.3 A team will load 50 million embeddings into an Aurora PostgreSQL table with pgvector. They reload the data in full once a quarter. Instance memory is tight, index build time must be short, and the team is willing to tune recall at query time.

Which index approach fits BEST?
- A. An HNSW index with high m and ef_construction values.
- B. An IVFFlat index created after the data is loaded, with lists sized to the row count and probes tuned at query time.
- C. No index, using exact nearest-neighbour search.
- D. A B-tree index on the embedding column.

<details><summary>Answer</summary>B. IVFFlat builds faster and uses less memory than HNSW. Because the data is static between reloads, building it after loading is ideal. A uses the most memory and builds slowest. C is too slow at 50 million rows. D can't do vector similarity.</details>

D1.4 A Redshift fact table with 3 billion rows is filtered by ranges of event_time in most queries. It is joined to a 100-million-row users table on user_id.

Which TWO design choices improve performance MOST? (Select TWO.)
- A. DISTKEY(user_id) on both the fact table and the users table.
- B. DISTKEY(event_time) on the fact table.
- C. A sort key on the fact table that begins with event_time.
- D. DISTSTYLE ALL on the users table.
- E. An interleaved sort key on all 10 fact table columns.

<details><summary>Answer</summary>A and C. A co-locates the big join, and C lets zone maps skip blocks outside the time range. B skews range queries onto a few slices and breaks the co-located join. D is too large a table for ALL. E adds maintenance cost for no benefit here.</details>

### 2. Catalogs and partitions (Task 2.2)
**Master**
- How to keep partitions in sync:

  | Option | When to use it |
  |---|---|
  | Crawler | Discover schemas and partitions; it costs money and adds delay |
  | `MSCK REPAIR TABLE` | Hive-style `key=value` paths only; slows down as partitions grow |
  | `ALTER TABLE ADD PARTITION` | Exact, but someone has to run it |
  | Glue job writes with `enableUpdateCatalog` and `partitionKeys` | Partitions are added as the job writes them |
  | Athena partition projection | No catalog partitions at all; Athena only; supports custom paths with `storage.location.template` |

- Three kinds of catalog:
  - Glue Data Catalog: technical metadata (schemas, partitions) for Athena, EMR and Spectrum.
  - SageMaker Catalog: business catalog (glossary, metadata forms, publish, subscribe and approval).
  - Lake Formation LF-Tags: access control only.
- **Fix:** crawlers aren't the default answer. Check which engines read the table and how many partitions it has.

**Read**
- Athena User Guide → Partition projection.
- Glue Developer Guide → Updating the schema and adding new partitions in the Data Catalog using AWS Glue ETL jobs; Defining crawlers.
- SageMaker Unified Studio User Guide → Amazon SageMaker Catalog.

**Do** (30 min, cents)
1. Upload a few files under date paths like `logs/2026/12/31/` (not Hive-style).
2. Create one Athena table using partition projection with `storage.location.template`, and a second table using a crawler.
3. Compare how quickly each sees a new day's files.
4. **Teardown:** delete the crawler, the tables and the bucket.

**Drill**

D2.1 Logs land in `s3://logs/2026/12/31/` (not `key=value` paths). Only Amazon Athena queries them, and new days must be queryable immediately.

Which solution has the LEAST operational overhead?
- A. Run MSCK REPAIR TABLE every day.
- B. Configure partition projection with a storage.location.template.
- C. Run an AWS Glue crawler every hour.
- D. Rename the objects to Hive-style paths, and then run MSCK REPAIR TABLE.

<details><summary>Answer</summary>B. Projection works out the locations from the template. MSCK (A) doesn't work on paths that aren't Hive-style. C adds cost and delay. D is a large one-off rewrite plus ongoing MSCK runs.</details>

D2.2 A table is read by Amazon Athena, Amazon Redshift Spectrum and Amazon EMR. A nightly AWS Glue ETL job writes a new date partition. The partition must be in the Data Catalog as soon as the job ends, with no additional jobs.

Which solution meets these requirements?
- A. Enable Athena partition projection on the table.
- B. Write from the Glue job with a sink that sets enableUpdateCatalog and partitionKeys.
- C. Run a Glue crawler every 6 hours.
- D. Use an S3 event to invoke a Lambda function that runs MSCK REPAIR TABLE for every object.

<details><summary>Answer</summary>B. The job registers partitions as it writes them. Only Athena uses projection (A), so Spectrum and EMR wouldn't see the partitions. C leaves a gap of up to 6 hours. D runs once per object and is custom code.</details>

D2.3 A company needs (1) one schema and partition metastore shared by Athena and EMR, and (2) a business glossary where consumers request access to datasets and owners approve.

Which TWO services meet these needs with the LEAST overhead? (Select TWO.)
- A. AWS Glue Data Catalog
- B. Amazon SageMaker Catalog
- C. An Amazon Kendra index
- D. A self-managed Hive metastore on Amazon EC2
- E. Lake Formation LF-Tags

<details><summary>Answer</summary>A and B. A is the technical metastore and B is the business catalog with subscribe and approve. Kendra (C) is search only. D works but you have to run it. LF-Tags (E) control access but have no glossary or request workflow.</details>

### 3. Lambda configuration and serverless deployment (Task 1.4)
**Master**
- Concurrency:
  - Reserved concurrency caps how many copies run and guarantees capacity for the function.
  - Provisioned concurrency keeps environments warm, which removes cold starts. It doesn't cap anything.
  - Maximum concurrency on an SQS event source caps that one source.
- Use RDS Proxy for connection pooling to RDS and Aurora.
- Storage:

  | Option | Limit and use |
  |---|---|
  | `/tmp` ephemeral storage | Up to 10 GB, per execution environment |
  | Layers | 250 MB unzipped in total |
  | Container image | Up to 10 GB |
  | EFS | Large, shared or changing files; needs a VPC |

- Timeout is at most 15 minutes. Memory goes up to 10 GB, and CPU scales with memory.
- Deployment tools:
  - SAM: short serverless templates, `sam local invoke`, `sam deploy`.
  - CDK: real programming languages, loops and reusable constructs.
  - StackSets: one template deployed to many accounts and Regions.
- **Fix:** learn the limits table above. Size-based questions hinge on it.

**Read**
- Lambda Developer Guide → Lambda quotas; Configuring reserved concurrency; Configuring provisioned concurrency; Configuring file system access; Configuring ephemeral storage.
- RDS User Guide → Amazon RDS Proxy.
- AWS SAM Developer Guide → Getting started.

**Do** (45 min, under $1)
1. Run `sam init` and add a function, a Step Functions state machine and a DynamoDB table.
2. Run `sam local invoke`, then `sam deploy --guided`.
3. Set reserved concurrency to 1 and invoke the function twice at once to see throttling.
4. **Teardown:** run `sam delete`.

**Drill**

D3.1 A Lambda function loads large libraries during initialisation. Users see multi-second delays on the first requests each morning. Traffic is predictable from 9 AM to 5 PM.

Which solution reduces the delay MOST?
- A. Set reserved concurrency on the function.
- B. Configure provisioned concurrency, scheduled for business hours.
- C. Increase the function timeout.
- D. Increase the function's ephemeral storage.

<details><summary>Answer</summary>B. Provisioned concurrency keeps environments initialised. Reserved concurrency (A) only caps or guarantees capacity, and C and D don't affect cold starts.</details>

D3.2 Each invocation of a Lambda function unzips a 6 GB archive into scratch space. The data isn't shared between invocations.

Which solution has the LEAST operational overhead?
- A. Mount an Amazon EFS file system.
- B. Package the archive in a Lambda layer.
- C. Increase the function's ephemeral storage (/tmp) to at least 6 GB.
- D. Use a container image that includes the archive.

<details><summary>Answer</summary>C. /tmp can be configured up to 10 GB. A works but needs a VPC and a file system. B exceeds the 250 MB layer limit. D doesn't fit, because the archive changes per invocation.</details>

D3.3 A team writes TypeScript. It wants to create 30 similar AWS Glue jobs in a loop with reusable components and deploy them through AWS CloudFormation.

Which tool fits BEST?
- A. An AWS SAM template
- B. An AWS CDK app
- C. CloudFormation StackSets
- D. A hand-written CloudFormation JSON template

<details><summary>Answer</summary>B. CDK gives you loops and constructs in TypeScript, and it synthesises CloudFormation. SAM (A) is declarative YAML that is short for serverless resources, but it has no loops. StackSets (C) are for deploying to many accounts. D means copying and pasting 30 times.</details>

### 4. Performance: find the bottleneck (Tasks 1.1, 1.2, 3.3, 3.4)
**Master**
- Kinesis Data Streams:
  - Writes: 1 MB/s or 1,000 records/s per shard. A hot partition key overloads one shard, and adding shards doesn't spread a single key.
  - Reads: 2 MB/s per shard and 5 GetRecords calls per second, shared by all polling consumers. Enhanced fan-out gives each consumer its own throughput.
- Lambda stream consumers:
  - Parallelization factor (up to 10 batches per shard) when the function is the bottleneck.
  - Bisect batch on error, maximum retry attempts or record age, and an S3 on-failure destination (it keeps the payload).
  - `ReportBatchItemFailures` for partial batch responses.
- Glue:
  - File grouping (`groupFiles`/`groupSize`) for many small CSV/JSON files.
  - Flex execution for jobs that aren't urgent.
  - Job bookmarks to process only new data.
- Spark: salt hot keys to fix skew. For "Container killed by YARN", raise `spark.executor.memoryOverhead`.
- **Fix:** when the stem names one bottleneck (one shard, one task, tiny tasks, one key), more or bigger resources is almost never the answer.

**Read**
- Kinesis Data Streams Developer Guide → Quotas and limits; Enhanced fan-out consumers; Resharding.
- Lambda Developer Guide → Using Lambda with Kinesis (parallelization factor, error handling).
- Glue Developer Guide → Reading input files in larger groups; Flex execution class; Job bookmarks.

**Do** (45 min, under $1)
1. Create a provisioned stream with one shard and a Lambda consumer. Send a poison record with bisect turned on, maximum retry attempts set to 2, and an S3 on-failure destination. Read the S3 record that results.
2. Register an enhanced fan-out consumer.
3. **Teardown:** delete the stream, the function and the bucket.

**Drill**

D4.1 A producer gets WriteProvisionedThroughputExceeded errors on one Kinesis shard while the other shards are idle. The partition key is the country code, and 90% of traffic comes from one country.

Which solution fixes this?
- A. Double the shard count with UpdateShardCount.
- B. Register enhanced fan-out consumers.
- C. Use a high-cardinality partition key, such as device ID.
- D. Increase the stream's retention period.

<details><summary>Answer</summary>C. Every record with the same key hashes to the same shard, so a more varied key spreads the writes. A still sends that one key to one shard. B is a read-side fix. D doesn't affect throughput.</details>

D4.2 A nightly AWS Glue Spark job runs for 1 hour starting at midnight, and its results are needed by 9 AM. The company wants to cut its cost, and some variation in start time and duration is acceptable.

Which solution meets these requirements MOST cost-effectively?
- A. Use the Flex execution class.
- B. Switch the job to G.2X workers.
- C. Turn on job bookmarks.
- D. Move the job to an Amazon EMR cluster that runs 24/7.

<details><summary>Answer</summary>A. Flex runs on spare capacity at a lower price, for jobs that aren't urgent. B costs more. C doesn't help, because the job already processes only new data. D costs more, because the cluster runs all day.</details>

D4.3 A Lambda function is the only consumer of a Kinesis stream. IteratorAge is rising steadily on all shards. There are no errors, GetRecords isn't throttled, and each batch takes 2 seconds to process.

Which change helps MOST?
- A. Turn on bisect batch on function error.
- B. Increase the event source mapping's parallelization factor.
- C. Register the function as an enhanced fan-out consumer.
- D. Increase the stream's retention period.

<details><summary>Answer</summary>B. Lambda can process up to 10 batches per shard at the same time. A only helps when there are errors. C fixes read contention, which this stream doesn't have. D only delays data loss.</details>

### 5. Security networking and audit (Tasks 4.1, 4.4, 4.5)
**Master**
- VPC endpoints:
  - Gateway endpoints exist only for S3 and DynamoDB. They are free and added to the route table.
  - Interface endpoints (PrivateLink) are ENIs charged per hour. The RDS and Redshift interface endpoints serve the *management API*, not database connections.
- A Glue connection needs a security group with a self-referencing all-TCP inbound rule, plus a path to S3.
- CloudTrail:
  - Management events (control plane, e.g. PutBucketPolicy) are logged by default, and Event history keeps 90 days of them.
  - Data events (object-level GetObject/DeleteObject, Lambda Invoke) are opt-in on a trail. Scope them with advanced event selectors by ARN and read or write.
- Redshift data sharing: live, read-only access with no copy. The consumer uses its own compute, and it works across accounts and Regions.
- **Fix:** for "this one bucket" or "MOST cost-effective", scope the logging narrowly.

**Read**
- VPC PrivateLink Guide → Gateway endpoints.
- Glue Developer Guide → Setting up a VPC to connect to JDBC data stores.
- CloudTrail User Guide → Logging data events; Viewing events with Event history.
- Redshift Database Developer Guide → Data sharing.

**Do** (30 min, cents)
1. Add a data event selector to a trail for write events on one test bucket.
2. Delete an object, then query the trail logs in Athena to find the principal.
3. Create an S3 gateway endpoint and check the route table.
4. **Teardown:** remove the selector, or the trail if you created it, and delete the endpoint and the bucket.

**Drill**

D5.1 A job in private subnets with no internet access must read and write Amazon DynamoDB.

Which solution meets this requirement MOST cost-effectively?
- A. Add a NAT gateway.
- B. Create a DynamoDB gateway VPC endpoint, and add it to the route table.
- C. Create an interface endpoint for AWS Lambda.
- D. Peer the VPC with another VPC that has internet access.

<details><summary>Answer</summary>B. The DynamoDB gateway endpoint is free and keeps traffic private. A adds cost and an internet path. C is the wrong service. D doesn't give private access to DynamoDB.</details>

D5.2 Someone changed the bucket policy on a data lake bucket yesterday. The account has never had a trail, AWS Config or S3 server access logging turned on.

How can the team find who made the change?
- A. Turn on CloudTrail data events for the bucket now.
- B. Search CloudTrail Event history for the PutBucketPolicy event.
- C. Review the bucket's configuration timeline in AWS Config.
- D. Search the S3 server access logs.

<details><summary>Answer</summary>B. PutBucketPolicy is a management event, and Event history keeps 90 days of them with no trail needed. A wouldn't log past events, and this isn't a data event anyway. C and D were never turned on.</details>

D5.3 A data science team wants to run heavy queries on live data in a central Amazon Redshift RA3 cluster. Their queries must not compete with the cluster's dashboards for compute.

Which solution meets these requirements?
- A. Create user accounts for the team on the cluster, with their own WLM queue.
- B. Create a datashare, and consume it from a separate Redshift Serverless workgroup.
- C. UNLOAD the data to S3 nightly, and query it with Spectrum from the same cluster.
- D. Restore a snapshot to a second cluster every day.

<details><summary>Answer</summary>B. The consumer workgroup queries live data with its own compute. A still shares the cluster's compute. C and D are out of date, and C also uses the producer's compute.</details>

### 6. Exam technique
- **Pace:** 2 minutes per question (65 in 130 minutes on the real exam). Checkpoints: Q10 at 20 minutes, Q20 at 40 minutes. If a question passes 2.5 minutes, pick your best answer, flag it and move on. Never leave a blank; there's no penalty for guessing.
- **Read constraints first.** Before reading the options, note the qualifier (MOST cost-effective, LEAST overhead) and every hard requirement ("no copy", "no scheduled jobs", "one bucket", "no write capacity"). Then eliminate any option that breaks one of them before comparing the rest. This alone would have fixed up to 5 of your misses.
- **Distrust "add capacity" options** when the stem describes a specific bottleneck.

## Schedule: 8 weeks at 6–8 h/week, starting Mon 4 Jan 2027 → exam week of 1 Mar 2027

Budget: about 56 hours. About 20 hours go to the five weak areas, 15 to topics mock 01 didn't cover, 12 to mocks and their review, and 9 to practice questions and buffer.

| Week | Dates | Focus | Checkpoint |
|---|---|---|---|
| 1 | 4–10 Jan | Area 1, data stores: Redshift access patterns, distribution and sort keys, Iceberg and S3 Tables, vector indexes | Drills D1.1–D1.4 |
| 2 | 11–17 Jan | Area 2, catalogs and partitions, plus the rest of Domain 2: COPY/UNLOAD, S3 Lifecycle and Object Lock, DynamoDB TTL and modelling, SCT / DMS Schema Conversion, Bedrock knowledge bases | Drills D2.1–D2.3 |
| 3 | 18–24 Jan | Area 3, Lambda and SAM/CDK, plus orchestration: Step Functions, MWAA, EventBridge | **Mock 02** (60 min, weighted to weak tasks): **65%+** |
| 4 | 25–31 Jan | Area 4, performance: Kinesis, Firehose, MSK, Glue (bookmarks, grouping, Flex, workers), EMR, Spark skew and memory | Drills D4.1–D4.3 |
| 5 | 1–7 Feb | Area 5, security: VPC endpoints, IAM/KMS, Lake Formation, Secrets Manager, Macie, CloudTrail, Config, Redshift security and data sharing | **Mock 03** (60 min, fresh): **75%+** |
| 6 | 8–14 Feb | Domain 3 operations and data quality: Glue Data Quality, DataBrew, Athena SQL (window functions, CTAS, workgroups), QuickSight, CloudWatch Logs Insights. AWS Skill Builder official practice question set. Re-drill misses from mocks 02 and 03. | Practice set: 75%+ |
| 7 | 15–21 Feb | **Full-length mock 1** (65 questions, 130 min) and review | **Go/no-go: 80%+, no domain below 70%** |
| 8 | 22–28 Feb | Fix the remaining gaps. Full-length mock 2 by midweek. Light review only in the last 2 days. | Second 80%+ confirms |
| Exam | 1–5 Mar | Sit DEA-C01 | — |

- **If you're ahead:** if both 60-minute mocks score 80%+ by week 5, you can sit 1–2 weeks earlier, around mid-February.
- **If you're behind:** if a checkpoint misses by more than 5 points, add a week on that checkpoint's areas and move the exam back 2 weeks.

Booking: book now for the week of 1 March so you have a deadline, and use the week 7 result to keep or move the date. Check AWS's current rescheduling policy when you book.

## Next mock
Ask the coach for mock 02 after weeks 1–2. It will weight toward the weak tasks above and won't repeat mock 01's scenarios.
