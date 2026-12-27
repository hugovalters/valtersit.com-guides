> 📖 **Original article:** [GitHub Actions: Secure Your Copied Pipeline Code](https://www.valtersit.com/guides/gitlab/GitHub-Actions-Your-Pipeline-is-Only-as-Secure-as-the-Random-Code-You-Copied/)
> *Mirror of the full guide published on [valtersit.com](https://www.valtersit.com)*

---

The `actions/checkout@v4` line you copy-pasted from a Stack Overflow answer in 2021 is now a supply chain liability. In March 2025, the `tj-actions/changed-files` compromise burned through 23,000+ repositories in a single weekend — not because those teams were careless, but because they used a mutable tag like everyone else. The attacker rewrote the tag, pointed it at a malicious commit, and every workflow that referenced `@v45` (or whatever the moving version was) started exfiltrating secrets to a public gist.

GitHub Actions is a CI/CD system with a dependency graph nobody audits, a permissions model most people ignore, and a threat model that treats your secrets as a public resource. It is, functionally, a distributed remote code execution framework that you invited into your build environment and gave your AWS keys to.

This guide is for engineers who own pipelines and are tired of pretending "it's just CI." By the end, you'll know how to audit what you're actually running, lock it down, and stop being the next headline. Three things to fix today: pinning, `permissions:`, and OIDC.

:::note[TL;DR]
- **Pin every `uses:` to a full commit SHA.** Mutable tags (`@v4`, `@main`) are a supply chain attack vector, not a versioning convenience.
- **Set `permissions: \{\}` at the workflow top and grant per-job.** The default `GITHUB_TOKEN` scope is broader than you think, especially on older repos.
- **Replace long-lived cloud credentials with OIDC.** No secrets to leak means no secrets to rotate and no leak window.
- **`pull_request_target` + checking out PR head = remote code execution with your secrets.** Stop doing it.
- **Self-hosted runners are persistent by default.** They retain credentials, caches, and network access between jobs. Treat them as untrusted.
:::

## Prerequisites

- A GitHub organization or personal account with admin access to at least one repository
- `gh` CLI installed and authenticated (`gh auth login`)
- `jq` for JSON wrangling
- Optional but recommended: `pinact`, `zizmor`, and `actionlint` installed locally
- Familiarity with YAML and basic shell

## The Copy-Paste Threat Model — Why Your Pipeline Is a Target

Your CI runner has more privilege than most of your production servers. It has network egress, cloud credentials, npm and PyPI publish tokens, and frequently a path to production via deploy workflows. Attackers know this. The pipeline is the shortest path from "I found a typo in a README" to "I own your cloud account."

Consider what a minimal workflow actually exposes:

```yaml
name: ci
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    env:
      AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
      AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    steps:
      - uses: actions/checkout@v4
      - uses: some-random-org/build-helper@v2
      - run: npm install && npm test
```

That `some-random-org/build-helper@v2` line runs arbitrary code with your AWS keys in the environment. If that org gets compromised, or the maintainer decides to sell the repo, or the tag gets rewritten — your keys are gone. And the default `GITHUB_TOKEN` those steps receive is often broader than people realize:

```bash
# Inspect the effective token permissions for a workflow run
gh api /repos/OWNER/REPO/actions/runs/RUN_ID \
  --jq '.permissions // "default (repo-dependent)"'
```

---

> **⚠️ TRUNCATED** — This is a shortened mirror.
> Full guide (with all configs, diagrams and examples): **[https://www.valtersit.com/guides/gitlab/GitHub-Actions-Your-Pipeline-is-Only-as-Secure-as-the-Random-Code-You-Copied/](https://www.valtersit.com/guides/gitlab/GitHub-Actions-Your-Pipeline-is-Only-as-Secure-as-the-Random-Code-You-Copied/)**
