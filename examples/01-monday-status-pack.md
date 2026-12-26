# Status pack, week 19: Project Atlas

> Fictional example. The weekly report to the sponsor: one page, exceptions only.

**Project:** Atlas, payment provider migration
**Status as of:** Monday, 2026-05-04, 14:00
**Reports on:** week 18 (27 April to 30 April, 1 May was a public holiday)
**From:** PM
**To:** Sponsor (Head of Operations)

## Overall status: AMBER

The first settlement test cycle is four working days late because the provider's test system was down. Go-live on 12 June is not affected.

## 1. Status by area

| Area | Status | Last week | Note |
|---|---|---|---|
| Scope | Green | Green | No open change requests |
| Schedule | Amber | Green | M-04 is four working days late |
| Budget | Green | Green | 64 % of the work done, 62 % of the budget spent (CPI 1.03) |
| Quality | Green | Green | No severe defects, three minor ones open |
| Risk | Amber | Amber | Fallback for R-08 in use |

## 2. Milestones until go-live

| ID | Milestone | Baseline | Forecast | Status |
|---|---|---|---|---|
| M-04 | Settlement test cycle 1 complete | 2026-05-15 | **2026-05-21** | Amber |
| M-05 | Compliance pre-audit pack submitted | 2026-05-22 | 2026-05-22 | Green |
| M-06 | Dress rehearsal | 2026-06-02 | 2026-06-02 | Green |
| M-07 | Go-live | 2026-06-12 | 2026-06-12 | Green |

The delay of M-04 is absorbed by the time planned before the dress rehearsal. A second outage of the same length would use up most of it.

## 3. Exceptions

**EX-01: Test system outage**
- What happened: the provider's test system was down from 27 to 30 April.
- Effect: test cycle 1 ends on 21 May instead of 15 May.
- What we did: moved to the provider's fallback system, tests restarted this morning. Procurement is asking for a credit.
- Needed from the sponsor: nothing at the moment.

**EX-02: Compliance reviewer on leave**
- What happened: the main reviewer is away in the week of the pre-audit.
- Effect: M-05 depends on a deputy.
- What we did: deputy named, handover on Tuesday.
- Needed from the sponsor: nothing. The leave had been approved two weeks earlier and was missing in the resource plan.

## 4. Decisions in week 18

| ID | Decision | Made by | Date |
|---|---|---|---|
| D-019 | Use the provider's fallback system for test cycle 1 | PM and WS2 Lead | 2026-04-30 |
| D-020 | Move the readiness review from Thursday to Friday | PM | 2026-04-29 |

## 5. Main risks

| ID | Risk | Probability × impact | Owner | Status |
|---|---|---|---|---|
| R-08 | Provider's test system is unstable | 4 × 3 = 12 | WS2 Lead | Fallback in use |
| R-11 | Only one person can do the compliance review | 3 × 4 = 12 | Compliance Lead | Deputy named |
| R-15 | Not enough support staff on the go-live weekend | 3 × 4 = 12 | Operations Lead | Staffing check on Tuesday, review on Wednesday |

## 6. What we need from the sponsor this week

1. Read the decision briefs, which arrive on Wednesday at 14:00.
2. Chair the steering committee on Friday, 8 May, 14:00. The choice of the reconciliation tool (DB-007) is on the agenda.

**Copies:** workstream leads, Compliance, project file
**Next report:** Monday, 2026-05-11, 14:00

---

<sub>Armin K · fictional example from [project-operating-rhythm](https://github.com/armin-k-pm/project-operating-rhythm) · Template: [02 Status report](https://github.com/armin-k-pm/pmo-playbooks/blob/main/templates/02-status-report.md)</sub>
