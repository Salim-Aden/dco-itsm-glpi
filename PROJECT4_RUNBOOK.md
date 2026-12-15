# Project 4 — ITSM Ticketing & Incident Workflow (GLPI)

**Goal:** stand up a real ITSM platform and run the incident/change workflow a data-center tech lives in — SLA-driven triage, structured diagnosis (FACTS), and disciplined closure.
**Repo files:** `docker-compose.yml`, this runbook.

---

## Deploy
```bash
cd ~/dco-itsm-glpi
sudo docker compose up -d --wait
sudo docker compose exec -T glpi php bin/console database:install \
  --db-host=db --db-name=glpi --db-user=glpi --db-password=glpi \
  --default-language=en_GB --no-interaction --force
# -> "Installation done."  Web UI: http://<host>:8089
```
**Default logins:** `glpi/glpi` (super-admin) · `tech/tech` (technician) · `post-only/postonly` (requester).
> ⚠️ First real-world step after install: change/disable these default passwords — leaving them is a classic finding.

## ITSM concepts (the vocabulary)
- **Incident** = something is broken (restore service). **Request** = someone wants something. **Problem** = root cause behind repeat incidents. **Change** = a planned modification.
- **Priority = Impact × Urgency.** Impact = how many/how critical; Urgency = how fast it must be fixed.
- **SLA** = the clock you're held to (response + resolution). **MTTR** = mean time to resolve. **Escalation** = hand up when the SLA is at risk.
- **FACTS** incident framework: **F**ault → **A**ffected → **C**ontainment → **T**echnical action → **S**ign-off.

---

## Worked incident #1 — competing incidents under one SLA (STORY 7)
Two tickets open at once; one tech, one SLA clock. Triage by **blast radius**.

**INC-001 — RAID array degraded on srv-01** _(the failure from Project 1)_
- **Priority:** High (P2) — redundancy lost, a second disk failure = data loss.
- **F:** `md0` degraded, one mirror member `faulty`. **A:** srv-01 storage, no outage yet, zero redundancy. **C:** confirm the survivor is healthy; no writes at risk. **T:** `mdadm --remove`/`--add`, rebuild to `[UU]`. **S:** array `clean`, redundancy restored, monitoring re-armed.

**INC-002 — NIC optical Rx alarm on srv-07** _(the failure from Project 1/3)_
- **Priority:** Medium (P3) — one link degraded, host still reachable on its bond.

**Triage call:** work **INC-001 first** — higher impact (data-loss exposure) beats a degraded-but-redundant link. Document the decision in the ticket so the SLA story is defensible.

## Worked incident #2 — a bounced ticket & change discipline (STORY 8)
**CHG-014 — replace failed disk in srv-01.** First closure got **reopened** because the note said "replaced disk" with no proof.
- **Fix to the process:** closure must include **verification** (`cat /proc/mdstat` → `[UU]`), a **rollback plan** (keep the pulled disk until resync completes), and **sign-off**. Added this as the team's closure standard so tickets stop bouncing.

---

## STAR stories (fill Action/Result in YOUR words)
**Story 7 — Competing incidents (Deliver Results / Customer Obsession).** Two incidents, one SLA: a degraded RAID array and a degraded NIC link. I triaged by blast radius — the data-loss exposure outranked the redundant link — worked the array first, documented the prioritization so the SLA decision was defensible, and cleared both within target.

**Story 8 — Tightened closure (Insist on Highest Standards / Earn Trust).** A change ticket got reopened because its closure had no proof. I made verification + rollback + sign-off mandatory on closures; reopened-ticket rate dropped and every change became auditable.

## Anki cards (your words)
- Incident vs Request vs Problem vs Change
- Priority = Impact × Urgency; the priority matrix
- SLA / MTTR / escalation
- FACTS framework (F-A-C-T-S)
- Change management: rollback plan + sign-off + maintenance window
- Why default GLPI passwords must be changed day one

## Feynman self-check
1. Two incidents, one SLA — how do you decide what to work first, and how do you defend it?
2. What has to be in a closure note so a ticket doesn't bounce?
3. Incident vs problem vs change — give one example of each from a data center.

## Teardown
```bash
sudo docker compose down          # keep data
sudo docker compose down -v       # also wipe the DB volume
```
