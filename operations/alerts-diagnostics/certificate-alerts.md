---
title: Certificate alerts
parent: Alerts & Diagnostics
nav_order: 3
permalink: /operations/alerts-diagnostics/certificate-alerts/
---

# Certificate alerts

A fleet whose [domain]({{ site.baseurl }}/configuration/domains-certificates/)
has **automatic certificates** gets default alerts that warn you before a
certificate fails to renew or expires. They cover the fleet's own certificate
and every workload certificate Streamtime issued for the fleet: Kafka clusters
on their own domain, each Virtual Kafka Cluster, and ClickHouse over HTTPS.

Fleets with an **uploaded certificate**, and certificates you manage yourself,
get none of these alerts. Watch those certificates where you manage them.

## The alerts

| Alert | Severity | Fires when |
|---|---|---|
| `FleetCertificateRenewalScheduled` | notice | A renewal is due within 7 days. Nothing to do; this is a heads-up |
| `FleetCertificateRenewalOverdue` | warning | The renewal time passed and the certificate was not replaced |
| `FleetCertificateExpiringSoon` | warning | The certificate expires in 72 hours to 7 days |
| `FleetCertificateExpiryImminent` | critical | The certificate expires within 72 hours, or already has |
| `FleetCertificateNotReady` | warning | A certificate has not been ready for 30 minutes |
| `FleetCertificateMetricsMissing` | warning | The fleet certificate's metrics have not been collected for 30 minutes, so expiry cannot be watched |

Each alert names the certificate and its namespace. For a workload, the
namespace is the workload's identifier, so you can see which cluster is
affected.

## Renewal time and expiry time

The two kinds of alert answer different questions.

* **Renewal alerts** (`RenewalScheduled`, `RenewalOverdue`) watch the *renewal
  time*: when Streamtime plans to replace the certificate. If your
  organization has a maintenance window, the renewal time moves to the latest
  window before the planned time, and the notice follows it. Nothing is
  suppressed because of the window.
* **Expiry alerts** (`ExpiringSoon`, `ExpiryImminent`) watch the *expiry time*:
  when clients start rejecting the certificate. They are never delayed by a
  maintenance window.

Let's Encrypt certificates last about 90 days and renew about 30 days before
they expire, so each certificate raises a renewal notice roughly every 60 days.

A failed renewal does **not** make a certificate not ready: it stays ready
while the old certificate is still valid. That is why the overdue alert exists
next to the not-ready one.

## Where the alerts go

Alerts reach the fleet's [alert channels]({{ site.baseurl }}/bring-your-own/alert-channels/)
like any other alert. A **notice** is informational: it goes to Slack and to
webhooks, but never to PagerDuty, and Streamtime does not start an automatic
investigation for it.

## What to do

| Alert | First thing to check |
|---|---|
| Renewal overdue, expiring soon, expiry imminent | The certificate's issuance: is a request pending or failing? The usual cause is DNS credentials that are no longer valid for the domain. Fix them under [DNS & certificates]({{ site.baseurl }}/configuration/domains-certificates/) |
| Not ready | The same. The certificate's events say why it was not issued |
| Metrics missing | The fleet's certificate manager is running and the fleet's monitoring is healthy |

Alerts resolve on their own once the certificate is renewed.

## Change or turn off an alert

The alerts are ordinary [alert rules]({{ site.baseurl }}/operations/alerts-diagnostics/alert-rules/)
in the fleet's rule set, marked **Default**. You can change a threshold or turn
one off, and the change is kept. They are removed only when the fleet stops
using automatic certificates, and added back if it starts again.
