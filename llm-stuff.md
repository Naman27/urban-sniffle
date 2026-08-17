# OCPP 1.6J Network Operations Intelligence

## Technical approach for a diagnostic and monitoring agent

### Objective

Build a read-only operational intelligence layer that analyses OCPP 1.6J activity, identifies chargers and sessions that need attention, and produces evidence-backed diagnostics for the existing operations UI.

The first release focuses on:

- identifying failed or degraded charging sessions;
- highlighting chargers that are behaving abnormally relative to their own history or peer chargers;
- explaining event sequences in operational language;
- providing a clear, auditable next action for an operator.

The system does **not** control chargers in the initial phase. Its purpose is detection, investigation, and operator decision support.

---

## 1. Solution architecture

~~~mermaid
flowchart LR
    CP["Charge Points<br/>OCPP 1.6J"] --> CSMS["Existing CSMS / Backend"]
    CSMS --> PROD["Production Log Store"]
    CSMS -->|"sanitized, normalized copy"| INGEST["Analytics Ingestion"]

    subgraph Analytics_Environment["Isolated analytics environment"]
        INGEST --> RAW["Immutable Event Store"]
        RAW --> MODEL["Protocol & Session Modelling"]
        MODEL --> METRICS["Health Metrics & Reliability KPIs"]
        METRICS --> DETECT["Rules & Anomaly Detection"]
        DETECT --> CANDIDATES["Investigation Candidates"]
    end

    subgraph Intelligence_Layer["Operational intelligence layer"]
        CANDIDATES --> AGENT["Diagnostic Agent"]
        REF["OCPP 1.6J Reference<br/>Vendor Manuals<br/>Internal Runbooks"] --> AGENT
        AGENT --> INCIDENT["Evidence-backed Incident Report"]
    end

    INCIDENT --> UI["Existing UI / Alerting"]
~~~

### Architectural principle

The language model is an **investigator**, not the primary data-processing engine.

Deterministic processing converts large log volumes into a small set of high-value investigation candidates. The agent then correlates timeline evidence, operational metrics, protocol semantics, and troubleshooting knowledge to explain each candidate.

---

## 2. Data boundaries and security model

~~~mermaid
flowchart TB
    subgraph Production["Production boundary"]
        P1["Live OCPP traffic"]
        P2["Production logs and operational data"]
        P1 --> P2
    end

    subgraph Analytics["Analytics boundary"]
        A1["Read-only export / dual-write"]
        A2["Redaction and field allow-list"]
        A3["Normalized OCPP event store"]
        A4["Derived metrics and incidents"]
        A1 --> A2 --> A3 --> A4
    end

    subgraph Agent["Agent boundary"]
        G1["Read-only data tools"]
        G2["Protocol and vendor knowledge retrieval"]
        G3["Structured diagnosis"]
        G1 --> G3
        G2 --> G3
    end

    Production -->|"No direct agent access"| Analytics
    Analytics -->|"Scoped evidence only"| Agent
~~~

| Control | Implementation |
|---|---|
| Production isolation | The agent never queries production logs directly. |
| Data minimization | Export only diagnostic fields. Hash or remove driver identifiers, payment data, secrets, and tokens. |
| Least privilege | Agent tools are read-only and enforce bounded time windows, charger IDs, and site IDs. |
| Traceability | Every diagnosis stores source event IDs, timestamps, metrics, and knowledge references used. |
| No autonomous commands | No reset, unlock, stop transaction, configuration change, or firmware action in the first release. |

---

## 3. Canonical OCPP event model

Every inbound and outbound OCPP message is transformed into a consistent event envelope. The original redacted payload is preserved for investigation, while frequently queried fields are extracted into columns.

~~~mermaid
flowchart LR
    R["Raw OCPP message"] --> E["Canonical event envelope"]
    E --> S["Structured columns"]
    E --> J["Redacted JSON payload"]
    S --> Q["Query and aggregation"]
    J --> X["Evidence timeline"]
~~~

### Required fields

~~~json
{
  "event_id": "globally-unique-event-id",
  "occurred_at": "2026-08-17T08:15:04Z",
  "charger_id": "CP-042",
  "connector_id": 2,
  "protocol_version": "1.6J",
  "direction": "charge_point_to_csms",
  "message_type": "CALL | CALLRESULT | CALLERROR",
  "message_id": "request-correlation-id",
  "action": "StatusNotification",
  "transaction_id": 98127,
  "connector_status": "Faulted",
  "error_code": "GroundFailure",
  "vendor_error_code": "E001",
  "payload_json": {}
}
~~~

### Initial message coverage

| Category | OCPP 1.6J messages |
|---|---|
| Connectivity | <code>BootNotification</code>, <code>Heartbeat</code> |
| Connector state | <code>StatusNotification</code> |
| Authorization and charging | <code>Authorize</code>, <code>StartTransaction</code>, <code>StopTransaction</code> |
| Energy delivery | <code>MeterValues</code> |
| Failures | <code>CALLERROR</code>, protocol error codes, vendor error codes |
| Operational context | Firmware, charge-point model, connector count, site, and operator metadata |

---

## 4. Transform raw logs into operational facts

The processing layer reconstructs operational entities from individual messages.

~~~mermaid
flowchart LR
    E["Canonical events"] --> T["Ordered event timelines"]
    T --> P["Connector state periods"]
    T --> A["Charging attempts"]
    A --> V["Driver / charging visits"]
    T --> S["Charging sessions"]
    S --> M["Energy delivery and duration"]
    P --> H["Availability / fault duration"]
    V --> R["Reliability outcomes"]
    M --> R
    H --> R
~~~

| Entity | Purpose |
|---|---|
| Connector state period | Measures how long a connector was Available, Charging, Faulted, offline, or in another state. |
| Charging attempt | Captures one attempt to begin charging, whether or not it reaches energy delivery. |
| Visit | Groups closely related retries into one driver experience instead of treating each raw event as independent. |
| Charging session | Tracks authorization, transaction start and stop, meter values, energy delivered, and stop reason. |
| Charger health window | Aggregates availability, failures, reconnects, message errors, and data-quality signals over a fixed interval. |

---

## 5. Detection pipeline

The candidate engine combines deterministic rules with statistical signals.

~~~mermaid
flowchart TB
    M["15-minute health metrics"] --> R["Deterministic rules"]
    M --> A["Behavioural anomaly scoring"]
    S["Session / visit outcomes"] --> R
    T["Ordered OCPP timeline"] --> R

    R --> D["Candidate de-duplication"]
    A --> D
    D --> P["Severity and priority calculation"]
    P --> Q["Top candidates for agent investigation"]
~~~

### Initial deterministic rules

| Signal | Candidate condition | Operational meaning |
|---|---|---|
| Missing heartbeat | No heartbeat beyond the configured tolerance | Connectivity, firmware, or charger availability issue |
| Persistent fault | Connector remains Faulted beyond a defined duration | Charger or connector requires investigation |
| Boot loop | Repeated boot registrations in a short period | Instability, power cycle, firmware, or network issue |
| Abandoned authorization | Authorization succeeds but no transaction begins | Failed initiation, user friction, or station-side error |
| No energy after transaction start | Transaction exists without meaningful energy delivery | Charging did not effectively start |
| Meter-value gap | Connector remains Charging but telemetry stops | Data-quality, connectivity, or charger issue |
| Message failures | Repeated OCPP CALLERROR events | Protocol, backend, network, or vendor implementation issue |
| Repeat attempts | Multiple failed attempts within one visit | Real driver impact even if a later attempt succeeds |

### Severity calculation

~~~mermaid
flowchart LR
    I["Impact<br/>failed session / fault duration"] --> S["Severity"]
    F["Frequency<br/>repeat events / affected sessions"] --> S
    C["Confidence<br/>evidence completeness"] --> S
    B["Business context<br/>site, charger type, criticality"] --> S
    S --> O["P1 / P2 / P3 / Informational"]
~~~

---

## 6. Diagnostic agent workflow

~~~mermaid
sequenceDiagram
    participant Scheduler as Background Scheduler
    participant Metrics as Analytics Layer
    participant Agent as Diagnostic Agent
    participant Reference as Protocol / Vendor Knowledge
    participant UI as Operations UI

    Scheduler->>Metrics: Process latest 15-minute window
    Metrics->>Metrics: Update sessions, visits, health metrics
    Metrics->>Metrics: Create ranked investigation candidates
    Metrics->>Agent: Candidate bundle with scoped evidence
    Agent->>Reference: Retrieve OCPP 1.6J semantics and relevant runbook
    Reference-->>Agent: Version-filtered reference material
    Agent->>Agent: Reconstruct sequence and assess evidence
    Agent-->>UI: Structured incident report with confidence
~~~

### Agent tool contract

The agent uses bounded, read-only tools:

~~~text
get_candidate_bundle(candidate_id)
get_charger_timeline(charger_id, connector_id, from, to)
get_session_details(transaction_id)
get_charger_health(charger_id, window)
compare_peer_chargers(charger_id, site_id, window)
get_protocol_reference(version, action, state)
get_vendor_runbook(vendor, model, firmware, error_code)
~~~

The agent must not receive a complete fleet log dump. It receives one candidate and retrieves only the evidence required to investigate that candidate.

---

## 7. Evidence-backed incident report

~~~mermaid
flowchart LR
    E["Observed events"] --> I["Protocol interpretation"]
    I --> H["Hypothesis"]
    H --> N["Recommended next action"]
    E --> C["Confidence assessment"]
    C --> N
~~~

### Required output contract

~~~json
{
  "incident_id": "INC-20260817-042",
  "severity": "high",
  "charger_id": "CP-042",
  "connector_id": 2,
  "summary": "Charging initiation failure on connector 2",
  "observed_evidence": [
    {
      "time": "2026-08-17T08:12:01Z",
      "event_id": "evt-123",
      "fact": "StatusNotification reported Faulted with GroundFailure"
    }
  ],
  "protocol_interpretation": "The connector entered a faulted state before a transaction began.",
  "likely_cause": "Charger-side fault; exact cause requires vendor error-code confirmation.",
  "confidence": "medium",
  "recommended_next_action": "Review the vendor error code and inspect connector hardware.",
  "needs_human_review": true
}
~~~

### Output quality rules

- Cite timestamps and event IDs.
- Separate observed facts from interpretations.
- Do not infer a hardware root cause without a vendor-specific source.
- State missing evidence explicitly.
- Return a machine-readable result for UI rendering, alerting, and audit.

---

## 8. Delivery plan

~~~mermaid
gantt
    title Phased implementation
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b

    section Foundation
    Export and sanitize historical OCPP logs     :a1, 2026-08-17, 3d
    Create canonical event model                 :a2, after a1, 3d
    Validate event ordering and correlations     :a3, after a2, 2d

    section Operational modelling
    Reconstruct sessions and connector states    :b1, after a3, 4d
    Produce health metrics and reliability KPIs  :b2, after b1, 3d
    Define candidate rules                       :b3, after b2, 2d

    section Intelligence
    Add OCPP 1.6J reference retrieval            :c1, after b3, 2d
    Implement read-only diagnostic agent         :c2, after c1, 3d
    Evaluate against known incidents              :c3, after c2, 4d

    section Controlled rollout
    Replay in 15-minute windows                  :d1, after c3, 3d
    Read-only pilot with operator review         :d2, after d1, 10d
~~~

---

## 9. Definition of success

| Dimension | POC acceptance criteria |
|---|---|
| Data correctness | Request/response correlation and chronological session timelines are correct for selected test cases. |
| Diagnostic quality | Operators agree with the evidence and protocol interpretation for the majority of reviewed candidates. |
| Safety | The system is read-only and never sends a charger command. |
| Traceability | Each report includes event IDs, timestamps, metrics, and references. |
| Usefulness | The UI surfaces a concise ranked list instead of requiring operators to inspect raw logs manually. |
| Cost control | The model is invoked only for high-value candidates, not every event. |

---

## 10. Future capability path

~~~mermaid
flowchart LR
    P1["Phase 1<br/>Read-only diagnosis"] --> P2["Phase 2<br/>Fleet trend analysis"]
    P2 --> P3["Phase 3<br/>Vendor reliability intelligence"]
    P3 --> P4["Phase 4<br/>Human-approved remediation"]
    P4 --> P5["Phase 5<br/>Controlled automation"]
~~~

| Phase | Added capability | Required safeguard |
|---|---|---|
| 1 | Session and charger diagnosis | Read-only access and human review |
| 2 | Cross-site trend and anomaly analysis | Minimum data volume and baseline validation |
| 3 | Firmware and vendor-model comparisons | Statistical confidence thresholds |
| 4 | Suggested remediation workflows | Explicit operator approval |
| 5 | Limited automated recovery actions | Per-action policy, rollback, audit logs, and safety review |

---

## Summary

The approach is to first establish a clean operational data foundation, then identify abnormal or failed charging behavior deterministically, and finally use an AI agent to investigate and explain the highest-value cases with protocol-aware, evidence-based reasoning.

This keeps the system technically robust, operationally safe, and ready to evolve from read-only diagnostics into proactive network operations.
