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
