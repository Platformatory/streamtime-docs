---
title: Troubleshooting
nav_order: 3
parent: Operations
---

# Troubleshooting
Streamtime provides tools and processes to help you troubleshoot issues in your Kubernetes fleets and Kafka clusters. This guide outlines common troubleshooting steps and resources.

## Topic configuration cannot reach a cluster

Reading a Kafka cluster's topic configuration uses its HTTPS REST interface. **TLS certificate verification is always enabled** and cannot be disabled through cluster configuration — the request carries cluster credentials.

Trust is configured centrally on the fleet's **BaseDomain**, not per cluster. Streamtime resolves it through Kafka → Fleet → BaseDomain:

- By default Streamtime trusts the **system roots**, so publicly signed certificates work unchanged.
- If the REST interface's certificate is signed by a private certificate authority, set `tls_ca_bundle` on the BaseDomain to that authority's PEM bundle. The bundle **extends** the system roots rather than replacing them, so public and private certificates both work.
- Certificates that cannot be verified — untrusted issuers or hostname mismatches — are rejected. Topic configuration reads fail with a configuration error when the CA bundle is invalid.
- If a domain uses an uploaded certificate and key, the certificate must chain to the configured CA bundle. The CA bundle is supported **only in manual certificate mode** (manually supplied certificates); it establishes trust for the user-provided TLS certificate when its issuing CA is not already trusted by the system, and for outbound Kafka REST verification it extends (not replaces) the system trust roots. **Automatic certificate mode does not accept the field; switching to automatic certificate mode clears any previously stored CA bundle.** This concerns outbound trust, separate from the domain certificate itself, but the CA field is only accepted with a manually supplied certificate.

OAuth token requests additionally honour the identity provider's `tlsTrustedCert` as an extra trust source for that token endpoint; it does not relax verification.

### Release note — TLS verification is now mandatory

Kafka REST topic-configuration requests now always verify the server certificate. Deployments whose REST interface uses a self-signed or private-CA certificate must configure the issuing CA bundle on the corresponding BaseDomain (`tls_ca_bundle`); otherwise those reads are rejected. Deployments using publicly signed certificates need no configuration change. Untrusted certificates and hostname mismatches are rejected instead of being silently accepted.


## Sign-in with Okta fails

For sign-in to Streamtime, Control Center or Kafka UI, and for Kafka clients
that use Okta tokens, see
[Okta troubleshooting]({{ site.baseurl }}/configuration/identity-providers/okta/#troubleshooting).

## Troubleshooting Features

- **Audit Logs**: Access detailed audit logs for all operations and events across your fleets and clusters.
![Audit logs]({{site.baseurl}}/assets/images/troubleshooting/audit-logs.png)

- **Alerts**: Receive real-time alerts for critical issues, failures, or performance bottlenecks.
![Alerts]({{site.baseurl}}/assets/images/troubleshooting/alerts.png)

- **AI Health Agent**: Streamtime includes an AI-powered health agent that analyzes cluster metrics and provides prompt, actionable resolutions.  
![AI Health Agent Metrics]({{site.baseurl}}/assets/images/troubleshooting/agent-metrics.jpeg)
  - You can configure your own AI model for the health agent to tailor troubleshooting to your environment.
  - The health agent continuously monitors metrics and suggests solutions based on detected anomalies.
![AI Health Agent logs]({{site.baseurl}}/assets/images/troubleshooting/agent-logs.jpeg)
---

A resource that stays in **Error** or **Deleting** because its delete cannot finish can be
removed by an administrator: see
[Removing a resource stuck in Error or Deleting]({{ site.baseurl }}/operations/remove-stuck-resource/).

Use these tools in the Streamtime UI to quickly identify, analyze, and resolve issues in your infrastructure and Kafka workloads.

## Upgrade stops: user accounts share an email

Streamtime allows one user account per email address, ignoring case: `Alice@example.com` and `alice@example.com` are the same person. Older installs could end up with two accounts for one email. On those installs the upgrade stops before the API starts, with a message like:

```
Cannot make user emails unique: 1 email address(es) are shared by 2 user accounts (ignoring case).
Run `python manage.py report_duplicate_user_emails` to list them, ...
```

Nothing has been changed when this happens. To continue:

1. List the accounts that share an email. The command only reads; it changes nothing.
   - Single image (the container keeps running; only the API waits):
     ```bash
     docker exec streamtime bash -c "source /app/backend.env.sh && cd /app/backend && python manage.py report_duplicate_user_emails"
     ```
   - Kubernetes (Helm): the upgrade's migration job keeps retrying, so run the command in it:
     ```bash
     kubectl -n streamtime get jobs -l app.kubernetes.io/name=fleet-manager
     kubectl -n streamtime exec job/<migration job name> -- python manage.py report_duplicate_user_emails
     ```

   Each email is followed by its accounts, with their last sign-in and the organizations they belong to.
2. Keep one account per email: usually the one that signs in and holds the memberships. If an extra account belongs to an organization the kept one does not, add the kept account to it first (**Team Members**). Then clear the extra account's email, using the `id` from the listing (run it the same way as step 1):
   ```bash
   python manage.py shell -c "from django.contrib.auth.models import User; User.objects.filter(pk=<id>).update(email='')"
   ```
   Nothing else about the account changes, and you can give it an email again later.
3. The upgrade continues by itself once no email is shared: the migration job retries every few seconds on Kubernetes; restart the container for the single image.
