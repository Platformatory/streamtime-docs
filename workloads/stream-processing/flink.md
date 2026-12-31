---
title: Apache Flink
parent: Stream Processing
grand_parent: Workloads
nav_order: 1
---

# Apache Flink

Streamtime runs Flink on a Kubernetes fleet and keeps it monitored and up
to date. **Apache Flink** runs in a **Job Workspace** (session mode): a shared
cluster, sized up to **Max Flink Units**, that you submit jobs to. Each job
claims Flink Units from it. Apache Flink does not offer a single-job cluster.

**Confluent Manager for Flink** keeps its single-job cluster (application
mode): the cluster runs one job, from an application JAR or a registered Flink
project version, and is sized in **Flink Units**.

## Key Features

- **Open-source Apache Flink or Confluent Flink**, chosen as the
  **Provider**.
- **Sized in Flink Units**, with an **Optimization Goal** (Cost, Balanced
  or Performance). Streamtime derives the rest from the Flink Units: each
  TaskManager gets min(Flink Units, 4) slots and the cluster gets enough
  TaskManagers to cover them. A job runs as wide as the Flink Units it was
  given. These numbers are provisional. What a Flink Unit is, and what it
  takes from the fleet: [Capacity units]({{ site.baseurl }}/about/scaling/#flink-units).
- **RocksDB state** in every Job Workspace.
- **Checkpoints and savepoints on by default**, in object storage on the
  fleet, in a folder of the cluster's own. On AWS, Google Cloud and Oracle
  Cloud fleets they go to the cloud's own object storage, reached with an
  identity that belongs to that cluster alone; on kind and BYOK fleets, to
  the fleet's RustFS. A job that stops or restarts resumes from them, and
  deleting the cluster removes them. See
  [Where checkpoints and savepoints are kept](#where-checkpoints-and-savepoints-are-kept).
- **Jobs survive a JobManager restart** on a fleet that keeps Flink state in
  its RustFS (kind and BYOK fleets, and a cloud fleet without a cloud logs
  bucket): an Apache Flink Job Workspace brings its jobs back by itself. A Job
  Workspace that keeps its state in the cloud's object storage does not:
  deploy its jobs again. A workspace created before this was added gets it
  at its next update that redeploys it, such as a change of **Optimization
  Goal** (changing only the description or tags does not). That update restarts
  the JobManager once, and the jobs running then must be deployed again. After
  that, a change of **Optimization Goal** brings running jobs back by itself,
  provided the fleet has room for the new size.
- **State handling** per job: **Start fresh** (stateless), **Keep running
  state** (savepoint) or **Resume from the latest checkpoint** (last-state).
- **Flink Web UI** on every deployment, with metrics, logs and alerts.
- **Flink projects**: CI registers each build from your own artifact store
  as a version, and deployments run it by version. See
  [Flink projects]({{ site.baseurl }}/workloads/stream-processing/flink-projects/).

## Settings

**Provider**: Apache Flink or Confluent Manager for Flink.

**Basic Configuration**: **Identifier**, **Description**, and **Max Flink
Units** (Job Workspace) or **Flink Units** (Confluent single-job cluster) with
the **Optimization Goal**. For Apache Flink, **Jobs run in**: Java (the
default) or Python. Python installs the image that runs PyFlink jobs and needs
no project to exist first. A Python release is refused on a Java workspace, and
the language cannot change once the workspace has jobs. Confluent Manager for
Flink also asks for the **State Backend Tier**.

**Fleet Selection**: the fleet to run on, or let Streamtime choose one.

**Advanced Configuration**: the **Version**, to upgrade or for local
testing. Confluent Manager for Flink also asks for the application JAR (or a
project version), entry class and arguments, and its license. Task slots,
TaskManager count, security, Web UI, savepoint and checkpoint settings are not
asked for; the API still accepts them as overrides.

## Where checkpoints and savepoints are kept

An Apache Flink cluster keeps its checkpoints and savepoints in object storage
on its fleet, in a folder of its own: `<organization>/<cluster>/checkpoints`
and `<organization>/<cluster>/savepoints`. Streamtime sets this up when it
creates the cluster, so there is nothing to configure.

| Fleet | Where state is kept | What can read and write it |
|---|---|---|
| **AWS** (EKS) | The fleet's Flink state bucket in Amazon S3, `st-<id>-<fleet>-flink-state` | An IAM role made for this cluster alone, which its pods use through the cluster's Kubernetes service account (IRSA). It reaches only the cluster's folder. No access keys. |
| **Google Cloud** (GKE) | The fleet's Flink state bucket in Cloud Storage, `st-<id>-<fleet>-flink-state` | The cluster's Kubernetes service account, through Workload Identity. It reads and writes only the cluster's folder, and can list object names in the bucket. No keys. |
| **Oracle Cloud** (OKE) | A bucket of the cluster's own in OCI Object Storage, `st-<id>-<cluster>-state` | An IAM user and group made for this cluster alone, with a policy that names only its bucket, and one Customer Secret Key, kept in a Secret in the cluster's namespace |
| **kind or BYOK**, and any fleet without a cloud logs bucket | The fleet's RustFS, in the `flink` bucket | The fleet's one RustFS credential, shared by every cluster on the fleet, so any cluster on the fleet can read another's state |

`<id>` is a short code Streamtime derives from the organization and the fleet
(and the cluster, on Oracle Cloud), so two organizations sharing a cloud
account never share a bucket.

### Why each cluster has an identity of its own

Flink runs your job code. If its pods used the fleet's own credentials (the
Agent's), job code could reach every bucket and much of the cloud account. So
each cluster gets an identity that can reach only its own state, and the
Agent's identity is never given to Flink pods. The state bucket is also
separate from the fleet's logs bucket, so job code can't read the fleet's logs.

### Why Oracle Cloud gets a bucket per cluster

On AWS and Google Cloud, an identity's access can be limited to a folder
inside a bucket, and the pods sign in with short-lived tokens, not keys. One
bucket per fleet, with a folder per cluster, keeps clusters apart there.

On Oracle Cloud, the S3-compatible API that Flink uses accepts only Customer
Secret Keys, and a key can do whatever its group's policies allow. A policy can
be limited to one bucket, but not reliably to a folder inside a bucket. With
one shared bucket, any cluster's key could read or overwrite another cluster's
checkpoints and savepoints. So each cluster gets its own bucket and a policy
that names only that bucket.

This key is the one static credential in Flink state storage. It reaches only
its cluster's bucket, is kept in Streamtime's secret store and in the cluster's
Secret, and never appears in the cluster's settings, its Helm values or what
the API returns for the cluster. Streamtime deletes it with the cluster.

### Encryption

- **AWS:** the bucket's default encryption. On a fleet created with a
  [customer-managed KMS key]({{ site.baseurl }}/fleet-management/aws/#bring-your-own-key-byok),
  the bucket is encrypted with that key (SSE-KMS with S3 Bucket Keys), and each
  cluster's role may use the key only through S3 and only for this bucket. The
  key policy must let IAM principals in the account use the key, as it must for
  the fleet's logs bucket.
- **Google Cloud and Oracle Cloud:** the cloud's default encryption. On Google
  Cloud the bucket also has uniform bucket-level access and public access
  prevention; on Oracle Cloud each bucket is private.

### How long state is kept

- A checkpoint is taken every 60 seconds, and the last 3 are kept. Your
  Streamtime operator can change how many are kept. Checkpoints are kept when a
  job is cancelled.
- Savepoints are kept until you delete the cluster.
- On AWS the bucket is versioned. Earlier versions of replaced checkpoint files
  are removed after a day, and so are uploads that never finished, so old
  checkpoints don't pile up.

### When cloud storage can't be set up

A cluster that can't get its cloud storage (for example, when the cloud
account lacks a permission) uses the fleet's RustFS instead, if the fleet runs
one. Otherwise the cluster fails, and its status says why. A cluster keeps the
storage it was first deployed with: one that started on RustFS stays there
when it's updated later.

**Keep running state** and **Resume from the latest checkpoint** need state
that survives a restart, so they're offered once the cluster runs with its
storage. A cluster without it keeps state on its pods' temporary disk, and
those options are refused.

### What deleting removes

| Delete | Removed |
|---|---|
| **The cluster** | Its folder, including every checkpoint and savepoint (on AWS, every earlier version too); on Oracle Cloud, its bucket; and its identity (role, Workload Identity grant, or user, group, policy and key) |
| **The fleet** | The fleet's Flink state bucket, and the identity of any cluster still on the fleet. Flink clusters don't block deleting their fleet |

{: .warning }
**Deleting a cluster deletes its savepoints.** Copy any savepoint you want to
keep before you delete the cluster.

On an AWS fleet with a customer-managed KMS key, Streamtime deletes the Flink
state bucket only when its own records show it created that bucket. Otherwise
the bucket is kept and the fleet deletion stops with an error.

### What the fleet's cloud account needs

Streamtime makes each cluster's storage and identity with the fleet's cloud
account:

- **AWS:** creating, updating and deleting the cluster roles under
  `/streamtime/flink-state/` and their inline policy, and setting the Flink
  state bucket's lifecycle rule. The
  [exact IAM policy]({{ site.baseurl }}/fleet-management/aws/#exact-iam-policy)
  includes these (`FlinkStateRoles` and `FlinkStateBucket`).
- **Google Cloud:** changing the Flink state bucket's settings and its IAM
  policy, and deleting objects in it. The Storage Admin role covers this.
- **Oracle Cloud:** creating an IAM user and group with a Customer Secret Key
  for each cluster, in the tenancy or, when the cloud account sets a
  **Domain OCID**, in that identity domain; and creating policies and buckets in
  the fleet's compartment. See
  [Fleets on Oracle Cloud]({{ site.baseurl }}/fleet-management/oracle/#prerequisites).

{: .note }
A Python Job Workspace with restricted outbound traffic reaches its state over
HTTPS only to the address ranges your Streamtime operator lists for the cloud,
in the `flink_state_egress_cidrs_aws`, `flink_state_egress_cidrs_gcp` or
`flink_state_egress_cidrs_oci` setting (comma-separated CIDR ranges). Without
it, the workspace fails to deploy with an error that names the setting.

### Check where a cluster keeps its state

{% capture ui %}
1. In the sidebar, select **Flink** and open the cluster.
2. On the **Overview** tab, in the **Capacity** card, read **State storage**:
   **Kept across restarts** when the cluster keeps its state in object
   storage, or **Temporary disk** when it doesn't.
{% endcapture %}

{% capture curl %}
```bash
curl -H "Authorization: Bearer $STREAMTIME_TOKEN" \
  "https://api.example.com/organizations/<org>/flink/<cluster>/"
```

The response includes:

```json
"effective_checkpoints_location": "s3://st-<id>-<fleet>-flink-state/<org>/<cluster>/checkpoints",
"effective_savepoints_location": "s3://st-<id>-<fleet>-flink-state/<org>/<cluster>/savepoints"
```

The locations start with `s3://` on AWS, Oracle Cloud and RustFS, and with
`gs://` on Google Cloud.
{% endcapture %}
{% capture python %}
```python
import httpx

cluster = httpx.get(
    "https://api.example.com/organizations/<org>/flink/<cluster>/",
    headers={"Authorization": f"Bearer {token}"},
).json()
print(cluster["effective_checkpoints_location"])
print(cluster["effective_savepoints_location"])
```
{% endcapture %}
{% capture typescript %}
```typescript
const response = await fetch(
  "https://api.example.com/organizations/<org>/flink/<cluster>/",
  { headers: { Authorization: `Bearer ${token}` } },
);
const cluster = await response.json();
console.log(cluster.effective_checkpoints_location, cluster.effective_savepoints_location);
```
{% endcapture %}
{% capture go %}
```go
req, _ := http.NewRequest("GET", "https://api.example.com/organizations/<org>/flink/<cluster>/", nil)
req.Header.Set("Authorization", "Bearer "+token)
resp, err := http.DefaultClient.Do(req)
// decode the JSON body: effective_checkpoints_location, effective_savepoints_location
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="flink-state-location-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
```bash
streamtime flink get <cluster>    # prints effective_checkpoints_location and effective_savepoints_location
```
{% endcapture %}

{% capture mcp %}
Not available in MCP yet.
{% endcapture %}

{% capture terraform %}
Not exposed by the provider: `streamtime_flink` manages the cluster, and its
state locations are reported by the API only.
{% endcapture %}

{% include tabs.html id="flink-state-location" ui=ui api=api cli=cli mcp=mcp terraform=terraform %}

---

{% capture create_section %}
## Create a Flink deployment

{% capture ui %}
1. In the sidebar, select **Flink**, then **Create Flink**.
2. **Provider**: choose Apache Flink or Confluent Manager for Flink.
3. **Basic Configuration**: enter the **Identifier**, choose **Jobs run in**
   (Apache Flink), and set **Max Flink Units** and the **Optimization Goal**.
4. **Fleet Selection**: choose the fleet.
5. **Advanced Configuration**: change the **Version** only if you need to.
6. Create it. It shows **Pending**, then **Provisioning**, then
   **Healthy**.

{% include screenshot.html dir="flink" file="create.png" alt="Flink Basic Configuration step with provider, mode and Flink Units" %}
{% endcapture %}

{% capture curl %}
```bash
# 1. Save a session cluster. The response includes "generation".
curl -X POST "$API/flink/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "identifier": "analytics",
    "mode": "session",
    "provider": "open-source",
    "max_flink_units": 8,
    "advanced_configuration": {"optimization_goal": "Balanced", "state_tier": "Light"}
  }'

# 2. Provision it
curl -X POST "$API/flink/analytics/reconcile/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"generation": 1}'
```

`identifier` and `mode` are required. Apache Flink takes `"mode": "session"` and
`max_flink_units`; `"mode": "application"` is refused for it. For Confluent
Manager for Flink (`"provider": "cmf"`), send `"mode": "application"`,
`flink_units` and either `advanced_configuration.application_jar` or
`project_version` (`{"project": "<project>", "version": "<version>"}`).
Sizing, state backend and checkpoint locations are Streamtime's defaults; the
rest of `advanced_configuration` is optional.
Add `"fleet": "<fleet>"` to choose the fleet.
{% endcapture %}
{% capture python %}
```python
import uuid

from streamtime_sdk.api.flink_clusters import organizations_flink_reconcile_create
from streamtime_sdk.models import ReconcileRequest

resp = client.get_httpx_client().post(
    f"/organizations/{ORG}/flink/",
    json={
        "identifier": "analytics",
        "mode": "session",
        "provider": "open-source",
        "max_flink_units": 8,
        "advanced_configuration": {"optimization_goal": "Balanced", "state_tier": "Light"},
    },
)
resp.raise_for_status()

organizations_flink_reconcile_create.sync(
    ORG,
    "analytics",
    client=client,
    body=ReconcileRequest(generation=resp.json()["generation"]),
    idempotency_key=str(uuid.uuid4()),
)
```
{% endcapture %}
{% capture typescript %}
```typescript
import { organizationsFlinkReconcileCreate } from "./client";

const { data: saved } = await client.post({
  url: "/organizations/{org_identifier}/flink/",
  path: { org_identifier: org },
  body: {
    identifier: "analytics",
    mode: "session",
    provider: "open-source",
    max_flink_units: 8,
    advanced_configuration: { optimization_goal: "Balanced", state_tier: "Light" },
  },
});

await organizationsFlinkReconcileCreate({
  path: { org_identifier: org, identifier: "analytics" },
  headers: { "Idempotency-Key": crypto.randomUUID() },
  body: { generation: (saved as { generation: number }).generation },
});
```
{% endcapture %}
{% capture go %}
```go
resp, err := call("POST", "/flink/", map[string]any{
    "identifier":      "analytics",
    "mode":            "session",
    "provider":        "open-source",
    "max_flink_units": 8,
    "advanced_configuration": map[string]any{
        "optimization_goal": "Balanced", "state_tier": "Light",
    },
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
resp, err = call("POST", "/flink/analytics/reconcile/",
    map[string]any{"generation": saved.Generation}, newKey())
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="flink-create-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
```bash
streamtime flink create \
  --identifier analytics \
  --mode session \
  --runtime python \
  --fleet <fleet>
```

`--runtime` is `java` (the default) or `python`, and applies to session mode
only. The API field is `advanced_configuration.runtime`.

The command also starts provisioning once the settings are complete;
otherwise run `streamtime flink reconcile analytics` when they are.
{% endcapture %}

{% capture mcp %}
Ask your assistant, for example: *"Create a Flink Job Workspace called
analytics with 8 Flink Units."* The `create_flink_cluster` prompt walks you
through it one question at a time:

1. `list_flink_providers` and `list_flink_cloud_providers` show the choices.
2. `get_flink_fleet_selection` lists the fleets it can run on, and
   `validate_flink_fleet_selection` checks the one you pick.
3. `get_flink_advanced_configuration` shows the settings, and
   `validate_flink_advanced_configuration` checks your values.
4. `create_flink_cluster` saves the deployment and starts provisioning. It
   returns at once without waiting; ask for its status with
   `get_flink_status`.

Creating needs a role that can create Flink deployments. The MCP Agent role
and automated alert investigations can read but not create.
{% endcapture %}

{% capture terraform %}
```hcl
resource "streamtime_flink" "analytics" {
  identifier      = "analytics"
  mode            = "session"
  fleet           = "<fleet>"
  max_flink_units = 8

  advanced_configuration = jsonencode({})
}
```

`terraform apply` saves the deployment, starts provisioning it and waits until
it is ready, the same two steps as the API. Leave out `fleet` to let Streamtime
choose one. Apache Flink takes `mode = "session"` and `max_flink_units`. For
Confluent Manager for Flink, set `flink_provider = "cmf"`, `mode = "application"`
and `flink_units`, and either the JAR in `advanced_configuration` or a project
version:

```hcl
resource "streamtime_flink" "shared" {
  identifier       = "shared"
  flink_provider   = "open-source"
  mode             = "session"
  fleet            = "<fleet>"
  max_flink_units  = 8
}

# A project runs in a Job Workspace and reserves Flink Units on it.
# The build tool follows the runtime (Java: Maven, Scala: sbt, Python: pip).
resource "streamtime_flink_project" "etl" {
  identifier        = "etl"
  name              = "ETL jobs"
  runtime           = "java"
  cluster           = streamtime_flink.shared.identifier
  flink_unit_budget = 2
}

resource "streamtime_flink" "etl" {
  identifier      = "etl"
  flink_provider  = "cmf"
  mode            = "application"
  fleet           = "<fleet>"
  flink_units = 2

  project_version = {
    project = streamtime_flink_project.etl.identifier
    version = "<version>"
  }
}
```

Terraform does not manage the project's CI upload key: create it when you set up
CI, on the project page or with `streamtime flink-project rotate-key`. To manage an existing deployment or
project, import it by identifier: `terraform import streamtime_flink.analytics analytics`.
See [streamtime_flink]({{ site.baseurl }}/terraform/flink/) and
[streamtime_flink_project]({{ site.baseurl }}/terraform/flink-project/).
{% endcapture %}

{% include tabs.html id="flink-create" ui=ui api=api cli=cli mcp=mcp terraform=terraform %}
{% endcapture %}

{% capture extra_section %}
## See how many Flink Units a Job Workspace has free

Every project books a **Flink Unit budget** from its Job Workspace, and the
workspace's **Max Flink Units** is the pool those budgets come from. A new or
resized project is refused when its budget is more than the free Flink Units.
A budget is reserved for its project even while the project's jobs do not use
it: a job with no project, or from a project without a budget, can only take
Flink Units that no project has booked. Those jobs count against the pool too:
a project cannot book Flink Units that such jobs already use, and the pool
cannot shrink below the bookings plus those jobs.
The workspace reports its capacity: the pool, how many Flink Units projects
have booked (including a project that is moving away), how many are free to
book (the largest budget a project can still ask for), how many a job outside
any booking can take (**available**), and for each project its booking, how
much of it the project's jobs use, and how many more Flink Units another of its
jobs can take. Only a Job Workspace has capacity. A project also reports how
much of its own budget its jobs use.

{% capture ui %}
1. In the sidebar, select **Flink** and open the Job Workspace.
2. In the **Capacity** card, read **Pool**, **Booked** and **Free**, each in
   Flink Units. **Used by jobs** is how many Flink Units the running jobs
   use of what projects booked.
3. The table under the chips lists each project with its **Booked** Flink
   Units and what its jobs use (**Used by jobs**). Select a project to open
   it.

Everyone who can open the workspace sees its capacity. When you create or
edit a project, the **Job Workspace** list shows each workspace's free room,
for example `analytics: 6 of 10 Flink Units free`.

When you create a job, the form shows how many Flink Units you can give it, for
example `2 of 4 Flink Units available`, with one line saying why: `2 are booked
by projects` for a JAR, or `1 is left in project etl's booking` for a version
of a project with a booking. The size cannot go above that number, and
**Resize** on a job offers the same room plus the job's own Flink Units.
Lowering a job's size is always possible. When none are available, ask a
project owner to lower a budget, or choose another workspace.

{% include screenshot.html dir="flink" file="workspace-capacity.png" alt="Capacity card of a Job Workspace with Pool, Booked and Free Flink Units and a table of project bookings" %}
{% endcapture %}

{% capture curl %}
```bash
curl -H "Authorization: Bearer $STREAMTIME_TOKEN" \
  "https://api.example.com/organizations/<org>/flink/<workspace>/"
```

The response includes:

```json
"capacity": {
  "pool": 10, "booked": 4, "free": 6, "units_outside_bookings": 0, "available": 6, "units_in_use": 3,
  "projects": [{"identifier": "etl", "flink_unit_budget": 4, "units_used": 3, "available": 1}]
}
```
{% endcapture %}
{% capture python %}
```python
import httpx

workspace = httpx.get(
    "https://api.example.com/organizations/<org>/flink/<workspace>/",
    headers={"Authorization": f"Bearer {token}"},
).json()
print(workspace["capacity"]["free"])
```
{% endcapture %}
{% capture typescript %}
```typescript
const response = await fetch(
  "https://api.example.com/organizations/<org>/flink/<workspace>/",
  { headers: { Authorization: `Bearer ${token}` } },
);
console.log((await response.json()).capacity.free);
```
{% endcapture %}
{% capture go %}
```go
req, _ := http.NewRequest("GET", "https://api.example.com/organizations/<org>/flink/<workspace>/", nil)
req.Header.Set("Authorization", "Bearer "+token)
resp, err := http.DefaultClient.Do(req)
// decode the JSON body: capacity.pool, capacity.booked, capacity.free, capacity.available
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="flink-capacity-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
```bash
streamtime flink get <workspace>          # prints capacity
streamtime flink-project get <project>    # prints flink_units_used and flink_units_by_cluster
```
{% endcapture %}

{% capture mcp %}
Not available in MCP yet.
{% endcapture %}

{% capture terraform %}
Not exposed by the provider: `streamtime_flink` and `streamtime_flink_project`
manage the pool and the budget, and `capacity`, `flink_units_used` and `flink_units_by_cluster` (the Flink Units
the project's jobs use on each workspace) are
reported by the API only.
{% endcapture %}

{% include tabs.html id="flink-capacity" ui=ui api=api cli=cli mcp=mcp terraform=terraform %}

## Submit and manage jobs (session mode)

A session cluster runs the jobs you submit to it. Each job claims Flink
Units from the cluster's **Max Flink Units**. Submitting a job starts it
straight away.

A session job downloads its JAR when it starts, so the JAR location must be an
`https://` or `s3://` address. A path inside the image (`local://`) can't be
used and is refused with a 400. To run a JAR you ship yourself, deploy it as a
project version. If a job can't start, for example because the JAR can't be
fetched, it moves to **Error** within a few minutes and shows the reason from
Flink, instead of staying in **Provisioning**. A deployment that Flink refuses
ends in **Error** at once, and one that can't be installed or doesn't come up
ends in **Error** after a limited number of attempts.

While a job is being deployed, a change that would deploy it again is refused
with a 409 and nothing is saved. Wait for it to finish, or delete the job.
After a failed deployment, correct the setting and save it to deploy again.

A job runs as wide as the Flink Units you give it, so it has no parallelism
setting of its own, and it keeps its saved state where its Job Workspace does.
A request that sets `parallelism`, `savepoint_strategy`, `flink_conf` or chart
`values` on a job is refused.

{% capture ui %}
1. Open the session deployment from **Flink** and select **Submit Job**
   (**Submit First Job** when it has none yet).
2. Enter the **Job Identifier** and its **Flink Units**, then the JAR or
   project version and the state handling, and select **Submit Flink
   Job**.
3. Open a job to see its status, change it or delete it.
{% endcapture %}

{% capture curl %}
```bash
# Submit a job
curl -X POST "$API/flink/analytics/jobs/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "identifier": "clickstream",
    "flink_units": 2,
    "advanced_configuration": {
      "application_jar": "<jar-url>",
      "upgrade_mode": "savepoint"
    }
  }'

# List jobs, check one, delete one
curl -s "$API/flink/analytics/jobs/" -H "Authorization: Bearer $STREAMTIME_TOKEN"
curl -s "$API/flink/analytics/jobs/clickstream/" -H "Authorization: Bearer $STREAMTIME_TOKEN"
curl -X DELETE "$API/flink/analytics/jobs/clickstream/" -H "Authorization: Bearer $STREAMTIME_TOKEN"
```

Change a running job with `PATCH $API/flink/analytics/jobs/clickstream/`
(for example a new `flink_units` or `advanced_configuration`).
{% endcapture %}
{% capture python %}
```python
from streamtime_sdk.api.flink_clusters import (
    organizations_flink_jobs_create,
    organizations_flink_jobs_destroy,
    organizations_flink_jobs_list,
)
from streamtime_sdk.models import FlinkJobCreateSchema

job = organizations_flink_jobs_create.sync(
    ORG,
    "analytics",
    client=client,
    body=FlinkJobCreateSchema.from_dict({
        "identifier": "clickstream",
        "flink_units": 2,
        "advanced_configuration": {
            "application_jar": "<jar-url>",
            "upgrade_mode": "savepoint",
        },
    }),
)

jobs = organizations_flink_jobs_list.sync_detailed(ORG, "analytics", client=client)
print(jobs.content.decode())

organizations_flink_jobs_destroy.sync_detailed(ORG, "analytics", "clickstream", client=client)
```
{% endcapture %}
{% capture typescript %}
```typescript
import {
  organizationsFlinkJobsCreate,
  organizationsFlinkJobsDestroy,
  organizationsFlinkJobsList,
} from "./client";

await organizationsFlinkJobsCreate({
  path: { org_identifier: org, flink_identifier: "analytics" },
  body: {
    identifier: "clickstream",
    flink_units: 2,
    advanced_configuration: {
      application_jar: "<jar-url>",
      upgrade_mode: "savepoint",
    },
  },
});

const { data: jobs } = await organizationsFlinkJobsList({
  path: { org_identifier: org, flink_identifier: "analytics" },
});
console.log(jobs);

await organizationsFlinkJobsDestroy({
  path: { org_identifier: org, flink_identifier: "analytics", identifier: "clickstream" },
});
```
{% endcapture %}
{% capture go %}
```go
resp, err := call("POST", "/flink/analytics/jobs/", map[string]any{
    "identifier":  "clickstream",
    "flink_units": 2,
    "advanced_configuration": map[string]any{
        "application_jar": "<jar-url>",
        "upgrade_mode":    "savepoint",
    },
})

resp, err = call("GET", "/flink/analytics/jobs/", nil)
resp, err = call("DELETE", "/flink/analytics/jobs/clickstream/", nil)
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="flink-jobs-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
```bash
streamtime flink job create analytics \
  --identifier clickstream \
  --application-jar <jar-url> \
  --upgrade-mode savepoint \
  --flink-units 2

streamtime flink job list analytics
streamtime flink job get analytics clickstream
streamtime flink job update analytics clickstream --flink-units 4 --wait
streamtime flink job delete analytics clickstream --yes
```

Use `--project-version PROJECT@VERSION` instead of `--application-jar` to
run a registered project version. Without `--flink-units`, a job gets
1 Flink Unit; a job's Flink Units come out of the cluster's Flink Unit budget.

`flink job update` changes a job and redeploys it: `--flink-units` resizes
it, `--project-version` runs another project version, and
`--advanced-config` replaces its whole advanced configuration (give every
setting, not only the ones you change). A job with the stateless upgrade
mode restarts without a savepoint, so its in-progress state is lost.
{% endcapture %}

{% capture mcp %}
Ask your assistant, for example: *"Submit the etl-main release 1.4.0 to the
analytics workspace."*

- `list_flink_jobs` lists the jobs of a Job Workspace with their status and
  version. A Project Owner sees only the jobs of projects they own.
- `create_flink_job` submits a job to a healthy Job Workspace and starts it.
  It returns at once; follow it with `get_flink_status`. A Project Owner
  submits a version of a project they own.
- Deleting or updating a job isn't available in MCP. Use the UI, API or CLI.
{% endcapture %}

{% include tabs.html id="flink-jobs" ui=ui api=api cli=cli mcp=mcp %}
{% endcapture %}

{% capture update_note %}
Change the Flink Units, or upgrade to a new **Version**
(`advanced_configuration.chart_config.main.version`). With the
`savepoint` upgrade mode, Streamtime takes a savepoint first and resumes
the job from it.
{% endcapture %}
{% capture update_body %}{"max_flink_units": 12}{% endcapture %}

{% capture tf_update %}
Change the attributes in the `streamtime_flink` block, for example
`max_flink_units`, `project_version` or the settings in
`advanced_configuration`, and run `terraform apply`. The plan shows an
in-place update; Terraform saves the change, applies it and waits until the
deployment runs it. Changing `identifier`, `mode`, `flink_provider` or `fleet`
replaces the deployment.
{% endcapture %}
{% capture tf_delete %}
Remove the `streamtime_flink` block and run `terraform apply`, or run
`terraform destroy -target=streamtime_flink.analytics`. Terraform waits until
Streamtime has removed the deployment.
{% endcapture %}

{% capture flink_mcp_status %}
Ask your assistant, for example: *"What is the state of the analytics Flink
deployment?"*

`list_flink_clusters` and `get_flink_cluster` show the deployment and its
jobs. `get_flink_status` shows its pods, releases and events: the last
collected status, or a live one when you ask for a refresh. A Project Owner
sees only the jobs of the projects they own.
{% endcapture %}
{% capture flink_mcp_monitor %}
Ask your assistant, for example: *"Any alerts on the analytics Flink
deployment today?"* or *"Show its error logs from the last hour."*

It uses `get_flink_alerts`, `get_flink_logs`, `list_flink_metrics` and
`get_flink_metric`. Every query is confined to the deployment's own
namespace, so it cannot read another deployment's data. These cover the
whole deployment, which names every owner's jobs, so a Project Owner gets
them through `get_flink_status` for their own jobs instead.
{% endcapture %}

{% include workload-tasks.md name="Flink" id="flink" res="analytics" path="flink" mcp_status=flink_mcp_status mcp_monitor=flink_mcp_monitor py_mod="flink_clusters" py_fn="organizations_flink" ts_fn="organizationsFlink" menu="Flink" cli="flink" cli_reconcile="yes" has_status="yes" update_body=update_body update_note=update_note create_section=create_section extra_section=extra_section shots="flink" tf_update=tf_update tf_delete=tf_delete %}
