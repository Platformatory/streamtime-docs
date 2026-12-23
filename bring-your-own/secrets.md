---
title: Secrets
parent: Bring your own
nav_order: 6
permalink: /bring-your-own/secrets/
---

# Secrets

Credentials Streamtime holds for you (cloud account keys, kubeconfigs,
SSH keys, DNS and monitoring credentials, Kafka passwords) live in a
secret store, never in plain configuration.

| Store | What it is |
|---|---|
| **Built-in vault (default)** | An encrypted store inside Streamtime. Nothing to set up |
| **HashiCorp Vault (AppRole sign-in)** | Your own Vault server keeps the secrets and Streamtime's encryption keys, with automatic key rotation |

The store is chosen in first-time setup, at the **Secrets Vault** step.
**Settings → Secrets Management** then lists the secrets Streamtime holds,
and lets you add your own and choose which store each one goes to.

## Before you start: HashiCorp Vault

From your Vault administrator:

- The **Vault URL**. The Streamtime server must be able to reach it.
- The **Namespace**, if you use Vault Enterprise namespaces.
- An AppRole **Role ID** and **Secret ID** for Streamtime. Treat both as
  credentials.
- Where AppRole sign-in is mounted (**Auth Mount Path**) and where the
  secrets go (**Secrets Mount Path**, a KV version 2 engine), if not at
  Vault's usual paths.

## Use HashiCorp Vault

{% capture ui %}
1. In first-time setup, at the **Secrets Vault** step, choose **HashiCorp
   Vault (AppRole sign-in)**.
2. Enter **Vault URL**, **Namespace (optional)**, **Role ID** and **Secret
   ID**. Change **Auth Mount Path** and **Secrets Mount Path** only if your
   administrator mounted them elsewhere.
3. Select **Test Connection**, then continue.
{% endcapture %}
{% capture api %}
The store is set during first-time setup only; there is no published API
for it yet.
{% endcapture %}
{% capture cli %}
Not available in the CLI.
{% endcapture %}
{% capture mcp %}
Not available in MCP.
{% endcapture %}
{% include tabs.html id="secrets-vault" ui=ui api=api cli=cli mcp=mcp %}

{% include api-setup.md id="secrets" %}

## Add a secret

Store a value under a path, for example for a workload setting that
refers to a secret.

{% capture ui %}
1. Go to **Settings → Secrets Management** and select **Create Secret**.
2. Choose the **Provider** (where to store it; it can't be changed later),
   enter a unique **Path** such as `apps/db-password`, and the
   **Content** as plain text or JSON.
3. Save. The value is never shown again.
{% endcapture %}

{% capture curl %}
```bash
curl -X POST "$API/secrets/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" -H "Content-Type: application/json" \
  -d '{"path": "apps/db-password", "content": "<value>", "provider": "builtin"}'
```

`provider` is `builtin` or `vault`. List secrets with `GET $API/secrets/`
(values are not returned), and the stores available with
`GET $API/secrets/providers/`.
{% endcapture %}
{% capture python %}
```python
from streamtime_sdk.api.secrets import organizations_secrets_create
from streamtime_sdk.models import Secret

organizations_secrets_create.sync(
    ORG,
    client=client,
    body=Secret.from_dict({"path": "apps/db-password", "content": "<value>"}),
)
```
{% endcapture %}
{% capture typescript %}
```typescript
import { organizationsSecretsCreate } from "./client";

await organizationsSecretsCreate({
  path: { org_identifier: org },
  body: { path: "apps/db-password", content: "<value>" },
});
```
{% endcapture %}
{% capture go %}
```go
resp, err := call("POST", "/secrets/", map[string]any{
    "path":    "apps/db-password",
    "content": "<value>",
})
if err != nil {
    return err
}
defer resp.Body.Close()
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="secrets-add-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
```bash
streamtime secret create --path apps/db-password --from-file ./db-password.txt
streamtime secret list
```
{% endcapture %}

{% capture mcp %}
Not available in MCP.
{% endcapture %}

{% capture terraform %}
```hcl
variable "db_password" {
  type      = string
  sensitive = true
}

resource "streamtime_secret" "db_password" {
  path    = "apps/db-password"
  content = var.db_password
}
```

```bash
terraform import streamtime_secret.db_password <secret-id>
```

See [streamtime_secret]({{ site.baseurl }}/terraform/secret/).
{% endcapture %}

{% include tabs.html id="secrets-add" ui=ui api=api cli=cli mcp=mcp terraform=terraform %}

## Read a secret

Some resources store a credential for you and show only its path. A
ClickHouse cluster, for example, returns `credentials_secret_uri`. Use that
path to read the credential.

Sign-in provider client secrets and base domain private keys can't be read
back this way.

{% capture ui %}
Not available in the UI: a stored value is never shown there. Use the CLI or
the API.
{% endcapture %}

{% capture curl %}
```bash
curl -G "$API/secrets/by-path/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" \
  --data-urlencode "uri=builtin://apps/db-password"
```

The value is in `content`. The `uri` is the store (`builtin` or `vault`),
then `://`, then the path. If you don't know the store, use the one marked
`active` in `GET $API/secrets/providers/`: the other store is then checked
too.
{% endcapture %}
{% capture python %}
```python
resp = client.get_httpx_client().get(
    f"/organizations/{ORG}/secrets/by-path/",
    params={"uri": "builtin://apps/db-password"},
)
resp.raise_for_status()
value = resp.json()["content"]
```
{% endcapture %}
{% capture typescript %}
```typescript
const { data: secret } = await client.get({
  url: "/organizations/{org_identifier}/secrets/by-path/",
  path: { org_identifier: org },
  query: { uri: "builtin://apps/db-password" },
});
```
{% endcapture %}
{% capture go %}
```go
// Also import "net/url".
uri := url.QueryEscape("builtin://apps/db-password")
resp, err := call("GET", "/secrets/by-path/?uri="+uri, nil)
if err != nil {
    return err
}
defer resp.Body.Close()
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="secrets-read-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
```bash
streamtime secret get --path apps/db-password
```

You don't need to know which store holds the secret. To choose one, put it
in front of the path: `--path vault://apps/db-password`.

When the value is JSON, `--field` prints a single key and nothing else, so
you can use it in a script:

```bash
CLICKHOUSE_PASSWORD=$(streamtime secret get \
  --path /organizations/<org>/clickhouses/<cluster>/credentials --field password)
export CLICKHOUSE_PASSWORD
```

Keep `export` on its own line: on the same line, it hides a failed read from
your script.
{% endcapture %}

{% capture mcp %}
Not available in MCP.
{% endcapture %}

{% include tabs.html id="secrets-read" ui=ui api=api cli=cli mcp=mcp %}
