> 📖 **Original article:** [MinIO in Production: Distributed Mode, Erasure Coding, Lifecycle](https://www.valtersit.com/guides/storage/minio-in-production-distributed-mode-erasure-coding-lifecycle/)
> *Mirror of the full guide published on [valtersit.com](https://www.valtersit.com)*

---

# MinIO in Production: Distributed Mode, Erasure Coding, and Lifecycle Policies

The ticket said "we need S3-compatible storage." Three weeks later someone had `minio server /data` running on a VM in the dev cluster, pointed the production uploader at it, and went to lunch. Six months after that, an intern ran `rm -rf` on the wrong directory and 400GB of customer attachments evaporated — no versioning, no erasure coding, no backup, no alert. The postmortem ran four pages and the only actionable item was "enable backups."

This guide is for SREs and platform engineers who've been handed that ticket and told to make it work *properly*. By the end you'll know how to size a distributed cluster, do the erasure coding math without lying to your capacity spreadsheet, write lifecycle policies that actually fire, and build a monitoring and upgrade story that doesn't require heroics at 3AM. We skip the Kubernetes operator hand-holding and the "just use the Helm chart" cargo cult — this is about understanding what you're deploying.

The thesis is simple: MinIO is a storage system, not a magic S3 button. Treat it like Ceph's easier cousin, not like `minio server /data`.

:::note[TL;DR]
- **Minimum viable production**: 4 nodes × 4 drives, EC:4, 10GbE, chrony, Prometheus scraping.
- **Erasure coding is not backup**: EC:4 on 16 drives gives you 12 data + 4 parity = 75% usable, tolerates 4 drive failures. It does not survive `mc rm --recursive --force`.
- **Lifecycle policies only fire if versioning is enabled and noncurrent rules exist** — set `AbortIncompleteMultipartUpload` on every bucket, always.
- **Replication is not backup.** `mc mirror` to a second cluster is the boring, correct answer.
:::

**Prerequisites:** MinIO `RELEASE.2024-XX-XX` or later (check the release notes for the exact tag you pin), the `mc` client at a matching version, four hosts with at least four dedicated data drives each, `chrony` running on all of them, and a Prometheus instance you control.

---

## 1. Why Single-Node MinIO Is Not Production

Single-node MinIO is a fine development tool and a catastrophic production choice. The failure modes are documented, but nobody reads them until after the first incident.

The disk fills and writes fail at the S3 layer with `XMinioStorageFull` — but only after the client retries, and only if the client checks the error code. The application typically doesn't. There's no parity, so a single bad sector on a single drive is unrecoverable data loss. The backup story becomes "rsync the data dir," which copies the on-disk format *while MinIO is writing to it* and produces a corrupt restore nine times out of ten.

Here's what the bad version looks like — you've seen it:

```bash
# DO NOT DO THIS IN PRODUCTION
# This gives you: one drive, no erasure coding, no parity, no HA.
# A single disk failure = permanent data loss. A full disk = silent write failures.
minio server /data
```

The minimum viable production topology is **4 nodes × 4 drives = 16 drives**. Why four nodes and not two? Quorum math. Distributed MinIO needs `(N/2 + 1)` drives for writes; with two nodes you have no tolerance for a full node outage without losing quorum on some erasure sets, and split-brain scenarios during network partitions get ugly fast. Four nodes gives you real fault tolerance.

---

> **⚠️ TRUNCATED** — This is a shortened mirror.
> Full guide (with all configs, diagrams and examples): **[https://www.valtersit.com/guides/storage/minio-in-production-distributed-mode-erasure-coding-lifecycle/](https://www.valtersit.com/guides/storage/minio-in-production-distributed-mode-erasure-coding-lifecycle/)**
