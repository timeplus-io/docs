# Timeplus Enterprise 2.8
Each release of Timeplus Enterprise includes the following components:

* timeplusd: The core SQL engine
* timeplus_appserver: The application server providing web console access and REST API
* timeplus_web: The web console static resources, managed by timeplus_appserver
* timeplus_connector: The service providing extra sources and sinks, managed by timeplus_appserver
* timeplus: The CLI (Command Line Interface) to start/stop/manage the deployment.

Each component maintains its own version numbers. The version number for each Timeplus Enterprise release represents a verified combination of these components.

## Key Highlights
Key highlights of this release:
* New Compute Node server role to [run materialized views elastically](/materialized-view) with checkpoints on S3 storage.
* Timeplus can read or write data in Apache Iceberg tables. [Learn more](/iceberg-sink)
* Timeplus can read or write PostgreSQL tables directly via [PostgreSQL External Table](/pg-external-table) or look up data via [dictionaries](/dictionary#source_pg).
* Use S3 as the [tiered storage](/append-stream-tiered-storage) for streams.
* New SQL command to [rename streams](/sql-rename-stream) or [columns](/sql-alter-stream#rename-column).
* JavaScript UDFs benefit from multiple V8 instances, improving concurrency and isolation.
* A new page to visualize nodes in a cluster.
* New page to view the details of streams or materialized views.
* Major improvements for Materialized Views
* Major stability improvements for cluster

## Supported OS {#os}
|Deployment Type| OS |
|--|--|
|Linux bare metal| x64 or ARM chips: Ubuntu 20.04+, RHEL 8+, Fedora 35+, Amazon Linux 2023|
|Mac bare metal| Intel or Apple chips: macOS 14, macOS 15|
|Kubernetes|Kubernetes 1.25+, with Helm 3.12+|

## Releases
We recommend using stable releases for production deployment. Engineering builds are available for testing and evaluation purposes.

### 2.8.22 (Public GA) {#2_8_22}
Released on 12-28-2026. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_22)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.45 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.22`

Component versions:
* timeplusd 2.8.53
* timeplus_web 2.8.19
* timeplus_appserver 2.8.13
* timeplus_connector 2.8.1
* timeplus cli 2.8.0
  
#### Changelog {#changelog_2_8_22}
Compared to the [2.8.21](#2_8_21) release:
* timeplusd 2.8.49 -> 2.8.53
  * Bugfixes&Improvements  
    *   Fixed a materialized-view recovery storm after a restart on memory-pressured nodes.
        Impact: Rebuilding all materialized-view pipelines at once could cause repeated `MEMORY_LIMIT_EXCEEDED` failures and keep the node pinned at its memory limit. Materialized-view builds are now deferred to backoff recovery when node RSS is at or above `mv_execution_memory_usage_to_server_limit_ratio` (default `0.9`) of the server memory limit; `_tp_pause_all_materialized_views` (default `false`) can also force all materialized views to attach paused for controlled recovery. — #12219
    *   Fixed inaccurate memory accounting in hybrid hash tables.
        Impact: In-memory mapped values and RocksDB spill batches could be charged to the wrong query or thread, causing `max_memory_usage` and server-level memory limits to be evaluated against incorrect usage. — #10675
    *   Fixed materialized views repeatedly auto-recovering from the same memory-limit failure without checkpoint progress.
        Impact: A view could retry forever, pin the node at its memory limit, and take co-located materialized views down with it. After three consecutive no-progress `MEMORY_LIMIT_EXCEEDED` failures attributable to the view, timeplusd now parks it in `Error` status. The new `recovery_max_retries_without_progress` setting controls the limit (`0` disables it), and a fresh lifecycle such as `SYSTEM RECOVER MATERIALIZED VIEW` resets the counter. — #12619
    *   Added throttled memory-usage diagnostics for hybrid aggregation.
        Impact: Operators can inspect hot and approximate key counts, recent keys, disk usage, and RocksDB memory usage for hybrid aggregation hash tables; diagnostics are logged at INFO at most every 30 seconds. — #10670
#### Known issues {#known_issue_2_8_22}
Same as 3.3.4.

The following issues are also open in the 2.8 issue tracker:

1. A `timeplusd` node can report `Raft recv queue is full` and background commit pool exhaustion, with related mutable-stream consumer errors including `std::out_of_range` and `SEQUENCE_COMPACTED_AWAY`. No workaround is documented (#11288).
2. There is no warning period or grace period before license expiration, so plan to renew before the license expires (#11213).
3. Historical queries on a large mutable stream can be much slower when a large `IN` list causes the query plan to use a broader scan instead of the primary-key range scan. Keep `IN` lists short and filter on leading primary-key columns where possible (#10059).
4. Sending a historical Raft snapshot can crash a `timeplusd` follower with a segmentation fault in `HistoricalSnapshotReader::nextBatch()`; logs may first report `Can't accept the snapshot transmission delegation request ... because 'Not implemented'`. No workaround is documented (#9658).

### 2.8.21 (Public GA) {#2_8_21}
Released on 10-21-2026. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_21)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.44 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.21`

Component versions:
* timeplusd 2.8.49
* timeplus_web 2.8.19
* timeplus_appserver 2.8.13
* timeplus_connector 2.8.1
* timeplus cli 2.8.0
  
#### Changelog {#changelog_2_8_21}
Compared to the [2.8.20](#2_8_20) release:
* timeplusd 2.8.47 -> 2.8.49
  * Bugfixes  
    *   Fixed streaming queries and materialized views pinning outdated parts, which prevented cleanup.
        Impact: Disk usage grew continuously because old parts were never deleted until the query or view restarted. — #12374
    *   Fixed a Raft scheduler self-deadlock that could stop replication and elections cluster-wide.
        Impact: A backpressure bug in the Raft scheduler could deadlock its worker threads, halting log replication and leader election across the cluster until the affected node was restarted. — #12416
    *   Reduced default retention for high-volume system log tables and disabled timeplusd's logging of query thread lifecycle events by default. This is a default-configuration change with upgrade side effects: `log_query_threads` now defaults to `false`, and retention drops to 7 days for `query_thread_log`, 14 days for `part_log`, 3 days for `trace_log`, and 7 days for `stream_metric_log`. On first start after upgrade, the existing `trace_log`, `query_thread_log` and `part_log` tables (whose definition changed) are renamed to `<name>_N` and kept rather than dropped, so their disk space is not reclaimed until you drop the renamed tables; `stream_metric_log` is a stream and cannot be renamed, so it is dropped and re-created with the new retention. The same change is #12441 in the 3.x release notes.
        Impact: System log tables, especially query_thread_log, could grow large and consume most of a node's disk; upgrading nodes will see their old `trace_log`, `query_thread_log` and `part_log` tables renamed and preserved rather than removed, while the existing `stream_metric_log` data is discarded. — #12440
    *   Fixed an append-only stream JOIN with versioned_kv silently dropping left-side rows while the joined key was being updated.
        Impact: An enrichment join could lose or misrepresent left-side rows whenever the joined right-side key was updated. — #12437
    *   Fixed TTL-expired entries on a mutable stream being only partially hidden instead of cleanly removed.
        Impact: Point/predicate lookups on a `ttl_seconds` mutable stream could silently return 0 rows for a key that still existed according to `count()` (#12471); full scans could instead raise a `LOGICAL_ERROR 'Invalid number of rows in Chunk'` (#12470). — #12470, #12471
    *   Fixed system.parts queries filtering on the active column returning zero rows for stream tables.
        Impact: Queries filtering system.parts on active returned no rows for stream tables, even though matching parts existed. — #12192

### 2.8.20 (Public GA) {#2_8_20}
Released on 09-21-2026. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_20)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.43 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.20`

Component versions:
* timeplusd 2.8.47
* timeplus_web 2.8.19
* timeplus_appserver 2.8.13
* timeplus_connector 2.8.1
* timeplus cli 2.8.0
  
#### Changelog {#changelog_2_8_20}
Compared to the [2.8.19](#2_8_19) release:
* timeplusd 2.8.45 -> 2.8.47
  * Bugfixes  
    *   Fixed replica restart failures after abrupt host-level interruptions on clustered/replicated streams.
        Impact: After a forced reboot, power loss, or hard VM/host reset, a replica could enter a permanent crash loop during startup. Multiple replicas on the same shard could be affected simultaneously. Automatic recovery was not possible and manual repair was required.
    *   Fixed recovery from partially written log entries after an unclean shutdown.
        Impact: If a disk-full (ENOSPC) error occurred while appending to the log, the node could terminate with SIGABRT and enter a permanent crash loop. Simply freeing disk space was not sufficient to recover the node.
    *   Fixed secondary indexes on mutable streams not covering existing rows.
        Impact: When ALTER STREAM ... ADD INDEX was used on a mutable stream and the index key was a subset of the PRIMARY KEY, rows that existed before the index was created could be missing from index-accelerated queries. Running MATERIALIZE INDEX ... WITH CLEAR did not resolve the issue.
    *   Fixed _if aggregate combinators on nullable columns in streaming/changelog-retract queries.
        Impact: Functions such as sum_if and count_if on nullable columns could raise a NOT_IMPLEMENTED error when an existing key was updated in a changelog/retract query, causing the query or materialized view to stop. This could occur, for example, in a materialized view over versioned_kv.
    *   Fixed an internal sequence-number diagnostic that could report an incorrect negative value.
        Impact: In certain edge cases, introspection logs could report processed_sn as UINT64_MAX for a materialized-view source that had not consumed any data. This was a diagnostic-only issue and had no impact on data integrity or query correctness.

### 2.8.19 (Public GA) {#2_8_19}
Released on 07-22-2026. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_19)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.42 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.19`

Component versions:
* timeplusd 2.8.45
* timeplus_web 2.8.19
* timeplus_appserver 2.8.13
* timeplus_connector 2.8.1
* timeplus cli 2.8.0
  
#### Changelog {#changelog_2_8_19}
Compared to the [2.8.18](#2_8_18) release:
* timeplusd 2.8.44 -> 2.8.45
  * Bugfixes  
    *   Fixed issue of JS UDF dictionary getValue/batchGetValues missing-key handling. 

### 2.8.18 (Public GA) {#2_8_18}
Released on 07-01-2026. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_18)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.41 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.18`

Component versions:
* timeplusd 2.8.44
* timeplus_web 2.8.19
* timeplus_appserver 2.8.13
* timeplus_connector 2.8.1
* timeplus cli 2.8.0
  
#### Changelog {#changelog_2_8_18}
Compared to the [2.8.17](#2_8_17) release:
* timeplusd 2.8.43 -> 2.8.44
  * Bugfixes  
    *   Fixed NativeLog retention logic inaccurate log cleanup issue to use the actual applied sequence number instead of quorum fallback values.
    *   Fixed prefix-range slice rebinding after mutable stream merge operations to ensure correct data access and stream consistency.
    *   Fixed excessive system log growth issue by reducing the default retention period for high-frequency metric logs.
    *   Fixed external table materialized view build timing issue by ensuring builds start only after schemas are fully ready.
    *   Fixed memory allocation failure handling issue by throwing bad_alloc exceptions instead of triggering null-pointer dereference crashes.
      
### 2.8.17 (Public GA) {#2_8_17}
Released on 05-26-2026. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_17)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.40 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.17`

Component versions:
* timeplusd 2.8.43
* timeplus_web 2.8.19
* timeplus_appserver 2.8.13
* timeplus_connector 2.8.1
* timeplus cli 2.8.0
  
#### Changelog {#changelog_2_8_17}
Compared to the [2.8.16](#2_8_16) release:
* timeplusd 2.8.42 -> 2.8.43
  * Bugfixes  
    *   Fixed early meta-log compaction issue — #12136
    *   Fixed  min_size_to_keep floor for metadata and checkpoint logs — #12142

### 2.8.16 (Public GA) {#2_8_16}
Released on 05-12-2026. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_16)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.39 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.16`

Component versions:
* timeplusd 2.8.42
* timeplus_web 2.8.19
* timeplus_appserver 2.8.13
* timeplus_connector 2.8.1
* timeplus cli 2.8.0
  
#### Changelog {#changelog_2_8_16}
Compared to the [2.8.15](#2_8_15) release:
* timeplusd 2.8.41 -> 2.8.42
  * Bugfixes  
    *   Fixed deadlock may occur when consumer rdkafka is being destroyed  — #12103
    *   Fixed issue that caused phantom memory growth and MV recovery loops — #12096
    *   Fixed cache of last streaming sources metrics — #9980
    *   Fixed issue to prevent file descriptor exhaustion — #12094
    *   Fixed CF corruption issue for mutable stream after ALTER STREAM ADD INDEX and reboot — #12071
    *   Fixed "...Too many parts" in timeplusd-server.err.log. #12059
    *   Fixed multi-JOIN CTE leaking inner table alias into output column names — #12006
    *   Fixed double-finalize issue in PrometheusRequestHandler —  #11989
    *   Fixed skip index handling for NULL-valued granules with IS NULL / OR predicates —  #11947
    *   Improveed KV full-scan performance by setting fill_cache=false — #11851
    *   Supported timeout for reclaiming window buckets for range joins —  #11850
    *   Fixed hybrid update state after batch emission — #11766
    *   Added index to explain pipeline for mutable stream — #11740
    *   Fixed expired context issue in MV table subquery — #11738, #11739
    *   Fixed server recovery issue caused by HW issue — #11707
     
### 2.8.15 (Public GA) {#2_8_15}
Released on 03-17-2026. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_15)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.37 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.15`

Component versions:
* timeplusd 2.8.41
* timeplus_web 2.8.19
* timeplus_appserver 2.8.13
* timeplus_connector 2.8.1
* timeplus cli 2.8.0
  
#### Changelog {#changelog_2_8_15}
Compared to the [2.8.14](#2_8_14) release:
* timeplusd 2.8.39 -> 2.8.41
  * Bugfixes  
    *   Upgraded Pulsar client to v4.0.1.
    *   Fixed issue which DELETE is skipped on mutable stream in rare condition.
    *   Fixed bootstrap race condition where timeplusd could restart in rare condition.

### 2.8.14 (Public GA) {#2_8_14}
Released on 03-06-2026. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_14)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.36 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.14`

Component versions:
* timeplusd 2.8.39
* timeplus_web 2.8.19
* timeplus_appserver 2.8.13
* timeplus_connector 2.8.1
* timeplus cli 2.8.0
  
#### Changelog {#changelog_2_8_14}
Compared to the [2.8.13](#2_8_13) release:
* timeplusd 2.8.37 -> 2.8.39
  * Bugfixes  
    *   Fixed a secondary index cleanup issue on delete for mutable stream.
    *   Fixed a stablity issue when query using window aggregation.

### 2.8.13 (Public GA) {#2_8_13}
Released on 02-13-2026. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_13)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.34 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.13`

Component versions:
* timeplusd 2.8.37
* timeplus_web 2.8.19
* timeplus_appserver 2.8.13
* timeplus_connector 2.8.1
* timeplus cli 2.8.0
  
#### Changelog {#changelog_2_8_13}
Compared to the [2.8.11](#2_8_11) release:
* timeplusd 2.8.35 -> 2.8.37
  * Bugfixes  
    *   Fixed mutable stream stability issue.
    *   Fixed secondary index build/cleanup issues.
    *   Fixed mutable stream race conditions and alignment issue.
    *   Improved part consistency. 

### 2.8.11 (Public GA) {#2_8_11}
Released on 01-29-2026. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.32 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.11`

Component versions:
* timeplusd 2.8.35
* timeplus_web 2.8.19
* timeplus_appserver 2.8.13
* timeplus_connector 2.8.1
* timeplus cli 2.8.0
  
#### Changelog {#changelog_2_8_11}
Compared to the [2.8.10](#2_8_10) release:
* timeplusd 2.8.34 -> 2.8.35
  * Bugfixes  
    *   Fixed cross join issue.
    *   Fixed direct join complex expression issue.
    *   Fixed low_cardinality fields within array issue.
    
### 2.8.10 (Public GA) {#2_8_10}
Released on 01-18-2026. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_10)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.31 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.10`

Component versions:
* timeplusd 2.8.34
* timeplus_web 2.8.19
* timeplus_appserver 2.8.13
* timeplus_connector 2.8.1
* timeplus cli 2.8.0
  
#### Changelog {#changelog_2_8_10}
Compared to the [2.8.9](#2_8_9) release:
* timeplusd 2.8.33 -> 2.8.34
  * Bugfixes  
    *   Fixed checkpoint write buffer cleanup and shutdown pipeline deadlock.
    *   Fixed SIGSEGV in QueryProfiler during stack unwinding.
    *   Fixed race between aggregation and checkpointing.
    *   Fixed mutable stream secondary index issue.
    *   Enhanced primary index reads.
    *   Enhanced deduplication/merging for mutable index searches.
    *   Fixed binary prefix tree serialization issue.
    *   Fixed DELETE FROM mutable stream issues with subquery,cleanup and current database.
    *   Fixed Hybrid Hash Join issue.
    *   Enhanced for _tp_index_time to record creation time.
    *   Fixed pipeline behavior during shutdown affecting streams.
    *   Fixed pulsar topic creation timeout issue.
    *   Enhanced license expiration metrics.

### 2.8.9 (Public GA) {#2_8_9}
Released on 12-15-2025. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_9)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.30 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.9`

Component versions:
* timeplusd 2.8.33
* timeplus_web 2.8.19
* timeplus_appserver 2.8.13
* timeplus_connector 2.8.1
* timeplus cli 2.8.0
  
#### Changelog {#changelog_2_8_9}
Compared to the [2.8.8](#2_8_8) release:
* timeplus_appserver 2.8.12 -> 2.8.13
  * Bugfixes  
    *   Fixed comments displaying issue.

### 2.8.8 (Public GA) {#2_8_8}
Released on 12-10-2025. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_8)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.29 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.8`

Component versions:
* timeplusd 2.8.33
* timeplus_web 2.8.19
* timeplus_appserver 2.8.12
* timeplus_connector 2.8.1
* timeplus cli 2.8.0
  
#### Changelog {#changelog_2_8_8}
Compared to the [2.8.7](#2_8_7) release:
* timeplusd 2.8.32 -> 2.8.33
  * Bugfixes  
    *   Fixed schema-change metadata issue.
    *   Fixed external/stream tables: alter operations blocked.
    *   Fixed streaming versioning issue.
    *   Fixed schemaNativeReader cache issue.
    *   Fixed expandResizeProcessor issue..
    *   Fixed KVDB issue.
    *   Fixed checkpoint logic robustness issue.
    *   Fixed table_function_results racing issue.
    *   Fixed protobuf schema cache issue.
    *   Fixed comment-alter logic issue

### 2.8.7 (Public GA) {#2_8_7}
Released on 11-28-2025. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_7)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.28 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.7`

Component versions:
* timeplusd 2.8.32
* timeplus_web 2.8.19
* timeplus_appserver 2.8.12
* timeplus_connector 2.8.1
* timeplus cli 2.8.0

#### Changelog {#changelog_2_8_7}
Compared to the [2.8.6](#2_8_6) release:
* timeplusd 2.8.31 -> 2.8.32
  * Bugfixes
    *   Fixed Pulsar message key issue
    *   Fixed parsing of numbers as strings in JSON input formats
    *   Fixed coalesced mutable stream issue
    *   Fixed pending messages in Pulsar's batch buffer issue
    *   Fixed direct join key issue
### 2.8.6 (Public GA) {#2_8_6}
Released on 11-05-2025. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_6)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.27 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.6`

Component versions:
* timeplusd 2.8.31
* timeplus_web 2.8.19
* timeplus_appserver 2.8.12
* timeplus_connector 2.8.1
* timeplus cli 2.8.0

#### Changelog {#changelog_2_8_6}
Compared to the [2.8.5](#2_8_5) release:
* timeplusd 2.8.30 -> 2.8.31
  * Bugfixes
    *   Fixed Pulsar message key issue
    *   Fixed parsing of numbers as strings in JSON input formats
    *   Fixed issue in emptylist for Mutable stream historical query
    *   Fixed issue for delete mutable stream
    *   Fixed issue in streaming distinct processing
    *   Fixed issue of hybrid hash table in stream join table

### 2.8.5 (Public GA) {#2_8_5}
Released on 10-24-2025. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_5)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.26 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.5`

Component versions:
* timeplusd 2.8.30
* timeplus_web 2.8.19
* timeplus_appserver 2.8.12
* timeplus_connector 2.8.1
* timeplus cli 2.8.0

#### Changelog {#changelog_2_8_5}
Compared to the [2.8.4](#2_8_4) release:
* timeplusd 2.8.29 -> 2.8.30
  * New features, enhancements
    *   Support auto increment column for coalesced mutable stream
    *   Support PostgreSQL upsert via on_conflict setting
  * Bugfixes
    *   Fixed issue of aws credentials crash

### 2.8.4 (Public GA) {#2_8_4}
Released on 09-23-2025. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_4)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.25 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.4`

Component versions:
* timeplusd 2.8.29
* timeplus_web 2.8.18
* timeplus_appserver 2.8.12
* timeplus_connector 2.8.1
* timeplus cli 2.8.0

#### Changelog {#changelog_2_8_4}
Compared to the [2.8.3](#2_8_3) release:
* timeplusd 2.8.28 -> 2.8.29
  * New features, enhancements
    *   `EMIT AFTER KEY EXPIRE` is introduced to handle high cardinality trace outlier analysis use case.
    *   Performance enhancements for `SHUFFLE BY` 
    *   Mjaor Cluster stability improvements
  * Bugfixes
    *   Fixed Mutable stream TTL backward compatibility issue when upgrading from 2.4  
    *   Fixed system.stream_state_log and system.stream_metric_log upgraded issue from 2.4 to 2.8 

### 2.8.3 (Public GA) {#2_8_3}
Released on 09-01-2025. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_3)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.22 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.3`

Component versions:
* timeplusd 2.8.28
* timeplus_web 2.8.18
* timeplus_appserver 2.8.12
* timeplus_connector 2.8.1
* timeplus cli 2.8.0

#### Changelog {#changelog_2_8_3}
Compared to the [2.8.2](#2_8_2) release:
* timeplusd 2.8.27 -> 2.8.28
  * New features, enhancements:
    *   Introduced DLQ support for Materialized View.
    *   Introduced rack-aware placement for distributed storage.
    *   Supported auto-increment columns and auto-increment primary keys for Mutable stream.
    *   Supported nullable key columns in Mutable streams.
    *   Supported secondary index on coalesced Mutable streams.
    *   Refined JSON encoding/casting with better null handling.
    *   Added SSL configuration support for ClickHouse connections.
    *   Refined connection timeouts and improved ClickHouse connection pooling for Materialiazed View.
    *   Added two-phase commit for local checkpoints for Materialized View.
    *   Supported minimum auto checkpoint interval setting for Materialized View.
    *   Refined recovery from failed checkpoint epochs for Materialized View.
    *   Improved hop/tumble window aggregations in hybrid execution for Materialized View.
    *   Refined pure memory mode for hybrid hash tables for Materialized View.
    *   Added retries in stream sinks for reliability for Materialized View.
    *   Enforced explicit INTO targets for scheduled Materialized Views.
    *   Improved error reporting for abnormal finishes and refined consistency for Materialized View.
    *   Improved schema subject naming.
    *   Upgraded librdkafka and improved Kafka logging.
    *   Enhanced float parsing precision in VALUES format.
    *   Storage commit pool enhancement.
    *   Performance enhancements for batch Kafka ingestion.
    *   Workload balance and backpressure handling for ReplicatedLog to improve the overall cluster stablity.
    *   timeplusd log deduplication to save 3rd party's log aggregator's data volume
  * Bugfixes:
    *   Fixed hybrid changelog conversions and nullable key handling.
    *   Fixed sparse column handling.
    *   Fixed big-endian encoding for Kafka message keys.
    *   Fixed backfill from historical store.
    *   Fixed checkpoint log handling (skip compacted logs, applied sequence numbers, fix unknown epoch dirs).
    *   Fixed dynamic changing log level propagation issues.
    *   Fixed reverse index consistency by truncating garbage data.
* timeplus_web 2.8.12 -> 2.8.18
  * New UI features and enhancements:
      *   **Cluster Management:**
          *   Enhanced cluster node generation, layout, and visualization.
          *   Improved cluster table, warnings, and drilldown navigation.
          *   Updated cluster page design and improved node stats/details.
          *   Added percentage metrics in node stats and improved stats table layout.
          *   Various UI/UX fixes (offline node opacity, layout adjustments).
      *   **Materialized Views (MVs):**
          *   Added pause, recover, and transfer actions to MV status page.
          *   Improved MV action buttons and tables.
          *   Fixed MV deletion issues in non-default DBs.
          *   Enhanced MV/stream side panel and display of large diffs, memory, and source names.
      *   **Data Lineage:**
          *   Improved styles, filters, and node visualization.
          *   Added metrics display on streams.
          *   Enhanced handling of unselected nodes and error edges.
          *   Fixed background colors, badges, and refresh issues.
      *   **Schema & UDFs:**
          *   Added SchemaEvolutionModal to UDF, Schema, and Stream pages.
          *   Improved SchemaEvolution component (last modified info, copy, evolution handling).
          *   Fixed schema evolution for non-default DBs.
      *   **General Improvements:**
          *   Unified workspace and user settings.
          *   Added ButtonWithLoading component for better UX.
          *   Fixed various UI issues.
* timeplus_appserver 2.8.11 -> 2.8.12
  * URL Encoding: Properly support spaces in resource names.
  * Query: Correctly marshal nullable NaN values.
* timeplus_connector 2.8.1. No changes
* timeplus cli 2.8.0. No changes.

### 2.8.2 (Public GA) {#2_8_2}
Released on 07-22-2025. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_2)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.13 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.2`

Component versions:
* timeplusd 2.8.27
* timeplus_web 2.8.12
* timeplus_appserver 2.8.11
* timeplus_connector 2.8.1
* timeplus cli 2.8.0

#### Changelog {#changelog_2_8_2}
Compared to the [2.8.1](#2_8_1) release:
* timeplusd 2.8.26 -> 2.8.27
  * Some new features and enhancements in 2.9 are ported to 2.8.2:
    *   **New JSON Data Type & SQL Functions:** Added a native JSON data type and SQL functions [json_encode](/functions_for_json#json_encode), [json_cast](/functions_for_json#json_cast), [json_array_length](/functions_for_json#json_array_length), [json_merge_patch](/functions_for_json#json_merge_patch) for powerful JSON manipulation.
    * Mutable Stream Enhancements
      * Introduced coalesced mutable streams for optimized storage and querying of updatable data.
      * You can now define Time-To-Live (TTL) for data in mutable streams, automatically managing data retention.
      * Able to [add new columns](/sql-alter-stream#add-column) for an existing mutable stream.
      * Able to add or drop secondary index for mutable streams.
      * Able to set `version_column` to make sure only rows with higher value of the `version_column` will override the rows with same primary key. This setting can work with or without `coalesced`.
      * Support the `UUID` data type for primary key columns.
    *   **[HTTP External Stream](/http-external-stream):** Added a new type of external stream to send streaming data to external HTTP endpoints, such as Splunk, Open Search and Slack.
    *   **[MongoDB External Table](/mongo-external-table):** Added a new type of external table to send streaming data to MongoDB.
    * Enhanced [MySQL External Table](/mysql-external-table) to support `replace_query` and `on_duplicate_clause` settings.
    * Enhanced [Kafka External Stream](/kafka-source) allows to customize the `partitioner` property, e.g. `settings properties='partitioner=murmur2'`.
    * Enhanced [Kafka External Stream](/kafka-source) and [Pulsar External Stream](/pulsar-source) to support write message headers via `_tp_message_headers`.
    * Support [map_from_arrays](/functions_for_comp#map_from_arrays) and [map_cast](/functions_for_comp#map_cast) with 4 or more parameters.
    * [SHOW CREATE](/sql-show-create#show_multi_versions) command supports `show_multi_versions=true` to get the history of the object.
    * New query setting [precise_float_parsing](/query-settings#precise_float_parsing) to precisely handle float numbers.
    * JavaScript User Defined Aggregation Function supports null value as input.
    * Support [UUIDv7 functions](/functions_for_text#uuid7).
    * Support [ULID functions](/functions_for_text#generate_ulid).
    * [A set of views](/system-views) are provided in the `system` namespace that enable effective troubleshooting and monitoring of your streaming data operations.
    * Improved the support for gRPC protocol.
    * Support [EMIT TIMEOUT](/streaming-aggregations#emit-timeout) for both global aggregations and window aggregations.
    * Able to change log level during runtime via [SYSTEM SET LOG LEVEL](/sql-system-set-log-level) or REST API.
    * Support new JOIN type [FULL LATEST JOIN](/streaming-joins#full-latest-join).
* timeplus_web 2.8.8 -> 2.8.12
  * Some new UI features and enhancements in 2.9 are ported to 2.8.2:
      *   **Materialized Views (MVs):**
          *   Added UI support for **pausing and resuming** materialized views.
          *   Introduced **Dead Letter Queue (DLQ)** support and UI for MVs.
          *   Improved MV details page, monitoring, and statistics display.
          *   Enabled **modifying comments** for MVs via DDL.
          *   Added ability to inspect MV status data by navigating to the query page.
      *   **Improved Cluster Details Page:** Enhanced the cluster details page with a top statistics bar, better data presentation, and improved node details view.
      *   Enhanced cluster data generation and retrieval for UI display.
      * In stream and materialized view list page, the earliest and latest columns have been removed to improve performance.
      * In the SQL Query page, side panel is simplified by removing the snippets and functions accordion.
      * In database selector, the empty database is shown as dimmed.
      * In the materialized listing page, the "Pause" button is moved to the detailed page.
* timeplus_appserver 2.8.6 -> 2.8.11
  * Upgraded the `proton-go-driver` from [v2.0.19](https://github.com/timeplus-io/proton-go-driver/releases/tag/v2.0.19) to [v2.1.2](https://github.com/timeplus-io/proton-go-driver/releases/tag/v2.1.2) to support new json data type and various bug fixes.
  * Supported new database types: MySQL, PostgreSQL, and Iceberg. Skip stream statistics if the database is external.
  * Improved the performance of checking statistics for materialized views and streams.
  * Able to pause and resume materialized views asynchronously.
  * Able to transfer leadership of a materialized view to another node.
* timeplus_connector 2.2.8 --> 2.8.1
  * Upgraded the `proton-go-driver` from [v2.0.19](https://github.com/timeplus-io/proton-go-driver/releases/tag/v2.0.19) to [v2.1.2](https://github.com/timeplus-io/proton-go-driver/releases/tag/v2.1.2) to support new json data type and various bug fixes.
* timeplus cli 2.8.0. No changes.

### 2.8.1 (Public GA) {#2_8_1}
Released on 05-27-2025. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_1)
* For Kubernetes users: helm install timeplus/timeplus-enterprise --version v7.0.4 ..
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.1`

Component versions:
* timeplusd 2.8.26
* timeplus_web 2.8.8
* timeplus_appserver 2.8.6
* timeplus_connector 2.2.8
* timeplus cli 2.8.0

#### Changelog {#changelog_2_8_1}
Compared to the [2.8.0 (Preview)](#2_8_0) release:
* timeplusd 2.8.14 -> 2.8.26
  * Support [rename stream](/sql-rename-stream) and [column name](/sql-alter-stream#rename-column).
  * Support setting of connection_timeout_ms for Kafka external stream.
  * Improve distributed queries and external stream nodes.
  * Improve secondary index column validation.
  * Fix ingest timeout issue during data ingestion.
  * Improve checkpoint cleanup.
  * Improve normal function behavior and emit on updates.
  * Fix issues with 2-level aggregation and changelog emit.
  * Improve edge cases when TCP connections aren't ready.
  * Improve distributed query for historical query on mutable/append streams.
  * Improve left range join under certain conditions.
  * Fix Kafka external stream parsing issue.
  * Improve mutable stream creation flow when defined via engine.
  * When using `CREATE OR REPLACE FORMAT SCHEMA` to update an existing schema, and using `DROP FORMAT SCHEMA` to delete a schema, Timeplus will clean up the Protobuf schema cache to avoid misleading errors.
  * Support writing Kafka message timestamp via [_tp_time](/kafka-source)
  * Enable IPv6 support for KeyValueService
  * Simplified the [EMIT syntax](/streaming-aggregations#emit) to make it easier to read and use.
  * Support [EMIT ON UPDATE WITH DELAY](/streaming-aggregations#emit_on_update_with_delay)
  * Support [EMIT ON UPDATE](/streaming-aggregations#emit_on_update) for multiple shards
  * Transfer leadership to preferred node after election
  * Pin materialized view execution node [Learn more](/sql-create-materialized-view#preferred_exec_node)
  * Improve async checkpointing
  * Avoid loading Python scripts during analysis
  * Incremental checkpoint for hybrid hash join
  * Add support for external ClickHouse table metrics
  * Multiple JavaScript VMs support
  * Upgraded Pulsar CPP client to v3.7.0
  * Support for nullable JS UDFs and inference of numbers as strings in REST API
  * Enable incremental checkpointing by default
  * Support sqlanalysis show disks and other small SQL enhancements
* timeplus_web 2.8.7 -> 2.8.8
  * For data lineage, listing pages for streams, materialized views and other SQL resources, show a drop-down list for database namespaces from A to Z.
* timeplus_appserver 2.8.5 -> 2.8.6
  * Enhanced [REST API](pathname:///rest.html) to support database namespaces.
* timeplus_connector 2.2.8. No changes.
* timeplus cli 1.2.12 -> 2.8.0
  * Added a new [timeplus migrate kv](/cli-migrate#kv) command to migrate metadata from kv system to mutable streams.
  * Added extra wait while starting the components and activate the free trial.


### 2.8.0 (Preview) {#2_8_0}
Released on 03-25-2025. Installation options:
* For Linux or Mac users: `curl https://install.timeplus.com/2.8 | sh` [Downloads](/release-downloads#2_8_0)
* For Docker users (not recommended for production): `docker run -p 8000:8000 docker.timeplus.com/timeplus/timeplus-enterprise:2.8.0`
* We will provide new Helm Charts for Kubernetes deployment when v2.8 is GA.

Component versions:
* timeplusd 2.8.14
* timeplus_web 2.8.7
* timeplus_appserver 2.8.5
* timeplus_connector 2.2.8
* timeplus cli 1.2.12

#### Changelog {#changelog_2_8_0}
Compared to the [2.7.2](/enterprise-v2.7#2_7_2) release:
* timeplusd 2.7.27 -> 2.8.14
  * Timeplus can read or write data in Apache Iceberg tables.
  * Timeplus can read or write PostgreSQL tables directly via [PostgreSQL External Table](/pg-external-table) or look up data via [dictionaries](/dictionary#source_pg).
  * Use S3 as the [tiered storage](/append-stream-tiered-storage) for streams.
  * New SQL command to [rename streams](/sql-rename-stream).
  * List all tables in a remote MySQL database via [CREATE DATABASE .. SETTINGS type='mysql'](/sql-create-database).
  * Improved the experience of installing Python libraries for [Python UDF](/py-udf#install_pip).
  * New SQL functions: [group_array_sorted](/functions_for_agg#group_array_sorted), [group_array_sample](/functions_for_agg#group_array_sample), [histogram](/functions_for_agg#histogram).
* timeplus_web 2.2.12 -> 2.8.7
  * A new page to visualize nodes in a cluster.
  * New page to view the details of streams or materialized views.
  * Able to select a database while viewing the data lineage page.
* timeplus_appserver 2.2.13 -> 2.8.5
  * Enhanced [REST API](pathname:///rest.html) to update column comments, get Python UDF status and cluster information.
* timeplus_connector 2.2.8. No changes.
* timeplus cli 1.2.12. No changes.

#### Upgrade Instructions

Prior to Timeplus Enterprise 2.8, we use an internal KV store to persist the metadata for Timeplus appserver and connector. To simplify the architecture, starting from Timeplus Enterprise 2.8, we are deprecating the KV store and use a mutable stream (`neutron._timeplus_appserver_metastore`) to store those data. The KV store will be completely removed in the next 2.9 release.

The core functionality of the Timeplus Enterprise will still work even if you don't migrate the metadata. If you match all the conditions below, you can safely skip the migration:

1. All the resources are created via SQL or through timeplusd directly. No resources are created via Timeplus web console or Timeplus appserver REST API.
2. You don't use sources, sinks, dashboards, or alerts.

If you are still not sure, here are the things that would be broken without migration:
1. Sources, sinks, dashboards, alerts will be lost.
2. Some metadata such as descriptions, owner of the resource will be lost. It won't impact the functionality of the resource though.
3. Workspace setting will be lost.
4. Query history will be lost.

For Kubernetes users, please follow [the guide](/upgrade-helm#upgrade-from-v6-to-v7) to do the migration.

#### Known issues {#known_issue_2_8_0}
1. Direct upgrades from version 2.3 or earlier are not supported. Please perform a clean installation of 2.7.x and utilize [timeplus sync](/cli-sync) CLI or [Timeplus External Stream](/timeplus-source) for data migration.
2. Pulsar external stream functionality is limited to Linux bare metal builds and Linux-based Docker images, excluding macOS bare metal builds.
3. The `timeplus_connector` component may experience health issues on Ubuntu Linux with x86_64 chips, affecting Redpanda Connect functionality. This issue is specific to Ubuntu and does not affect other Linux distributions.
4. Python UDF support is limited to Linux x86_64 bare metal and Linux x86_64 Docker image, excluding macOS or ARM builds.
