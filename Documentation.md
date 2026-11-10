# Documentation

RRouter is one Rust binary with embedded SQLite and a compiled-in dashboard. Start with the
[README](Home) for install and the first request, then use this index.

## Deploy

| Guide | Use it for |
| --- | --- |
| [Deployment overview](Deployment-Overview) | Choosing a method, ports, volumes, the single-writer rule |
| [Docker](Docker) | Image, Compose, volumes, health checks, multi-arch |
| [Kubernetes](Kubernetes) | Raw manifests, PVC, probes, Ingress auth |
| [Helm](Helm) | Chart install, values, secrets, Ingress, upgrades |
| [systemd](systemd) | A single-node host install |
| [Operations](Operations) | Exposure, TLS, backups, upgrades, troubleshooting, monitoring |
| [Configuration](Configuration) | Every environment variable and precedence rule |

## Use

| Guide | Use it for |
| --- | --- |
| [API](API) | Endpoints, dialects, usage queries |
| [Routing](Routing) | Aliases, combos, strategies, breakers, preferred providers |
| [Models](Models) | Registry, custom models, disabled models, provider coverage |
| [Model presets](Model-Presets) | Saved layouts, reorder/hide, revision conflicts |
| [Keys and limits](Keys-and-Limits) | Key limits, teams, guardrails, PII redaction |
| [Caching](Caching) | Exact cache, semantic cache, prompt-cache preservation |
| [Providers](Providers) | OAuth/API-key support, endpoints, Antigravity |
| [Observability](Observability) | Request IDs, metrics, traces, dashboard/Activity/Logs |
| [Security](Security) | Encryption, admin gate, accounts, audit |
| [Updates](Updates) | Update checks, deployment-specific upgrade commands |

## Develop

| Guide | Use it for |
| --- | --- |
| [Architecture](Architecture) | Crates and request flow |
| [Development](Development) | Build, dashboard dev server, tests, release checks |
| [Releases](Releases) | Tagging, release assets, Docker manifests |
| [Events](Events) | Webhook event vocabulary and delivery |
| [Guardrails](Guardrails) | Policy semantics and limits |
| [Telemetry](Telemetry) | OTLP/HTTP spans and sampling |
| [Roadmap](Roadmap) | Status and planned work |


---
*Generated from [`docs/README.md`](https://github.com/centopw/RRouter/blob/main/docs/README.md) — edit it there, not in the wiki.*
