> 📖 **Original article:** [The .env Delusion: Docker Env Vars Leak Secrets](https://www.valtersit.com/guides/kubernetes/The-env-Delusion-Why-Your-Docker-Environment-Variables-are-Leaking-Secrets/)
> *Mirror of the full guide published on [valtersit.com](https://www.valtersit.com)*

---

# The .env Delusion: Why Your Docker Environment Variables are Leaking Secrets

A few years back I got pulled into an incident review for a credential that had surfaced in a third-party scanner's feed. The token belonged to a payments integration. When we traced it back, it was sitting in the environment of a long-dead container on a shared build runner — a runner that four teams had SSH access to. The response from the owning team was immediate and confident: "It's fine, the container is internal-only." It was not fine. That token had been valid for eleven months, and the only reason we found it was that someone else's scanner was more thorough than our own.

Here's the thing I want you to internalize before you read another line: **environment variables are a transport mechanism, not a secret store.** Docker treats them as container metadata. Kubernetes treats them as pod spec fields. Every observability tool, crash reporter, and process inspector on the host treats them as readable configuration. The `.env` file was a convenience for local development. At some point, a lot of teams quietly promoted it to an architecture. It is not one.

This guide is for backend, SRE, and platform engineers who run `docker run --env-file .env` in production and believe the container boundary is a security boundary. By the end, you'll understand exactly where your secrets live, who can read them, and how to move to a model that survives an attacker with `docker inspect`.

:::note[TL;DR]
- Docker stores every env var in the daemon's container config on disk (`config.v2.json`) and in the process environment at `/proc/[pid]/environ` — both readable by root, the `docker` group, and anything with the socket.
- Seven common leak vectors: `docker inspect`, build args baked into layers, CI logs, crash reporters, child processes, Kubernetes etcd, and the `.env` file itself.
- The fix is not "no env vars" — it's "no secrets in env vars." Mount secrets as files on tmpfs and read them once at startup.
- Migration without credential rotation is theater. If it was ever in a `.env`, assume it's burned.
:::

## Prerequisites

- Docker Engine installed and access to a host where you can inspect containers (root or `docker` group membership).
- `jq` for parsing JSON output: `apt install jq` or `brew install jq`.
- Optional but recommended: a Kubernetes cluster you can experiment on, `kubectl`, and `gitleaks` for the detection section.
- Familiarity with `docker-compose` or Compose Spec files, and basic Linux process inspection.

## How Docker Actually Handles Environment Variables

This matters because most engineers picture env vars as ephemeral strings that exist only inside the container's memory. In reality they pass through at least four persistent stages, and every one of them is a place an attacker can read from.

### The lifecycle of an env var in a container

When you run `docker run --env DB_PASSWORD=hunter2`, the following happens:

1. The Docker **client** reads the value from your shell or `--env-file` and sends it to the daemon over the API socket.
2. The **daemon** stores the full container configuration — including the env array — in `/var/lib/docker/containers/[container-id]/config.v2.json`.
3. When the container starts, the runtime sets the value in the **process environment** of PID 1.
4. That value is visible at `/proc/[pid]/environ` for the lifetime of the process, and inherited by every child process.

---

> **⚠️ TRUNCATED** — This is a shortened mirror.
> Full guide (with all configs, diagrams and examples): **[https://www.valtersit.com/guides/kubernetes/The-env-Delusion-Why-Your-Docker-Environment-Variables-are-Leaking-Secrets/](https://www.valtersit.com/guides/kubernetes/The-env-Delusion-Why-Your-Docker-Environment-Variables-are-Leaking-Secrets/)**
