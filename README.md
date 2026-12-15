# ITSM Ticketing & Incident Workflow (GLPI)

Hardware work in a data center is driven by tickets — every fix is an incident or a change, tracked against an SLA. This project runs a real ITSM platform (GLPI with a MariaDB backend) in containers and documents the workflow end to end: classifying work, prioritizing by impact and urgency, diagnosing with the FACTS framework, and closing with proof. The failures from my other labs are worked here as tickets.

![GLPI](https://img.shields.io/badge/GLPI-10.0-005073)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![ITSM](https://img.shields.io/badge/ITSM-Incident%20%C2%B7%20Change%20%C2%B7%20SLA-success)

## What's here

- A `docker-compose.yml` that brings up GLPI + MariaDB with a health-gated startup and a headless CLI install (no click-through wizard).
- A documented incident/change workflow with two worked scenarios.

## Running it

```bash
sudo docker compose up -d --wait
sudo docker compose exec -T glpi php bin/console database:install \
  --db-host=db --db-name=glpi --db-user=glpi --db-password=glpi --no-interaction --force
# Web UI: http://<host>:8089   (default login glpi/glpi — change it immediately)
```

## Workflow and scenarios

The vocabulary: incident (something broke) vs request vs problem (root cause of repeats) vs change (planned). Priority = impact × urgency. The FACTS framework for working an incident: Fault, Affected, Containment, Technical action, Sign-off.

**Competing incidents, one SLA.** A degraded RAID array (from the Linux lab) and a degraded NIC link come in together. I triage by blast radius — the data-loss exposure outranks the still-redundant link — work the array first, and document the decision so the SLA call is defensible.

**A bounced change ticket.** A disk-replacement change got reopened because its closure note had no proof. The fix was a process one: closures now require verification, a rollback plan, and sign-off.

Full detail: [PROJECT4_RUNBOOK.md](PROJECT4_RUNBOOK.md).

## Notes

- In a data center the ticket is the unit of work — clear classification and SLA awareness matter as much as the fix.
- Priority is impact × urgency, not who shouts loudest, and you should be able to defend the order you worked things in.
- A closure without verification, rollback, and sign-off is a ticket waiting to reopen.

---
Salim Aden — Columbus, OH — salimk44d@gmail.com — [linkedin.com/in/salim-aden-10293639a](https://www.linkedin.com/in/salim-aden-10293639a)
