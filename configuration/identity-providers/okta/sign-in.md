---
title: Okta for Streamtime sign-in
parent: Okta
grand_parent: Identity providers
nav_order: 1
permalink: /configuration/identity-providers/okta/sign-in/
---

# Okta for Streamtime sign-in

People sign in to the Streamtime console and API with their Okta account.
You register Streamtime as an application in Okta, then enter its details
in Streamtime.

## Before you start

- An Okta administrator account.
- A [custom authorization server]({{ site.baseurl }}/configuration/identity-providers/okta/#check-which-authorization-server-you-have),
  such as `default`, with the
  [`email` claim in its access tokens]({{ site.baseurl }}/configuration/identity-providers/okta/#set-up-the-authorization-server).
- Your Streamtime API address, `https://api.<domain>`.

## Create the application in Okta

1. In the Okta Admin Console, go to **Applications → Applications** and
   select **Create App Integration**.
2. Choose **OIDC - OpenID Connect**, then **Web Application**, and select
   **Next**.
3. Fill in the application and save it:

   | Setting | Value |
   |---|---|
   | App integration name | `Streamtime` |
   | Grant type | **Authorization Code** |
   | Sign-in redirect URIs | `https://api.<domain>/authHandler` |
   | Assignments | The people or groups who need the Streamtime console and API |

   Okta compares the redirect address exactly. If several Streamtime
   installations share the application, add the address of each one.
4. From the application's **General** tab, copy the **Client ID** and
   **Client Secret**.
5. Note your Okta domain, for example `example.okta.com`. The issuer is
   `https://<okta-domain>/oauth2/default`.

{: .note }
Sign-in uses only the Authorization Code grant. If the application also has
**Client Credentials**, Streamtime tests the client secret with it when you
save the provider under **Settings**. Okta refuses that test with
`invalid_scope` unless the authorization server has a default scope, so turn
the grant off, or mark a scope as a default scope on the server's **Scopes**
tab.

## Enter it in first-time setup

For a new installation, use Okta as the installation's sign-in:

1. In [first-time setup]({{ site.baseurl }}/getting-started/first-time-setup/),
   at **Sign-in**, choose **Your own identity provider**.
2. In **Issuer URL**, enter `https://<okta-domain>/oauth2/default` and select
   **Auto-discover**. It fills in **JWKS URI**, **Token Endpoint** and
   **Authorize Endpoint**.
3. Leave **Audience (optional)** and **Registration Endpoint** empty.
4. Enter the **Client ID** and **Client Secret**.

   {% include screenshot.html dir="okta" file="first-time-setup.png" alt="Sign-in step of first-time setup with Your own identity provider selected, and the Okta issuer, signing keys, token and authorize addresses filled in" %}
5. Select **Save & Continue**.

The administrators you named in the **Organization** step have to be
assigned to the application in Okta, with the same email address.
Otherwise nobody can sign in when setup finishes.

{% include api-setup.md id="okta-sign-in" %}

## Enter it for another organization

After setup, add Okta to an organization and make it that organization's
sign-in. If you add it while creating the organization, Streamtime sends you
to Okta to sign in as soon as you save, so register the redirect address in
Okta first.

{% capture ui %}
1. Go to **Settings → Identity providers** and create an identity provider.
2. Enter an **Identifier**, such as `okta`, and the **Issuer**,
   `https://<okta-domain>/oauth2/default`. Select **Auto-fill** to fill in
   **Token Endpoint**, **JWKS Endpoint** and **Authorize Endpoint**.
3. Enter the **Client ID** and **Client Secret**.
4. Under **Advanced Settings**, keep **Sub Claim Name** `sub`, **Email Claim
   Name** `email` and **Groups Claim Name** `groups`.

   {% include screenshot.html dir="okta" file="sign-in-provider.png" alt="Create Identity Provider form with the identifier okta, the Okta addresses, client ID and hidden client secret filled in" %}
5. Save.
6. Go to **Settings → Organization** and choose it as **Primary OIDC
   provider**.

   {% include screenshot.html dir="okta" file="primary-provider.png" alt="Organization settings with okta chosen as the Primary OIDC provider" %}
{% endcapture %}

{% capture curl %}
```bash
curl -X POST "$API/oauth-providers/" \
  -H "Authorization: Bearer $STREAMTIME_TOKEN" -H "Content-Type: application/json" \
  -d '{"identifier": "okta",
       "issuer": "https://<okta-domain>/oauth2/default",
       "jwks_endpoint_uri": "https://<okta-domain>/oauth2/default/v1/keys",
       "token_endpoint_uri": "https://<okta-domain>/oauth2/default/v1/token",
       "authorize_endpoint_uri": "https://<okta-domain>/oauth2/default/v1/authorize",
       "client_id": "<client-id>", "client_secret": "<client-secret>",
       "sub_claim_name": "sub", "email_claim_name": "email",
       "groups_claim_name": "groups"}'
```

Then choose it as the **Primary OIDC provider** under **Settings →
Organization**.
{% endcapture %}
{% capture python %}
```python
okta = "https://<okta-domain>/oauth2/default"

resp = client.get_httpx_client().post(
    f"/organizations/{ORG}/oauth-providers/",
    json={
        "identifier": "okta",
        "issuer": okta,
        "jwks_endpoint_uri": f"{okta}/v1/keys",
        "token_endpoint_uri": f"{okta}/v1/token",
        "authorize_endpoint_uri": f"{okta}/v1/authorize",
        "client_id": "<client-id>",
        "client_secret": "<client-secret>",
    },
)
resp.raise_for_status()
```
{% endcapture %}
{% capture typescript %}
```typescript
import { organizationsOauthProvidersCreate } from "./client";

const okta = "https://<okta-domain>/oauth2/default";

await organizationsOauthProvidersCreate({
  path: { org_identifier: org },
  body: {
    identifier: "okta",
    issuer: okta,
    jwks_endpoint_uri: `${okta}/v1/keys`,
    token_endpoint_uri: `${okta}/v1/token`,
    authorize_endpoint_uri: `${okta}/v1/authorize`,
    client_id: "<client-id>",
    client_secret: "<client-secret>",
  },
});
```
{% endcapture %}
{% capture go %}
```go
okta := "https://<okta-domain>/oauth2/default"

resp, err := call("POST", "/oauth-providers/", map[string]any{
    "identifier":             "okta",
    "issuer":                 okta,
    "jwks_endpoint_uri":      okta + "/v1/keys",
    "token_endpoint_uri":     okta + "/v1/token",
    "authorize_endpoint_uri": okta + "/v1/authorize",
    "client_id":              "<client-id>",
    "client_secret":          "<client-secret>",
})
if err != nil {
    return err
}
defer resp.Body.Close()
```
{% endcapture %}
{% capture api %}{% include code-tabs.html id="okta-sign-in-add-api" curl=curl python=python typescript=typescript go=go %}{% endcapture %}

{% capture cli %}
```bash
OKTA=https://<okta-domain>/oauth2/default
streamtime oauth-provider create --identifier okta \
  --issuer "$OKTA" \
  --jwks-uri "$OKTA/v1/keys" \
  --token-uri "$OKTA/v1/token" \
  --authorize-uri "$OKTA/v1/authorize" \
  --client-id "<client-id>" --client-secret "$CLIENT_SECRET"
```

Then choose it as the **Primary OIDC provider** under **Settings →
Organization**.
{% endcapture %}

{% capture mcp %}
Not available in MCP.
{% endcapture %}

{% capture terraform %}
```hcl
variable "okta_client_secret" {
  type      = string
  sensitive = true
}

locals {
  okta = "https://<okta-domain>/oauth2/default"
}

resource "streamtime_oauth_provider" "okta" {
  identifier             = "okta"
  issuer                 = local.okta
  client_id              = "<client-id>"
  client_secret          = var.okta_client_secret
  jwks_endpoint_uri      = "${local.okta}/v1/keys"
  token_endpoint_uri     = "${local.okta}/v1/token"
  authorize_endpoint_uri = "${local.okta}/v1/authorize"
}
```

See [streamtime_oauth_provider]({{ site.baseurl }}/terraform/oauth-provider/).
{% endcapture %}

{% include tabs.html id="okta-sign-in-add" ui=ui api=api cli=cli mcp=mcp terraform=terraform %}

## Check it

1. [Invite]({{ site.baseurl }}/getting-started/user-management/#invite-a-member)
   someone who is assigned to the application in Okta, using their Okta email
   address. Being assigned in Okta lets them sign in; the invite gives them
   a role in the organization.
2. Have them open the console in a private browser window. Okta asks them to
   sign in.
3. They land in the console, and **Fleets** loads.

If a step fails, see
[Troubleshooting]({{ site.baseurl }}/configuration/identity-providers/okta/#troubleshooting).

To take access away, remove the person's assignment in Okta.

## Next

Kafka clusters use a separate Okta application:
[Confluent (CFK)]({{ site.baseurl }}/configuration/identity-providers/okta/confluent/) or
[Apache Kafka]({{ site.baseurl }}/configuration/identity-providers/okta/apache-kafka/).
