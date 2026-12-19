<p align="center">
  <a href="https://z4j.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/z4jdev/.github/main/profile/assets/hero-dark.png">
      <img alt="z4j, the open-source control plane for Python task queues: Celery, RQ, Dramatiq, Huey, arq and taskiq in one dashboard" src="https://raw.githubusercontent.com/z4jdev/.github/main/profile/assets/hero-light.png" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://demo.z4j.dev"><b>Live demo</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://z4j.dev/docs/"><b>Documentation</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://z4j.dev"><b>Website</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/z4jdev/z4j"><b>Source</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://z4j.dev/docs/reference/changelog/"><b>Changelog</b></a>
</p>

<p align="center">
  <a href="https://pypi.org/project/z4j/"><img alt="PyPI" src="https://img.shields.io/pypi/v/z4j?label=pypi&color=2F5DF5"></a>
  <a href="https://pypi.org/project/z4j/"><img alt="Python" src="https://img.shields.io/pypi/pyversions/z4j?color=2F5DF5"></a>
  <a href="https://hub.docker.com/r/z4jdev/z4j"><img alt="Docker pulls" src="https://img.shields.io/docker/pulls/z4jdev/z4j?label=docker%20pulls&color=2F5DF5"></a>
  <a href="#license"><img alt="License" src="https://img.shields.io/badge/license-AGPL--3.0%20%2F%20Apache--2.0-19B394"></a>
  <a href="https://z4j.dev/docs/security/disclosure/"><img alt="Supply chain" src="https://img.shields.io/badge/supply%20chain-SBOM%20%2B%20cosign-19B394"></a>
</p>

<br>

**z4j is the open-source control plane for Python task queues.** One
dashboard, one API and one audit trail for the task engines you already
run: Celery, RQ, Dramatiq, Huey, arq and taskiq, side by side in the
same project. An agent per layer of your stack streams every task,
worker, queue and schedule event to a server you host, and carries
operator actions back. Self-hosted. No telemetry. Nothing to rewrite.

## Quick start

```bash
pip install z4j
z4j serve
```

Open **http://localhost:7700**. First boot mints the secrets, runs the
migrations and prints a one-time setup URL for the first admin. SQLite
and the dashboard are bundled in the wheel; no database server and no
npm install. For Docker, and for PostgreSQL when you want replicas,
partitioned history and full-text search, see the
[install guide](https://z4j.dev/docs/getting-started/install/). Switching the
database backend later does not move your data; the guide says exactly
what does and does not carry over.

Running containers? The signed multi-arch `z4jdev/z4j` image ships with
Compose stacks for SQLite and PostgreSQL
([Docker guide](https://z4j.dev/docs/guides/docker/)), and the Helm chart
installs it on Kubernetes
([Kubernetes guide](https://z4j.dev/docs/guides/kubernetes/)):

```bash
helm install z4j oci://ghcr.io/z4jdev/charts/z4j --namespace z4j --create-namespace
```

## What an operator gets

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>One control plane, six engines</h3>
      One project can run Celery, RQ and arq side by side. z4j renders the
      right badges per task, routes each action to the right adapter and
      keeps the audit log uniform.
    </td>
    <td width="50%" valign="top">
      <h3>Capability-aware controls</h3>
      Retry, cancel, bulk retry, purge, requeue dead-letter, restart worker,
      schedule CRUD and manual trigger, each run only where the connected
      adapter advertises it; z4j refuses the rest instead of faking them.
      Six engines do not have six identical feature sets, and the dashboard
      does not pretend they do.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Failure fingerprinting</h3>
      The same exception across runs, and across engines, collapses into
      one issue with an occurrence count and an open or recovered state.
    </td>
    <td width="50%" valign="top">
      <h3>Automation with the brakes built in</h3>
      Per-project rules that notify, retry or cancel on a task or scheduler
      trigger, each with a circuit breaker, a kill switch and a dry-run mode.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>An audit log you can verify</h3>
      Every privileged action lands on an HMAC-chained log with issuer,
      target, source IP, timestamp and result; <code>z4j audit verify</code>
      checks the chain offline. The threat model, and the boundary the chain
      does not cover, are published in the docs.
    </td>
    <td width="50%" valign="top">
      <h3>RBAC and MFA</h3>
      Four project-scoped roles (viewer, auditor, operator, admin), opt-in
      TOTP MFA with recovery codes, Argon2id passwords, signed session
      cookies, CSRF tokens and scoped API keys.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Reconciliation</h3>
      A background worker checks task state against the engine's own view
      where the engine exposes one, so a worker killed mid-task does not
      leave rows stuck on "running".
    </td>
    <td width="50%" valign="top">
      <h3>Notifications</h3>
      Email, Slack, Microsoft Teams, PagerDuty, Discord, Telegram and
      webhooks, with severity-aware subscriptions, cooldown and mute.
    </td>
  </tr>
</table>

## A look inside

<a href="https://demo.z4j.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/z4jdev/.github/main/profile/assets/shot-overview-dark.png">
    <img alt="Project overview in the z4j dashboard: tasks, failure rate, agents and workers, tasks by state, schedules needing attention and recent tasks" src="https://raw.githubusercontent.com/z4jdev/.github/main/profile/assets/shot-overview-light.png" width="100%">
  </picture>
</a>

<table>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/z4jdev/.github/main/profile/assets/shot-task-detail-dark.png">
        <img alt="A failed task with its traceback and the retry, cancel and rate limit actions" src="https://raw.githubusercontent.com/z4jdev/.github/main/profile/assets/shot-task-detail-light.png" width="100%">
      </picture>
      <b>Investigate a failure.</b> The traceback, the runtime and the
      actions the engine supports, on one page.
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/z4jdev/.github/main/profile/assets/shot-issues-dark.png">
        <img alt="Recurring failures grouped into issues with occurrence counts" src="https://raw.githubusercontent.com/z4jdev/.github/main/profile/assets/shot-issues-light.png" width="100%">
      </picture>
      <b>See the pattern.</b> Recurring failures grouped into issues across
      runs and engines.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/z4jdev/.github/main/profile/assets/shot-schedules-dark.png">
        <img alt="Schedules with expressions, next run, recent run history and a misfire warning" src="https://raw.githubusercontent.com/z4jdev/.github/main/profile/assets/shot-schedules-light.png" width="100%">
      </picture>
      <b>Own your schedules.</b> Recent runs, health and misfires next to
      the controls.
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/z4jdev/.github/main/profile/assets/shot-audit-dark.png">
        <img alt="The audit log: action, target, outcome, source IP and time" src="https://raw.githubusercontent.com/z4jdev/.github/main/profile/assets/shot-audit-light.png" width="100%">
      </picture>
      <b>Answer "who did what".</b> Every privileged action, allowed or
      denied, on the audit log.
    </td>
  </tr>
</table>

[**demo.z4j.dev**](https://demo.z4j.dev) is the dashboard running in your
browser against sample data. One click on the pre-filled login lands you
in a populated control plane with four sample projects, including a
Django + Celery project
with a live incident (a failing schedule, an alert firing, a worker
offline) and a mixed-engine project driven by z4j-scheduler.
It is a navigable preview, not a sandbox: mutations are blocked, no real
backend is connected, and a refresh resets it.

## How it fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/z4jdev/.github/main/profile/assets/architecture-dark.png">
  <img alt="Architecture: application agents connect outbound to the z4j control plane, z4j-scheduler submits fires over gRPC with mutual TLS, history lives in SQLite or PostgreSQL, operators use the dashboard and REST API, notifications go to email, Slack, Microsoft Teams, PagerDuty, Discord, Telegram and webhooks" src="https://raw.githubusercontent.com/z4jdev/.github/main/profile/assets/architecture-light.png" width="100%">
</picture>

[**z4j**](https://github.com/z4jdev/z4j) is the main application:
server, dashboard, REST API, rule engine, audit log. One deployment per
environment: a single process on SQLite, several worker processes or
replicas on PostgreSQL. Agents connect outbound over an HMAC-signed
WebSocket; the dashboard surfaces every task, worker, queue and schedule
event and exposes the operator controls. Agents initiate every
connection, so z4j never needs a route into your application network.

```bash
pip install z4j                  # SQLite, single process
pip install 'z4j[postgres]'      # PostgreSQL driver for a replicated install
z4j serve
```

## Engines we support

Six Python task engines, all first-class. Mix them within a project.

| Engine | Adapter | Native scheduler companion | Notes |
|---|---|---|---|
| **Celery** | [z4j-celery](https://github.com/z4jdev/z4j-celery) | [z4j-celerybeat](https://github.com/z4jdev/z4j-celerybeat) | Widest coverage: pool restart through Celery's own control channel, per-worker task rate limits. |
| **RQ** | [z4j-rq](https://github.com/z4jdev/z4j-rq) | [z4j-rqscheduler](https://github.com/z4jdev/z4j-rqscheduler) | Redis-backed; Django and Flask both first-class. |
| **Dramatiq** | [z4j-dramatiq](https://github.com/z4jdev/z4j-dramatiq) | (no upstream scheduler; use z4j-scheduler) | Middleware-based capture, no decorator changes to your actors. |
| **Huey** | [z4j-huey](https://github.com/z4jdev/z4j-huey) | [z4j-hueyperiodic](https://github.com/z4jdev/z4j-hueyperiodic) | Huey 2.4 and later, on Huey 2 and Huey 3. |
| **arq** | [z4j-arq](https://github.com/z4jdev/z4j-arq) | [z4j-arqcron](https://github.com/z4jdev/z4j-arqcron) | Async-native; the common pairing with FastAPI. |
| **taskiq** | [z4j-taskiq](https://github.com/z4jdev/z4j-taskiq) | [z4j-taskiqscheduler](https://github.com/z4jdev/z4j-taskiqscheduler) | Async-native; middleware hooks. |

Applications that schedule with APScheduler use
[z4j-apscheduler](https://github.com/z4jdev/z4j-apscheduler).

Each adapter streams task lifecycle events to z4j and accepts operator
actions back over the same WebSocket. All Apache-2.0. The exact action
matrix per engine is on [z4j.dev](https://z4j.dev/engines).

The native scheduler integrations surface schedules from your existing
scheduler so you can see them on the dashboard alongside tasks. Supported
producers can expose dashboard create, edit, pause, resume, delete and
manual-run controls alongside their observed schedules. Each control
requires the producer setup documented by its adapter and its advertised
capability; the native scheduler continues to execute the schedules.
Code-defined sources use durable overrides rather than rewriting
application files.

## z4j-scheduler: one scheduler for every engine

[**z4j-scheduler**](https://github.com/z4jdev/z4j-scheduler) is z4j's
own scheduler. Worth a closer look if you run more than one engine, want
to edit schedules without a daemon restart, or need a record of who
changed what.

- **Engine-agnostic.** One process drives all six engines. A project
  running Celery for older services and arq for a FastAPI rewrite uses
  one scheduler for both.
- **Live editing.** Schedules live in z4j's database. Create, edit,
  pause, resume and delete from the dashboard, declarative config or the
  REST API. No daemon restart.
- **Audited.** Every schedule change (who, what, when, from where) lands
  on the same HMAC-chained log as z4j's other privileged actions.
- **Leader election.** Multiple instances against one PostgreSQL
  database race for an advisory lock; only the leader ticks, followers
  stay warm. Takeover has no fixed response-time promise, and HA does
  not make task execution exactly-once.
- **Catch-up you choose.** After an outage each schedule decides for
  itself: skip what it missed, fire one, or fire every slot it owes.
- **Importers and advisory exports.** Import from celery-beat,
  django-celery-beat, rq-scheduler, APScheduler jobstores, system cron,
  Huey periodic tasks, arq cron jobs or taskiq schedule labels, with a
  diff you can verify before cutover. Exports for Celery, RQ,
  APScheduler, cron, Huey, arq and taskiq are advisory: you review and
  apply the generated file yourself. Dramatiq has no native scheduler
  to import from or export to.
- **Cron, interval, one-shot and solar triggers.** IANA zones are
  validated; during a fall-back an ambiguous wall-clock slot is two
  distinct instants and z4j fires once at each.

```bash
pip install 'z4j-scheduler[celery-import]'
z4j-scheduler import --from celery --celery-app myapp.celery:app --project myproject
# pass the brain URL with --brain-url (default http://localhost:7700); the
# token comes from Z4J_SCHEDULER_BRAIN_API_TOKEN or --api-token-file
```

Full comparison with celery-beat, django-celery-beat, rq-scheduler,
APScheduler and cron, including where those remain the right choice:
[z4j.dev/docs/schedulers/z4j-scheduler/](https://z4j.dev/docs/schedulers/z4j-scheduler/).

## Framework integrations and foundations

One package per web framework. Each adapter registers the engines whose
native handles you configure (Django discovers a configured Celery app;
Flask and FastAPI take the engine handles you configure or pass), so
cross-stack combinations such as Flask + RQ or FastAPI + arq are supported.

| Package | What it is |
|---|---|
| [**z4j-django**](https://github.com/z4jdev/z4j-django) | An AppConfig integration; the agent starts when Django boots. |
| [**z4j-flask**](https://github.com/z4jdev/z4j-flask) | The Flask extension pattern, initialised on your app. |
| [**z4j-fastapi**](https://github.com/z4jdev/z4j-fastapi) | A lifespan integration for async stacks. |
| [**z4j-bare**](https://github.com/z4jdev/z4j-bare) | The framework-free agent runtime for plain scripts, worker processes and custom services. |
| [**z4j-core**](https://github.com/z4jdev/z4j-core) | The shared SDK used by every agent and by the brain. Protocols, domain models, redaction, the signed envelope. No framework imports. |
| [**z4j**](https://github.com/z4jdev/z4j) | The flagship distribution. The brain, plus an extras catalogue for pulling in adapters: `pip install 'z4j[django,celery]'` resolves a coherent stack in one command, with version floors that keep every package on one line. |

Quickstarts for each: <https://z4j.dev/docs/getting-started/install/>.

## Security and supply chain

- **Self-hosted, no telemetry.** z4j runs on infrastructure you control
  and sends no unsolicited vendor telemetry. Optional Sentry and
  OpenTelemetry exporters send data only when an operator installs and
  configures them.
- **Verifiable audit trail.** The HMAC-chained audit log, the threat
  model and the boundary the chain does not cover are documented in the
  [threat model](https://z4j.dev/docs/security/threat-model/).
- **Release integrity.** Every PyPI release of every package has a
  CycloneDX SBOM attached to its GitHub Release. The `z4jdev/z4j` image
  is signed keylessly with cosign and carries build provenance and an
  SPDX SBOM attestation, and each published Helm chart digest is signed.
  The verify commands are in the
  [disclosure policy](https://z4j.dev/docs/security/disclosure/).
- **Reporting a vulnerability.** Email `security@z4j.com`; the same
  policy page covers scope, safe harbor and the response timeline.

## License

Split on purpose, not by accident.

- **z4j** (the central process you run in your infrastructure) is
  [**AGPL-3.0-or-later**](https://www.gnu.org/licenses/agpl-3.0.html).
  You can self-host, modify and redistribute. If you run a modified copy
  as a network service, publish your modifications under the same
  license. If that is incompatible with your policy, a commercial license
  is available: `licensing@z4j.com`.
- **All agent and scheduler packages** (engine adapters, framework
  integrations, foundations and z4j-scheduler) are
  [**Apache-2.0**](https://www.apache.org/licenses/LICENSE-2.0).
  Integrating z4j into a proprietary application does **not** subject
  your application to the AGPL.

## Project status

The ecosystem ships 19 active PyPI packages cross-versioned to one
release line, plus the frozen `z4j-brain` compatibility shim, which stays
at its legacy version and is not part of the release wave. Floors in
every package's pyproject keep mixed installs coherent. The badge at the
top of this page shows the current release; the release history is at
[z4j.dev/docs/reference/changelog/](https://z4j.dev/docs/reference/changelog/).
