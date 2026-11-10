<p align="center"><img src="https://raw.githubusercontent.com/centopw/RRouter/main/docs/assets/readme/hero.png" alt="RRouter — one endpoint for every model"></p>

# RRouter

**One endpoint for every model, in one Rust binary.**

RRouter is a self-hosted AI gateway. Point Cursor, Cline, Codex CLI, Aider, or your own
backend at it, and it routes each request to whichever provider account you configured —
translating between OpenAI Chat, OpenAI Responses and Anthropic Messages on the way in and
out.

No Node runtime, no Redis, no external database, no telemetry by default. SQLite, the
encryption key material and the dashboard all live inside the binary and one data directory.

- **Single binary, embedded storage.** SQLite and the dashboard are compiled in.
- **Protocol translation, not a proxy.** Anthropic clients can talk to a Codex account, and
  OpenAI clients get OpenAI-shaped streams back.
- **Account failover.** Rate-limited or broken accounts are skipped; a per-account breaker
  half-opens to probe recovery. 429 cooldowns are scoped per model.
- **Secrets stay secret.** Provider credentials are AES-256-GCM at rest; gateway keys are
  SHA-256 hashes and printed once.
- **A real model registry.** Catalog, provider `/models`, models.dev metadata, custom rows,
  provider coverage, disabled models and preferred providers.
- **Smart quota auto-ping.** Warm Claude/Codex subscription windows on reset, on a schedule,
  or with usage-aware staggered resets across accounts.

## See it

<p align="center"><img src="https://raw.githubusercontent.com/centopw/RRouter/main/docs/assets/readme/flow.png" alt="Clients to RRouter to providers"></p>

<p align="center"><img src="https://raw.githubusercontent.com/centopw/RRouter/main/docs/assets/readme/features.png" alt="Protocol translation, failover, encrypted secrets, quota auto-ping"></p>

<p align="center"><img src="https://raw.githubusercontent.com/centopw/RRouter/main/docs/assets/readme/panel-observe.png" alt="Activity dashboard and Models registry"></p>
<p align="center"><img src="https://raw.githubusercontent.com/centopw/RRouter/main/docs/assets/readme/panel-access.png" alt="Providers and API Keys"></p>
<p align="center"><img src="https://raw.githubusercontent.com/centopw/RRouter/main/docs/assets/readme/panel-ops.png" alt="Evals and Webhooks"></p>
<p align="center"><img src="https://raw.githubusercontent.com/centopw/RRouter/main/docs/assets/readme/panel-mobile.png" alt="Responsive dashboard on mobile"></p>

## Install

One line, Linux or macOS. The installer resolves the latest release for your
OS/architecture, verifies its SHA-256 and installs to `/usr/local/bin` (or `~/.local/bin`):

```sh
curl -fsSL https://raw.githubusercontent.com/centopw/RRouter/main/install.sh | sh
```

Pin a release or choose a directory:

```sh
RROUTER_VERSION=v0.5.1 RROUTER_INSTALL_DIR="$HOME/bin" \
  sh -c "$(curl -fsSL https://raw.githubusercontent.com/centopw/RRouter/main/install.sh)"
```

`install.sh` downloads a published release; `v0.5.1` is the newest. From source:

```sh
git clone https://github.com/centopw/RRouter && cd RRouter
cargo build --release
./target/release/rrouter
# http://127.0.0.1:20128
```

The first visit asks for the **setup code printed in the terminal** (`Setup code: XXXX-XXXX`),
then creates the owner account and shows ten recovery codes. Store them: they are the only
password-reset path besides the local CLI.

## Deploy

| Method | Start | Guide |
| --- | --- | --- |
| Docker | `docker compose up -d` | [Docker](Docker) |
| Kubernetes | `kubectl apply -f deploy/k8s.yaml` | [Kubernetes](Kubernetes) |
| Helm | `helm install rrouter deploy/helm/rrouter -n rrouter --create-namespace` | [Helm](Helm) |
| systemd | install `deploy/rrouter.service` | [systemd](systemd) |
| Binary | run the release tarball | [Operations](Operations) |

All methods share one constraint: **one process per SQLite data directory**. Kubernetes and
Helm use one replica with `Recreate`. Back up the data directory, especially `master.key`.
Choose a method and read [Deployment overview](Deployment-Overview), then
[Operations](Operations) for exposure, TLS, backups, restore drills and upgrades.

## Quick start

<p align="center"><img src="https://raw.githubusercontent.com/centopw/RRouter/main/docs/assets/readme/quickstart.png" alt="Install, then point any client at RRouter"></p>

```sh
export ANTHROPIC_BASE_URL=http://127.0.0.1:20128
export ANTHROPIC_AUTH_TOKEN=sk-rr-...

curl -s localhost:20128/v1/chat/completions \
  -H "Authorization: Bearer sk-rr-..." \
  -H "Content-Type: application/json" \
  -d '{"model":"codex/gpt-5.6-luna","messages":[{"role":"user","content":"ping"}]}'
```

The same traffic works on `/v1/messages` and `/v1/responses`; the model string decides
where it goes, not the protocol.

## Documentation

| Read | For |
| --- | --- |
| [Docs index](Documentation) | Everything below in one map |
| [API](API) | Endpoints, dialects, usage queries |
| [Routing](Routing) | Aliases, combos, strategies, breakers, preferred providers |
| [Models](Models) | Registry, disabled models, provider coverage, preferred provider |
| [Keys and limits](Keys-and-Limits) | Limits, teams, guardrails, PII redaction |
| [Providers](Providers) | OAuth/API-key support, endpoints, Antigravity |
| [Caching](Caching) | Exact/semantic cache and prompt-cache preservation |
| [Observability](Observability) | Request IDs, metrics, traces, dashboard |
| [Security](Security) | Encryption, admin gate, accounts, audit |
| [Configuration](Configuration) | Every environment variable |
| [Updates](Updates) | Update checks and deployment-specific upgrades |
| [Architecture](Architecture) | Crates and request flow |
| [Development](Development) | Build, dashboard dev server, tests |

## At a glance

- **Inference:** `/v1/chat/completions`, `/v1/responses`, `/v1/messages`, `/v1/embeddings`,
  token counting, images, audio, rerank, files and batches when the provider declares them.
- **Model strings:** `provider/model`, aliases, `combo:<name>`; bare ids expand across
  connected providers.
- **Strategies:** priority, weighted, least-latency and cheapest; canary and provider policy
  are request-scoped.
- **Limits:** rpm, tpm, token/USD budgets, allowed models, expiry, team budgets, guardrails
  and PII redaction.
- **Ops:** `/health`, `/ready`, Prometheus `/metrics`, request/attempt traces, audit and
  signed webhooks.
- **Dashboard:** Activity, Logs, Playground, Models, Providers, Evals, Keys, Teams, Users,
  Aliases, Combos, Webhooks, Settings.

## Tests

```sh
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
./scripts/verify.sh
python3 scripts/e2e_smoke.py
python3 scripts/oauth_smoke.py
```

See [Development](Development) for dashboard dev, load tests and the offline
acceptance harnesses.

## License

MIT. Wire formats were re-derived from the providers' published APIs and observed behaviour.


---
*Generated from [`README.md`](https://github.com/centopw/RRouter/blob/main/README.md) — edit it there, not in the wiki.*
