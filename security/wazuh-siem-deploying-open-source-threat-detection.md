> 📖 **Original article:** [Wazuh SIEM: Deploying Open Source Threat Detection](https://www.valtersit.com/guides/security/wazuh-siem-deploying-open-source-threat-detection/)
> *Mirror of the full guide published on [valtersit.com](https://www.valtersit.com)*

---

You don't need a $200k/year SIEM to detect a compromised host. You need someone who actually reads alerts. Wazuh is the agent-based open source stack that gets you 80% of the way there — host intrusion detection, log analysis, file integrity monitoring, SCA compliance checks, and vulnerability detection — without a procurement cycle. What it is *not* is a magic box. It is not a full SOAR, it does not replace your EDR, and it will absolutely drown you in noise if you deploy it the way the quickstart tells you to.

This guide is for sysadmins, security engineers, and DevOps folks running 10–5000 endpoints with no dedicated security headcount to spare. You already know Linux, you already know your way around a firewall, and you're tired of Splunk licensing quotes. By the end you'll have a working manager/agent deployment, TLS on every hop, tuned rules that don't page you at 3 AM for a cron job, and alerting that routes to humans who can act on it.

:::note[TL;DR]
- **Don't collapse the stack in production.** Split manager, indexer, and dashboard unless you enjoy single points of failure.
- **Tune rules before you trust alerts.** The default ruleset ships ~3000 rules enabled and will generate noise from minute one.
- **TLS everywhere, certs rotated on a schedule.** Shared self-signed certs are a lab artifact, not a production default.
- **Monitor the monitor.** If the manager dies silently, you are blind and nobody notices until the incident review.
:::

## Prerequisites

Before you start, you need:

- A Linux host (Ubuntu 22.04/24.04 or RHEL/Rocky 8/9 are the well-trodden paths) with root or sudo.
- 8+ GB RAM for a lab manager, 32+ GB for a production manager + indexer on separate hosts.
- Working DNS for the manager hostname — agents will resolve it and you'll regret IPs later.
- Outbound HTTPS from agents to the manager on 1514/tcp and 1515/tcp for enrollment.
- An Ansible control node if you're managing more than about 20 agents, because manual enrollment at scale is a waste of your life.
- A place to send alerts (Slack webhook, PagerDuty service key, or an email relay).

## Why Wazuh, and When You Shouldn't Bother

The honest pitch: Wazuh gives you host-level telemetry and rule-based detection with a rule ecosystem that's been evolving since the OSSEC days. The dishonest pitch is "free Splunk." It is not free. It costs you hardware, storage, an owner, and a tuning budget. I've watched a team "save money" by replacing a commercial SIEM with Wazuh and then burn 40 hours a week writing and suppressing rules for six months. That's not a win — that's a second job you didn't budget for.

Here's the comparison that actually matters:

---

> **⚠️ TRUNCATED** — This is a shortened mirror.
> Full guide (with all configs, diagrams and examples): **[https://www.valtersit.com/guides/security/wazuh-siem-deploying-open-source-threat-detection/](https://www.valtersit.com/guides/security/wazuh-siem-deploying-open-source-threat-detection/)**
