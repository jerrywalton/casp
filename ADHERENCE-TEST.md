# CASP — Adherence Test

Directed by Jerry, Nov 26, 2026: "We want a test for adherence to [the]
standard." This spec is the teeth of the compliance standard (rollout
ladder rung 2) and the requirements document for the validation engine
(rung 3). Every check traces to a numbered section of `CASP-PROTOCOL.md`
v0.1. Nothing here checks anything the protocol does not mandate.

## The honesty rule

Adherence evidence comes in three classes, and the report never lets one
class impersonate another:

- **M — Mechanical.** A tool reads the code and artifacts and returns
  pass/fail. No judgment involved.
- **T — Test-witnessed.** Behavior proven by running the system: the test
  does the thing and observes the result.
- **A — Attested.** A judgment no tool can honestly automate. A named
  reviewer attests, with the mechanical evidence in front of them. The
  standard names these as attested so the mark never claims more than
  the evidence holds — transparency is a design property of CASP, not a
  slogan.

A system is **CASP-adherent** when every M check passes, every T check
passes, and every A item carries a named attestation. The adherence
report lists every check, its class, and its evidence. There is no
partial mark.

## Class M — mechanical checks

| # | Check | Protocol |
|---|---|---|
| M1 | Dependency direction: the import/dependency graph, mapped to the three layers, contains no edge from an inner layer to an outer one | §1 CA, §2 |
| M2 | Core purity: the Core Domain imports no UI, framework, database, logging-library, or vendor package | §1 CA, §2, §3 |
| M3 | Ports owned by the core: every external dependency of the core is an interface declared in the core; adapters implement core-owned interfaces, never the reverse | §1 D, §4 |
| M4 | Placement: authentication code exists only in the ingress adapter; authorization checks sit in the core on a validated context; no concrete logging library is referenced outside adapters | §3 |
| M5 | Interface segregation: every interface is role-specific and lean; no interface declares a method no implementer or client uses (dead-method scan) | §1 I |
| M6 | Idempotency surface: every inbound unit type carries a unique business identifier field | §4 |
| M7 | Lifecycle surface: the system exposes IVerifiable, IMonitorable, IRepairable, and ILifecycleController as declared contracts segregated from business use cases | §6 |
| M8 | Latency declaration: the four profile numbers (minimum, maximum, sustained, burst) are declared in the system's configuration or spec artifacts — an undeclared profile fails | §5 |

## Class T — test-witnessed checks

| # | Check | Protocol |
|---|---|---|
| T1 | Liskov contracts: for each domain interface, the same contract test suite runs against every implementation and passes against all of them, no surprises | §1 L |
| T2 | Idempotent re-delivery: deliver the same unit twice; exactly one effect, or the second delivery is served from the recorded result | §4 |
| T3 | Undo: execute a domain action, invoke its compensating action; state returns to the pre-action state | §4 |
| T4 | Replay: replay the audit ledger in dry-run; reconstructed state matches live state exactly | §4 |
| T5 | Fallback tiers: disable the primary adapter — the system degrades to the alternative adapter behind the same interface with business rules unchanged; force failure past the breaker — the payload lands in the dead-letter queue, immutable and replayable, zero data loss | §5 |
| T6 | Latency profile: measured minimum/maximum latency, sustained throughput, and burst capacity meet the four declared numbers (M8) | §5 |
| T7 | Sleep/wake: checkpoint, stop the host, wake it — the host re-verifies the ledger and resumes from the checkpoint, no unit lost or doubled | §4 |
| T8 | Lifecycle state machine: Drain() stops new work, finishes the current batch, flushes checkpoints; Pause/Resume/Shutdown behave per the state machine; a Live Upgrading version self-verifies via IVerifiable before resuming | §6 |
| T9 | IVerifiable honesty: run verification in production configuration; integrity and dependency checks report, and no production side-effect occurs | §6 |

## Class A — attested checks

| # | Check | Protocol |
|---|---|---|
| A1 | Single Responsibility: each module has one reason to change. Evidence supplied to the reviewer: module size and cohesion metrics, change-history coupling. The call is the reviewer's | §1 S |
| A2 | Open/Closed: new variants and integrations are added as new code. Evidence: the change history of the last several extensions, diffs shown. The call is the reviewer's | §1 O |

## What the validation engine is

The engine (rollout rung 3) is the tool that runs M1–M8 statically, drives
T1–T9 against a running system or its test harness, collects A1–A2
attestations with their evidence packs, and emits the adherence report.
It is itself built under CASP, and its own adherence report ships with it.

First candidate subject for a full end-to-end run: the shop's own systems
(the tickler's "first full application" item) — CLASP is the natural
first candidate, an artifact built under CASP, tested against it.
