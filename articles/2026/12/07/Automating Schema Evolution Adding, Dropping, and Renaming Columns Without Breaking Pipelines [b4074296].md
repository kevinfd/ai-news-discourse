---
id: "b4074296eadc492c"
title: "Automating Schema Evolution: Adding, Dropping, and Renaming Columns Without Breaking Pipelines"
url: "https://kdnuggets.com/automating-schema-evolution-adding-dropping-and-renaming-columns-without-breaking-pipelines"
link: "https://kdnuggets.com/automating-schema-evolution-adding-dropping-and-renaming-columns-without-breaking-pipelines"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-07T13:00:00Z"
published_date: "2026-12-07"
collected_at: "2026-12-07T13:04:59Z"
authors: ["KDnuggets"]
language: "en"
summary: "Learn how Apache Iceberg handles adding, dropping, renaming, and widening columns across Apache Spark and BigQuery on Google Cloud, and how to build a schema gate that applies safe changes and blocks breaking ones."
tags: []
orgs: ["Google"]
topics: ["jobs & society", "chips & infrastructure"]
content_source: "fulltext"
word_count: 3474
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/kd-automating-schema-evolution-adding-dropping-and-renaming-columns-without-breaking-pipelines-feature.png"
discussion_url: null
score: null
comments: null
community: null
---

# Automating Schema Evolution: Adding, Dropping, and Renaming Columns Without Breaking Pipelines

KDnuggets · KDnuggets · 2026-12-07

Automating Schema Evolution: Adding, Dropping, and Renaming Columns Without Breaking Pipelines
Learn how Apache Iceberg handles adding, dropping, renaming, and widening columns across Apache Spark and BigQuery on Google Cloud, and how to build a schema gate that applies safe changes and blocks breaking ones.
Consider this scenario: an upstream team adds a field to its payload, renames another, and ships on a Tuesday. By Wednesday morning, a dashboard is empty and a nightly job has failed, even though nobody touched either one. Schema drift usually leaves the table intact and breaks whatever reads it.
Apache Iceberg solves the storage half of this problem. It tracks every column by an ID rather than by name or position, so adding, dropping, renaming, and widening a column are metadata-only commits. It never rewrites a data file, and it never causes an old file to be misread. On Google Cloud, a schema change to an Apache Iceberg table in the Lakehouse runtime catalog is committed once and is visible to both Apache Spark and BigQuery, so there is no engine-specific schema to migrate.
The other half is still yours. A table survives a rename without complaint, but a downstream query that references the old column name doesn't.
This article is for data platform engineers who own an ingest pipeline that other teams query. I run each kind of column change on one shared orders table, written with Managed Service for Apache Spark and queried by BigQuery, and show what each change does to readers on the other engine. Then I build a schema gate that auto-applies safe changes from the ingest job and blocks the breaking ones. Partition evolution is a separate topic and isn't covered here.
I ran every command here in a fresh Google Cloud project in November 2026, and I've reported the outputs as they came back. Several features used here are in Preview, so check the current documentation if something behaves differently. You can find the full set of scripts inthis repository.
Why Column Changes Are Metadata-Only
Formats like CSV track columns by position, and plain Parquet readers usually match them by name. Both break in predictable ways. Insert a column in the middle of a CSV, and every column after it shifts. Rename a Parquet column, and older files suddenly look like they're missing it.
Apache Iceberg gives each column a permanent field ID when it's created, and data files store values against that ID. The name is only a label in the table's metadata. That one design choice gives you the guarantees that make schema change safe for storage:
- An added column never reads values that belong to another column. Old files don't contain it, so readers see NULL.
- A dropped column doesn't change the values of any other column.
- A renamed column keeps its ID, so old and new files are read the same way.
- A type change is allowed only when it's a safe promotion, and the stored values are reinterpreted on read without being rewritten.
The schema lives in the table's metadata.json file. Each version of the file holds the full list of schemas the table has ever had, plus a current-schema-id pointing at the active one. These are the first four schemas from my run, read straight from that file:
schema 0 [(1, 'order_id', 'long'), (2, 'customer_id', 'int'), (3, 'status', 'string'), (4, 'amount', 'decimal(10, 2)'), (5, 'quantity', 'int'), (6, 'updated_at', 'timestamptz')]
schema 1 [... (6, 'updated_at', 'timestamptz'), (7, 'channel', 'string')]
schema 2 [(1, 'order_id', 'long'), (2, 'customer_id', 'long'), ... (5, 'quantity', 'long'), ...]
schema 3 [... (7, 'channel', 'string'), (8, 'discount_code', 'string')]
IDs only ever go up. Column 8 is the eighth column this table has ever had, even after others are dropped.
A schema change is a commit like any other. The writer builds a new metadata.json with the new schema and asks the Lakehouse runtime catalog to swap the table's pointer to it. If an ingest job committed in the meantime, the swap is refused, and one side has to refresh and retry. This is the same optimistic concurrency behavior covered in the previous article in this series. So schema changes and running writers compete for the same pointer, which matters later for timing.
Creating the Catalog and the Orders Table
The catalog setup follows the previous article: a bucket, then a multiple-bucket catalog in credential vending mode. Every command and query uses shell-style placeholders, such as ${PROJECT_ID}, that you replace with your own values.
gcloud storage buckets create gs://${BUCKET_NAME} --location=${REGION} --uniform-bucket-level-access
gcloud biglake iceberg catalogs create schema_evo_catalog \
  --project=${PROJECT_ID} \
  --catalog-type=biglake \
  --default-location=gs://${BUCKET_NAME} \
  --credential-mode=vended-credentials
Credential vending mode isn't optional here (see "Step 1: Creating the Catalog" of the previous article). Automatic table maintenance (table management) requires it at the catalog level. The table is created through the Apache Iceberg REST catalog endpoint in the Lakehouse runtime catalog, not as a BigQuery Apache Iceberg managed table. BigQuery Apache Iceberg managed tables accept external writes only through the BigQuery Storage Write API, and changing their files outside BigQuery can lead to data loss. A table that Apache Spark writes to directly needs to live in the runtime catalog.
There's no Trino this time, so there's no cluster either. Every step runs as a Managed Service for Apache Spark batch, configured the way Google'sApache Spark and BigQuery quickstart shows:
gcloud dataproc batches submit pyspark run_sql.py \
  --region=${REGION} --version=2.2 \
  --deps-bucket=gs://${DEPS_BUCKET} \
  --properties="spark.sql.defaultCatalog=schema_evo_catalog,\
spark.sql.catalog.schema_evo_catalog=org.apache.iceberg.spark.SparkCatalog,\
spark.sql.catalog.schema_evo_catalog.type=rest,\
spark.sql.catalog.schema_evo_catalog.uri=https://biglake.googleapis.com/iceberg/v1/restcatalog,\
spark.sql.catalog.schema_evo_catalog.warehouse=bl://projects/${PROJECT_ID}/catalogs/schema_evo_catalog,\
spark.sql.catalog.schema_evo_catalog.io-impl=org.apache.iceberg.gcp.gcs.GCSFileIO,\
spark.sql.catalog.schema_evo_catalog.header.x-goog-user-project=${PROJECT_ID},\
spark.sql.catalog.schema_evo_catalog.header.X-Iceberg-Access-Delegation=vended-credentials,\
spark.sql.catalog.schema_evo_catalog.rest.auth.type=org.apache.iceberg.gcp.auth.GoogleAuthManager,\
spark.sql.extensions=org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions" \
  -- gs://${DEPS_BUCKET}/sql/spark/01_create_table.sql
One setup detail matters in a new project: batches run on the region's default subnet, and that subnet needs Private Google Access turned on. The repo's setup script runs gcloud compute networks subnets update default --enable-private-ip-google-access for you.
Apache Spark creates the table so that every property exists from the first commit:
CREATE TABLE schema_evo_catalog.shop.orders (
  order_id     BIGINT,
  customer_id  INT,
  status       STRING,
  amount       DECIMAL(10,2),
  quantity     INT,
  updated_at   TIMESTAMP
)
USING iceberg
TBLPROPERTIES (
  'format-version'                       = '2',
  'gcp.biglake.bigquery-dml.enabled'     = 'true',
  'gcp.biglake.table-management.enabled' = 'true',
  'write.delete.mode'                    = 'copy-on-write',
  'write.update.mode'                    = 'copy-on-write',
  'write.merge.mode'                     = 'copy-on-write',
  'write.spark.accept-any-schema'        = 'true'
);
The first gcp.biglake property turns on BigQuery Data Manipulation Language (DML) and Data Definition Language (DDL) for the table, which are in Preview. The second turns on automatic table maintenance. The three copy-on-write settings are what both of those expect. The last one, write.spark.accept-any-schema, lets an Apache Spark write carry columns the table doesn't have yet, which the next section depends on.
That last property has a side effect worth knowing before your first insert. It makes Apache Spark match incoming columns by name instead of by position. A plain INSERT ... VALUES has no column names (Apache Spark assigns col1, col2, and so on), so my first load failed:
ERROR: Field col1 not found in source schema
Naming the values fixes it:
INSERT INTO schema_evo_catalog.shop.orders
SELECT * FROM VALUES
  (1001, 501, 'pending', 49.99,  2, TIMESTAMP '2026-11-01 09:15:00'),
  (1002, 502, 'paid',    120.00, 1, TIMESTAMP '2026-11-01 10:42:00'),
  (1003, 501, 'shipped', 18.50,  3, TIMESTAMP '2026-11-01 11:05:00'),
  (1004, 503, 'pending', 75.25,  1, TIMESTAMP '2026-11-02 08:30:00'),
  (1005, 504, 'paid',    260.00, 6, TIMESTAMP '2026-11-02 13:20:00')
AS v(order_id, customer_id, status, amount, quantity, updated_at);
SHOW TBLPROPERTIES confirmed every setting, and a query returned all five rows.
Adding Columns Automatically with Schema Merge
The first change is the friendliest one. The ingest job starts sending a channel field that the table has never seen. With write.spark.accept-any-schema on the table and mergeSchema on the write, Apache Iceberg adds the column in the same commit as the data:
batch.writeTo("shop.orders").option("mergeSchema", "true").append()
The job prints the table's columns before and after the write:
>>> Table columns before the write:
['order_id', 'customer_id', 'status', 'amount', 'quantity', 'updated_at']
>>> Table columns after the write:
['order_id', 'customer_id', 'status', 'amount', 'quantity', 'updated_at', 'channel']
No ALTER TABLE, and no separate migration step. BigQuery picked up the new column on its next query, with NULL for the five rows written before it existed:
SELECT order_id, status, channel
FROM `${PROJECT_ID}.schema_evo_catalog.shop.orders`
ORDER BY order_id;+----------+---------+---------+
| order_id | status  | channel |
+----------+---------+---------+
|     1001 | pending | NULL    |
|     1002 | paid    | NULL    |
|     1003 | shipped | NULL    |
|     1004 | pending | NULL    |
|     1005 | paid    | NULL    |
|     1006 | pending | web     |
|     1007 | paid    | app     |
|     1008 | pending | store   |
+----------+---------+---------+
Columns can come from the other side too. BigQuery DDL on Apache Iceberg tables in the Lakehouse runtime catalog is in Preview, and the only operations documented for it are ADD COLUMN (a schema change) and SET OPTIONS (table properties). So the second planned column, discount_code, comes from BigQuery:
ALTER TABLE `${PROJECT_ID}.schema_evo_catalog.shop.orders` ADD COLUMN discount_code STRING;
Apache Spark saw it right away, wrote SAVE10 into it for a new order, and BigQuery read that value back. But Apache Spark's DESCRIBE also showed something I hadn't asked for:
|customer_id  |bigint       |NULL   |
|quantity     |bigint       |NULL   |
...
|discount_code|string       |NULL   |Both customer_id and quantity had been created as INT. The schema history earlier in this article shows exactly when they changed: schema 2 promotes both from int to long, and schema 3, one step later, adds discount_code. Nothing else touched the table in between, so in my run the promotion came with BigQuery's ALTER TABLE. The field IDs stayed the same (2 and 5), so no data was rewritten, and nothing broke. But if a downstream consumer depends on 32-bit integers, an ADD COLUMN from BigQuery silently widens those columns to 64-bit.
Widening a Column Type
The planned change was widening quantity from INT to BIGINT, but BigQuery had already done that in the previous step. To show the change cleanly, I ran it on a small Apache Spark-only table, widen_demo, with a qty INT column and two rows. The question is whether widening rewrites any data.
SELECT COUNT(*) AS data_files FROM schema_evo_catalog.shop.widen_demo.files;
SELECT COUNT(*) AS metadata_files FROM schema_evo_catalog.shop.widen_demo.metadata_log_entries;ALTER TABLE schema_evo_catalog.shop.widen_demo ALTER COLUMN qty TYPE BIGINT;
The same two data files and one extra metadata file. The old files still hold 32-bit values, and readers promote them to 64-bit as they read. A value that wouldn't fit in INT went in right afterward, and BigQuery read it without any change on its side:
+----+------------+
| id |    qty     |
+----+------------+
|  1 |          2 |
|  2 |          7 |
|  3 | 5000000000 |
+----+------------+
Apache Iceberg allows only promotions that can't lose information. In format version 2, those are int to long, float to double, and decimal(P, S) to decimal(P2, S), where P2 is larger and the scale stays the same. Anything else is refused, including going back:
ALTER TABLE schema_evo_catalog.shop.widen_demo ALTER COLUMN qty TYPE INT;ERROR: [NOT_SUPPORTED_CHANGE_COLUMN] ALTER TABLE ALTER/CHANGE COLUMN is not supported for changing
`schema_evo_catalog`.`shop`.`widen_demo`'s column `qty` with type "BIGINT" to `qty` with type "INT".
Decimals need one more check when BigQuery reads the same table. BigQuery's NUMERIC type has a precision of 38 and a scale of 9, which leaves room for 29 digits before the decimal point. A wider Apache Iceberg decimal can be legal and still not fit. I tested where the line sits with a scratch table holding a DECIMAL(18,4) column:
The second attempt failed at the catalog with BadRequestException: Malformed request: Request contains an invalid argument. Apache Spark would allow it, and the Apache Iceberg spec allows it. The limit lines up exactly with what NUMERIC can hold, so plan decimal widenings with BigQuery's precision in mind, not just Apache Iceberg's. A separate table created with DECIMAL(38,12), a scale above nine, was accepted, and BigQuery read its value 0.123456789012 without trouble. So the integer digits are the side to watch.
This behavior was observed in my run. You can find the documented limitations here.
Renaming and Dropping: Tables Are Safe, but Queries Break
Renames and type changes run from Apache Spark. Renaming amount to order_total is a single statement:
ALTER TABLE schema_evo_catalog.shop.orders RENAME COLUMN amount TO order_total;
Apache Spark reads every old value under the new name right away, from data files written when the column was still called amount. The table's metadata, read with gcloud biglake iceberg tables describe, shows why. The new schema keeps the same ID:
    - id: 4
      name: order_total
      required: false
      type: decimal(10, 2)
The table is fine. The downstream query is not. Any BigQuery query written against the old name fails the moment the rename commits:
SELECT order_id, amount FROM `${PROJECT_ID}.schema_evo_catalog.shop.orders`;
The usual fix is to hide a rename behind a view so old queries keep working. That isn't available across both engines here. Apache Iceberg tables in the Lakehouse runtime catalog can't be renamed. A view also can't share a name with an existing table, so it can't stand in for one. While the Lakehouse runtime catalog supportsApache Iceberg views for open source engines such as Apache Spark and Trino, BigQuery SQL doesn't support querying Apache Iceberg views. Because no single catalog view spans both Apache Spark and BigQuery, the rename is done with expand-and-contract instead.
So I undid the hard rename and redid it in four steps:
- Expand: add order_total as a new column alongside amount, and have writers fill both.
- Backfill: copy amount into order_total for existing rows.
- Migrate: move every reader to order_total, while amount still works.
- Contract: drop amount once nothing reads it.
The expand step is a normal ADD COLUMN from Apache Spark, plus a dual-write. The backfill is row-level work, and in this setup row-level work belongs to BigQuery DML:
UPDATE `${PROJECT_ID}.schema_evo_catalog.shop.orders`
SET order_total = amount
WHERE order_total IS NULL;Number of affected rows: 9
Nine existing rows were backfilled, and the dual-written order already had both values. During the migrate step, old and new queries both work:
+----------+--------+-------------+
| order_id | amount | order_total |
+----------+--------+-------------+
|     1001 |  49.99 |       49.99 |
|     1002 |    120 |         120 |
|     ...  |   ...  |         ... |
|     1011 |   27.4 |        27.4 |
+----------+--------+-------------+
The contract step is a drop, so it's worth knowing what a drop does. Dropping a column is metadata-only too. I counted the data files before and after dropping discount_code:
>>> SELECT COUNT(*) AS data_files FROM schema_evo_catalog.shop.orders.files
2
>>> ALTER TABLE schema_evo_catalog.shop.orders DROP COLUMN discount_code
OK
>>> SELECT COUNT(*) AS data_files FROM schema_evo_catalog.shop.orders.files
2
The values are still in those files. They just belong to a field ID the current schema no longer has. So re-adding a column with the same name doesn't bring the old values back, because the new column gets a new ID:
>>> ALTER TABLE schema_evo_catalog.shop.orders ADD COLUMN discount_code STRING
OK
>>> SELECT order_id, discount_code FROM schema_evo_catalog.shop.orders WHERE order_id = 1009
|1009    |NULL         |Order 1009 had SAVE10 before the drop. After the re-add, it's NULL. Treat a drop as final for that column's data, even though the bytes are still on disk. Run drops from Apache Spark, too. Thetable options documentation lists a known issue with BigQuery DDL: an ALTER TABLE ... DROP COLUMN followed immediately by re-adding a column with the same name isn't supported.
A Schema Gate for the Ingest Job
Everything above was done on purpose, one change at a time. Real drift arrives inside an ingest batch, unannounced. Schema merge would happily accept a new column, but it would also let a producer's rename turn into one new column plus a silently missing one. The gate sits between the batch and the table and sorts every difference into one of two buckets.
It auto-applies new columns and legal widenings (int to bigint, float to double, and decimal precision increases at the same scale). It blocks missing columns, narrowed or incompatible types, and probable renames. A probable rename is a column that disappeared while a new column of the same type appeared. A blocked batch writes nothing.
The core is a comparison of two schemas:
def plan(table_schema, batch_schema):
    table = {f.name: f.dataType for f in table_schema.fields}
    batch = {f.name: f.dataType for f in batch_schema.fields}
    missing = [c for c in table if c not in batch]
    new = [c for c in batch if c not in table]
    apply, block = [], []
    # A column that vanished plus a new column of the same type looks like a rename.
    for m in list(missing):
        twin = next((n for n in new if batch[n] == table[m]), None)
        if twin:
            block.append(f"probable rename: {m} -> {twin} ({table[m].simpleString()})")
            missing.remove(m)
            new.remove(twin)
    block += [f"missing column: {m}" for m in missing]
    apply += [("add", n, batch[n]) for n in new]
    for c in table:
        if c in batch and batch[c] != table[c]:
            if is_widening(table[c], batch[c]):
                apply.append(("widen", c, batch[c]))
            elif is_widening(batch[c], table[c]):
                block.append(f"narrowing: {c} {table[c].simpleString()} -> {batch[c].simpleString()}")
            else:
                block.append(f"incompatible type: {c} {table[c].simpleString()} -> {batch[c].simpleString()}")
    return apply, block
If block is empty, the gate runs an ALTER TABLE for each planned change and appends the batch. Otherwise it stops. Narrowing is blocked even though Apache Spark could cast an INT into a BIGINT column without complaint. A producer that starts sending a smaller type has changed its contract, and someone should look at that before it reaches the table.
I tested it against three batches in one Managed Service for Apache Spark run:
>>> Table schema before the gate:
order_id bigint, customer_id bigint, status string, quantity bigint, updated_at timestamp, channel string, order_total decimal(10,2)
=== Batch 1: new column + widened decimal
  + add   gift_wrap boolean
  ^ widen order_total decimal(12,2)
  DECISION: APPLIED 2 change(s), wrote 2 row(s).
=== Batch 2: missing column + narrowed type
  x missing column: channel
  x narrowing: quantity bigint -> int
  DECISION: BLOCKED, nothing written. Needs human review.
=== Batch 3: renamed column
  x probable rename: status -> order_status (string)
  DECISION: BLOCKED, nothing written. Needs human review.
>>> Table schema after the gate:
order_id bigint, customer_id bigint, status string, quantity bigint, updated_at timestamp, channel string, order_total decimal(12,2), gift_wrap boolean
Batch 1 evolved the table and landed. Batch 2 would have written orders with no channel and a narrower quantity, and Batch 3 would have created an order_status column while leaving status empty for new rows. Neither got in. BigQuery saw the result on its next query: gift_wrap set for the two new orders, NULL for the rest, and order_total now reported as NUMERIC(12, 2).
The rename case is a heuristic, and it can be wrong. A producer could genuinely drop one string column and add an unrelated one in the same release. That's still the right call. Blocking a false positive costs a review, while letting a real rename through costs a silent gap in your data. The comparison is also top-level only. A new field inside a struct column changes the whole struct type, so the gate blocks it as an incompatible type, and a case-only change such as Status to status is flagged as a probable rename.
Conclusion
Every column change in this walkthrough was metadata-only, and Apache Spark and BigQuery both saw each one on their next query. What differed was the effect on readers:
Adds and widenings are safe to automate. Renames and drops are safe for the table and unsafe for everyone who queries it, which is why the gate blocks them and why the rename went through expand-and-contract.
If I were running this in production, here's what I'd focus on:
- Keep the schema history in check. Every schema change writes a new metadata.json, and each one carries every schema the table has ever had. My small test table went through twelve schema changes in one afternoon. Turn on write.metadata.delete-after-commit.enabled and set write.metadata.previous-versions-max so old metadata files are cleaned up, and let automatic table maintenance handle compaction and snapshot expiration. Automatic table maintenance doesn't expire schemas or partition specs, so every metadata.json keeps the full schema history even with table management enabled. Also, when managed capabilities are enabled, other Iceberg write properties can be set from open source engines, but BigQuery writes and table management jobs might not comply with them, so the write.metadata.* cleanup settings mainly apply to Spark commits.
- Time schema changes between ingest runs. A schema change and an ingest commit compete for the same catalog pointer. Run ALTER TABLE statements in the gap between batches, or from the ingest job itself as the gate does, so a migration and a large write don't keep forcing each other to retry.
- Keep a human on breaking changes. The gate's job is to stop the batch and say why. Route blocked batches to whoever owns the producer contract, and run renames and drops as planned expand-and-contract changes. Check that the backfill actually landed before the contract step. Once the old column is dropped, its old values don't come back.
- Finally, remember which engine changes what. BigQuery can add columns, and that ADD COLUMN can promote INT columns to INT64 along the way. Drops, renames, and type changes belong to Apache Spark. Write that split into your runbook, and nobody will have to rediscover it.
