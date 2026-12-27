> 📖 **Original article:** [Terraform State: One Corrupted File to Bring Down Your Cloud](https://www.valtersit.com/guides/gitlab/Terraform_State-One_Corrupted_File_to_Bring_Down_Your_Entire_Cloud/)
> *Mirror of the full guide published on [valtersit.com](https://www.valtersit.com)*

---

# Terraform State: One Corrupted File to Bring Down Your Entire Cloud

A junior engineer on my team once ran `terraform apply` from his laptop against a shared S3 backend. No DynamoDB lock table — "we'll add it later." At the same time, a CI job kicked off an apply for a different change. Both processes read the same state, both wrote back, and the second writer won. The state now claimed that half the production VPC didn't exist. The next plan wanted to recreate the NAT gateways, the route tables, and — briefly, before we caught it — the production RDS instance. We spent six hours in a war room learning that a 4KB JSON file was the single point of failure for the entire company.

This guide is for platform engineers, SREs, and security engineers who already run Terraform in production and want to stop treating state like a text file. By the end you'll know how to pick a backend that won't betray you, enforce locking that actually holds, detect drift before it becomes an incident, and recover when someone (possibly you) deletes the bucket.

:::note[TL;DR]
- State is a production database that contains plaintext secrets. Encrypt it, version it, lock it, and restrict writes to CI.
- S3 + DynamoDB is still the pragmatic default on AWS; GCS and Azure Blob have native equivalents. Pick one and stop arguing.
- Locking is not optional. `force-unlock` without verifying no apply is running is how you get split-brain state.
- Schedule `terraform plan -detailed-exitcode` nightly. Treat exit code 2 as a drift signal, not a five-alarm fire.
- A backup you have never restored is a hope, not a backup. Test the restore path quarterly.
:::

## Prerequisites

- Terraform 1.5+ (backend semantics have been stable since 1.0, but `-detailed-exitcode` behavior and `import` blocks are worth having current)
- AWS CLI v2 configured with credentials that can read/write the state bucket
- A working understanding of HCL, providers, and workspaces
- Access to your CI system (GitHub Actions, GitLab CI, or equivalent)
- Read access to CloudTrail or your cloud provider's audit log

## Why State Is the Crown Jewel (And Why Everyone Treats It Like a Text File)

State maps every resource in your config to a real object in your cloud provider. Lose it and Terraform has no idea what exists — it will happily propose creating duplicates of every resource you already own. Worse, state contains secrets in plaintext: RDS passwords, API keys, TLS private keys, connection strings. Base64 is not encryption. If you've ever committed `terraform.tfstate` to a repo, assume every secret in it is compromised and rotate.

### What's Actually Inside a State File

The top-level structure is deceptively simple. Here's a trimmed example showing exactly why you should never commit this to git:

---

> **⚠️ TRUNCATED** — This is a shortened mirror.
> Full guide (with all configs, diagrams and examples): **[https://www.valtersit.com/guides/gitlab/Terraform_State-One_Corrupted_File_to_Bring_Down_Your_Entire_Cloud/](https://www.valtersit.com/guides/gitlab/Terraform_State-One_Corrupted_File_to_Bring_Down_Your_Entire_Cloud/)**
