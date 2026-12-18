---
title: Kafka Replicator billing
parent: Billing
grand_parent: About Streamtime
nav_order: 1
permalink: /about/billing/kafka-replicator/
---

# Kafka Replicator billing

Each replicator is billed on its own, on the same organization bill as your
Kafka clusters and Connect clusters. Charges are worked out every hour, from
the hour of the replicator's first successful deployment until it is deleted.
A replicator that never deployed successfully is not billed. See
[Billing]({{ site.baseurl }}/about/billing/) for how chargeback works across
workloads.

## Billing models and rates

How a replicator is billed depends on its **Provider**. Each provider has one
billing model and one set of rates for every replicator that uses it.

### MirrorMaker 2

| Model | What is billed | Meter | Default rate |
|---|---|---|---|
| Usage-based (default) | Hours that replication tasks spend running | **Task hours** (`TaskHours`) | 0.015 USD per task-hour |
| | Data the replicator reads plus writes, in GiB (1 GiB = 1024³ bytes) | **Data replicated** (`Throughput`) | 0.025 USD per GiB |
| Cost-based | The compute cost of the replicator's own worker pods, times a rate | **Compute cost** (`ComputeCost`) | 1.25 × compute cost |

- **Task hours** counts only running tasks. A paused or stopped replicator
  has no running tasks, so it accrues no task hours.
- **Data replicated** counts the data the replicator reads from the source
  cluster plus the data it writes to the destination. The replicator's own
  bookkeeping (offsets, configuration and status) is not billed.
- **Compute cost** comes from the fleet's cost report, for the replicator's
  worker pods only. Pods that are still running while replication is paused
  are still billed.

### Cluster Link

| Model | What is billed | Meter | Default rate |
|---|---|---|---|
| Usage-based (the only model) | Hours the link exists, per Streamtime-managed endpoint and direction | **Link hours** (`LinkHours`) | 0.25 USD per endpoint link-hour |
| | Data sent by a Streamtime-managed source cluster, in GB (1 GB = 10⁹ bytes) | **Data read** (`DataRead`) | 0.25 USD per GB |
| | Data received by a Streamtime-managed destination cluster, in GB | **Data written** (`DataWritten`) | 0.01 USD per GB |

- A link runs inside the Kafka brokers it connects, which other workloads
  share, so Cluster Link has no compute of its own and can't be cost-based.
- **Link hours** counts each end of the link that Streamtime manages, in each
  direction. A link between two Streamtime clusters is 2 endpoint link-hours
  per hour; a bidirectional link between them is 4. A link from an external
  cluster into a Streamtime cluster is 1.
- **Data read** and **Data written** are both measured at the destination
  cluster, as the data the link copied into it. When the destination is
  outside Streamtime, the data can't be measured, so those hours stay
  pending and are not billed.

For example, an hour of a link between two Streamtime clusters that copies
3 GB costs 2 × 0.25 + 3 × 0.25 + 3 × 0.01 = 1.28 USD. The same hour with an
external source costs 1 × 0.25 + 3 × 0.01 = 0.28 USD. An idle link between
two Streamtime clusters costs 0.50 USD an hour.

### Prices on the bill

- Each charge is priced with the provider's rates when it is worked out, and
  keeps that price. Changing a rate applies from the next charge, to new and
  existing replicators; it never changes charges already on the bill.
- When the fleet's metrics or cost report can't be read for an hour, that
  hour is not billed as zero: it is billed on a later run, once the data is
  back.
- If a MirrorMaker 2 replicator itself reported no metrics for an hour, its
  task hours for that hour can't be recovered and may be billed as zero once
  its metrics return.
- When a MirrorMaker 2 provider switches between usage-based and cost-based,
  the new model starts where the old model's charges end, so no hour is
  billed twice.

{% include api-setup.md id="replicator-billing" %}

## See a replicator's bill

{% capture ui %}
1. In the sidebar, select **Replicators**, then the replicator.
2. On the **Overview** tab, the **Billing** card shows this month's amount so
   far (**Current**) and the amount expected by the end of the month
   (**Expected**).
3. The card also shows the month's usage: **Task hours** and **Data
   replicated** for a usage-based MirrorMaker 2 replicator, or **Link
   hours**, **Data read** and **Data written** for a Cluster Link. On
   cost-based billing, it shows the chart only. If you switch to cost-based
   during a month, the usage already billed that month stays on the card.
4. To see every resource together, select **Billing** in the sidebar. On the
   **Analysis** tab, each replicator has its own line,
   **Kafka Replicator (<provider>): <name>**, with one row per meter, its
   rate and its unit. **Download Detail Report** on a line saves it as CSV;
   past months are on the **Invoices** tab.
{% endcapture %}

{% capture curl %}
```bash
curl "$API/kafka-replicator/orders-link/usage/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"
```

```json
{
  "cluster": "orders-link",
  "cluster_type": "Cluster Link",
  "total_amount": 1.28,
  "expected_amount": 39.68,
  "currency": "USD",
  "month": "2026-12-01T00:00:00Z",
  "items": {
    "LinkHours": {"usage": 2.0, "unit": "endpoint link-hour", "unit_charge": 0.25, "amount": 0.5},
    "DataRead": {"usage": 3.0, "unit": "GB", "unit_charge": 0.25, "amount": 0.75},
    "DataWritten": {"usage": 3.0, "unit": "GB", "unit_charge": 0.01, "amount": 0.03}
  }
}
```

`cluster_type` is the replicator's provider. The response is empty (`{}`)
until the first hour is billed. On the organization bill
(`GET $API/billing/current/` and `GET $API/billing/historical/`),
replicator lines have `"resource_type": "kafka_replicator"`.
{% endcapture %}
{% capture python %}
```python
from streamtime_sdk.api.kafka_replicator import kafka_replicator_usage_retrieve

bill = kafka_replicator_usage_retrieve.sync(ORG, "orders-link", client=client)
```
{% endcapture %}
{% capture typescript %}
```typescript
import { kafkaReplicatorUsageRetrieve } from "./client";

const { data: bill } = await kafkaReplicatorUsageRetrieve({
  path: { org_identifier: org, identifier: "orders-link" },
});
```
{% endcapture %}
{% capture go %}
```go
resp, err := call("GET", "/kafka-replicator/orders-link/usage/", nil)
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="replicator-bill-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
No command for one replicator yet. The organization's bill includes every
replicator:

```bash
streamtime billing current
streamtime billing historical
```
{% endcapture %}

{% capture mcp %}
Not available in MCP yet. See the bill in the UI, API or CLI.
{% endcapture %}

{% include tabs.html id="replicator-bill" ui=ui api=api cli=cli mcp=mcp %}

## Change a provider's billing model or rates

Only an administrator of the root organization can change them. Each
provider has one setting:

| Provider | Setting |
|---|---|
| MirrorMaker 2 | `kafka_replicator_billing_mirrormaker2` |
| Cluster Link | `kafka_replicator_billing_cluster_link` |

The value is a list of entries, the same shape as a Kafka Connect cluster's
billing labels: `CostModel` (`UsageBased`, or `CostBased` for MirrorMaker 2
only), then one rate for every meter of the provider, each with its `unit`
and a `currency` (`USD` or `INR`). List every meter, even those the selected
model doesn't bill. The unit of each meter is fixed:

| Meter | Unit |
|---|---|
| `TaskHours` | `task-hour` |
| `Throughput` | `GiB` |
| `ComputeCost` | `USD of compute` |
| `LinkHours` | `endpoint link-hour` |
| `DataRead`, `DataWritten` | `GB` |

A value that is not valid is refused with `400` and the reason, and nothing
is saved. While a provider's setting is missing or not valid, its
replicators' hours stay pending and are billed once it is fixed.

{% capture ui %}
1. Switch to the root organization, then select **Settings** and the
   **System Config** tab.
2. Find `kafka_replicator_billing_mirrormaker2` or
   `kafka_replicator_billing_cluster_link`, and select **Edit**.
3. Enter the whole list of entries (see the API tab for an example), then
   select the check mark to save it.
{% endcapture %}

{% capture curl %}
```bash
# Current model and rates
curl "$ROOT_API/system-config/kafka_replicator_billing_mirrormaker2/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"

# Bill MirrorMaker 2 at 1.4 × compute cost. The value is sent as a JSON string.
curl -X PATCH "$ROOT_API/system-config/kafka_replicator_billing_mirrormaker2/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "value": "[{\"key\": \"CostModel\", \"value\": \"CostBased\"}, {\"key\": \"TaskHours\", \"value\": \"0.015\", \"unit\": \"task-hour\", \"currency\": \"USD\"}, {\"key\": \"Throughput\", \"value\": \"0.025\", \"unit\": \"GiB\", \"currency\": \"USD\"}, {\"key\": \"ComputeCost\", \"value\": \"1.4\", \"unit\": \"USD of compute\", \"currency\": \"USD\"}]"
  }'
```

`$ROOT_API` is `https://api.example.com/organizations/<root-org>`.
`CostBased` for Cluster Link is refused with `400`.
{% endcapture %}
{% capture python %}
```python
import json

ROOT_ORG = "<root-org>"
entries = [
    {"key": "CostModel", "value": "CostBased"},
    {"key": "TaskHours", "value": "0.015", "unit": "task-hour", "currency": "USD"},
    {"key": "Throughput", "value": "0.025", "unit": "GiB", "currency": "USD"},
    {"key": "ComputeCost", "value": "1.4", "unit": "USD of compute", "currency": "USD"},
]
# The generated client has no request body for this operation, so send it with its HTTP client.
response = client.get_httpx_client().patch(
    f"/organizations/{ROOT_ORG}/system-config/kafka_replicator_billing_mirrormaker2/",
    json={"value": json.dumps(entries)},
)
response.raise_for_status()
```
{% endcapture %}
{% capture typescript %}
```typescript
const rootOrg = "<root-org>";
const entries = [
  { key: "CostModel", value: "CostBased" },
  { key: "TaskHours", value: "0.015", unit: "task-hour", currency: "USD" },
  { key: "Throughput", value: "0.025", unit: "GiB", currency: "USD" },
  { key: "ComputeCost", value: "1.4", unit: "USD of compute", currency: "USD" },
];
// The generated function for this operation takes no request body, so send it with the client itself.
await client.patch({
  url: "/organizations/{org_identifier}/system-config/{key}/",
  path: { org_identifier: rootOrg, key: "kafka_replicator_billing_mirrormaker2" },
  body: { value: JSON.stringify(entries) },
});
```
{% endcapture %}
{% capture go %}
```go
entries, _ := json.Marshal([]map[string]string{
    {"key": "CostModel", "value": "CostBased"},
    {"key": "TaskHours", "value": "0.015", "unit": "task-hour", "currency": "USD"},
    {"key": "Throughput", "value": "0.025", "unit": "GiB", "currency": "USD"},
    {"key": "ComputeCost", "value": "1.4", "unit": "USD of compute", "currency": "USD"},
})
// call() is relative to your organization; run this as the root organization.
resp, err := call("PATCH", "/system-config/kafka_replicator_billing_mirrormaker2/",
    map[string]any{"value": string(entries)})
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="replicator-rates-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
Not available in the CLI. Change the model and rates in the UI or through
the API.
{% endcapture %}

{% capture mcp %}
Not available in MCP. Change the model and rates in the UI or through the
API.
{% endcapture %}

{% include tabs.html id="replicator-rates" ui=ui api=api cli=cli mcp=mcp %}

See [Kafka Replicator]({{ site.baseurl }}/workloads/streaming/kafka-replicator/)
to create and manage replicators, and
[Kafka Connect billing]({{ site.baseurl }}/workloads/streaming/kafka-connect-billing/)
for Connect clusters.
