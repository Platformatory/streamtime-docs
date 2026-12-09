---
title: Consumer groups
parent: Streaming
grand_parent: Workloads
nav_order: 22
permalink: /workloads/streaming/kafka-groups/
---

# Consumer groups

A Kafka cluster's **Administration** has a **Consumer Groups** section, next to
**Topics**. It shows who consumes from the cluster and how far behind they
are, and lets you move a group's position after a bad deploy or delete a group
that is no longer used:

| Task | Who can do it |
|---|---|
| Open **Consumer Groups**, see a group's lag and members, preview a reset | Administrators and Cluster Administrators |
| Reset a group's offsets | Administrators and Cluster Administrators |
| Delete a group | Administrators and Cluster Administrators |

Every group is listed with its type:

| Type | What it is |
|---|---|
| **Classic** | Consumers using the original group protocol |
| **Consumer** | Consumers using the newer consumer protocol (`group.protocol=consumer`) |
| **Queue (share group)** | Consumers sharing records from the same partitions. Their position is the queue's start offset |
| **Streams** | Kafka Streams applications. Shown, never changed here |

Groups that are not consumers, such as a Kafka Connect cluster's workers, are
listed and can be opened, but not reset or deleted. Confluent Platform on VMs
doesn't support consumer group management. A group whose ID contains a slash
or backslash, is `.` or `..`, or is longer than 512 characters is listed but
can't be opened.

Every reset and delete is recorded in the organization's audit log, with who
made it, the cluster, the group, and the offset of each partition before and
after. A reset records only the partitions it wrote; a delete records the
offsets it removed (up to 1,000, and says when there were more).

{: .note }
Consumer groups need a recent Agent on the cluster's fleet, and a cluster
updated to give Streamtime access to its groups. Until then, **Consumer
Groups** says which update to run instead of showing an empty list: run
**Update Agent** on the fleet, or update the Kafka cluster. Updating the
cluster to add group access restarts no broker. In the API, the two answers
are `424` with the code `agent_update_required` or `group_access_missing`.

{: .note }
Queues (share groups) need a Kafka version that supports them, with share
groups turned on in the cluster. On a cluster where they are off, filtering
by **Queue (share group)** says so; everything else works as usual.
Streamtime doesn't change the cluster's feature levels.

{% include api-setup.md id="kafka-groups" %}

## Browse consumer groups

{% capture ui %}
1. Open the cluster and select **Administration**, then **Consumer Groups**.
   Each group shows its **Type**, **State**, **Members**, **Topics** and total
   **Lag**: how many records it has not read yet. **Active** groups have
   running consumers; **Inactive** ones have none.
2. Search by part of the group ID, or filter by **Type** and **State**. If
   part of the cluster didn't answer, a notice says some groups may be
   missing; select **Refresh** to try again.
3. Select a group. **Partitions** shows, for each partition, the committed
   offset, the end offset, the lag, and the member reading it. **Members**
   shows each consumer's client ID, host and assigned partitions.
4. To see who reads one topic, open **Topics**, select the topic, then its
   **Consumer Groups** tab. Each group links to its page.
{% endcapture %}

{% capture curl %}
```bash
# One page of groups, filtered. type: classic, consumer, share, streams;
# state: stable (active), rebalancing, empty (inactive), dead.
curl "$API/kafka/<cluster>/groups/?search=payments&type=consumer&state=empty" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"

# The groups reading one topic.
curl "$API/kafka/<cluster>/groups/?topic=orders" -H "Authorization: Bearer $STREAMTIME_TOKEN"

# One group with its members, and its offsets and lag per partition.
curl "$API/kafka/<cluster>/groups/payments/" -H "Authorization: Bearer $STREAMTIME_TOKEN"
curl "$API/kafka/<cluster>/groups/payments/offsets/" -H "Authorization: Bearer $STREAMTIME_TOKEN"
```
{% endcapture %}
{% capture python %}
```python
from streamtime_sdk.api.kafka_groups import (
    get_kafka_group,
    get_kafka_group_offsets,
    list_kafka_groups,
)

groups = list_kafka_groups.sync(ORG, "<cluster>", client=client, topic="orders")
group = get_kafka_group.sync(ORG, "<cluster>", "payments", client=client)
offsets = get_kafka_group_offsets.sync(ORG, "<cluster>", "payments", client=client)
```
{% endcapture %}
{% capture typescript %}
```typescript
import { getKafkaGroup, getKafkaGroupOffsets, listKafkaGroups } from "./client";

const cluster = { org_identifier: org, kafka_id: "<cluster>" };
const { data: groups } = await listKafkaGroups({ path: cluster, query: { topic: "orders" } });
const { data: group } = await getKafkaGroup({ path: { ...cluster, group: "payments" } });
const { data: offsets } = await getKafkaGroupOffsets({ path: { ...cluster, group: "payments" } });
```
{% endcapture %}
{% capture go %}
```go
resp, err := call("GET", "/kafka/<cluster>/groups/payments/offsets/", nil)
if err != nil {
    return err
}
defer resp.Body.Close()
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="browse-groups-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
```bash
# One page of groups, filtered by name, state (stable, rebalancing, empty, dead) or type
streamtime kafka groups list <cluster> --search orders --state empty
# The groups reading one topic
streamtime kafka groups list <cluster> --topic orders
# One group: its members, and its offsets and lag per partition
streamtime kafka groups get <cluster> <group>
```
{% endcapture %}

{% capture mcp %}
Not available in MCP.
{% endcapture %}

{% include tabs.html id="browse-groups" ui=ui api=api cli=cli mcp=mcp %}

## Reset offsets

A reset moves where a group continues reading: to the **earliest** record
still kept, the **latest** (skipping everything not read yet), the first
record at or after **a date and time**, or **a specific offset**. It applies to
every topic the group has read, or only to the topics and partitions you
choose. Naming a topic the group has never read sets where it starts on it.

A reset is always previewed first, and a preview changes nothing. The reset
then writes exactly the previewed offsets:

- It is refused while the group has running consumers. Stop every consumer in
  the group first.
- It is refused if any offset moved after the preview (a consumer ran in
  between). Preview again.
- It is refused if a partition's current offset could not be read. Preview
  again, or choose only the other partitions.

Kafka writes offsets per partition, not as one change. If only some
partitions are written, the others are listed with the reason.

{% capture ui %}
1. Open the group (see above), stop every consumer in it, and select **Reset
   offsets**.
2. Choose **Move to**, and optionally the **Topics** and, for one topic, the
   **Partitions**. For a queue with no stored position yet, type the topics to
   set. Select **Preview**.
3. Review each partition's **Current offset**, **New offset**, and the
   **Effect**: how many records the group skips or reads again. **Moved into
   range** marks a value that was outside the partition. Nothing has changed
   yet. **Apply** stays disabled while the group is active or a partition
   can't be reset, and says why.
4. Select **Apply**. When it worked, the dialog says how many partitions were
   set. Start the consumers again: they continue from the new offsets.
{% endcapture %}

{% capture curl %}
```bash
# 1. Preview: a GET with a target. Add topic= (repeatable) and, for one
#    topic, partition= (repeatable). target=timestamp needs timestamp=,
#    target=offset needs offset= and exactly one topic.
curl "$API/kafka/<cluster>/groups/payments/offsets/?target=earliest&topic=orders" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"
# Each partition has committed_offset and new_offset. resettable is false
# while the group has members, and reason says why. A partition with an
# error has no new_offset and cannot be reset.

# 2. Apply exactly what was previewed: each partition with the committed
#    offset the preview showed (null for none) and the new offset.
curl -X PATCH "$API/kafka/<cluster>/groups/payments/offsets/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" -H "Content-Type: application/json" \
  -d '{"partitions": [
        {"topic": "orders", "partition": 0, "committed_offset": 300, "new_offset": 0},
        {"topic": "orders", "partition": 1, "committed_offset": null, "new_offset": 0}
      ]}'
# 200: every partition was written. 207: some were; each result has
# applied and, if not applied, error. 409 offsets_changed: preview again.
# 409 group_not_empty: stop the consumers.
```
{% endcapture %}
{% capture python %}
```python
from streamtime_sdk.api.kafka_groups import get_kafka_group_offsets, update_kafka_group_offsets
from streamtime_sdk.models import (
    GetKafkaGroupOffsetsTarget,
    GroupOffsetsUpdateRequest,
    GroupOffsetUpdate,
)

preview = get_kafka_group_offsets.sync(
    ORG, "<cluster>", "payments", client=client,
    target=GetKafkaGroupOffsetsTarget.EARLIEST, topic=["orders"],
)
if not preview.resettable or any(p.new_offset is None for p in preview.partitions):
    raise SystemExit("Not resettable now; see preview.reason and each partition's error.")

result = update_kafka_group_offsets.sync(
    ORG, "<cluster>", "payments", client=client,
    body=GroupOffsetsUpdateRequest(partitions=[
        GroupOffsetUpdate(
            topic=p.topic, partition=p.partition,
            committed_offset=p.committed_offset, new_offset=p.new_offset,
        )
        for p in preview.partitions
    ]),
)
failed = [p for p in result.partitions if not p.applied]
```
{% endcapture %}
{% capture typescript %}
```typescript
import { getKafkaGroupOffsets, updateKafkaGroupOffsets } from "./client";

const path = { org_identifier: org, kafka_id: "<cluster>", group: "payments" };
const { data: preview } = await getKafkaGroupOffsets({
  path,
  query: { target: "earliest", topic: ["orders"] },
  throwOnError: true,
});
const partitions = preview.partitions.flatMap((p) =>
  typeof p.new_offset === "number"
    ? [{
        topic: p.topic,
        partition: p.partition,
        committed_offset: p.committed_offset,
        new_offset: p.new_offset,
      }]
    : []
);
if (!preview.resettable || partitions.length !== preview.partitions.length) {
  throw new Error("Not resettable now; see preview.reason and each partition's error.");
}
const { data: result } = await updateKafkaGroupOffsets({
  path,
  body: { partitions },
  throwOnError: true,
});
const failed = result.partitions.filter((p) => !p.applied);
```
{% endcapture %}
{% capture go %}
```go
// After a preview (GET .../offsets/?target=earliest), send what it showed.
resp, err := call("PATCH", "/kafka/<cluster>/groups/payments/offsets/", map[string]any{
    "partitions": []map[string]any{
        {"topic": "orders", "partition": 0, "committed_offset": 300, "new_offset": 0},
    },
})
if err != nil {
    return err
}
defer resp.Body.Close()
// 200 all written, 207 some written (see each result), 409 preview again.
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="reset-offsets-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
```bash
# Preview only: changes nothing, and needs only view access
streamtime kafka groups reset-offsets <cluster> <group> --to earliest --topic orders --dry-run
# Preview, ask, then apply exactly what was previewed
streamtime kafka groups reset-offsets <cluster> <group> --to timestamp \
  --timestamp 2026-12-01T09:00:00Z --topic orders
# One topic's partitions 0 and 1 to offset 1200 (--offset and --partition need exactly one --topic)
streamtime kafka groups reset-offsets <cluster> <group> --to offset --offset 1200 \
  --topic orders --partition 0 --partition 1
```
`--yes` skips the question, not the preview. A group with members is refused before
any change is sent. If only some partitions were written, the command lists the ones
that weren't and exits with a non-zero status. If the offsets moved since the preview,
run the command again.
{% endcapture %}

{% capture mcp %}
Not available in MCP.
{% endcapture %}

{% include tabs.html id="reset-offsets" ui=ui api=api cli=cli mcp=mcp %}

## Delete a consumer group

Deleting removes the group and its committed offsets. An application that
uses the group again starts from its own reset setting (for example
`auto.offset.reset`), which may read records again or skip them. A group with
running consumers can't be deleted: stop them first. Deleting a group that is
already gone succeeds and changes nothing.

{% capture ui %}
1. Open the group and select **Delete group**.
2. Type the group's name under **Group name**. **Delete group** is enabled
   once the name matches.
3. Select **Delete group**. The list opens again without the group. If the
   group still has consumers, the dialog says to stop them and nothing is
   deleted.
{% endcapture %}

{% capture curl %}
```bash
# 204 whether the group was deleted or already gone; there is no confirm
# parameter. 409 group_not_empty while consumers run.
curl -X DELETE "$API/kafka/<cluster>/groups/payments/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"
```
{% endcapture %}
{% capture python %}
```python
from streamtime_sdk.api.kafka_groups import delete_kafka_group

response = delete_kafka_group.sync_detailed(ORG, "<cluster>", "payments", client=client)
assert response.status_code == 204
```
{% endcapture %}
{% capture typescript %}
```typescript
import { deleteKafkaGroup } from "./client";

await deleteKafkaGroup({
  path: { org_identifier: org, kafka_id: "<cluster>", group: "payments" },
});
```
{% endcapture %}
{% capture go %}
```go
resp, err := call("DELETE", "/kafka/<cluster>/groups/payments/", nil)
if err != nil {
    return err
}
defer resp.Body.Close()
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="delete-group-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
```bash
streamtime kafka groups delete <cluster> <group>          # asks first; --yes skips the question
```
{% endcapture %}

{% capture mcp %}
Not available in MCP.
{% endcapture %}

{% include tabs.html id="delete-group" ui=ui api=api cli=cli mcp=mcp %}
