# GLOSSARY — CASP

- **CASP** — Clean Architecture & SOLID Principles Protocol. Jerry's engineering discipline: the bundle, run as a compliance protocol ("Is it CASP-compliant?"). Coined Nov 22, 2026. Not to be confused with the CASP protein-prediction competition or CompTIA's CASP+ certification — same letters, other fields.
- **CLASP** — Control Layer for Agent Systems and Policy. The agent control-layer harness (github.com/jerrywalton/clasp). An artifact *built under* CASP; CASP is the discipline, CLASP is a thing built to it.
- **Core Domain** — CASP's innermost layer: pure business logic, invariants, use cases. Stateless, deterministic, owns its interfaces.
- **Interface Adapters** — the middle layer: gateways, repositories, presenters, log adapters implementing the core's ports.
- **Infrastructure Host** — the outer layer and home of runtime effects: threading, partitioning, batching, restart, auth ingress.
- **The mandates** — Jerry's standing checklist: idiomatic best practices, accepted patterns, vendor neutrality, modularity, idempotency, undo, audit/trace/replay, race-condition and sleep/wake handling, explicit volume/throughput design.
- **Latency profile** — the four numbers: minimum, maximum (hard ceiling), sustained, burst.
- **Fallback topology** — the degradation tiers: retry with backoff → alternative adapter → circuit breaker + dead-letter queue.
- **Lifecycle interfaces** — the operational plane: IVerifiable (self-test), IMonitorable (self-monitor), IRepairable (self-repair), ILifecycleController (drain/pause/resume/shutdown; the Active → Draining → Offline → Upgrading state machine).
