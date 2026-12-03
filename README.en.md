# dsh-overwatch

[![ci](https://github.com/AiLunSin/dsh-overwatch/actions/workflows/ci.yml/badge.svg)](https://github.com/AiLunSin/dsh-overwatch/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/@ailunsin/dsh-overwatch?label=npm)](https://www.npmjs.com/package/@ailunsin/dsh-overwatch)
[![release](https://img.shields.io/github/v/release/AiLunSin/dsh-overwatch?include_prereleases&label=release)](https://github.com/AiLunSin/dsh-overwatch/releases)
[![dsh](https://img.shields.io/badge/dsh-0.2.2--rc.3-4f46e5.svg)](./docs/compatibility.md)
[![node](https://img.shields.io/badge/node-%3E%3D22-339933.svg)](./package.json)
[![tests](https://img.shields.io/badge/tests-164-2ea44f.svg)](README.en.md#verify)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

[简体中文](./README.md) | English

> **Two-layer supervision for DSH swarms: a model-free hard guard, a tool-restricted watch officer, and a hash-chained evidence ledger.**
>
> *The model may judge but never act; hard limits never depend on a model; no evidence, no action.*

**Status**: bundle `1.0.1`, M0–M4 release candidate. npm `1.0.0` is published; `1.0.1` waits on the account holder's OTP. 164 tests. Verified on real DSH `0.2.2-rc.3`: M0–M3 capability probes, eight incident-scenario regressions, one real DeepSeek watch wake (9,958 tokens, PASS), the full A/B/C comparison (27/27, 9 wakes, 135,346 tokens / ¥2.1655), and real `dsh-swarm` I-5/6/7 (3/3 PASS).

In `supervised` formation, the first L2+ case lazily starts a subagent that can **only read case cards and fetch evidence**. It submits a structured decision; code validates, authorizes, executes, verifies, and records it. Budget 80/95/100% and event-stream gaps stay with the deterministic Guard, never the model.

![Overwatch: swarm events pass through the hard guard and watch officer into a hash-chained evidence ledger](./docs/preview.svg)

## What it solves

A swarm can start many agents, but nobody is on duty when it goes wrong, and afterwards nobody can say who intervened when. Overwatch splits supervision three ways:

- **Code decides what code can decide** — budget, wall clock, event-stream integrity → deterministic Guard, zero model calls.
- **The model judges under restraint** — L2+ cases → a watch officer with exactly three tools (`watch_case`, `watch_evidence`, `watch_decide`). It cannot edit, merge, or write code.
- **Humans sign what humans must sign** — `requiresHuman` enters a durable approval queue with a one-time token; approval replays the original decision verbatim.

## Should you install it

| Your situation | Verdict |
|---|---|
| Running `dsh-swarm` and afraid of burning the budget | **Install `guard`.** Budget tiers, wall clock, event gaps — all model-free |
| You want a model to read cases and judge, without hands | **Install `supervised`.** Three tools, nothing else |
| You need to prove later why a pause or throttle happened | **Install.** Single-writer `watch.jsonl`, SHA-256 chain, external anchors |
| Single agent, no swarm | **Not needed.** No upstream port; you only get `source_unavailable` |
| You want it to fix bugs or merge branches | **Out of scope.** The watch officer has no swarm/fs/bash/subagent tools |
| You want a 100% no-overspend guarantee | **Impossible.** The bound is `B + S` (S ≤ 5% of B), and only while supervision is alive |

## How the two layers split work

| Layer | Responsibility |
| --- | --- |
| **Guard** | Deterministic, model-free: throttle at 80% budget, hard pause at 95%, abort at 100%, abort on a swarm event gap. |
| **Watch** | One lazy, tool-restricted child agent for L2+ cases; it proposes, the executor validates/authorizes/acts/verifies. |
| **Evidence** | Per-run `watch.jsonl` with a SHA-256 chain, materialized cases, shift handover, restore intent/result records. |

The watch officer never sees `bash`, `write`, `subagent`, `swarm_*` or merge tools. Restrictions are applied synchronously in the serial `agent/created` listener and re-applied on cold resume.

## Install

`@ailunsin/dsh-overwatch@1.0.0` is on npm. DSH 0.2.2-rc.3 has no public plugin index, so package installs need a profile that can reach the registry:

```powershell
dsh plugin --profile ow add @ailunsin/dsh-overwatch@1.0.0
```

For development, install from a local directory:

```powershell
$env:DSH_HOME = "$env:TEMP\dsh-overwatch-try"
dsh --profile ow --from-default-profile web --dump-config
dsh plugin --profile ow add C:\path\to\dsh-overwatch
```

The panel appears in the sidebar as "Overwatch". `GET /overwatch/api/health` reports version, mode, chain state and source freshness.

![Watch room: budget, open cases, source freshness and log self-check](./docs/images/panel-room.png)

![Fish tank: checkpoints, the fishkeeper browser surface and the restore entry](./docs/images/panel-fish.png)

## Quickstart

```js
// root agent
watch_arm({ runId: 'swarm_xxx', mode: 'supervised' })
watch_status({ runId: 'swarm_xxx' })
watch_report({ runId: 'swarm_xxx' })
watch_disarm({ runId: 'swarm_xxx', reason: 'done' })
```

`supervised` requires the root agent, a write token, and `non-queen members + 1 <= maxActiveSubagents`. HTTP can arm only `guard`/`observe` because it has no agent tree. The watch officer wakes on the first L2+ case; later cases cold-resume the same child via `sendMessage`, so no subagent slot is held permanently.

Read-only endpoints:

```powershell
curl http://127.0.0.1:PORT/overwatch/api/runs/swarm_xxx
curl 'http://127.0.0.1:PORT/overwatch/api/runs/swarm_xxx/cases?state=open'
curl 'http://127.0.0.1:PORT/overwatch/api/runs/swarm_xxx/timeline?since=0'
curl http://127.0.0.1:PORT/overwatch/api/doctor
```

Key configuration (`examples/profile-patch.yml` has a full example):

```yaml
- id: dsh-overwatch
  config:
    mode: guard
    http: { token: change-me }
    ports: { swarmToken: change-me, origin: '' }
    fish: { dataDir: '' }          # default ~/.dsh/fishkeeper
    policy:
      autopilot: { pauseOnHardLimit: true, abortOnHardLimit: true }
```

## Verify

```powershell
npm test        # 164 tests incl. the eight incident scenarios
npm run lint
npm run m0      # capability probe
npm run m1      # M1/M3 web end-to-end (33 checks)
npm run m2      # M2 watch officer headless end-to-end (12 checks)
npm run m4:real # one real-model watch wake (account credentials, 80k cap)
npm run m4:abc  # full A/B/C: real watch officer, scripted swarm members (¥10 cap)
npm run m4:swarm # real dsh-swarm I-5/I-6/I-7 (no model cost)
npm run build:release
npm run smoke:install
```

See [docs/m4.md](./docs/m4.md) for the hardening matrix, the A/B/C and real-swarm results, and the remaining external gate (npm 1.0.1 OTP + tag/push).

## Boundaries

- A/B/C measures a real watch officer over a scripted swarm (no model-cost members); it is not a real-model worker productivity benchmark.
- Real dsh-swarm I-5/I-6/I-7 exercises the real market/review/gate/merge machinery with scripted worker edits, not model workers.
- `coach`/`throttle` text is recorded as a swarm `steer` event; upstream does not guarantee delivery to a member inbox.
- `pause` needs a human resume; `throttle` resumes only when overwatch paused.
- Human approval never overrides `observe`; under `guard`, model decisions remain rejected. One-time tokens appear once in the challenge response only.
- Fish data checkpoints/restores run in the browser; the Host is read-only and never stores fishkeeper confirm tokens.
- Total spend can reach `B + S` (S ≤ 5% of B) if overwatch crashes.
- The watch officer judges only: no code edits, no merges, no bug fixes.
- The panel's real-browser restore/keyboard/AX drill is recorded in `e2e/m4/browser/results/`; CI still runs only the offline tests.

## License

MIT

Contributions: see [CONTRIBUTING.md](./CONTRIBUTING.md). For security issues, use a private advisory as described in [SECURITY.md](./SECURITY.md).
