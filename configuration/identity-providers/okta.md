---
title: Okta
parent: Identity providers
grand_parent: Bring your own
nav_order: 1
has_children: true
permalink: /configuration/identity-providers/okta/
---

# Okta

Okta can sign people in to Streamtime, sign Kafka clients in to your
clusters, and sign people in to Control Center and Kafka UI. Each use has
its own guide:

| Use | Okta application | Where you enter it in Streamtime | Guide |
|---|---|---|---|
| Console and API sign-in | Streamtime | First-time setup, at **Sign-in**. For another organization, **Settings → Identity providers** | [Okta for Streamtime sign-in]({{ site.baseurl }}/configuration/identity-providers/okta/sign-in/) |
| Confluent (CFK): Kafka clients and Control Center | Streamtime Confluent Control Center | On the cluster: **Advanced Configuration → OAuth Provider** | [Okta for Confluent (CFK)]({{ site.baseurl }}/configuration/identity-providers/okta/confluent/) |
| Apache Kafka: Kafka clients and Kafka UI | Streamtime Kafka UI | On the cluster: **Advanced Configuration → OAuth Provider** | [Okta for Apache Kafka]({{ site.baseurl }}/configuration/identity-providers/okta/apache-kafka/) |

Use a separate Okta application for sign-in and for Kafka: they need
different redirect addresses, grants and assignments.

{: .warning }
Don't add the Kafka application under **Settings → Identity providers**.
Clusters don't read it from there. Enter it on the cluster itself.

## Check which authorization server you have

An Okta **authorization server** issues the tokens. In the Okta Admin
Console, go to **Security → API → Authorization Servers**. A server listed
there, such as `default`, is a *custom* authorization server. If there is
none, only Okta's built-in organization server is available.

The access tokens of Okta's organization server are meant for Okta itself.
You can't add the `kafka` scope to that server, or the email to its access
tokens. See
[Okta: authorization servers](https://developer.okta.com/docs/concepts/auth-servers/).
That decides what you can use:

| Use | Custom authorization server | Organization server only |
|---|---|---|
| Streamtime sign-in | Yes | No |
| Kafka clients with SASL/OAUTH | Yes | No. Use SASL/PLAIN (Confluent) or SASL/SCRAM (Apache Kafka) |
| Control Center or Kafka UI single sign-on | Yes | Yes, on a cluster that uses SASL/PLAIN or SASL/SCRAM |

In production, custom authorization servers need Okta's API Access
Management product.

## Set up the authorization server

Do this once for each custom authorization server. The guides use `default`; to use
another one, replace `default` in the addresses with its ID. Open the
server under **Security → API → Authorization Servers**.

1. **Note the Issuer and the Audience.** They are on the **Settings** tab.
   The issuer has to be `https://<okta-domain>/oauth2/default`; the audience
   is `api://default` unless you changed it.
2. **For Kafka, add a scope.** On the **Scopes** tab, add a scope named
   `kafka`.
3. **For Streamtime sign-in, add an email claim to the access token.** Okta
   leaves the email out of access tokens, and Streamtime needs it there to
   know who is calling. On the **Claims** tab, add:

   | Field | Value |
   |---|---|
   | Name | `email` |
   | Include in token type | **Access Token** / **Always** |
   | Value type | **Expression** |
   | Value | `user.email` |
   | Include in | **The following scopes**: `email` |

   Limiting the claim to the `email` scope keeps it out of the tokens Kafka
   clients get, which have no user.
4. **For Control Center, add a groups claim to the ID token.** On the
   **Claims** tab, add:

   | Field | Value |
   |---|---|
   | Name | `groups` |
   | Include in token type | **ID Token** / **Always** |
   | Value type | **Groups** |
   | Filter | **Matches regex** `.*` |
   | Include in | **Any scope** |

   `.*` sends every group the person is in. Okta refuses the sign-in when
   more than 100 groups match, so in a large directory use a narrower filter,
   such as **Starts with** `kafka-`. It must still match the group you give
   administrator access to.
5. **Allow the applications to get tokens.** On the **Access Policies** tab,
   check that a policy applies to each application you create in the guides,
   with a rule that allows:

   | Application | Grant types | Scopes |
   |---|---|---|
   | Streamtime | Authorization Code | `openid`, `profile`, `email` |
   | Kafka (either guide) | Client Credentials, Authorization Code | `kafka`, `openid`, `profile`, `email`, `offline_access` |

6. **Check the result.** After you create an application, open the **Token
   Preview** tab, choose the application, and request a token:

   | Application | Grant type | Scopes | Look for |
   |---|---|---|---|
   | Streamtime | Authorization Code, with a user | `openid profile email` | `email` in the access token (the **token** tab) |
   | Kafka | Client Credentials | `kafka` | A token is issued, with `kafka` in `scp` |
   | Kafka | Authorization Code, with a user | `openid email` | `email` and `groups` in the ID token (the **id_token** tab) |

## Okta addresses

Replace `<okta-domain>` with your Okta domain, for example
`example.okta.com`.

{: .warning }
Don't copy the domain from the Okta Admin Console's address bar. It contains
`-admin` (`example-admin.okta.com`), and Okta's tokens don't: leave `-admin`
out, or sign-in and Kafka clusters fail.

| | Custom authorization server (`default`) | Organization server |
|---|---|---|
| Issuer | `https://<okta-domain>/oauth2/default` | `https://<okta-domain>` |
| JWKS (signing keys) | `https://<okta-domain>/oauth2/default/v1/keys` | `https://<okta-domain>/oauth2/v1/keys` |
| Authorize | `https://<okta-domain>/oauth2/default/v1/authorize` | `https://<okta-domain>/oauth2/v1/authorize` |
| Token | `https://<okta-domain>/oauth2/default/v1/token` | `https://<okta-domain>/oauth2/v1/token` |

Your server publishes the exact values in its discovery document:

```bash
curl -s "https://<okta-domain>/oauth2/default/.well-known/openid-configuration" \
  | jq '{issuer, jwks_uri, authorization_endpoint, token_endpoint}'
```

If your Okta organization has a custom domain, use the same domain in the
issuer and in every address.

## Troubleshooting

{: .note }
A running Kafka cluster keeps the Okta settings it was created with. To
correct them, delete the cluster and create it again, which deletes its
data. See [Scale or change the configuration]({{ site.baseurl }}/workloads/streaming/confluent/#scale-or-change-the-configuration).

| What you see | Cause | What to do |
|---|---|---|
| Okta shows a `redirect_uri` error, "must be a Login redirect URI in the client app settings" | The redirect address isn't registered on the application, or differs by a character | Copy the address from the guide into **Sign-in redirect URIs**: same scheme, host and path. With a wildcard, check that **Allow wildcard * in login URI redirect** is selected |
| Sign-in to Streamtime fails with `MISSING_EMAIL_IN_TOKEN`, or succeeds and then every page fails with `MISSING_EMAIL_CLAIM` | No `email` claim in the token, or the issuer is the organization server's | Use a custom authorization server, and add the `email` claim to the **access token** ([step 3](#set-up-the-authorization-server)), then sign in again |
| Sign-in succeeds, then every page fails with `INVALID_SIGNATURE` or `INVALID_ISSUER` | The issuer or the signing keys address doesn't match the server that issued the token | Enter both exactly as the custom authorization server's discovery document shows them |
| Saving under **Settings → Identity providers** fails with `invalid_scope` | Streamtime checks the client secret with the Client Credentials grant and no scope, and the server has no default scope | Turn off **Client Credentials** on the sign-in application, which sign-in doesn't use, or mark a scope as a default scope on the **Scopes** tab |
| A new Kafka cluster doesn't become **Healthy**, or Kafka UI reports that the issuer "did not match the requested issuer" | The Okta addresses on the cluster contain `-admin` | Create the cluster again, without `-admin` in any of its Okta addresses |
| A Kafka client gets `invalid_scope` | The `kafka` scope doesn't exist on this server, or the client didn't ask for it | Add the scope, and set `scope="kafka"` in the client's settings |
| A Kafka client gets `access_denied`, or Token Preview shows a policy error | No access policy rule covers this application, grant and scope | Add the application to a policy, with a rule that allows Client Credentials and `kafka` |
| A Kafka client gets a token, but the cluster refuses it | The issuer or audience on the cluster doesn't match the token | Compare `iss` and `aud` in the token with the cluster's **Issuer** and **Audience** |
| A Kafka client connects, but gets an authorization error | The client is known but has no permissions | Grant them to its client ID. See the guide for your cluster type |
| Control Center opens, but shows no clusters | The cluster has no **Additional System Admin**, the `groups` claim is missing, or it has no group with a role | Check that **Additional System Admin** is set on the cluster, and check the ID token in Token Preview. The person has to be in the **Additional System Admin** group, and the claim's filter has to match it |
| Okta refuses the sign-in once someone is in many groups | More than 100 groups match the claim's filter | Use a narrower filter on the `groups` claim |
| Kafka UI sign-in fails with an `offline_access` or scope error | The application has no Refresh Token grant | Turn on **Refresh Token** on the application, and allow `offline_access` in the policy rule |
| Control Center signs people out early | Okta replaces the refresh token on each use | On the application, set refresh tokens to persistent, not rotating |
