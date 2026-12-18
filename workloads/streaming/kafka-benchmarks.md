---
title: Benchmarks
parent: Streaming
grand_parent: Workloads
nav_order: 23
permalink: /workloads/streaming/kafka-benchmarks/
---

# Benchmarks

A benchmark (**Monitoring → Benchstress**) loads a Kafka cluster with producers and consumers and
reports their throughput and latency. It works the same way for every Kafka cluster Streamtime
manages, whatever its Kafka provider.

## Benchmark duration

In a **Simple** scenario, **Kill After (seconds)** is how long the benchmark runs; an **Advanced**
scenario runs for one hour. There is no maximum.

- Every producer and consumer stops at that duration, or sooner once it has sent or read its
  number of records, and still reports its results. A scenario stopped by its duration is
  **Completed** and shows the results up to that point.
- Producers and consumers are started once and never restarted. If one fails, the scenario is
  **Failed** and its load is removed from the cluster.
- Deleting a running scenario stops its load within about a minute.
- A long benchmark can write up to *number of records × record size × replicas* to the cluster.
  Check free disk before a long run with unlimited throughput.

Benchmarks run with the Apache Kafka 4.4 clients. Results from earlier runs, made with other client
versions, are not directly comparable.
