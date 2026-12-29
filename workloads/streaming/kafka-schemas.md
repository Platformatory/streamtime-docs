---
title: Schemas
parent: Streaming
grand_parent: Workloads
nav_order: 21
permalink: /workloads/streaming/kafka-schemas/
---

# Schemas

A Kafka cluster with a schema registry has a **Schemas** section under
**Administration**, next to **Topics**. It shows every subject in the
registry, each subject's versions and each schema, and lets you manage them:

| Task | Who can do it |
|---|---|
| Open **Schemas** and browse subjects, versions and schemas | Administrators and Cluster Administrators |
| Register a schema, check compatibility | Administrators and Cluster Administrators |
| Set or clear a subject's compatibility level | Administrators and Cluster Administrators |
| Delete a version or a subject, and remove it permanently | Administrators and Cluster Administrators |

Clusters without a schema registry have no **Schemas** section. To give an
Apache Kafka cluster one, turn on **Schema Registry** in the cluster's
**Advanced Configuration** (see
[Apache Kafka]({{ site.baseurl }}/workloads/streaming/apache-kafka/)). Its
default compatibility level is **Full**. Confluent Platform on VMs doesn't
support schema management.

Every change you make here is recorded in the organization's audit log, with
who made it, the cluster, the subject, the version and the schema ID. The
schema text itself is never recorded.

{: .note }
Managing schemas needs a recent Agent on the cluster's fleet. If the fleet
runs an older Agent, **Schemas** shows a notice and offers browsing only, and
the API answers `agent_update_required`. Run **Update Agent** on the fleet to
enable registering, compatibility changes and deletes.

Schemas that reference other schemas (Protobuf imports, Avro named types
from another subject) can be browsed but not registered here.

{% include api-setup.md id="kafka-schemas" %}

## Browse schemas

{% capture ui %}
1. Open the cluster and select **Administration**, then **Schemas**. The
   registry's default level is shown at the top, as **Registry default
   compatibility**.
2. Search for a subject, and select it. Its latest version opens, with the
   schema type, the schema ID and the schema. A subject named after an
   existing topic links to that topic.
3. Choose another **Version** to see an older schema. The compatibility
   level the subject uses is shown beside it, under **Compatibility**.

   {% include screenshot.html dir="kafka-schemas" file="browse.png" alt="Schemas page with orders-value selected: the subject list on the left, and Version 2, its Avro type and ID, Registry default (Full) under Compatibility, and the schema on the right" %}
4. Turn on **Show deleted** to list soft-deleted subjects and versions too.
   Deleted subjects are marked **Deleted** in the list. Deleted versions
   are marked *(deleted)* in the **Version** list.
{% endcapture %}

{% capture curl %}
```bash
# Whether the cluster has a registry, and its default compatibility level.
curl "$API/kafka/<cluster>/schemas/" -H "Authorization: Bearer $STREAMTIME_TOKEN"

# Subjects; deleted=true adds soft-deleted ones in "deleted_subjects".
curl "$API/kafka/<cluster>/schemas/subjects/?deleted=true" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"

curl "$API/kafka/<cluster>/schemas/subjects/payments-value/versions/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"
curl "$API/kafka/<cluster>/schemas/subjects/payments-value/versions/latest/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"
```
{% endcapture %}
{% capture python %}
```python
from streamtime_sdk.api.kafka_schemas import (
    get_kafka_schema_registry,
    get_kafka_schema_subject_version,
    list_kafka_schema_subjects,
)

registry = get_kafka_schema_registry.sync(ORG, "<cluster>", client=client)
subjects = list_kafka_schema_subjects.sync(ORG, "<cluster>", client=client, deleted=True)
schema = get_kafka_schema_subject_version.sync(
    ORG, "<cluster>", "payments-value", "latest", client=client
)
```
{% endcapture %}
{% capture typescript %}
```typescript
import {
  getKafkaSchemaRegistry,
  getKafkaSchemaSubjectVersion,
  listKafkaSchemaSubjects,
} from "./client";

const cluster = { org_identifier: org, kafka_id: "<cluster>" };
const { data: registry } = await getKafkaSchemaRegistry({ path: cluster });
const { data: subjects } = await listKafkaSchemaSubjects({
  path: cluster,
  query: { deleted: true },
});
const { data: schema } = await getKafkaSchemaSubjectVersion({
  path: { ...cluster, subject: "payments-value", version: "latest" },
});
```
{% endcapture %}
{% capture go %}
```go
resp, err := call("GET", "/kafka/<cluster>/schemas/subjects/?deleted=true", nil)
if err != nil {
    return err
}
defer resp.Body.Close()
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="browse-schemas-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
Not available in the CLI yet.
{% endcapture %}

{% capture mcp %}
Not available in MCP.
{% endcapture %}

{% include tabs.html id="browse-schemas" ui=ui api=api cli=cli mcp=mcp %}

## Register a schema

Registering under a new subject creates it. Registering under an existing
subject adds a version, if the schema is compatible under the subject's
compatibility level. Registering a schema identical to an existing version
returns that version and creates nothing.

Subjects are usually named after the topic: `<topic>-value` for message
values and `<topic>-key` for keys.

{% capture ui %}
1. In **Administration → Schemas**, select **Register Schema**. To add a
   version to a subject, select the subject and then **Register New
   Version**; the subject is filled in.
2. Enter the **Subject**, choose the **Schema type** (**Avro**, **JSON
   Schema** or **Protobuf**) and paste the **Schema**, up to 1 MiB.

   {% include screenshot.html dir="kafka-schemas" file="register.png" alt="Register a schema dialog with Subject refunds-value, Schema type Avro and an Avro record schema pasted in, above the Cancel, Check Compatibility and Register buttons" %}
3. Optionally select **Check Compatibility** first (see below).
4. Select **Register**. The new version opens. A schema that isn't
   compatible is refused with the registry's reason, and nothing is
   registered.
{% endcapture %}

{% capture curl %}
```bash
curl -X POST "$API/kafka/<cluster>/schemas/subjects/payments-value/versions/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" -H "Content-Type: application/json" \
  -d '{"schema_type": "avro",
       "schema": "{\"type\":\"record\",\"name\":\"Payment\",\"fields\":[{\"name\":\"id\",\"type\":\"string\"}]}"}'
# {"subject": "payments-value", "id": 12, "version": 1}
```
{% endcapture %}
{% capture python %}
```python
from streamtime_sdk.api.kafka_schemas import register_kafka_schema
from streamtime_sdk.models import SchemaCandidate, SchemaType

registered = register_kafka_schema.sync(
    ORG, "<cluster>", "payments-value",
    client=client,
    body=SchemaCandidate(schema=open("payment.avsc").read(), schema_type=SchemaType.AVRO),
)
print(registered.id, registered.version)
```
{% endcapture %}
{% capture typescript %}
```typescript
import { readFileSync } from "node:fs";
import { registerKafkaSchema } from "./client";

const { data: registered } = await registerKafkaSchema({
  path: { org_identifier: org, kafka_id: "<cluster>", subject: "payments-value" },
  body: { schema: readFileSync("payment.avsc", "utf8"), schema_type: "avro" },
});
```
{% endcapture %}
{% capture go %}
```go
schema, err := os.ReadFile("payment.avsc")
if err != nil {
    return err
}
resp, err := call("POST", "/kafka/<cluster>/schemas/subjects/payments-value/versions/",
    map[string]string{"schema": string(schema), "schema_type": "avro"})
if err != nil {
    return err
}
defer resp.Body.Close()
// 200 with {"subject", "id", "version"}; 409 schema_incompatible; 422 schema_invalid.
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="register-schema-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
Not available in the CLI yet.
{% endcapture %}

{% capture mcp %}
Not available in MCP.
{% endcapture %}

{% capture terraform %}
```hcl
resource "streamtime_kafka_schema" "payments_value" {
  kafka       = "<cluster>"
  subject     = "payments-value"
  schema_type = "avro"
  schema      = file("${path.module}/payment.avsc")
}
```

`terraform plan` shows the resource to create, and `terraform apply`
registers the schema; a plan after that reports no changes. Changing
`schema` plans an in-place update with the schema diff, and `schema_id` and
`version` known after apply; applying it registers the next version.

To manage a subject that already exists, import it:
`terraform import streamtime_kafka_schema.payments_value <cluster>/payments-value`.

See [streamtime_kafka_schema]({{ site.baseurl }}/terraform/kafka-schema/).

{: .note }
Today a schema file that differs from the registered one only in formatting
(including right after an import) keeps planning an in-place update that
registers nothing.
{% endcapture %}

{% include tabs.html id="register-schema" ui=ui api=api cli=cli mcp=mcp terraform=terraform %}

| Answer | Meaning | What to do |
|---|---|---|
| `409 schema_incompatible` | The schema breaks the subject's compatibility level | Change the schema, or change the subject's compatibility level |
| `422 schema_invalid` | The registry can't parse the schema as the chosen type | Fix the schema text, or choose the right type |
| `424 agent_update_required` | The fleet's Agent predates schema management | Run **Update Agent** on the fleet |

## Check compatibility before registering

The check asks the registry the same question registering would, without
registering anything. Under a level that covers all versions (for example
**Backward, all versions**) the schema is checked against every version;
otherwise against the latest. A subject with no versions is always
compatible.

{% capture ui %}
1. In the register dialog, enter the subject, type and schema.
2. Select **Check Compatibility**. The dialog shows **Compatible**, or
   **Not compatible with the subject's existing versions** followed by the
   registry's reasons. Nothing is registered.

   {% include screenshot.html dir="kafka-schemas" file="check-compatibility.png" alt="Register a new version of orders-value dialog showing a warning: Not compatible with the subject's existing versions, with the registry's reason" %}
{% endcapture %}

{% capture curl %}
```bash
curl -X POST "$API/kafka/<cluster>/schemas/subjects/payments-value/compatibility/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" -H "Content-Type: application/json" \
  -d '{"schema_type": "avro", "schema": "<schema text>"}'
# {"compatible": false, "messages": ["..."]}
```
{% endcapture %}
{% capture python %}
```python
from streamtime_sdk.api.kafka_schemas import check_kafka_schema_compatibility
from streamtime_sdk.models import SchemaCandidate, SchemaType

verdict = check_kafka_schema_compatibility.sync(
    ORG, "<cluster>", "payments-value",
    client=client,
    body=SchemaCandidate(schema=candidate_text, schema_type=SchemaType.AVRO),
)
if not verdict.compatible:
    print("\n".join(verdict.messages))
```
{% endcapture %}
{% capture typescript %}
```typescript
import { checkKafkaSchemaCompatibility } from "./client";

const { data: verdict } = await checkKafkaSchemaCompatibility({
  path: { org_identifier: org, kafka_id: "<cluster>", subject: "payments-value" },
  body: { schema: candidateText, schema_type: "avro" },
});
```
{% endcapture %}
{% capture go %}
```go
resp, err := call("POST", "/kafka/<cluster>/schemas/subjects/payments-value/compatibility/",
    map[string]string{"schema": candidateText, "schema_type": "avro"})
if err != nil {
    return err
}
defer resp.Body.Close()
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="check-compatibility-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
Not available in the CLI yet.
{% endcapture %}

{% capture mcp %}
Not available in MCP.
{% endcapture %}

{% include tabs.html id="check-compatibility" ui=ui api=api cli=cli mcp=mcp %}

## Set or clear a subject's compatibility level

A subject uses the registry's default level unless it sets its own. The
levels are **Backward**, **Backward, all versions**, **Forward**, **Forward,
all versions**, **Full**, **Full, all versions** and **None** (API values
`BACKWARD`, `BACKWARD_TRANSITIVE`, `FORWARD`, `FORWARD_TRANSITIVE`, `FULL`,
`FULL_TRANSITIVE`, `NONE`). The registry's default level (**Full** on
Apache Kafka) can't be changed here.

{% capture ui %}
1. In **Administration → Schemas**, select the subject.
2. Choose a level in **Compatibility**. It applies at once, and
   **Compatibility** shows the new level with a line on what it checks.

   {% include screenshot.html dir="kafka-schemas" file="compatibility-level.png" alt="Compatibility list open on payments-value, showing Registry default and the seven levels, with Backward selected" %}
3. To go back to the registry's default, choose **Registry default**.
   **Compatibility** then shows **Registry default (Full)**, and the line
   below says the subject uses the registry default.
{% endcapture %}

{% capture curl %}
```bash
# Set
curl -X PUT "$API/kafka/<cluster>/schemas/subjects/payments-value/config/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" -H "Content-Type: application/json" \
  -d '{"compatibility": "FULL"}'
# {"subject": "payments-value", "compatibility": "FULL", "inherited": false}

# Clear: the registry default applies again
curl -X DELETE "$API/kafka/<cluster>/schemas/subjects/payments-value/config/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"
# {"subject": "payments-value", "compatibility": "FULL", "inherited": true}
```
{% endcapture %}
{% capture python %}
```python
from streamtime_sdk.api.kafka_schemas import (
    clear_kafka_schema_subject_compatibility,
    set_kafka_schema_subject_compatibility,
)
from streamtime_sdk.models import CompatibilityLevel, SubjectCompatibilityRequest

set_kafka_schema_subject_compatibility.sync(
    ORG, "<cluster>", "payments-value",
    client=client,
    body=SubjectCompatibilityRequest(compatibility=CompatibilityLevel.FULL),
)
clear_kafka_schema_subject_compatibility.sync(ORG, "<cluster>", "payments-value", client=client)
```
{% endcapture %}
{% capture typescript %}
```typescript
import {
  clearKafkaSchemaSubjectCompatibility,
  setKafkaSchemaSubjectCompatibility,
} from "./client";

const subject = { org_identifier: org, kafka_id: "<cluster>", subject: "payments-value" };
await setKafkaSchemaSubjectCompatibility({ path: subject, body: { compatibility: "FULL" } });
await clearKafkaSchemaSubjectCompatibility({ path: subject });
```
{% endcapture %}
{% capture go %}
```go
resp, err := call("PUT", "/kafka/<cluster>/schemas/subjects/payments-value/config/",
    map[string]string{"compatibility": "FULL"})
if err != nil {
    return err
}
defer resp.Body.Close()
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="schema-compatibility-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
Not available in the CLI yet.
{% endcapture %}

{% capture mcp %}
Not available in MCP.
{% endcapture %}

{% capture terraform %}
```hcl
resource "streamtime_kafka_schema" "payments_value" {
  # …
  compatibility = "FULL"
}
```

Adding `compatibility` plans an in-place update, `+ compatibility = "FULL"`;
a plan after the apply reports no changes. Remove `compatibility` to clear
the subject's level and use the registry's default: the plan shows
`- compatibility = "FULL" -> null`. When an apply changes both the level and
the schema, the level is changed first, so relaxing it to `NONE` lets an
otherwise incompatible schema register in the same apply.
{% endcapture %}

{% include tabs.html id="schema-compatibility" ui=ui api=api cli=cli mcp=mcp terraform=terraform %}

## Delete a version or a subject

Deleting happens in two steps:

- A **soft delete** stops a version, or every version of a subject, being
  used for new data. The schemas and their IDs are kept, so messages
  already written with them still decode.
- A **permanent delete** removes something that is already soft-deleted.
  Messages written with it can no longer be decoded. It cannot be undone.

Either way you type the subject name to confirm, and the API needs
`confirm=true`. Deleting something already deleted, or absent, succeeds with
`"deleted": false`.

{% capture ui %}
1. In **Administration → Schemas**, select the subject.
2. To delete one version, choose it in **Version** and select **Delete
   Version *n***. To delete the whole subject, select **Delete Subject**.
3. Type the subject name, then select **Delete Version *n*** (or **Delete
   Subject**) in the dialog. After a version delete the subject stays open
   on its latest version; after a subject delete it leaves the list.

   {% include screenshot.html dir="kafka-schemas" file="delete-version.png" alt="Delete version 1 dialog for payments-value with the subject name typed in, and the Delete Version 1 button enabled" %}
4. To remove it permanently, turn on **Show deleted**:
   - For a version, select the subject, choose **Version *n* (deleted)** in
     **Version**, then select **Delete Version *n* Permanently**.
   - For a subject, select the subject marked **Deleted**, then select
     **Delete Subject Permanently**.

   Type the subject name again and select **Delete Permanently**. It's no
   longer listed, even with **Show deleted** on.
{% endcapture %}

{% capture curl %}
```bash
# Soft-delete one version, then remove it permanently
curl -X DELETE "$API/kafka/<cluster>/schemas/subjects/payments-value/versions/1/?confirm=true" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"
# {"subject": "payments-value", "version": 1, "permanent": false, "deleted": true}
curl -X DELETE "$API/kafka/<cluster>/schemas/subjects/payments-value/versions/1/?confirm=true&permanent=true" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"
# {"subject": "payments-value", "version": 1, "permanent": true, "deleted": true}

# Soft-delete a subject, then remove it permanently
curl -X DELETE "$API/kafka/<cluster>/schemas/subjects/payments-value/?confirm=true" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"
# {"subject": "payments-value", "versions": [2], "permanent": false, "deleted": true}
curl -X DELETE "$API/kafka/<cluster>/schemas/subjects/payments-value/?confirm=true&permanent=true" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"
# {"subject": "payments-value", "versions": [2], "permanent": true, "deleted": true}
```
{% endcapture %}
{% capture python %}
```python
from streamtime_sdk.api.kafka_schemas import (
    delete_kafka_schema_subject,
    delete_kafka_schema_subject_version,
)

delete_kafka_schema_subject_version.sync(
    ORG, "<cluster>", "payments-value", "1", client=client, confirm=True
)
delete_kafka_schema_subject.sync(ORG, "<cluster>", "payments-value", client=client, confirm=True)
delete_kafka_schema_subject.sync(
    ORG, "<cluster>", "payments-value", client=client, confirm=True, permanent=True
)
```
{% endcapture %}
{% capture typescript %}
```typescript
import { deleteKafkaSchemaSubject, deleteKafkaSchemaSubjectVersion } from "./client";

const subject = { org_identifier: org, kafka_id: "<cluster>", subject: "payments-value" };
await deleteKafkaSchemaSubjectVersion({ path: { ...subject, version: "1" }, query: { confirm: true } });
await deleteKafkaSchemaSubject({ path: subject, query: { confirm: true } });
await deleteKafkaSchemaSubject({ path: subject, query: { confirm: true, permanent: true } });
```
{% endcapture %}
{% capture go %}
```go
resp, err := call("DELETE", "/kafka/<cluster>/schemas/subjects/payments-value/?confirm=true", nil)
if err != nil {
    return err
}
defer resp.Body.Close()
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="delete-schema-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
Not available in the CLI yet.
{% endcapture %}

{% capture mcp %}
Not available in MCP.
{% endcapture %}

{% capture terraform %}
```hcl
resource "streamtime_kafka_schema" "payments_value" {
  # …
  hard_delete = true
}
```

`terraform destroy` plans the resource's removal (`- destroy`) and
soft-deletes the subject. With `hard_delete = true` it then removes it
permanently, which cannot be undone. Adding `hard_delete = true` to an
existing resource plans an in-place update, `~ hard_delete = false -> true`,
that changes nothing in the registry; apply it before you destroy. Deleting
single versions isn't available in Terraform.
{% endcapture %}

{% include tabs.html id="delete-schema" ui=ui api=api cli=cli mcp=mcp terraform=terraform %}

A permanent delete of something still live is refused with
`409 subject_not_soft_deleted`: soft-delete it first.

## Find a topic's schemas

Topics link to the subjects named after them, and each link opens
**Schemas** with that subject selected:

- In **Administration → Topics**, the **Schema** column links **Value** and
  **Key** for topics with a `<topic>-value` or `<topic>-key` subject.
- In a topic, the **Schemas** tab lists every subject that belongs to it,
  with its role: the message value and key subjects, and subjects named
  after the topic and record type (`<topic>-<record name>`).
  **Browse All Subjects On This Cluster** opens the full list. A subject
  that belongs to a longer topic name, such as `orders-v2-value` for topic
  `orders`, isn't linked from `orders`.
- When the topic's own configuration sets how its subjects are named, only
  matching subjects are linked. A topic whose schemas are named after the
  record type alone can't be matched by name; the tab says so and links to
  the full list.

A subject named `<topic>-value` or `<topic>-key` links back to its topic
when that topic exists.

Reading messages doesn't depend on these links: each message is decoded
with the schema whose ID it carries.

{% capture ui %}
1. Open **Administration → Topics** and select **Value** or **Key** in a
   topic's **Schema** column, or open the topic and its **Schemas** tab.

   {% include screenshot.html dir="kafka-schemas" file="topic-schemas.png" alt="Topic orders on its Schemas tab, listing orders-value (Message value), orders-key (Message key) and orders-com.acme.Order (Named after the topic and record type), with Browse All Subjects On This Cluster below" %}
2. Select a subject to open it in **Schemas**. **Back To All Topics**
   returns to the topic list.
{% endcapture %}

{% capture curl %}
```bash
curl "$API/kafka/<cluster>/topics/orders/schemas/" -H "Authorization: Bearer $STREAMTIME_TOKEN"
# {"subjects": [{"subject": "orders-value", "role": "value", "match": "exact"},
#               {"subject": "orders-key", "role": "key", "match": "exact"},
#               {"subject": "orders-com.acme.Order", "role": "record", "match": "prefix"}],
#  "strategy": null}
```
{% endcapture %}
{% capture python %}
```python
from streamtime_sdk.api.kafka_topics import list_kafka_topic_schema_subjects

linked = list_kafka_topic_schema_subjects.sync(ORG, "<cluster>", "orders", client=client)
```
{% endcapture %}
{% capture typescript %}
```typescript
import { listKafkaTopicSchemaSubjects } from "./client";

const { data: linked } = await listKafkaTopicSchemaSubjects({
  path: { org_identifier: org, kafka_id: "<cluster>", topic: "orders" },
});
```
{% endcapture %}
{% capture go %}
```go
resp, err := call("GET", "/kafka/<cluster>/topics/orders/schemas/", nil)
if err != nil {
    return err
}
defer resp.Body.Close()
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="topic-schemas-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
Not available in the CLI yet.
{% endcapture %}

{% capture mcp %}
Not available in MCP.
{% endcapture %}

{% include tabs.html id="topic-schemas" ui=ui api=api cli=cli mcp=mcp %}

## Connect to an Apache Kafka cluster's registry directly

Your own producers, consumers and connectors can use the registry too, at its
address on the cluster's **Overview** (the **schema_registry** endpoint).
Inside the fleet it's also at
`http://schema-registry.<cluster>.svc.cluster.local:8081`.

What it asks for depends on the cluster's authentication mechanism:

| Authentication mechanism | Registry asks for |
|---|---|
| SASL/SCRAM or SASL/PLAIN | The cluster's REST login (HTTP basic auth), at its address and inside the fleet |
| SASL/OAUTH | An access token at its address. Inside the fleet it asks for nothing |

The cluster's connection sample commands show the login, ready to copy:

```bash
curl -u '<username>:<password>' https://<cluster>-schema-registry.<base-domain>/subjects
```

A Confluent-compatible client takes the login as:

```properties
basic.auth.credentials.source=USER_INFO
basic.auth.user.info=<username>:<password>
```

Streamtime's own clients (the **Schemas** section, Kafka Tables and SQL
workspaces) are given the login for you.

{: .warning }
Clusters created before the registry asked for a login start asking for it
when the cluster is next updated. Add the login to any client that reads or
registers schemas without it before you update the cluster, or the registry
refuses that client.

{: .note }
On SASL/OAUTH clusters the registry doesn't check tokens inside the fleet
yet, so any workload in the fleet can reach it. Keep the fleet's network
policies in mind until that changes.
