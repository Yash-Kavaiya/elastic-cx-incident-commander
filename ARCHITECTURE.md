# Architecture — Elastic CX Incident Commander

## 1) System Goal

Turn fragmented incident context (tickets, logs, runbooks, chat events) into fast, explainable, and reliable actions.

## 2) High-Level Flow

```mermaid
flowchart LR
  A[Support Tickets] --> I[Ingestion Layer]
  B[Logs/APM Events] --> I
  C[Runbooks/KB Docs] --> I
  D[Chat/Email Signals] --> I

  I --> E[(Elasticsearch\nHybrid + Vector Indices)]

  E --> T[Triage Agent]
  E --> V[Investigator Agent]
  V --> Q[ES|QL Analytics]
  V --> S[Hybrid/Vector Search]

  T --> X[Action Agent]
  V --> X
  X --> R[Reviewer Agent]

  R -->|Approved| J[Jira/GitHub Ticket]
  R -->|Approved| N[Slack/Email Notification]
  R -->|Needs Human Validation| H[Human-in-the-loop]
```

## 3) Agent Responsibilities

### Triage Agent
- Classifies severity (P1/P2/P3)
- Estimates business impact and urgency
- Produces initial incident summary

### Investigator Agent
- Fetches similar incidents and known fixes
- Runs ES|QL over logs/events for pattern detection
- Produces root-cause hypotheses with confidence

### Action Agent
- Creates execution plan (owner, next step, ETA)
- Triggers workflow actions (ticket + notification)
- Records rationale and evidence references

### Reviewer Agent
- Verifies confidence threshold and evidence quality
- Blocks unsafe or low-confidence automation
- Escalates to human approval when needed

## 4) Data Model (initial)

### `tickets` index
- `ticket_id`, `title`, `description`, `severity`, `status`, `created_at`, `service`, `embedding`

### `incident_logs` index
- `timestamp`, `service`, `level`, `message`, `trace_id`, `host`, `embedding`

### `runbooks` index
- `doc_id`, `title`, `steps`, `tags`, `last_updated`, `embedding`

## 5) Success Metrics

- Mean triage time reduction
- Number of manual handoff steps removed
- Precision of severity classification
- Action acceptance rate (reviewer pass %)
- Analyst override rate (lower is better with safety)

## 6) Safety & Reliability

- Confidence score per recommendation
- Reviewer gate before action execution
- Audit log of all tool calls and outcomes
- Human override path for critical incidents
