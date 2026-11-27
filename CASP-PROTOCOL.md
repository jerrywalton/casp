# CASP — Clean Architecture & SOLID Principles Protocol

**v0.1 — founded Nov 22, 2026.** Coined by Jerry Walton in a working session with Gemini (full log: `gemini-casp-founding-session-2026-11-22.pdf` in this project; session record in `turns/`). Jerry's ruling the same day: CASP is its own project — the methodology is to be written up as a book and brought forward as a standard.

CASP binds Clean Architecture and the SOLID Principles into a single named protocol with a compliance question — **"Is it CASP-compliant?"** — and extends the base with the operational mandates below. The base is industry canon (Clean Architecture: Robert C. Martin, 2017; SOLID: Martin's principles, acronym by Michael Feathers). The bundle, the name, and the operational extensions are Jerry's synthesis. Prior art note (checked Nov 22, 2026): nobody else uses CASP for this bundle; the bare letters are occupied elsewhere (the CASP protein-prediction competition; CompTIA's CASP+ security certification).

## 1. The verification checklist

| Pillar | Check |
|---|---|
| **CA — Clean Architecture** | Do all dependencies point inward? Is the core engine 100% independent of UIs, frameworks, and databases? |
| **S — Single Responsibility** | Does this module have exactly one reason to change, one conceptual task? |
| **O — Open/Closed** | Can a new variant or integration be added as new code without modifying this code? |
| **L — Liskov Substitution** | Do all implementations of the domain interfaces honor the contract, no surprises? |
| **I — Interface Segregation** | Are boundaries lean, split into minimal role-specific interfaces? |
| **D — Dependency Inversion** | Does the core domain own the interfaces that external adapters must implement? |

## 2. Layering

Three layers, dependencies pointing inward only:

- **Core Domain** — pure business logic, invariants, use cases. Stateless, deterministic; processes one unit of work perfectly and does not know how it is being run.
- **Interface Adapters** — gateways, checkpoint repositories, presenters, log adapters. They implement the ports the core owns.
- **Infrastructure Host & Runtime Effects** — everything about *how* the system runs: multi-threading, partitioning, batching, restartability, auth ingress. Runtime effects are classified as cross-cutting aspects or host orchestration; they never enter the core.

## 3. Where runtime effects live (the placement rule)

| Concern | Home | Why |
|---|---|---|
| Batching, partitioning, multi-threading | Infrastructure Host | Execution mechanics; the core stays stateless and synchronous |
| Checkpointing, restartability | Host, via adapters (e.g. an `ICheckpointRepository` port) | The core reports progress; an adapter persists it (SQLite, Redis, file) |
| Logging & metrics | Abstract diagnostic interfaces in every layer | The core emits semantic events; adapters write them (stdout, file, telemetry platform). Never couple the core to a concrete logging library |
| Authentication | Outermost ingress adapter | Tokens validated before the core; the core receives a plain context and asserts permission rules |
| Authorization | Core domain, on the validated context | Deterministic rule checks, no crypto or session handling |

## 4. The mandates (Jerry's checklist, from the founding session)

- Always best practices for the language and platform; always accepted patterns.
- Always vendor neutral, vendor agnostic; always modular — every external dependency behind a port the core owns.
- **Idempotency** — every inbound unit carries a unique business identifier; re-delivery is detected and skipped or served from the recorded result.
- **Undo** — domain actions carry compensating actions (Command/Memento), so a failed step can be reverted cleanly.
- **Audit trail, trace, replay** — state mutations are recorded to an immutable ledger by an adapter; history can be replayed in dry-run to reconstruct exact state.
- **Race conditions** — stateless core; locking lives at the repository layer.
- **Sleep / wake-from-sleep** — persistent checkpointing, heartbeats, reconnect back-off; on wake, the host re-verifies the ledger and resumes from the checkpoint.
- **Volumes & throughput** — design against explicit rates (per second / minute / hour / day); backpressure and chunked partitioning keep memory flat.

## 5. Latency profile & fallback topology

Performance is specified in four numbers: **minimum** latency (ideal path), **maximum** latency (the hard ceiling — defines timeouts and circuit-breaker trips), **sustained** throughput (the marathon — guides memory and backpressure tuning), **burst** capacity (the sprint — guides elastic limits and queue buffers).

On failure, degrade in tiers, without touching business rules: (1) retry with exponential backoff for transient errors; (2) graceful degradation — fall back to an alternative adapter behind the same interface (local replica, stale cache, lighter model); (3) circuit breaker trips, the payload goes to a dead-letter queue — immutable, auditable, replayable. Zero data loss.

## 6. Lifecycle interfaces (the operational plane)

A CASP system exposes four operational contracts, segregated from business use cases:

- **IVerifiable** — self-testing: on-demand verification of internal integrity and dependency connections (files writable, sockets reachable, keys valid) without executing production side-effects.
- **IMonitorable** — self-monitoring: the system computes and exposes its own vitals (latency, throughput, error rates) and heartbeats, instead of being scraped.
- **IRepairable** — self-repair: automated remediation before alarm — reinitialize a corrupted state file from snapshot, flush an overloaded cache, force-reconnect a stalled socket, purge a failing pathway.
- **ILifecycleController** — state shifts: `Drain()`, `Pause()`, `Resume()`, `Shutdown()`. The lifecycle state machine: **Active/Healthy → Out of Service/Draining** (stop accepting new work, finish the current batch, flush checkpoints) **→ Offline/Maintenance** (migrations, upgrades) **→ Live Upgrading** (new version self-verifies via IVerifiable, reads the last checkpoint, resumes) **→ Active**.

## 7. Relationship to Jerry's other work

- **CASP is the discipline; CLASP is an artifact built under it.** CASP governs how systems are constructed. CLASP (Control Layer for Agent Systems and Policy) is the agent control-layer harness — built to CASP, as is everything else in the shop: Bento Box, the job agent, the simulator.
- Correct-by-construction is the point: a CASP system is built so whole classes of failure have no home, rather than tested for continuously at runtime.
