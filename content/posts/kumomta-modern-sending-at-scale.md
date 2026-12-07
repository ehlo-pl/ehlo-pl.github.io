+++
title = "KumoMTA on the corporate edge: sending external mail"
date = 2026-12-10T00:00:00Z
draft = true
tags = ["kumomta", "lua", "smtp", "bounces", "dkim", "dmarc", "week-20"]
categories = ["Modern Solutions"]
description = "KumoMTA as a send-only edge MTA, accepting from outside only non-delivery and feedback reports and relaying them to internal servers"
+++

## Why KumoMTA for sending, and who it is built for

- Design choice: KumoMTA only sends. It is not the MX for mailboxes and does not inbound filtering.
- The one exception: reports about mail it has sent (non-delivery reports and similar), relayed to internal servers.
- Say it early: the FAQ [Who is KumoMTA for?](https://docs.kumomta.com/faq/who_is_kumomta_for/) sends those below about 1 million messages per month to a more general-purpose MTA.
- License is Apache 2.0 ([preface](https://docs.kumomta.com/userguide/general/preface/)).
- Documented minimum is 4 CPU cores, 4 GB RAM and 20 GB of storage ([hardware](https://docs.kumomta.com/userguide/installation/hardware/)).

## Everything is Lua policy

- No configuration directives: behavior is written as event handlers in `init.lua`, with TOML helper files.
- Python fits around it: SMTP test client (`smtplib`) and reading the JSON logs.

## Topology

- Sending: internal servers and applications, then KumoMTA, then the recipient's MX.
- Returning: the remote side, then KumoMTA (MX of the return-path domain only), then an internal server.
- Normal inbound mail does not pass KumoMTA (diagram to draw).

## Sending external mail

- Who may relay: nobody by default. Either `relay_hosts` or SMTP AUTH, and an authenticated session still needs the policy to allow relaying (`get_listener_domain`).
- Submission in release `2026.09.29-b90d8bc1`: STARTTLS only, `AUTH PLAIN` only after STARTTLS.
- No automatic banning of failed sign-ins.
- Check both `MAIL FROM` and `From:` against the sender's allowed domains.
- Rate limit per account (`kumo.make_throttle`).
- [DKIM signing](https://docs.kumomta.com/userguide/configuration/dkim/) comes last, after every other change to the message.
- [Sending IPs, egress sources and pools](https://docs.kumomta.com/userguide/configuration/sendingips/): the EHLO name has to match the PTR record.
- [Traffic shaping](https://docs.kumomta.com/userguide/trafficshaping/).
- MTA-STS and DANE.
- Delivering through a smart host with [SMTP AUTH](https://docs.kumomta.com/userguide/operation/outbound_auth/).

> **NEEDS YOUR LAB:** run the sending policy and capture a submission session, the DKIM headers of a delivered message and a log record.

## Non-delivery reports and similar returns

There are two different ways a delivery failure shows up.

### Rejected during delivery

- The remote server refuses the message while KumoMTA is sending it. KumoMTA logs it, and [bounce classification](https://docs.kumomta.com/userguide/configuration/bounce/) adds a category.
- No DSN goes back to the internal sender by default. In this design the logs are enough, for now.
- [`kumo.generate_rfc3464_message`](https://docs.kumomta.com/reference/kumo/generate_rfc3464_message/) can build one (release `2025.10.06-5ec871ab` or later). The reference advises against it for a sending-focused setup, because of load and backscatter.

### Returned later (out-of-band) and feedback reports

- The remote server accepts the message and sends a report afterwards to the `MAIL FROM` address. Feedback reports (ARF) come from mailbox providers.
- A dedicated return-path domain, here `bounce.example.com`, with its MX on KumoMTA keeps this separate from normal mail.
- `log_oob` and `log_arf` take `Ignore`, `LogThenDrop` or `LogThenRelay` ([receiving inbound mail](https://docs.kumomta.com/faq/receiving_inbound_mail/), [domains](https://docs.kumomta.com/userguide/configuration/domains/)). Use the string, not `true`.
- `relay_to` stays off, so the domain is not opened for ordinary mail.

`listener_domains.toml`:

```toml
["bounce.example.com"]
log_oob = "LogThenRelay"
log_arf = "LogThenRelay"
```

Queue helper, pointing at the internal server so the MX lookup does not loop back to KumoMTA:

```toml
[queue.'bounce.example.com']
routing_domain = '[10.0.0.1]'
```

> **NEEDS YOUR LAB:** both snippets are put together from the documentation and not tested. Send a bounce, a feedback report and an ordinary message to the return-path domain, and check that only the first two reach the internal server.

## Running it in a container

- Image `ghcr.io/kumocorp/kumomta` ([Docker install](https://docs.kumomta.com/userguide/installation/docker/)); there is no major-version tag, so pin a dated release.
- Podman Quadlet, Traefik as TCP proxy with PROXY protocol v2, trusted only from the proxy address.
- Persistent spool and logs; keys and users as secrets.

> **NEEDS YOUR LAB:** container unit and proxy configuration as they really run, with `example.com` names.

## Operating it

- `kcli` for queues, bounces and suspensions.
- Local JSON logs and bounce classification.

> **NEEDS YOUR LAB:** `kcli queue-summary` output from a running instance.

## KumoMTA vs Postfix, ZoneMTA, or only Stalwart

- For low volume, a dedicated account per application on the existing mail server is simpler: bounces reach the sender and failed logins are banned (true for Stalwart).

---

**Preparation notes:**

Sources in the `stalwart-aio` repository (submission and sending only, never run so far, under `docs/`):

- `adr/0044-kumomta-submission-service.md`: decisions, product limits, alternatives.
- `deploy/kumomta/policy/init.lua` and `shaping.toml`: sending policy examples.
- `deploy/quadlet/optional/kumomta.container`, `deploy/traefik/optional/kumomta.yml`: container and proxy. The 768 MB memory limit is well below the documented minimum, mention it.
- `deploy/scripts/kumomta.sh`, `deploy/README.md` section 12.6: keys, users, tests.

Gaps:

- The lab does not receive reports yet. Port 25 on that host goes to Stalwart, so the return-path MX needs another address or another way in.
- The documentation does not say what happens to ordinary mail when only `log_oob` and `log_arf` are set.
- `log_oob = true` is described differently on the domains page and the FAQ.
- SparkPost heritage and the ZoneMTA comparison have no source yet.
- Metrics, webhooks and HTTP API pages not read yet; recheck exact syntax while writing.

Open questions:

- Which internal server gets the reports, and does a person or a script read them?
- DMARC aggregate reports are neither bounces nor feedback reports: keep their address on the normal mail server?
- Real lab hostnames or `example.com`?
