---
title: Okta for Apache Kafka
parent: Okta
grand_parent: Identity providers
nav_order: 3
permalink: /configuration/identity-providers/okta/apache-kafka/
---

# Okta for Apache Kafka

On an [Apache Kafka]({{ site.baseurl }}/workloads/streaming/apache-kafka/)
(Strimzi) cluster, Okta does two things:

- **Kafka clients** authenticate with an Okta token (SASL/OAUTH).
- **People** sign in to Kafka UI with their Okta account.

One Okta application covers both, and can serve all your Apache Kafka
clusters. It is separate from the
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
   | App integration name | `Streamtime Kafka UI` |
   | Grant type | **Client Credentials**, **Authorization Code**, **Refresh Token** |
   | Sign-in redirect URIs | `https://*.<domain>/login/oauth2/code/oidc` |
   | Allow wildcard * in login URI redirect | Selected |
   | Assignments | The people or groups who need Kafka UI |

4. From the **General** tab, copy the **Client ID** and **Client Secret**,
   and note your Okta domain.

{: .note }
The wildcard covers every cluster under the domain, now and later. Okta
[advises caution with wildcards](https://support.okta.com/help/s/article/Does-Okta-Support-Wildcard-Redirect-URIs):
any host under the domain can receive a sign-in. The stricter choice is one
exact address per cluster,
`https://kafka-ui-<cluster>.<domain>/login/oauth2/code/oidc`, where
`<cluster>` is the cluster's identifier. Add it before people sign in to
that cluster.

{: .warning }
Everyone assigned to this application gets the same access in Kafka UI.
Assign only the people who should have it.

## Set up the authorization server

In your custom authorization server, follow
[Set up the authorization server]({{ site.baseurl }}/configuration/identity-providers/okta/#set-up-the-authorization-server).
This application needs:

- the `kafka` **scope**. Okta gives a Kafka client no token without one;
- an **access policy** that gives this application a token for the `kafka`
  scope with Client Credentials, and for `openid`, `profile`, `email` and
  `offline_access` with Authorization Code. Check it in **Token Preview**;
- the server's **audience**, which you enter on the cluster.

The `groups` claim is optional here: Kafka UI access doesn't depend on it.

{% include api-setup.md id="okta-strimzi" %}

## Create the cluster

{% include okta-kafka-cluster.md workload="strimzi" name="Apache Kafka" id="okta-strimzi" cluster="orders" authorize_label="Authorization URI" authorize_key="authorizationUri" token_label="Token URI" token_key="tokenUri" screenshot="kafka-oauth.png" page="apache-kafka" %}

**Scope** is what Streamtime asks for when it gets a token for this cluster,
and what it puts in the client settings it shows you. The brokers check a
token's issuer and signature, but not its audience. The cluster's REST and
Schema Registry endpoints do check the **Audience** you enter.

**Refresh Token** makes Kafka UI ask Okta for `offline_access`. If you turn
it off, the application doesn't need the Refresh Token grant.

## Connect a Kafka client

1. When the cluster is **Healthy**, open **Show Endpoints** and select
   **Test**. Copy the `client.properties` shown there. With Okta it looks
   like this:

   ```properties
   security.protocol=SASL_SSL
   sasl.mechanism=OAUTHBEARER
   sasl.login.callback.handler.class=org.apache.kafka.common.security.oauthbearer.OAuthBearerLoginCallbackHandler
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
Credentials), and add it to the access policy. Then allow its client ID on
the topics and consumer groups it uses:

```bash
kafka-acls --bootstrap-server <bootstrap-server> --command-config client.properties \
  --add --allow-principal "User:<app-client-id>" \
  --operation Read --operation Write --operation Describe \
  --topic orders

kafka-acls --bootstrap-server <bootstrap-server> --command-config client.properties \
  --add --allow-principal "User:<app-client-id>" \
  --operation Read --group orders-app
```

## Sign in to Kafka UI

{: .warning }
Kafka UI sign-in with Okta doesn't work yet if your organization signs in
with Streamtime identity: Okta shows **400 Bad Request**. Kafka clients
aren't affected.

1. Open the Kafka UI address from **Show Endpoints**:
   `https://kafka-ui-<cluster>.<domain>`.
2. Sign in with Okta. You come back to Kafka UI, showing the cluster.

## Without a custom authorization server

Kafka clients can't use Okta, because its organization server doesn't issue
tokens for your own scopes, such as `kafka`. Use **SASL/SCRAM** for Kafka
clients, and Okta for Kafka UI sign-in only. Create the cluster as above,
with these differences:

| Field | Value |
|---|---|
| **Authentication Mechanism** | **SASL/SCRAM** |
| **Issuer** | `https://<okta-domain>` |
| **JWKS Endpoint** | `https://<okta-domain>/oauth2/v1/keys` |
| **Authorization URI** | `https://<okta-domain>/oauth2/v1/authorize` |
| **Token URI** | `https://<okta-domain>/oauth2/v1/token` |
| **Audience**, **Scope** | Leave empty |

In the API, CLI and Terraform:

```json
"advanced_config": {
  "authentication_mechanism": "SASL/SCRAM",
  "oauth": {
    "clientId": "<client-id>",
    "clientSecret": "<client-secret>",
    "issuer": "https://<okta-domain>",
    "jwksEndpoint": "https://<okta-domain>/oauth2/v1/keys",
    "authorizationUri": "https://<okta-domain>/oauth2/v1/authorize",
    "tokenUri": "https://<okta-domain>/oauth2/v1/token"
  }
}
```

With SASL/SCRAM, the OAuth provider is optional and only turns on Kafka UI
single sign-on. It works the same with a custom authorization server, using
that server's addresses.

If something fails, see
[Troubleshooting]({{ site.baseurl }}/configuration/identity-providers/okta/#troubleshooting).
