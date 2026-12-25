<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark-v2.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light-v2.svg">
  <img src="assets/banner-dark-v2.svg" alt="Indra Prasetya, Senior Software Engineer, AI infrastructure and cloud native engineering">
</picture>

# Indra Prasetya <img align="right" src="https://komarev.com/ghpvc/?username=prascli&style=flat-square&color=gray&label=views" alt="profile views">

### Senior Software Engineer | AI Infrastructure & Cloud Native Engineering

I am a software engineer focused on **Cloud Native infrastructure, AI model
serving, and DevSecOps**. Building software professionally since 2012, I spent
most of my career on enterprise backend and data-migration systems at
telecommunications scale (including customer data migration for Telkomsel,
Indonesia's largest mobile operator), and now focus on the platforms,
observability, and inference tooling that run modern AI workloads.

Day to day I work in **Go, Python, and TypeScript** on Linux, Docker,
Kubernetes, and PostgreSQL. At [Qansa Solusi Indonesia](https://www.qansa.id) I
build production systems and maintain our open-source tooling, including
[agentdiet](https://github.com/qansaid/agentdiet).

[Email](mailto:indra@qansa.id) |
[LinkedIn](https://www.linkedin.com/in/prascli/) |
[GitHub](https://github.com/prascli) |
[qansa.id](https://www.qansa.id) |
[agentdiet.qansa.web.id](https://agentdiet.qansa.web.id)

---

## Engineering focus

- **Cloud Native & Platform Engineering.** Container orchestration,
  observability, and declarative infrastructure across Kubernetes,
  OpenTelemetry, Prometheus, Grafana, and Terraform.
- **AI Infrastructure & Inference.** Model serving, CPU/GPU inference,
  memory optimization, and API compatibility (with upstream contributions to
  [NVIDIA/cudaq-pulse](https://github.com/NVIDIA/cudaq-pulse/pull/401) and
  [openkruise/agents](https://github.com/openkruise/agents/pull/1301)),
  alongside AI agent context optimization in
  [agentdiet](https://github.com/qansaid/agentdiet).
- **Enterprise Backend & Data Systems.** High-integrity services and migrations
  in Go, Python, TypeScript, and PostgreSQL where correctness and
  reconciliation matter.
- **Observability & DevSecOps.** Metrics, logs, and alerting with Prometheus,
  Loki, Promtail, and Grafana; security scanning, CI/CD checks, and runtime
  hardening.

---

## Expertise

**Languages.** Go, Python, TypeScript and Node.js, SQL (PostgreSQL), Bash.

**Cloud Native & Observability.** Docker and Compose, Kubernetes,
OpenTelemetry, Prometheus, Grafana, Loki, NGINX, GitHub Actions, Linux.

**AI Infrastructure & Security.** Model serving and inference benchmarking
(vLLM, llama.cpp), AI agent tooling, Kafka with TLS and SASL-SCRAM, static
analysis and CI security checks.

**Working knowledge.** Java and Spring Boot, from reviewed and tested changes
to a Spring Boot ERP codebase.

---

## Flagship projects

### [agentdiet](https://github.com/qansaid/agentdiet)

Every AI coding agent loads its instruction files before it reads your request:
`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `copilot-instructions.md`. Those files
are paid for on every call, and most repositories never measure them.

agentdiet is a single static Go binary that measures that cost, keeps always-on
context separate from on-demand material, detects verbatim and near-duplicate
guidance, and fails CI when the always-on figure grows. On a simulated
repository it measured 6,770 always-on tokens at grade C and 711 at grade A, an
89.5 percent reduction. No account, no API key, no network call.

Stack: Go, GitHub Actions, Next.js product site. MIT licensed.
[source](https://github.com/qansaid/agentdiet) |
[site](https://agentdiet.qansa.web.id) |
`go install github.com/qansaid/agentdiet@latest`

### [gha-bill](https://github.com/prascli/gha-bill)

CI bills arrive after the cost is committed. gha-bill reads the workflow files
already in a repository and reports cost per workflow, per month, before the
invoice exists.

The interesting part is modelling what GitHub actually charges: per-job minute
rounding, operating system multipliers, and matrix expansion, computed from
triggers and schedules with no API token. Python CLI with a test suite, and a
CI workflow that runs it.

Stack: Python, GitHub Actions, CodeQL.

### [consistency-nginx](https://github.com/prascli/consistency-nginx)

A cache cluster only works when the same key lands on the same node, or the hit
rate collapses. This project builds a working demonstration: an NGINX router
using consistent hashing in front of two cache nodes and a backend, with a
script that proves routing is stable across requests.

Stack: NGINX, Docker Compose, Makefile, Shell.

### Repository status

Facts about each flagship repository, refreshed from the GitHub API.

<!-- PROJECTS:START -->
| Project | Release | Commit | License |
| --- | --- | --- | --- |
| [agentdiet](https://github.com/qansaid/agentdiet) | v0.1.8 | 25 days ago | MIT |
| [gha-bill](https://github.com/prascli/gha-bill) | none | 48 days ago | MIT |
| [consistency-nginx](https://github.com/prascli/consistency-nginx) | none | 44 days ago | MIT |
<!-- PROJECTS:END -->

---

## Other repositories

[kafka-security-ssl-sasl](https://github.com/prascli/kafka-security-ssl-sasl)
and [kafka-monitoring](https://github.com/prascli/kafka-monitoring):
operating a Kafka cluster is two problems, proving a broker is healthy and
seeing what it is doing. The first is a health checker for brokers behind TLS
and SASL-SCRAM, with retries and webhook alerts when a broker fails. The second
is a Compose stack that collects metrics and logs with Prometheus, Loki and
Promtail and visualises them in Grafana. Both are complete and stable rather
than under active development.

[backend-wis-mulai-hidup](https://github.com/prascli/backend-wis-mulai-hidup):
backend for a wedding invitation platform, with invitation and theme modules,
wedding media, transactional email and Prisma migrations on PostgreSQL.
Node.js, Express, TypeScript.

---

## Open source contributions

Merged pull requests into repositories I do not own, including upstream work in
[NVIDIA/cudaq-pulse](https://github.com/NVIDIA/cudaq-pulse/pull/401) and
[openkruise/agents](https://github.com/openkruise/agents/pull/1301) (Alibaba),
alongside fixes across cloud-native, AI tooling, and developer infrastructure.

<!-- CONTRIBUTIONS:START -->
- **[draarivpatel-ui/prepdraw](https://github.com/draarivpatel-ui/prepdraw)**: 1 merged pull request, latest 2026-12-24
  - fix(copy): use singular second for a one-second grace period ([#36](https://github.com/draarivpatel-ui/prepdraw/pull/36), merged 2026-12-24)
- **[AnjalLLL/voxwire](https://github.com/AnjalLLL/voxwire)**: 1 merged pull request, latest 2026-12-23
  - fix(api): reject non-positive limit and days query parameters ([#69](https://github.com/AnjalLLL/voxwire/pull/69), merged 2026-12-23)
- **[omerdeb/nexguard](https://github.com/omerdeb/nexguard)**: 1 merged pull request, latest 2026-12-23
  - fix(deploy): add --help and --dry-run to kur.sh ([#52](https://github.com/omerdeb/nexguard/pull/52), merged 2026-12-23)
- **[betterlib/hono-feed](https://github.com/betterlib/hono-feed)**: 1 merged pull request, latest 2026-12-23
  - feat(atom): emit optional source id and updated (RFC 4287 §4.2.11) ([#235](https://github.com/betterlib/hono-feed/pull/235), merged 2026-12-23)
- **[d-kavinraja/openbridge](https://github.com/d-kavinraja/openbridge)**: 1 merged pull request, latest 2026-12-23
  - fix(proxy): treat non-stream JSON error bodies as failed attempts ([#210](https://github.com/d-kavinraja/openbridge/pull/210), merged 2026-12-23)
- **[pyrite-wiki/pyrite](https://github.com/pyrite-wiki/pyrite)**: 1 merged pull request, latest 2026-12-23
  - fix(storage): aggregate name and login in get_contributors grouped query ([#2694](https://github.com/pyrite-wiki/pyrite/pull/2694), merged 2026-12-23)
- **[orridian/osel](https://github.com/orridian/osel)**: 1 merged pull request, latest 2026-12-23
  - fix(compare): warn when both sides are the same run ([#109](https://github.com/orridian/osel/pull/109), merged 2026-12-23)
- **[nazarli-shabnam/clevis](https://github.com/nazarli-shabnam/clevis)**: 1 merged pull request, latest 2026-12-22
  - docs: add root npm ci to AGENTS.md setup and guardrail 5 ([#2112](https://github.com/nazarli-shabnam/clevis/pull/2112), merged 2026-12-22)
<!-- CONTRIBUTIONS:END -->

Also credited: [garrytan/gstack#4085](https://github.com/garrytan/gstack/pull/4085),
merged 2026-11-06, where my work appears as a `Co-authored-by` trailer on commit
[5e2964d](https://github.com/garrytan/gstack/commit/5e2964d). The pull request
belongs to the maintainer, so it does not appear in the generated list.

---

## Engineering practice

- **Measure the cost before optimising it.** Token budgets, CI spend and broker
  health all start as numbers nobody looked at.
- **Keep failures visible.** Services that report staleness, truncation and
  partial results are easier to operate than services that only report success.
- **Automate the repeatable part.** Migrations, releases and health checks
  should behave the same at 03:00 as they do on a laptop.
- **Write the documentation with the change.** A tool nobody can install is not
  shipped, which is why each repository above carries run and verify steps.
- **Prefer the smallest design that survives production.** Fewer moving parts
  means fewer things to get paged about.

---

## Current focus

- **Cloud Native & Platform Engineering (50%).** Deepening upstream work around
  Kubernetes, OpenTelemetry, and cloud-native observability.
- **AI Infrastructure (35%).** Model serving, CPU/GPU inference benchmarking,
  and distributed serving ecosystems (vLLM, llama.cpp), building on earlier
  contributions to NVIDIA and OpenKruise.
- **Cybersecurity & DevSecOps (15%).** Vulnerability scanning, detection rules,
  and CI/CD security checks.

---

## Activity

<!-- STATS:START -->
| Metric | Value |
| --- | --- |
| Contributions, last 12 months | 1,034 |
| Commits, last 12 months | 424 |
| Pull requests opened, last 12 months | 279 |
| Private contributions, last 12 months | 208 |
| Merged pull requests authored, all time | 193 in 87 repositories |
| Merged upstream, all time | 105 in 78 repositories |

_Refreshed 2026-12-24 from the GitHub API._
<!-- STATS:END -->

<a href="https://github.com/prascli">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=prascli&theme=dark&hide_border=true&short_numbers=true">
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=prascli&theme=default&hide_border=true&short_numbers=true">
    <img src="https://streak-stats.demolab.com?user=prascli&theme=dark&hide_border=true&short_numbers=true" alt="GitHub streak: total contributions, current streak and longest streak">
  </picture>
</a>

---

## Contact

- Email: [indra@qansa.id](mailto:indra@qansa.id)
- LinkedIn: [Indra Prasetya](https://www.linkedin.com/in/prascli/)
- GitHub: [@prascli](https://github.com/prascli)
- Company: [Qansa Solusi Indonesia](https://www.qansa.id)
- Product: [agentdiet.qansa.web.id](https://agentdiet.qansa.web.id)

Open to senior backend, AI infrastructure, and cloud-native platform engineering roles.
