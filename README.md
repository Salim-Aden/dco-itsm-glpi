# ITSM Ticketing & Incident Workflow (GLPI)

> **A real ITSM platform (GLPI + MariaDB, one `docker compose up`) and the incident/change workflow a data-center tech lives in — SLA-driven triage, FACTS diagnosis, and disciplined closure.**

![GLPI](https://img.shields.io/badge/GLPI-10.0-005073)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![ITSM](https://img.shields.io/badge/ITSM-Incident%20%C2%B7%20Change%20%C2%B7%20SLA-success)

## 📋 Overview
Hardware work in a data center is driven by **tickets** — every fix is an incident or a change, tracked against an **SLA**. This project stands up a production-style ITSM tool (**GLPI**, backed by MariaDB) in containers, then documents the workflow end to end: classifying work, prioritizing by **impact × urgency**, diagnosing with the **FACTS** framework, and closing with proof. It ties directly to my other labs — the failures from Projects 1–3 are worked here as real tickets.

## 🔨 What I built
- **A containerized GLPI stack** — `docker-compose.yml` brings up GLPI + MariaDB with a health-gated startup and a headless CLI install (no click-through wizard).
- **An incident/change workflow** — two worked scenarios: triaging competing incidents under one SLA, and fixing a bounced change ticket with a stronger closure standard.

## 🎯 What it demonstrates
| Area | Skill shown |
|---|---|
| **ITSM fundamentals** | Incident / request / problem / change; SLA, MTTR, escalation |
| **Prioritization** | Priority = impact × urgency; defending triage decisions |
| **Structured diagnosis** | FACTS framework (Fault → Affected → Containment → Technical action → Sign-off) |
| **Change discipline** | Rollback plans, verification, sign-off, auditability |
| **Ops tooling** | Docker Compose, service health gating, headless app install |

## ▶️ Quick start
```bash
sudo docker compose up -d --wait
sudo docker compose exec -T glpi php bin/console database:install \
  --db-host=db --db-name=glpi --db-user=glpi --db-password=glpi --no-interaction --force
# Web UI: http://<host>:8089   (default: glpi/glpi — change it immediately)
```

## 🎫 Worked incidents (full detail in the runbook)
- **Competing incidents, one SLA** — a degraded RAID array (from Project 1) vs a degraded NIC link; triaged by blast radius, prioritizing the data-loss exposure, with the decision documented.
- **A bounced change ticket** — a disk-replacement change reopened for lack of proof; fixed by making verification + rollback + sign-off mandatory on closure.

Full workflow, FACTS tickets, and SLA reasoning → [`PROJECT4_RUNBOOK.md`](PROJECT4_RUNBOOK.md)

## 💡 Key takeaways
- In a DC, **the ticket is the unit of work** — clear classification and SLA awareness matter as much as the technical fix.
- **Priority = impact × urgency**, and you must be able to *defend* why you worked one thing before another.
- A closure without **verification + rollback + sign-off** isn't done — it's a ticket waiting to reopen.

<sub>Salim Aden — Network & Data Center Infrastructure · Columbus, OH · salimk44d@gmail.com</sub>
