---
title: Container registry
parent: Bring your own
nav_order: 7
permalink: /bring-your-own/container-registry/
---

# Container registry

Every fleet pulls the images of the services Streamtime installs and of
your workloads. By default they come from public registries, and each
fleet keeps a local cache so a node pulls an image from the internet
once.

Two things you can bring:

| | What it does | Where |
|---|---|---|
| **A private registry** | Used two ways. **Builds:** Kafka Connect and Flink push the images they build to it. **Mirror** (when **Pull platform images from this registry** is on): Streamtime copies the images it needs into it, and fleets, the agent and Kafka clusters pull from there. For air-gapped or controlled environments | **Settings → Container Registry** (root organization), or first-time setup at **Image Registries** |
| **Registry credentials** | Streamtime tracks new versions of the packages it installs, and needs read access to GitHub Container Registry and Quay.io for it (Docker Hub is optional). The same credentials pull artefacts in private and air-gapped installations | First-time setup, **Image Registries** |

## Before you start

- **Mirror:** the registry's address (host and optional port), and a
  username and token if it needs them. For registries such as GHCR that
  only accept pushes under a path you own, the **Destination namespace**
  (for example `your-org`). Not needed for ECR.
- **GitHub Container Registry:** a classic personal access token with the
  `read:packages` scope.
- **Quay.io:** a robot account with read access; its username is
  `orgname+robotname`.

{% include api-setup.md id="registry" %}

## Set up a mirror registry

{% capture ui %}
1. Go to **Settings → Container Registry**.
2. Enter **Registry URL**, and **Username (optional)** and **Password /
   Token (optional)** if the registry needs them. Add a **Destination
   namespace (optional)** for registries that need one.
3. Turn on **Pull platform images from this registry** to use it as a
   mirror: fleets, the agent and Kafka clusters then pull their images
   from it. Leave it off for a registry that only stores Kafka Connect
   and Flink builds; everything else keeps pulling from public
   registries. First-time setup turns it on, since it asks for a mirror.
4. Select **Test Connection**. It shows **Connected successfully.** when
   Streamtime can sign in.
5. Save, then, as a mirror, select **Sync Now** to copy the images into it.
   The copy runs in the background; this page doesn't show its progress
   yet.
{% endcapture %}

{% capture curl %}
```bash
# Validates the credentials, then saves them.
curl -X POST "$API/container-registry/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" -H "Content-Type: application/json" \
  -d '{"container_registry_url": "mirror.example.com",
       "container_registry_username": "<user>",
       "container_registry_password": "<token>",
       "container_registry_namespace": "your-org",
       "container_registry_mirror_images": true}'

# Copy the images into the mirror.
curl -X POST "$API/container-registry/sync/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN"
```

`container_registry_mirror_images` is `false` when left out: the
registry then only stores Kafka Connect and Flink builds.
`GET $API/container-registry/` shows the saved settings (not the
password); `DELETE` removes them.
{% endcapture %}
{% capture python %}
```python
from streamtime_sdk.api.container_registry import (
    organizations_container_registry_create,
    organizations_container_registry_sync_create,
)
from streamtime_sdk.models import OrganizationsContainerRegistryCreateBody

organizations_container_registry_create.sync(
    ORG,
    client=client,
    body=OrganizationsContainerRegistryCreateBody.from_dict({
        "container_registry_url": "mirror.example.com",
        "container_registry_username": "<user>",
        "container_registry_password": "<token>",
        "container_registry_mirror_images": True,
    }),
)
organizations_container_registry_sync_create.sync(ORG, client=client)
```
{% endcapture %}
{% capture typescript %}
```typescript
import {
  organizationsContainerRegistryCreate,
  organizationsContainerRegistrySyncCreate,
} from "./client";

const path = { org_identifier: org };
await organizationsContainerRegistryCreate({
  path,
  body: {
    container_registry_url: "mirror.example.com",
    container_registry_username: "<user>",
    container_registry_password: "<token>",
    container_registry_mirror_images: true,
  },
});
await organizationsContainerRegistrySyncCreate({ path });
```
{% endcapture %}
{% capture go %}
```go
resp, err := call("POST", "/container-registry/", map[string]any{
    "container_registry_url":      "mirror.example.com",
    "container_registry_username": "<user>",
    "container_registry_password": "<token>",
    "container_registry_mirror_images": true,
})
if err != nil {
    return err
}
resp.Body.Close()

resp, err = call("POST", "/container-registry/sync/", nil)
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="registry-mirror-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
Not available in the CLI yet. Use the console or the API.
{% endcapture %}

{% capture mcp %}
Not available in MCP.
{% endcapture %}

{% include tabs.html id="registry-mirror" ui=ui api=api cli=cli mcp=mcp %}

## Which versions a sync copies

Each image is copied at the version fleets install. For some images, Streamtime also
copies a range of nearby versions, so an upgrade or a rollback can still pull from
your mirror. Fleets always install the one tested version, never a newer version
that appeared upstream.

Two limits stop a sync from filling your registry. Change them in
**Settings → System Configuration**:

| Key | Default | Limits |
|---|---|---|
| `container_registry_mirror_max_versions_per_artifact` | `20` | Versions of one image copied in a sync |
| `container_registry_mirror_max_versions_total` | `500` | Image versions copied in one sync, across all images. Each image's pinned version counts, so it must be at least the number of images |

When a limit is reached, the newest versions are kept and the version fleets install is
always copied.

## Check the result of a sync

{% capture ui %}
1. Go to **Settings → Container Registry**.
2. Look at **Last sync**, under **Sync Now**. It shows whether the sync is running, completed,
   completed with errors or failed, when it started and finished, and one row per image: the
   versions it covered, how many were copied, how many were already up to date, how many failed,
   and a note when something needs attention.
3. While a sync runs, the panel updates by itself and **Sync Now** is disabled.
{% endcapture %}

{% capture curl %}
```bash
curl "$API/container-registry/sync/" -H "Authorization: Bearer $STREAMTIME_TOKEN"
```

`status` is `never_run`, `running`, `completed`, `completed_with_errors` or `failed`.
`summary` counts versions across all images; `images` has one entry per image, problems
first, each with `versions`, `copied`, `up_to_date`, `failed`, `cap_reached`, `no_match`
and `error` (`code` and `message`) when it failed.
{% endcapture %}
{% capture python %}
```python
from streamtime_sdk.api.container_registry import organizations_container_registry_sync_retrieve

last = organizations_container_registry_sync_retrieve.sync(ORG, client=client)
print(last.status, last.summary)
```
{% endcapture %}
{% capture typescript %}
```typescript
import { organizationsContainerRegistrySyncRetrieve } from "./client";

const { data } = await organizationsContainerRegistrySyncRetrieve({ path: { org_identifier: org } });
console.log(data?.status, data?.summary);
```
{% endcapture %}
{% capture go %}
```go
resp, err := call("GET", "/container-registry/sync/", nil)
if err != nil {
    return err
}
defer resp.Body.Close()
var last struct {
    Status  string `json:"status"`
    Summary struct{ Images, Copied, UpToDate, Failed int } `json:"summary"`
}
err = json.NewDecoder(resp.Body).Decode(&last)
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="registry-last-sync-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
Not available in the CLI yet. Use the console or the API.
{% endcapture %}

{% capture mcp %}
Not available in MCP.
{% endcapture %}

{% include tabs.html id="registry-last-sync" ui=ui api=api cli=cli mcp=mcp %}

### What the messages mean

| Message | What to do |
|---|---|
| The public registry refused access to this image. | Check the saved credentials for that registry in Settings, then sync again. |
| This version was not found in its source registry. | The version was removed upstream; nothing to do unless fleets still need it. |
| The mirror refused the upload. | Check that the saved username can push to the destination namespace, then sync again. |
| The mirror could not be reached. | Check the mirror's URL and network access, then sync again. |
| The copy took too long and was stopped. | Sync again; large images may need a faster connection to the mirror. |
| More versions matched than the limit allows; the newest N were copied. | Raise the per-image limit (see above) if you need more. |
| No versions matched. | The image's version selectors match nothing upstream; only the version fleets install was copied. |
| The sync stopped before it finished. | Select **Sync Now** again. |

## Registry credentials

{% capture ui %}
1. In first-time setup, at the **Image Registries** step, enter the
   **Username** and **Token / Password** for **GitHub Container Registry
   (GHCR)** and **Quay.io**, and optionally **Docker Hub**. Each section
   explains how to create the credential.
2. Optionally fill in **Container Image Mirror Registry (optional)**, the
   same mirror as above.
3. Check and continue.
{% endcapture %}
{% capture api %}
Set during first-time setup only; there is no published API for it yet.
{% endcapture %}
{% capture cli %}
Not available in the CLI.
{% endcapture %}
{% capture mcp %}
Not available in MCP.
{% endcapture %}
{% include tabs.html id="registry-credentials" ui=ui api=api cli=cli mcp=mcp %}
