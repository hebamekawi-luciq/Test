# iOS SDK v2 — Module Specifications

Generated from architecture docs in `/Rearch/`. All specs are **drafts pending team review**.

> **Architecture source of truth:** `Rearch/1. Abstract Overview.md`, `Rearch/2. DeepDive/`, `Rearch/3. Blueprints.md`, `Rearch/4. Re-arch. Final Game plan.md`

---

## Module Index

| Spec ID | Module | File | Layer | Status | Owner |
|---|---|---|---|---|---|
| — | Shared Types | [00-shared-types.md](00-shared-types.md) | Cross-cutting | Draft | TBD |
| SDK-001 | Interceptors | [frontend/interceptors.md](frontend/interceptors.md) | Frontend | Draft | TBD |
| SDK-002 | Data Plugins | [frontend/data-plugins.md](frontend/data-plugins.md) | Frontend | Draft | TBD |
| SDK-003 | Data Aggregation (Datahub) | [backend/data-aggregation.md](backend/data-aggregation.md) | Backend | Draft | TBD |
| SDK-004 | Contexts Aggregation (ContextsHub) | [backend/contexts-aggregation.md](backend/contexts-aggregation.md) | Backend | Draft | TBD |
| SDK-005 | Gateway (Client) | [backend/gateway.md](backend/gateway.md) | Backend | Draft | TBD |
| SDK-006 | Transmission (Transport) | [backend/transmission.md](backend/transmission.md) | Backend | Draft | TBD |
| SDK-007 | Event & Telemetry Producers | [frontend/event-telemetry-producers.md](frontend/event-telemetry-producers.md) | Frontend | Draft | TBD |
| SDK-008 | Session Tracer | [frontend/session-tracer.md](frontend/session-tracer.md) | Frontend | Draft | TBD |
| SDK-009 | Context Attributors | [frontend/context-attributors.md](frontend/context-attributors.md) | Frontend | Draft | TBD |
| SDK-010 | SDK Lifecycle | [sdk-lifecycle.md](sdk-lifecycle.md) | Core | Draft | TBD |

---

## How to review

1. **Read `00-shared-types.md` first** — it defines all shared protocols and types. Every other spec uses these.
2. **Read backend specs** (SDK-003 → SDK-006) before frontend specs — frontend modules depend on backend interfaces.
3. **Review each spec for correctness** against the architecture docs in `Rearch/`.
4. **Resolve all Open Questions** — every spec contains a checklist of genuine ambiguities that need team decisions. Do not mark a spec Approved until its Open Questions are resolved or explicitly deferred.
5. Once approved, change `Status: Draft` → `Status: Approved` and assign an `Owner`.

**Recommended review order:** 00-shared-types → SDK-003 → SDK-004 → SDK-005 → SDK-006 → SDK-001 → SDK-002 → SDK-007 → SDK-008 → SDK-009 → SDK-010

---

## Architecture reference

### Core shift: Deferred Attribution → Direct Attribution

The v2 rewrite inverts the data flow:

```
BEFORE (v1 — Deferred Attribution)
Products (APM, CR, SR) → own storage silos → sessions query at sync time → Transport

AFTER (v2 — Direct Attribution)
Products → Client (enriches + stores) → session directory → Transport
```

**Products in v2 are pure collectors.** No product module owns storage, network, or session awareness. All of these are centralized in the `Client` (SDK-005) and `Transport` (SDK-006).

### Module dependency graph

```
                        ┌─────────────────┐
                        │   SDK Lifecycle  │ SDK-010
                        │   (Luciq entry)  │
                        └───────┬──────────┘
                                │ wires up
              ┌─────────────────┼──────────────────┐
              ▼                 ▼                   ▼
    ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
    │  Session     │   │   Client     │   │  ContextsHub │
    │  Tracer      │──▶│  (Gateway)   │◀──│  SDK-004     │
    │  SDK-008     │   │  SDK-005     │   └──────┬───────┘
    └──────────────┘   └──────┬───────┘          │ written by
                              │                   ▼
                              │          ┌──────────────────┐
                              │          │ Context Attributors│
                              │          │    SDK-009        │
                              │          └──────────────────┘
                              │
                   ┌──────────┼──────────┐
                   ▼          ▼          ▼
          ┌──────────┐ ┌──────────┐ ┌──────────┐
          │ Transport│ │ Datahub  │ │  Event & │
          │ SDK-006  │ │ SDK-003  │ │ Telemetry│
          └──────────┘ └────┬─────┘ │ Producers│
                            │       │ SDK-007  │
                            │ written└──────────┘
                            │ by          │
                            ▼             ▼
                   ┌──────────────┐  ┌──────────────┐
                   │ Data Plugins │  │ Interceptors │
                   │  SDK-002     │  │  SDK-001     │
                   └──────────────┘  └──────────────┘
                            ▲               ▲
                            └───────┬───────┘
                                    │ reads raw data from
                                    │ (SDK-001 → SDK-002)
```

### Key data flows

**Event reporting (crash, non-fatal, bug report, ANR):**
```
Reporter Plugin (SDK-007)
  → submitEvent(SDKEvent) to Client (SDK-005)
    → snapshot() from ContextsHub (SDK-004)
    → lastEntries() from Datahub (SDK-003)
    → enrich + write events.json to session directory
    → enqueue EnrichedEventPayload to Transport (SDK-006)
      → HTTP POST to backend
```

**Log data collection:**
```
Interceptor (SDK-001) [raw data]
  → Data Plugin (SDK-002) [transform → LogEntry]
    → append(LogEntry) to Datahub (SDK-003) [store]
```

**APM span:**
```
APMPlugin (SDK-007)
  → submitSpan(Span) to Client (SDK-005)
    → append to spans.json in session directory
    → enqueue to Transport (SDK-006)
```

**Context setting:**
```
Context Attributor (SDK-009)
  → set*()/merge*() on ContextsHub (SDK-004)
    → persists to Keychain/UserDefaults
```

### Session model (v2)

Sessions are OTel spans (root span of the trace). The session directory layout:

```
luciq/sessions/{session_id}/
├── metadata.json     — SessionMetadata (isGhost flag, start/end times, traceID)
├── contexts.json     — ContextSnapshot captured at session start
├── spans.json        — NDJSON, append-only (APM spans)
├── events.json       — NDJSON, append-only (crashes, bug reports, ANRs)
└── replay/           — Session Replay data
```

**Ghost sessions** (pre-build): The SDK creates a ghost session at process load. If `configure()` is called with `isEnabled: true`, the ghost session is materialized (persisted to disk). If `isEnabled: false` or `configure()` is never called, the ghost session is purged.

### Game plan → Spec mapping

| Task | Description | Spec |
|---|---|---|
| T1 | Logs Hub Contract | SDK-003 |
| T2 | Telemetry Hub Contract | SDK-003 (telemetry section) |
| T3 | Tracing Infrastructure | SDK-008 (SessionTracer) |
| T4 | Contexts Hub Contract | SDK-004 |
| T5 | Client Contract | SDK-005 |
| T6 | Transport Contract | SDK-006 |
| T7 | User Tracking | SDK-002 (UserStepsPlugin) |
| T8 | Replay v2 | SDK-002 (ReproStepsPlugin) |
| T9 | Network Spans | SDK-001 (NetworkInterceptor) + SDK-007 (APMPlugin) |
| T10 | Console Logs | SDK-002 (ConsoleLogsPlugin) |
| T11 | Luciq Logs | SDK-002 (LuciqLogsPlugin) |
| T12 | User Events | SDK-002 (UserStepsPlugin) |
| T13 | Session Profiler | SDK-002 (SessionProfilerPlugin) |
| T14 | APM v2 | SDK-007 (APMPlugin) |
| T15 | Device/OS/App contexts | SDK-009 (DeviceContextAttributor) |
| T16 | User Management | SDK-009 (UserContextAttributor) |
| T17 | Tags | SDK-009 (TagsAttributor) |
| T18 | Session Tracing | SDK-008 |
| T19 | Logs Hub Implementation | SDK-003 |
| T20 | Telemetry Hub Implementation | SDK-003 |
| T21 | Contexts Hub Implementation | SDK-004 |
| T22 | Client Implementation | SDK-005 |
| T23 | Transport Implementation | SDK-006 |
| T24 | Bug Reporting Integration | SDK-007 (BugReportingPlugin) |
| T25 | Crash Reporting v2 | SDK-007 (CrashReportingPlugin) |
