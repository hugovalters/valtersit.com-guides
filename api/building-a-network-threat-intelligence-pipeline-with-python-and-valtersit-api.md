> 📖 **Original article:** [Building a Network Threat Intelligence Pipeline with Python and ValtersIT API](https://www.valtersit.com/guides/api/building-a-network-threat-intelligence-pipeline-with-python-and-valtersit-api/)
> *Mirror of the full guide published on [valtersit.com](https://www.valtersit.com)*

---

&#x26A1;
    
      Founding Member &#x2014; Standard &#x20AC;19/mo &#xB7; Pro &#x20AC;65/mo &#xB7; Locked for life
      &#x20AC;10/mo off forever &#xB7; Ends 31 Dec 2026 &#xB7; Free sandbox: vit_sandbox_free_demo_key_2026
    
    See Pricing &#x2192;
  


Most security teams do not have a threat intelligence problem — they have a plumbing problem. You already know that CVE-2026-1234 matters, that CISA added something to the KEV catalogue this morning, and that a handful of IPs on your perimeter log are actively scanning for the exact bug you patched last Tuesday. What you do not have is a reliable, low-friction way to move that knowledge from a dozen upstream feeds into the tools your sysadmins and SecOps engineers actually look at: your SIEM, your ticketing system, your asset inventory, your runbooks.

This article walks through building that plumbing in Python. We will pull CVE data, CVSS vectors, EPSS exploitation probability, embedded Nuclei detection templates, and a live threat-IP feed from the ValtersIT API, then turn it into something useful: an enriched alert pipeline that answers "is this vulnerability being exploited right now, and does it touch anything I own?" That is the difference between a vulnerability management programme and a spreadsheet with anxiety.

## TL;DR

- Build a small Python pipeline that pulls CVE records from the ValtersIT API (`https://api.valtersit.com/v1`), enriches them with CVSS, EPSS, CISA KEV status, and embedded Nuclei templates, then correlates against your asset list.
- Cross-reference a live threat-IP feed against your firewall or proxy logs to catch active exploitation attempts, not just theoretical exposure.
- Use the `change_feed` and `pending_fields` endpoints to poll incrementally instead of hammering the API with full refreshes — this is how you keep a pipeline cheap and fast.
- Start with the free sandbox key `vit_sandbox_free_demo_key_2026` — no signup, no credit card, no excuses.
- Everything below is runnable Python 3.10+ using only `requests` and the standard library.

## Getting Started in 30 Seconds

You do not need an account to start building. The sandbox key works immediately:

```bash
export VALTERSIT_API_KEY="vit_sandbox_free_demo_key_2026"
export VALTERSIT_BASE_URL="https://api.valtersit.com/v1"
```

Now confirm the API is alive and see the shape of a CVE record:

```python
# smoke_test.py — verify connectivity and inspect a CVE record shape
import os
import json
import requests

BASE = os.environ.get("VALTERSIT_BASE_URL", "https://api.valtersit.com/v1")
KEY = os.environ.get("VALTERSIT_API_KEY", "vit_sandbox_free_demo_key_2026")

resp = requests.get(
    f"{BASE}/cve/CVE-2024-3400",  # a well-known, heavily exploited CVE
    headers={"Authorization": f"Bearer {KEY}"},
    timeout=15,
)
resp.raise_for_status()
record = resp.json()

# Print the fields that matter for a triage pipeline
for field in ("id", "cvss", "epss", "kev", "detection", "references"):
    print(field, "->", json.dumps(record.get(field), indent=2)[:300])
```

If you get a JSON blob back with a CVSS vector, an EPSS score, and a `detection` block containing Nuclei template references, your environment is ready. Everything from here is just composition.

## Why a Pipeline Beats a Dashboard

Dashboards are where threat intelligence goes to be admired and ignored. A pipeline is where it goes to be acted upon. The distinction matters for three reasons.

---

> **⚠️ TRUNCATED** — This is a shortened mirror.
> Full guide (with all configs, diagrams and examples): **[https://www.valtersit.com/guides/api/building-a-network-threat-intelligence-pipeline-with-python-and-valtersit-api/](https://www.valtersit.com/guides/api/building-a-network-threat-intelligence-pipeline-with-python-and-valtersit-api/)**
