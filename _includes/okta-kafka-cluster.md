{%- comment -%}
  Creating a Kafka cluster with Okta as its OAuth provider, in every interface.
  The Confluent and Apache Kafka guides share it: only the names of the two
  endpoint fields, the optional groups scope and the cluster type differ.

    {% include okta-kafka-cluster.md workload="cfk" name="Confluent Platform" id="okta-cfk"
       cluster="clickstream-pipe" authorize_label="Authorize Endpoint" authorize_key="authorizeEndpoint"
       token_label="Token Endpoint" token_key="tokenEndpoint" groups_scope="email" page="confluent" %}

  Params:
    workload          Kafka provider key sent as `workload`
    name              product name as shown on the Cluster Type step
    id                unique, kebab-case prefix for the tab ids
    cluster           example cluster identifier
    authorize_label, token_label   on-screen names of the endpoint fields
    authorize_key, token_key       their API names
    groups_scope      optional value for Groups Scope (`groupsScope`)
    admin_group       optional placeholder for the group with full access (`additional_system_admin`)
    screenshot        image of the filled-in form, under assets/images/okta/
    page              the workload page under /workloads/streaming/
{%- endcomment -%}
{%- assign w = include.workload -%}
{%- assign c = include.cluster -%}
{%- assign p = include.id -%}
{%- assign kw = include.authorize_key | size -%}{%- comment -%} column width for the Terraform block {%- endcomment -%}
{%- capture page_url -%}{{ site.baseurl }}/workloads/streaming/{{ include.page }}/{%- endcapture -%}

{: .warning }
Check these settings before you deploy. Streamtime can't yet change them on
a running cluster: to correct one, you have to delete the cluster and create
it again.

{% capture ui %}
1. In the sidebar, select **Clusters**, then **Create cluster**. Choose
   **{{ include.name }}** and fill in the first steps as in
   [Create a cluster]({{ page_url }}#create-a-cluster).
2. In **Advanced Configuration**, keep **Authentication Mechanism** at
   **SASL/OAUTH**.
3. Under **OAuth Provider**, enter:

   | Field | Value |
   |---|---|
   | **Client ID**, **Client Secret** | From the Okta application |
   | **Issuer** | `https://<okta-domain>/oauth2/default` |
   | **JWKS Endpoint** | `https://<okta-domain>/oauth2/default/v1/keys` |
   | **{{ include.authorize_label }}** | `https://<okta-domain>/oauth2/default/v1/authorize` |
   | **{{ include.token_label }}** | `https://<okta-domain>/oauth2/default/v1/token` |
   | **Audience** | The authorization server's audience, for example `api://default` |
   | **Scope** | `kafka` |
   | **Sub Claim**, **Email Claim**, **Groups Claim** | Keep `sub`, `email` and `groups` |
{%- if include.groups_scope %}
   | **Groups Scope** | `{{ include.groups_scope }}` |
{%- endif %}
   | **Refresh Token** | Keep it on |

   {% include screenshot.html dir="okta" file=include.screenshot alt="OAuth Provider section of Advanced Configuration with the client ID, hidden client secret, Okta addresses, audience and scope filled in" %}
{%- if include.admin_group %}

   In **Additional System Admin**, enter your admin group. The form fills in
   `Administrators`.
{%- endif %}

4. Review the summary and select **Deploy**.
{% endcapture %}

{% capture curl %}
```bash
# 1. Save the cluster. The response includes its "generation" (1 for a new cluster).
curl -X POST "$API/kafka/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" -H "Content-Type: application/json" \
  -d '{
    "identifier": "{{ c }}",
    "workload": "{{ w }}",
    "kafka_units": 3,
    "tenancy_mode": "Shared",
    "fleet": "<fleet>",
    "advanced_config": {
      "authentication_mechanism": "SASL/OAUTH",
{%- if include.admin_group %}
      "additional_system_admin": "{{ include.admin_group }}",
{%- endif %}
      "oauth": {
        "clientId": "<client-id>",
        "clientSecret": "<client-secret>",
        "issuer": "https://<okta-domain>/oauth2/default",
        "jwksEndpoint": "https://<okta-domain>/oauth2/default/v1/keys",
        "{{ include.authorize_key }}": "https://<okta-domain>/oauth2/default/v1/authorize",
        "{{ include.token_key }}": "https://<okta-domain>/oauth2/default/v1/token",
        "audience": "api://default",
{%- if include.groups_scope %}
        "groupsScope": "{{ include.groups_scope }}",
{%- endif %}
        "scope": "kafka"
      }
    }
  }'

# 2. Start provisioning that generation.
curl -X POST "$API/kafka/{{ c }}/reconcile/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"generation": 1}'

# 3. Poll until "status" is Healthy (or Error).
curl -s "$API/kafka/{{ c }}/" -H "Authorization: Bearer $STREAMTIME_TOKEN" | jq .status
```
{% endcapture %}
{% capture python %}
```python
import uuid

from streamtime_sdk.api.kafka_clusters import (
    organizations_kafka_reconcile_create,
    organizations_kafka_retrieve,
)
from streamtime_sdk.models import ReconcileRequest

okta = "https://<okta-domain>/oauth2/default"

resp = client.get_httpx_client().post(
    f"/organizations/{ORG}/kafka/",
    json={
        "identifier": "{{ c }}",
        "workload": "{{ w }}",
        "kafka_units": 3,
        "tenancy_mode": "Shared",
        "fleet": "<fleet>",
        "advanced_config": {
            "authentication_mechanism": "SASL/OAUTH",
{%- if include.admin_group %}
            "additional_system_admin": "{{ include.admin_group }}",
{%- endif %}
            "oauth": {
                "clientId": "<client-id>",
                "clientSecret": "<client-secret>",
                "issuer": okta,
                "jwksEndpoint": f"{okta}/v1/keys",
                "{{ include.authorize_key }}": f"{okta}/v1/authorize",
                "{{ include.token_key }}": f"{okta}/v1/token",
                "audience": "api://default",
{%- if include.groups_scope %}
                "groupsScope": "{{ include.groups_scope }}",
{%- endif %}
                "scope": "kafka",
            },
        },
    },
)
resp.raise_for_status()

organizations_kafka_reconcile_create.sync(
    ORG,
    "{{ c }}",
    client=client,
    body=ReconcileRequest(generation=resp.json()["generation"]),
    idempotency_key=str(uuid.uuid4()),
)

cluster = organizations_kafka_retrieve.sync(ORG, "{{ c }}", client=client)
print(cluster.status)  # Pending → Provisioning → Healthy
```
{% endcapture %}
{% capture typescript %}
```typescript
import {
  organizationsKafkaReconcileCreate,
  organizationsKafkaRetrieve,
} from "./client";

const okta = "https://<okta-domain>/oauth2/default";

const { data: created } = await client.post({
  url: "/organizations/{org_identifier}/kafka/",
  path: { org_identifier: org },
  body: {
    identifier: "{{ c }}",
    workload: "{{ w }}",
    kafka_units: 3,
    tenancy_mode: "Shared",
    fleet: "<fleet>",
    advanced_config: {
      authentication_mechanism: "SASL/OAUTH",
{%- if include.admin_group %}
      additional_system_admin: "{{ include.admin_group }}",
{%- endif %}
      oauth: {
        clientId: "<client-id>",
        clientSecret: "<client-secret>",
        issuer: okta,
        jwksEndpoint: `${okta}/v1/keys`,
        {{ include.authorize_key }}: `${okta}/v1/authorize`,
        {{ include.token_key }}: `${okta}/v1/token`,
        audience: "api://default",
{%- if include.groups_scope %}
        groupsScope: "{{ include.groups_scope }}",
{%- endif %}
        scope: "kafka",
      },
    },
  },
});

await organizationsKafkaReconcileCreate({
  path: { org_identifier: org, identifier: "{{ c }}" },
  headers: { "Idempotency-Key": crypto.randomUUID() },
  body: { generation: (created as { generation: number }).generation },
});

const { data } = await organizationsKafkaRetrieve({
  path: { org_identifier: org, identifier: "{{ c }}" },
});
console.log(data?.status);
```
{% endcapture %}
{% capture go %}
```go
okta := "https://<okta-domain>/oauth2/default"

resp, err := call("POST", "/kafka/", map[string]any{
    "identifier":   "{{ c }}",
    "workload":     "{{ w }}",
    "kafka_units":  3,
    "tenancy_mode": "Shared",
    "fleet":        "<fleet>",
    "advanced_config": map[string]any{
        "authentication_mechanism": "SASL/OAUTH",
{%- if include.admin_group %}
        "additional_system_admin": "{{ include.admin_group }}",
{%- endif %}
        "oauth": map[string]any{
            "clientId":     "<client-id>",
            "clientSecret": "<client-secret>",
            "issuer":       okta,
            "jwksEndpoint": okta + "/v1/keys",
            "{{ include.authorize_key }}": okta + "/v1/authorize",
            "{{ include.token_key }}": okta + "/v1/token",
            "audience": "api://default",
{%- if include.groups_scope %}
            "groupsScope": "{{ include.groups_scope }}",
{%- endif %}
            "scope": "kafka",
        },
    },
})
if err != nil {
    return err
}
defer resp.Body.Close()

var created struct {
    Generation int `json:"generation"`
}
if err := json.NewDecoder(resp.Body).Decode(&created); err != nil {
    return err
}

// Start provisioning that generation.
resp, err = call("POST", "/kafka/{{ c }}/reconcile/",
    map[string]any{"generation": created.Generation}, newKey())
// Then poll: call("GET", "/kafka/{{ c }}/", nil) until "status" is "Healthy".
```
{% endcapture %}
{%- capture tid -%}{{ p }}-create-api{%- endcapture -%}
{% capture api %}{% include code-tabs.html id=tid curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
Save the settings in `okta.json`:

```json
{
  "authentication_mechanism": "SASL/OAUTH",
{%- if include.admin_group %}
  "additional_system_admin": "{{ include.admin_group }}",
{%- endif %}
  "oauth": {
    "clientId": "<client-id>",
    "clientSecret": "<client-secret>",
    "issuer": "https://<okta-domain>/oauth2/default",
    "jwksEndpoint": "https://<okta-domain>/oauth2/default/v1/keys",
    "{{ include.authorize_key }}": "https://<okta-domain>/oauth2/default/v1/authorize",
    "{{ include.token_key }}": "https://<okta-domain>/oauth2/default/v1/token",
    "audience": "api://default",
{%- if include.groups_scope %}
    "groupsScope": "{{ include.groups_scope }}",
{%- endif %}
    "scope": "kafka"
  }
}
```

```bash
streamtime kafka create \
  --identifier {{ c }} \
  --workload {{ w }} \
  --fleet <fleet> \
  --kafka-units 3 \
  --tenancy-mode Shared \
  --advanced-config "$(cat okta.json)"
```

{: .note }
The CLI saves the cluster but can't start provisioning yet. Start it from
the API (step 2 in the API tab) or from the cluster's page in the UI. The
file holds the client secret: delete it afterwards.
{% endcapture %}

{% capture mcp %}
Don't give an assistant the client secret. Create a cluster that uses Okta
from the UI, the API, the CLI or Terraform. MCP can check it afterwards:
*"What is the status of the {{ c }} cluster?"*
{% endcapture %}

{% capture terraform %}
```hcl
variable "okta_kafka_client_secret" {
  type      = string
  sensitive = true
}

locals {
  okta = "https://<okta-domain>/oauth2/default"
}

resource "streamtime_kafka" "{{ c | replace: "-", "_" }}" {
  identifier  = "{{ c }}"
  workload    = "{{ w }}"
  fleet       = "<fleet>"
  kafka_units = 3

  advanced_config = jsonencode({
    authentication_mechanism = "SASL/OAUTH"
{%- if include.admin_group %}
    additional_system_admin  = "{{ include.admin_group }}"
{%- endif %}
    oauth = {
      {{ "clientId                " | slice: 0, kw }} = "<client-id>"
      {{ "clientSecret            " | slice: 0, kw }} = var.okta_kafka_client_secret
      {{ "issuer                  " | slice: 0, kw }} = local.okta
      {{ "jwksEndpoint            " | slice: 0, kw }} = "${local.okta}/v1/keys"
      {{ include.authorize_key }} = "${local.okta}/v1/authorize"
      {{ include.token_key | append: "                " | slice: 0, kw }} = "${local.okta}/v1/token"
      {{ "audience                " | slice: 0, kw }} = "api://default"
{%- if include.groups_scope %}
      {{ "groupsScope             " | slice: 0, kw }} = "{{ include.groups_scope }}"
{%- endif %}
      {{ "scope                   " | slice: 0, kw }} = "kafka"
    }
  })
}
```

The client secret is stored in the Terraform state, so protect the state.
See [streamtime_kafka]({{ site.baseurl }}/terraform/kafka/).
{% endcapture %}

{%- capture tid -%}{{ p }}-create{%- endcapture -%}
{% include tabs.html id=tid ui=ui api=api cli=cli mcp=mcp terraform=terraform %}
