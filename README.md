# Elastic CX Incident Commander

Context-driven, multi-step AI incident response system built for the **Elasticsearch Agent Builder Hackathon (2026)**.

## 🚀 Overview

Elastic CX Incident Commander helps support and ops teams move from noisy incident reports to reliable actions in minutes.

Instead of single-prompt answers, this project uses a tool-driven multi-step flow:
1. **Triage Agent** classifies severity and impact.
2. **Investigator Agent** retrieves evidence from Elasticsearch and runs ES|QL diagnostics.
3. **Action Agent** recommends and executes next actions (ticketing + notifications).
4. **Reviewer Agent** verifies confidence and safety before final execution.

## ✨ Core Features

- Hybrid + vector retrieval over tickets, logs, and runbooks
- ES|QL-based timeline and anomaly analysis
- Multi-agent orchestration for plan → execute → verify flow
- Action traceability with evidence-backed outputs
- Designed for measurable impact (time saved, handoff reduction)

## 🧱 Tech Stack

- Elasticsearch
- Kibana
- Elastic Agent Builder
- ES|QL
- Python
- FastAPI
- Docker

## 📂 Project Files

- `ARCHITECTURE.md` → high-level system design and data flow
- `HACKATHON_PLAN.md` → 5-day implementation roadmap

## 🎯 Hackathon Fit

This project directly aligns with the challenge requirements:
- Multi-step AI agent behavior
- Tool usage (Search + ES|QL + workflow actions)
- Real-world workflow automation
- Measurable operational impact

## 🛣️ Next Steps

- Add Slack/Jira/GitHub workflow connectors
- Add confidence thresholds + policy guardrails
- Add benchmark dashboard (triage time, MTTR proxy, action accuracy)

---

Built by **Yash Kavaiya** for Elastic Agent Builder Hackathon 2026.
