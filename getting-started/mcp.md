---
title: MCP
nav_order: 2
parent: Interfaces
grand_parent: Getting Started
permalink: /getting-started/mcp/
---

# MCP

AI assistants such as Claude Code and Cursor can work with Streamtime
through MCP (the Model Context Protocol). The assistant acts as you: it sees
what your role can see in your organization, and nothing else.

## Connect your assistant

The MCP server is part of the API, at
`https://api.example.com/organizations/<org>/mcp/` (HTTP transport). Sign
in with an API key from that organization that has the **MCP Agent** or
**Administrator** role, or with your own sign-in token:

```json
{
  "mcpServers": {
    "streamtime": {
      "url": "https://api.example.com/organizations/<org>/mcp/",
      "headers": { "X-Streamtime-Key": "<mcp-agent-key>" }
    }
  }
}
```

An API key's role decides what the assistant may do; with a sign-in token,
your own role does. An **MCP Agent** key can read but not create or change
resources; an **Administrator** key can do everything an administrator can in
the organization. Use an MCP Agent key unless the assistant must make changes.
Keys with other roles, and keys limited to a single resource, cannot connect. See [API keys and OAuth clients]({{ site.baseurl }}/getting-started/api-keys/).

## Getting started

Ask your assistant, for example:

- *"How do I get started with Streamtime?"* It checks your organization's
  setup: a cloud account (optional), a fleet, the Agent connected, a first
  workload, and alert notifications. It says what is done and what to do
  next.
- *"What can I run on Streamtime?"* It lists the workload types (Kafka,
  Kafka Connect, Kafka Replicator, Flink, ClickHouse and Virtual Kafka) with
  the options your organization can use.
- *"How do I install the Agent on edge-lab?"* It explains the automatic and
  the manual install, says where to get the Agent's settings, and checks
  whether the Agent is connected.

{: .note }
The Agent's settings include its API key, which Streamtime shows only once.
Your assistant never fetches them: it points you to the CLI
(`streamtime fleet connect <fleet> --manual`, which writes them to files only
you can read) or to **Agent Management** in the console. See
[Connect the cluster]({{ site.baseurl }}/fleet-management/byok/#connect-the-cluster).

## Set up a fleet with an assistant

In your MCP client, choose `get_started` for a setup checklist or
`set_up_fleet` for a guided setup. In the console assistant, ask
*“Help me set up a fleet.”*

The assistant walks you through the cloud account or your own cluster,
planned workloads, sizing, and placement. It shows the proposed defaults
and asks for your approval before creating the fleet. To change advanced
settings, name the settings you want to change. Clients that support MCP
form elicitation can show simple choices in a form. You can also answer in
chat, including in the console assistant.

After submitting the fleet setup, the assistant reports the **Operation ID**
and uses it to check progress. Follow any Agent installation steps it shows
for your fleet.

## Ask the docs

Ask *"How do I connect a fleet over Tailscale?"* or any other "how do I…"
question, and your assistant searches this documentation with `search_docs`.
It answers from the sections closest in meaning and links the pages it used.
The docs come with your Streamtime installation, so the answers match the
version you run, in every install (single image, Docker Compose and Helm).

Docs search uses your organization's **embedding model**, the one set in
**Streamtime AI** settings, on the **Model** tab. See
[AI models]({{ site.baseurl }}/bring-your-own/ai-models/). Without one, the
assistant says that docs search is not available and names the setting.

The first question in an organization prepares the docs for search, which
can take up to a minute; the assistant may ask you to try again shortly.
After an upgrade, only the pages that changed are prepared again.

{: .note }
Docs search sends the documentation text and your questions to your
embedding model's provider, the same provider your organization chose for
Streamtime AI. Nothing about your organization's resources is sent.

## The whole API

Beyond the tools for status, metrics, logs, alerts and benchmarks, the
assistant can use any part of the Streamtime API your organization allows,
read from the same OpenAPI document the API publishes. It looks up an
operation, reads its parameters, and calls it as you, so a new API feature
is available to your assistant as soon as your installation has it.

It does this with three tools:

| Tool | What it does |
|---|---|
| `list_api_operations` | Lists the groups of operations, or the operations in a group or matching a search |
| `describe_api_operation` | Shows one operation's parameters, request body and response |
| `call_api` | Runs one operation as you, in your organization |

For operations whose schema requires an `Idempotency-Key` header, pass
`idempotency_key` to `call_api`. Use a unique key for each new attempt and
reuse it if you repeat the same request.

What you get back is what the API returns for your role. Credentials, keys,
certificates and other secrets are masked before the assistant sees them,
and very large results are shortened, with a hint on how to narrow them
(filters or pagination).

### Changes need your consent

An operation that changes something runs only after the assistant shows you
what it will do and you agree. Automated alert investigations never change
anything.

The console assistant loads its onboarding tools when you ask for a setup
checklist or guided fleet setup.

### Which operations are available

Your installation's administrator decides which parts of the API MCP clients
may use, in **Settings → System Config**, key `mcp_api_operation_policy`:

| Field | Meaning |
|---|---|
| `read_tags` | Operation groups the assistant may read |
| `write_tags` | Operation groups the assistant may change (always with your consent). Empty turns changes off |
| `read_operation_ids` | Operations that send a request body but change nothing, such as validating a configuration or previewing sizing |
| `deny_operation_ids` | Operations never available, by ID; `*` matches any text |

Operations that show or issue credentials, such as the Agent's settings,
kubeconfigs and secrets, are denied by default. Your role's permissions
still apply to every call: the setting can only narrow what MCP may do.

## Flink

The assistant can work with Flink deployments, jobs and projects the way it
does with Kafka clusters and fleets. It applies your role's permissions to
every call, so it shows you what the console shows you: a Project Owner sees
only the projects they own and the jobs that run them.

| Task | Tools |
|---|---|
| See deployments and jobs | `list_flink_clusters`, `get_flink_cluster`, `list_flink_jobs`, `get_flink_status` |
| Check health | `get_flink_metric`, `list_flink_metrics`, `get_flink_logs`, `get_flink_alerts`, and the `health_check_flink` prompt |
| Create a deployment | `list_flink_providers`, `list_flink_cloud_providers`, `get_flink_fleet_selection`, `validate_flink_fleet_selection`, `get_flink_advanced_configuration`, `validate_flink_advanced_configuration`, `create_flink_cluster`, and the `create_flink_cluster` prompt |
| Submit a job | `create_flink_job` |
| Read a project | `list_flink_projects`, `get_flink_project`, `list_flink_project_versions`, `list_flink_project_deployments`, `get_flink_project_head`, `get_flink_project_owners`, `get_flink_project_ci_template`, `get_flink_project_dev_env` |
| Change a project | `create_flink_project`, `register_flink_project_release`, `set_flink_project_owners` |
| Deploy, move or delete a project | `set_flink_project_head`, `move_flink_project`, `delete_flink_project`, and the `deploy_flink_project_release` prompt |

`get_resource_context` also answers for a Flink deployment (`flink`) and a
Flink project (`flink_project`).

Metrics, logs and alerts cover a whole deployment, which names every owner's
jobs, so a Project Owner reads their own jobs through `get_flink_status`
instead. Creating and changing things needs a role that can do it in the
console; the MCP Agent role and automated alert investigations can read but
not change.

### Deploying, moving and deleting need your go-ahead

`set_flink_project_head`, `move_flink_project` and `delete_flink_project`
change something that is already running. Called on their own, they change
nothing and return a preview: for a deployment, the current and target
release, the job, the workspace and whether the job restarts. The assistant
shows you the preview and calls the tool again with confirmation only after
you agree. Deploying an older release is a normal way to roll back: the
deployment history keeps every release.

The project tools run through the same operation settings as the whole API:
if your administrator leaves Flink projects read-only, they can read but not
change. Rotating a project's CI key, changing its artifact store connection
and the credentials of a deployment are never available through MCP: do them
in the console, where a key is shown once.

## Tools

| Tool | Reads or changes |
|---|---|
| `get_setup_status` | Reads your organization's getting-started checklist |
| `list_workload_types` | Reads the workload types and their options |
| `get_agent_install_instructions` | Reads how to install the Agent on a fleet, and its connection status |
| `search_docs` | Searches this documentation |
| `list_api_operations`, `describe_api_operation` | Read the API's operations |
| `call_api` | Reads, or changes with your consent, through any allowed operation |
| `get_fleet_status`, `get_cluster_status`, metrics, logs and alerts tools | Read status and monitoring data |
| `create_kafka_cluster` | Creates a Kafka cluster |
| Flink tools | Read and create Flink deployments, jobs and projects; see [Flink](#flink) |

Your MCP client lists every tool with its description.
