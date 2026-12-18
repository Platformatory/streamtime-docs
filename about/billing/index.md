---
title: Billing
nav_order: 9
parent: About Streamtime
has_children: true
permalink: /about/billing/
---

# Billing

Streamtime charges workloads back to the organization that runs them. Kafka
Connect clusters and Kafka Replicators are each billed on their own, on the
same organization bill as your Kafka clusters.

## How charges are worked out

- **Every hour.** Charges are worked out hourly for each billed resource.
  When billing starts and stops is on each workload's page.
- **Usage-based or cost-based.** A usage-based charge counts what the
  workload did, such as task hours or data moved, at a rate per unit. A
  cost-based charge takes the compute cost of the workload's own pods, from
  the fleet's cost report, times a rate. Which models a workload offers, and
  its default rates, are on its own page.
- **Missing data is billed later, not as zero.** When the fleet's metrics or
  cost report can't be read for an hour, that hour is billed on a later run,
  once the data is back.

## See the bill

- A Connect cluster's or replicator's **Overview** tab has a **Billing** card
  with this month's amount so far (**Current**) and the amount expected by
  the end of the month (**Expected**).
- To see every resource together, select **Billing** in the sidebar. On the
  **Analysis** tab, each resource has its own line, with one row per meter.
  **Download Detail Report** on a line saves it as CSV; past months are on the
  **Invoices** tab.

## Billing by workload

| Workload | Page |
|---|---|
| Kafka Replicator | [Kafka Replicator billing]({{ site.baseurl }}/about/billing/kafka-replicator/) |
| Kafka Connect | [Kafka Connect billing]({{ site.baseurl }}/workloads/streaming/kafka-connect-billing/) |
