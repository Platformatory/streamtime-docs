---
title: Removing a stuck resource
parent: Operations
nav_order: 4
permalink: /operations/remove-stuck-resource/
---

# Removing a resource stuck in Error or Deleting

A normal **Delete** tears a resource down: it removes what Streamtime
installed on the fleet's cluster, the cloud resources it created and its
DNS records, and then removes the resource from Streamtime. Sometimes that
teardown cannot finish. The cluster is gone, the cloud account no longer
has access, or a DNS provider refuses the change, and the resource stays in
**Error**, or in **Deleting** with nothing running.

An administrator can then **hard delete** it: remove the resource's record
from Streamtime **without tearing anything down**. Streamtime lists what may
still exist, so you can clean it up by hand.

{: .warning }
Hard delete is a last resort. Try a normal **Delete** first, and fix what
stopped it if you can (the operation's error says what failed). A hard
delete leaves anything still running in your cluster or your cloud account
in place, and Streamtime no longer tracks it.

## When you can use it

All of these must hold:

- **You are an administrator** of the organization. Other members don't see
  the option, and the API refuses them.
- **The resource is stuck:** its status is **Error** or **Failed**, or it is
  **Deleting** and no operation on it is still running. An operation that
  was stopped (for example, terminated from the operations view) counts as
  ended: Streamtime marks it failed when you hard delete.
- **Nothing depends on it.** Remove these first:

| Resource | Remove first |
|---|---|
| Fleet | Its Kafka clusters, replicators, Kafka Connect clusters, virtual clusters, Flink deployments and ClickHouse clusters |
| Kafka cluster | Its Kafka Connect clusters, replicators (as source or destination) and virtual clusters |
| Kafka Connect cluster | Its connectors |
| Flink deployment | Its jobs |
| Connector, replicator, virtual cluster, Flink job, ClickHouse cluster | Nothing |

A connector and a Flink job keep no operation history, so they qualify
only once their delete has failed (**Error** or **Failed**), not while they
are **Deleting**.

{% include api-setup.md id="remove-stuck" %}

## Hard delete a resource

The examples use a Kafka cluster. For other resources, use the same
request on its path, or its CLI `delete` command:

| Resource | API path (under `/organizations/<org>`) | CLI |
|---|---|---|
| Fleet | `/fleet/<fleet>/` | `streamtime fleet delete <fleet> --force` |
| Kafka cluster | `/kafka/<cluster>/` | `streamtime kafka delete <cluster> --force` |
| Kafka Connect cluster | `/kafka-connect/<connect>/` | `streamtime kafka-connect delete <connect> --force` |
| Connector | `/kafka-connect/<connect>/connectors/<connector>/` | `streamtime kafka-connect connectors delete <connect> <connector> --force` |
| Replicator | `/kafka-replicator/<replicator>/` | `streamtime kafka-replicator delete <replicator> --force` |
| Virtual cluster | `/virtual-kafka/<virtual-cluster>/` | `streamtime virtual-kafka-cluster delete <virtual-cluster> --force` |
| Flink deployment | `/flink/<deployment>/` | `streamtime flink delete <deployment> --force` |
| Flink job | `/flink/<deployment>/jobs/<job>/` | `streamtime flink job delete <deployment> <job> --force` |
| ClickHouse cluster | `/clickhouses/<cluster>/` | `streamtime clickhouse delete <cluster> --force` |

{% capture ui %}
1. Open the resource's actions menu and choose **Delete**.
2. Tick **Hard delete**. The checkbox shows only to administrators, and
   only while the resource is stuck.
3. Read the warning: hard delete removes the record only, and deployments
   on the fleet, cloud resources and DNS records may remain.
4. Type the resource's name exactly, then select **Hard delete**.

The resource leaves the list. The confirmation names what may still exist,
for example *Hard deleted Kafka cluster orders. These may still exist and
need cleaning up by hand: orders, orders.example.com.*
{% endcapture %}

{% capture curl %}
```bash
curl -X DELETE "$API/kafka/<cluster>/?force=true&confirm=<cluster>" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"
```

`confirm` must be the resource's identifier, the same one as in the path.
A successful hard delete returns `200` with what may remain:

```json
{
  "identifier": "orders",
  "removed": true,
  "may_remain": [
    {
      "kind": "deployment",
      "name": "orders",
      "detail": "Workloads deployed on fleet prod-east, if the fleet's cluster is still reachable"
    },
    {
      "kind": "dns_record",
      "name": "orders.example.com",
      "detail": "DNS record for the endpoint"
    }
  ]
}
```

| Field | What it is |
|---|---|
| `identifier` | The removed resource |
| `removed` | Always `true` on success |
| `may_remain[].kind` | `cloud_resource`, `deployment` (on the fleet's cluster) or `dns_record` |
| `may_remain[].name` | Its name, as Streamtime knew it |
| `may_remain[].detail` | Where it is and why it may remain |
{% endcapture %}
{% capture python %}
```python
from streamtime_sdk.api.kafka_clusters import organizations_kafka_destroy
from streamtime_sdk.models import ForceDeleteResult

result = organizations_kafka_destroy.sync(
    ORG, "<cluster>", client=client, force=True, confirm="<cluster>",
)
if isinstance(result, ForceDeleteResult):
    for item in result.may_remain:
        print(item.kind, item.name, item.detail)
else:
    print(result)  # a refusal: its detail says why
```
{% endcapture %}
{% capture typescript %}
```typescript
import { organizationsKafkaDestroy } from "./client/sdk.gen";

const { data, error } = await organizationsKafkaDestroy({
  path: { org_identifier: org, identifier: "<cluster>" },
  query: { force: true, confirm: "<cluster>" },
});
if (error) throw new Error(JSON.stringify(error)); // a refusal: its detail says why
console.log(data);
```
{% endcapture %}
{% capture go %}
Add `fmt` to the setup's imports.

```go
resp, err := call("DELETE", "/kafka/<cluster>/?force=true&confirm=<cluster>", nil)
if err != nil {
    return err
}
defer resp.Body.Close()
var result struct {
    Identifier string `json:"identifier"`
    Removed    bool   `json:"removed"`
    MayRemain  []struct {
        Kind   string `json:"kind"`
        Name   string `json:"name"`
        Detail string `json:"detail"`
    } `json:"may_remain"`
}
if resp.StatusCode != http.StatusOK {
    return fmt.Errorf("refused: %s", resp.Status) // the body's detail says why
}
return json.NewDecoder(resp.Body).Decode(&result)
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="remove-stuck-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
```bash
streamtime kafka delete <cluster> --force
```

The CLI asks you to confirm (`--yes` skips the question), then prints what
may remain:

```text
Removed the record of Kafka cluster 'orders'.
These may still exist and need cleaning up by hand:
kind        name                 detail
deployment  orders               Workloads deployed on fleet prod-east, if the fleet's cluster is still reachable
dns_record  orders.example.com   DNS record for the endpoint
```

`--output json` prints the API's response instead.
{% endcapture %}

{% capture mcp %}
Not available in MCP. MCP can't delete resources; use the console, the
API or the CLI.
{% endcapture %}

{% include tabs.html id="remove-stuck" ui=ui api=api cli=cli mcp=mcp %}

## When it is refused

Streamtime checks everything before it removes anything. A refused hard
delete changes nothing, and its message says what to do:

| Status | Why | What to do |
|---|---|---|
| `403` | You are not an administrator of the organization | Ask an administrator, or use a normal delete |
| `400` | `confirm` is missing or isn't the resource's identifier | Pass `confirm=<identifier>`, the same identifier as in the path |
| `409` | The resource isn't stuck (it isn't in Error, Failed or Deleting) | Use a normal delete |
| `409` | An operation on the resource is still running | Wait for it to finish, or stop it from the operations view, then try again |
| `409` | It is still being deleted, and it keeps no operation history (connectors, Flink jobs) | Wait until its delete fails (**Error** or **Failed**), then try again |
| `409` | Other resources still depend on it, for example a fleet that still has workloads | Delete or hard delete those first (see [When you can use it](#when-you-can-use-it)) |

## Clean up what may remain

Streamtime lists everything the resource's record knew about. Each item
may or may not still exist: check, then remove what you find.

| Kind | Where to look | How to remove it |
|---|---|---|
| `deployment` | The fleet's Kubernetes cluster, in the resource's **Deployment namespace** | `helm uninstall` the release, or delete the namespace if nothing else uses it. If the cluster itself is gone, there is nothing to do |
| `cloud_resource` | The cloud account the fleet was created with (the detail names the provider and region) | Delete it in your cloud provider's console or CLI |
| `dns_record` | Your DNS provider | Delete the record |

## What stays

- **Operation history.** Past operations on the resource still open by
  their **Operation ID**, and an operation that was stopped shows as failed.
- **The audit log** records the hard delete, who did it, and what may
  remain.
- **Billing** counts a billed resource (a fleet, a Kafka cluster or a Kafka
  Connect cluster) up to the moment of the hard delete.
