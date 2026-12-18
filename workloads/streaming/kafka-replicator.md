---
title: Kafka Replicator
parent: Streaming
grand_parent: Workloads
nav_order: 10
---

# Kafka Replicator

A replicator copies topics, and optionally consumer group offsets, from
one Kafka cluster to another: between two Streamtime clusters, or between
a Streamtime cluster and an external one. Use it for disaster recovery,
migrations, or to bring data closer to its readers.

## Key Features

- **MirrorMaker 2 or Cluster Link**, chosen as the **Provider**.
- **Active-passive or active-active** replication.
- **Choose what to copy**: topic and consumer group allow and deny lists
  (comma-separated names or patterns).
- **Offset translation and checkpoints**, so consumers can fail over.
- **Lag alerts**: an alert fires when replication falls behind by a
  threshold you set, in messages, bytes or seconds.

Each replicator is billed on its own, by its provider: see
[Kafka Replicator billing]({{ site.baseurl }}/about/billing/kafka-replicator/).

## Settings

- **Basic Configuration**: **Identifier**, **Provider** (MirrorMaker2 or
  Cluster Link).
- **Source Cluster** and **Destination Cluster**: a Streamtime **Kafka
  Cluster**, or an **External Cluster** with its bootstrap servers,
  security protocol, authentication and the secret holding its
  credentials.
- **Replication Settings**: **Replication Mode**, **Topic Whitelist** /
  **Topic Blacklist**, **Groups Whitelist** / **Groups Blacklist**, and the
  **Lag Alert Threshold** with its unit.
- **Advanced Configuration**: MirrorMaker 2 or Cluster Link tuning, such
  as checkpoints, heartbeats, offset sync topics and producer and consumer
  settings.
- **Restart failed tasks automatically** (MirrorMaker 2, on by default):
  when a replication task fails, it is restarted automatically, with a
  growing delay between attempts. **You can only set it when you create the
  replicator.** Once the replicator is deployed it cannot be changed; an
  update that would change it is rejected. In the API it is
  `auto_restart_enabled` in `mirrormaker2_advanced_settings`. To change it,
  create a new replicator with the setting you need.

---

{% capture create_section %}
## Create a replicator

{% capture ui %}
1. In the sidebar, select **Replicators**, then **Add Replicator**.
2. **Basic Configuration**: enter the **Identifier** and choose the
   **Provider**.
3. **Source Cluster** and **Destination Cluster**: choose a Streamtime
   **Kafka Cluster** for each, or enter an **External Cluster**'s
   connection details.
4. **Replication Settings**: choose the **Replication Mode**, the topics
   and groups to copy, and the **Lag Alert Threshold**.
5. **Advanced Configuration**: tune the replication if you need to, then
   create it. It shows **Pending**, then **Provisioning**, then
   **Healthy**.
{% endcapture %}

{% capture curl %}
```bash
# 1. Save it. The response includes "generation".
curl -X POST "$API/kafka-replicator/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "identifier": "orders-dr",
    "provider": "MirrorMaker2",
    "source_kafka_id": "<source-cluster>",
    "destination_kafka_id": "<destination-cluster>",
    "replication_mode": "active-passive",
    "topic_whitelist": "orders.*",
    "lag_alert_threshold": 10000,
    "lag_alert_threshold_unit": "messages"
  }'

# 2. Provision it
curl -X POST "$API/kafka-replicator/orders-dr/reconcile/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"generation": 1}'
```

For an external cluster, send `source_connection_details` (or
`destination_connection_details`) and the matching `…_secret_path`
instead of the `…_kafka_id`. `replication_mode` is `active-passive` or
`active-active`; `lag_alert_threshold_unit` is `messages`, `bytes` or
`seconds`.
{% endcapture %}
{% capture python %}
```python
import uuid

from streamtime_sdk.api.kafka_replicator import organizations_kafka_replicator_reconcile_create
from streamtime_sdk.models import ReconcileRequest

resp = client.get_httpx_client().post(
    f"/organizations/{ORG}/kafka-replicator/",
    json={
        "identifier": "orders-dr",
        "provider": "MirrorMaker2",
        "source_kafka_id": "<source-cluster>",
        "destination_kafka_id": "<destination-cluster>",
        "replication_mode": "active-passive",
        "topic_whitelist": "orders.*",
        "lag_alert_threshold": 10000,
        "lag_alert_threshold_unit": "messages",
    },
)
resp.raise_for_status()

organizations_kafka_replicator_reconcile_create.sync(
    ORG,
    "orders-dr",
    client=client,
    body=ReconcileRequest(generation=resp.json()["generation"]),
    idempotency_key=str(uuid.uuid4()),
)
```
{% endcapture %}
{% capture typescript %}
```typescript
import { organizationsKafkaReplicatorReconcileCreate } from "./client";

const { data: saved } = await client.post({
  url: "/organizations/{org_identifier}/kafka-replicator/",
  path: { org_identifier: org },
  body: {
    identifier: "orders-dr",
    provider: "MirrorMaker2",
    source_kafka_id: "<source-cluster>",
    destination_kafka_id: "<destination-cluster>",
    replication_mode: "active-passive",
    topic_whitelist: "orders.*",
    lag_alert_threshold: 10000,
    lag_alert_threshold_unit: "messages",
  },
});

await organizationsKafkaReplicatorReconcileCreate({
  path: { org_identifier: org, identifier: "orders-dr" },
  headers: { "Idempotency-Key": crypto.randomUUID() },
  body: { generation: (saved as { generation: number }).generation },
});
```
{% endcapture %}
{% capture go %}
```go
resp, err := call("POST", "/kafka-replicator/", map[string]any{
    "identifier":               "orders-dr",
    "provider":                 "MirrorMaker2",
    "source_kafka_id":          "<source-cluster>",
    "destination_kafka_id":     "<destination-cluster>",
    "replication_mode":         "active-passive",
    "topic_whitelist":          "orders.*",
    "lag_alert_threshold":      10000,
    "lag_alert_threshold_unit": "messages",
})
if err != nil {
    return err
}
defer resp.Body.Close()

var saved struct {
    Generation int `json:"generation"`
}
if err := json.NewDecoder(resp.Body).Decode(&saved); err != nil {
    return err
}
resp, err = call("POST", "/kafka-replicator/orders-dr/reconcile/",
    map[string]any{"generation": saved.Generation}, newKey())
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="replicator-create-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
```bash
streamtime kafka-replicator create --config '{
  "identifier": "orders-dr",
  "provider": "MirrorMaker2",
  "source_kafka_id": "<source-cluster>",
  "destination_kafka_id": "<destination-cluster>",
  "replication_mode": "active-passive",
  "topic_whitelist": "orders.*",
  "lag_alert_threshold": 10000,
  "lag_alert_threshold_unit": "messages"
}'
```

The command also starts provisioning once the settings are complete;
otherwise run `streamtime kafka-replicator reconcile orders-dr` when they are.
{% endcapture %}

{% capture mcp %}
Not available in MCP yet. Create the replicator from the UI, API or CLI.
{% comment %}Gap: #1811{% endcomment %}
{% endcapture %}

{% capture terraform %}
```hcl
resource "streamtime_kafka_replicator" "mirror" {
  identifier               = "east-to-west"
  replicator_provider      = "MirrorMaker2"
  source_kafka_id          = "<source-kafka-cluster>"
  destination_kafka_id     = "<destination-kafka-cluster>"
  source_secret_path       = "builtin:///replicators/east-to-west/source-secret"
  destination_secret_path  = "builtin:///replicators/east-to-west/destination-secret"
  replication_mode         = "active-passive"
  lag_alert_threshold      = 1000
  lag_alert_threshold_unit = "messages"
}
```

`terraform apply` saves the replicator, starts it and waits until it is ready.
Both secret paths are required, and the secrets must already exist.
For a cluster outside Streamtime, leave out its `*_kafka_id` and set
`source_connection_details` or `destination_connection_details`. A later change
is saved with a warning: the running replicator keeps its current settings until
you recreate it (`terraform apply -replace=...`). Import by identifier:
`terraform import streamtime_kafka_replicator.mirror east-to-west`. See
[streamtime_kafka_replicator]({{ site.baseurl }}/terraform/kafka-replicator/).
{% endcapture %}

{% include tabs.html id="replicator-create" ui=ui api=api cli=cli mcp=mcp terraform=terraform %}
{% endcapture %}

{% capture update_note %}
Change the replicated topics or groups, the lag threshold, or the
advanced replication settings. Replication lag shows on the replicator's **Monitoring**
tab, and the lag alert fires when it passes the threshold.
{% endcapture %}
{% capture update_body %}{"topic_whitelist": "orders.*,payments.*", "lag_alert_threshold": 5000}{% endcapture %}

{% include workload-tasks.md name="Kafka Replicator" id="replicator" res="orders-dr" path="kafka-replicator" py_mod="kafka_replicators" py_mod_reconcile="kafka_replicator" py_fn="organizations_kafka_replicator" ts_fn="organizationsKafkaReplicator" menu="Replicators" cli="kafka-replicator" cli_reconcile="yes" update_body=update_body update_note=update_note create_section=create_section shots="kafka-replicator" %}

---

## Restart, pause, stop and resume replication

For a deployed **MirrorMaker 2** replicator (not Cluster Link) you can:

| Operation | What it does |
|---|---|
| **Restart failed tasks** | Restarts only the replication tasks that have failed. |
| **Restart all workers** | Restarts every worker, one at a time. With one worker, replication pauses briefly while it restarts. |
| **Pause replication** | Pauses copying messages. Refused while a task has failed: restart failed tasks first, or stop instead. |
| **Stop replication** | Stops copying messages. |
| **Resume replication** | Continues a paused or stopped replicator from where it left off. |

One operation runs at a time, and not while the replicator is being
created, updated or deleted. Once the replicator is deployed, its page
shows the replication state next to its status: **Paused** or
**Stopped**, or **Running** while the replicator is healthy. The
replication state is hidden while the replicator is being deployed,
redeployed or deleted. In the **Replicators** list, a healthy replicator
whose replication is paused or stopped shows **Paused** or **Stopped** as
its status. The page also shows the operation in progress and, when an
operation fails, what went wrong and what to do.

If a pause, stop or resume fails after it changed the replicator, the
change is undone. The error then shows why the operation failed and,
beneath it, what happened to the change: it was undone; it was left in
place because the replicator was changed again in the meantime (check its
status before you try again); or it could not be undone (run the same
operation again). A paused or stopped replicator stays paused or stopped
through later updates until you resume it.

{% capture ops_ui %}
1. In the sidebar, select **Replicators**, then open the replicator.
2. Select **Actions**, then the operation. **Stop replication** and
   **Restart all workers** ask you to confirm.
3. The page shows the operation in progress, then the new replication
   state, or what went wrong.
{% endcapture %}

{% capture ops_curl %}
```bash
# restart-failed-tasks, restart-workers, pause, stop or resume
curl -X POST "$API/kafka-replicator/orders-dr/pause/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"
# 202 {"replication_state": "running", "current_operation": "pause"}

# Poll until current_operation is null
curl "$API/kafka-replicator/orders-dr/" -H "Authorization: Bearer $STREAMTIME_TOKEN"
```

The request returns `202` at once. Poll the replicator: when
`current_operation` is `null`, the operation has finished;
`replication_state` shows the result, and `last_operation_error` says
what went wrong if it failed (`code` and `message`). For a pause, stop or
resume that had to undo its change, `last_operation_error.rollback` adds
`status` (`reverted`, `skipped` or `failed`) and a `message`; it is absent
or `null` when nothing had to be undone. `409` means the operation is not possible
right now (another operation is running, the replicator is being updated,
it is not deployed yet, or it is a Cluster Link replicator); the response's
`error` says why. `503` means the operation was not started (`code`
`not_started`), or it ended without reporting a result before the request
could confirm it (`code` `no_result`); check the replicator's status, then
try again.
{% endcapture %}
{% capture ops_python %}
```python
# One module per operation: organizations_kafka_replicator_restart_failed_tasks,
# _restart_workers, _pause, _stop and _resume.
from streamtime_sdk.api.kafka_replicator import organizations_kafka_replicator_pause

resp = organizations_kafka_replicator_pause.sync_detailed(ORG, "orders-dr", client=client)
assert resp.status_code == 202  # resp.parsed.current_operation == "pause"
```
{% endcapture %}
{% capture ops_typescript %}
```typescript
await client.post({
  url: "/organizations/{org_identifier}/kafka-replicator/{identifier}/pause/",
  path: { org_identifier: org, identifier: "orders-dr" },
});
```
{% endcapture %}
{% capture ops_go %}
```go
resp, err := call("POST", "/kafka-replicator/orders-dr/pause/", nil)
```
{% endcapture %}
{% capture ops_api %}{% include code-tabs.html id="replicator-ops-api" curl=ops_curl python=ops_python typescript=ops_typescript go=ops_go %}{% endcapture %}

{% capture ops_cli %}
Not available in the CLI yet. Use the UI or the API.
{% endcapture %}

{% capture ops_mcp %}
Not available in MCP yet. Use the UI or the API.
{% endcapture %}

{% include tabs.html id="replicator-ops" ui=ops_ui api=ops_api cli=ops_cli mcp=ops_mcp %}

{% comment %}#2138: the Python snippet was checked against the generated SDK offline (mock transport: POST /organizations/{org}/kafka-replicator/{id}/pause/, 202 parsed). The curl, TypeScript and Go snippets have not been run against a running stack yet.{% endcomment %}
