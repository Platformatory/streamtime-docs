---
title: Okta for Confluent (CFK)
parent: Okta
grand_parent: Identity providers
nav_order: 2
permalink: /configuration/identity-providers/okta/confluent/
---

# Okta for Confluent (CFK)

On a [Confluent (CFK)]({{ site.baseurl }}/workloads/streaming/confluent/)
cluster, Okta does two things:

- **Kafka clients** authenticate with an Okta token (SASL/OAUTH).
- **People** sign in to Control Center with their Okta account.

One Okta application covers both, and can serve all your CFK clusters. It is
separate from the
[Streamtime sign-in]({{ site.baseurl }}/configuration/identity-providers/okta/sign-in/)
application.

{: .warning }
Enter this application on the cluster, under **Advanced Configuration →
OAuth Provider**, not under **Settings → Identity providers**. Set it when
you create the cluster: Streamtime can't yet apply a changed OAuth provider
to a running cluster.

## Before you start

- An Okta administrator account.
- For Kafka clients, a
  [custom authorization server]({{ site.baseurl }}/configuration/identity-providers/okta/#check-which-authorization-server-you-have),
  such as `default`. If you have none, follow
  [Without a custom authorization server](#without-a-custom-authorization-server).
- A [fleet]({{ site.baseurl }}/fleet-management/) to run the cluster, and the
  base domain it publishes endpoints under (`<domain>` below).

## Create the application in Okta

1. In the Okta Admin Console, go to **Applications → Applications** and
   select **Create App Integration**.
2. Choose **OIDC - OpenID Connect**, then **Web Application**, and select
   **Next**.
3. Fill in the application and save it:

   | Setting | Value |
   |---|---|
   | App integration name | `Streamtime Confluent Control Center` |
   | Grant type | **Client Credentials**, **Authorization Code**, **Refresh Token** |
   | Sign-in redirect URIs | `https://*.<domain>/api/metadata/security/1.0/oidc/authorization-code/callback` |
   | Allow wildcard * in login URI redirect | Selected |
   | Assignments | The people or groups who need Control Center |

4. From the **General** tab, copy the **Client ID** and **Client Secret**,
   and note your Okta domain.
5. Still on **General**, keep the refresh token behavior at **Use persistent
   token**. Control Center doesn't support refresh tokens that rotate.

{: .note }
The wildcard covers every cluster under the domain, now and later. Okta
[advises caution with wildcards](https://support.okta.com/help/s/article/Does-Okta-Support-Wildcard-Redirect-URIs):
any host under the domain can receive a sign-in. The stricter choice is one
exact address per cluster,
`https://cc-<cluster>.<domain>/api/metadata/security/1.0/oidc/authorization-code/callback`,
where `<cluster>` is the cluster's identifier. Add it before people sign in
to that cluster.

## Set up the authorization server

In your custom authorization server, follow
[Set up the authorization server]({{ site.baseurl }}/configuration/identity-providers/okta/#set-up-the-authorization-server).
This application needs:

- the `kafka` **scope**;
- the `groups` **claim** in the ID token, always;
- an **access policy** that gives this application a token for the `kafka`
  scope with Client Credentials and Authorization Code. Check it in **Token
  Preview**;
- the server's **audience**, which you enter on the cluster.

## Choose who administers the cluster

**Additional System Admin** on the cluster is the Okta group whose members
get full access. The form fills in `Administrators`. With the API, CLI or
Terraform, set it yourself: without it, no group gets access. Create the
group in Okta, or use one you have, and add the people who administer Kafka. The group's
name has to match exactly, and the `groups` claim has to include it.

To name one person instead, set **Additional System Admin Type** to `user`
and enter their email.

Everyone else assigned to the application can sign in, but sees only what
a role in Control Center lets them see.

{% include api-setup.md id="okta-cfk" %}

## Create the cluster

{% include okta-kafka-cluster.md workload="cfk" name="Confluent Platform" id="okta-cfk" cluster="clickstream-pipe" authorize_label="Authorize Endpoint" authorize_key="authorizeEndpoint" token_label="Token Endpoint" token_key="tokenEndpoint" groups_scope="email" admin_group="<admin-group>" screenshot="confluent-oauth.png" page="confluent" %}

**Groups Scope** is what Control Center asks Okta for in addition to
`openid`. It needs `email` because people are identified by their email.
With a custom authorization server the `groups` claim needs no scope of its
own.

To change who administers the cluster, also set **Additional System Admin**
(`additional_system_admin`) and **Additional System Admin Type**
(`additional_system_admin_type`: `group` or `user`), which sit next to
`oauth` in `advanced_config`. For everything else, see
[Cluster settings]({{ site.baseurl }}/workloads/streaming/confluent/#cluster-settings).

## Connect a Kafka client

1. When the cluster is **Healthy**, open **Show Endpoints** and select
   **Test**. Copy the `client.properties` shown there. With Okta it looks
   like this:

   ```properties
   security.protocol=SASL_SSL
   sasl.mechanism=OAUTHBEARER
   sasl.login.callback.handler.class=org.apache.kafka.common.security.oauthbearer.OAuthBearerLoginCallbackHandler
   sasl.login.connect.timeout.ms=15000
   sasl.oauthbearer.token.endpoint.url=https://<okta-domain>/oauth2/default/v1/token
   sasl.jaas.config=org.apache.kafka.common.security.oauthbearer.OAuthBearerLoginModule required clientId="<client-id>" clientSecret="<client-secret>" scope="kafka";
   ```

2. With Kafka 4 command-line tools, allow the token address first:

   ```bash
   export KAFKA_OPTS="-Dorg.apache.kafka.sasl.oauthbearer.allowed.urls=https://<okta-domain>/oauth2/default/v1/token"
   ```

3. Produce and consume with the commands shown in the same dialog.

The cluster's own application has full access to it. Give each of your
applications its own Okta application instead (**API Services**, Client
Credentials), add it to the access policy, and give its client ID a role
in Control Center, as a user principal.

## Sign in to Control Center

1. Open the Control Center address from **Show Endpoints**:
   `https://cc-<cluster>.<domain>`.
2. Choose single sign-on, and sign in with Okta.
3. A member of the **Additional System Admin** group sees the cluster and can
   manage it.

## Without a custom authorization server

Kafka clients can't use Okta, because its organization server doesn't issue
tokens for your own scopes, such as `kafka`. Use **SASL/PLAIN** for Kafka
clients, and Okta for Control Center sign-in only:

1. Open the application in Okta. On its **Sign On** tab, edit **OpenID
   Connect ID Token**. In newer Okta versions it is under **Token claims**:
   select **Show legacy configuration**.

   | Setting | Value |
   |---|---|
   | Issuer | **Dynamic (based on request domain)** |
   | Groups claim type | **Filter** |
   | Groups claim filter | `groups` **Matches regex** `.*` |

   More than 100 matching groups make the sign-in fail. Use a narrower
   filter in a large directory.
2. Create the cluster as above, with these differences:

   | Field | Value |
   |---|---|
   | **Authentication Mechanism** | **SASL/PLAIN** |
   | **Issuer** | `https://<okta-domain>` |
   | **JWKS Endpoint** | `https://<okta-domain>/oauth2/v1/keys` |
   | **Authorize Endpoint** | `https://<okta-domain>/oauth2/v1/authorize` |
   | **Token Endpoint** | `https://<okta-domain>/oauth2/v1/token` |
   | **Audience**, **Scope** | Leave empty |
   | **Groups Scope** | `groups email` |

   In the API, CLI and Terraform:

   ```json
   "advanced_config": {
     "authentication_mechanism": "SASL/PLAIN",
     "additional_system_admin": "<admin-group>",
     "oauth": {
       "clientId": "<client-id>",
       "clientSecret": "<client-secret>",
       "issuer": "https://<okta-domain>",
       "jwksEndpoint": "https://<okta-domain>/oauth2/v1/keys",
       "authorizeEndpoint": "https://<okta-domain>/oauth2/v1/authorize",
       "tokenEndpoint": "https://<okta-domain>/oauth2/v1/token",
       "groupsScope": "groups email"
     }
   }
   ```

With SASL/PLAIN, the OAuth provider is optional and only turns on Control
Center single sign-on. Fill in every required field, or leave the section
empty. It works the same with a custom authorization server, using that
server's addresses.

If something fails, see
[Troubleshooting]({{ site.baseurl }}/configuration/identity-providers/okta/#troubleshooting).
