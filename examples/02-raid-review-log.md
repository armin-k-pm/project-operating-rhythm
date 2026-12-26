# RAID review, week 19: Project Atlas

> Fictional example. Record of a 30-minute review: what was discussed, closed and escalated, and why.

**Date:** Wednesday, 2026-05-06, 10:00 to 10:30
**Chair:** PM
**Present:** WS1 Lead, WS2 Lead, Compliance Lead, Operations Lead

## What is on the list

The register has 87 open items. Discussed are only those that meet one of these conditions:

- score of 10 or more
- status changed since the last review
- target date within the next 14 days
- raised by the owner

This leaves 12 items. Two more were opened during the meeting, so 14 were handled in total.

## Escalated (1)

**R-15: Not enough support staff on the go-live weekend**
- Before: 3 × 4 = 12. Now: 3 × 5 = 15.
- Reason: Tuesday's staffing check showed that nobody is available on Sunday night. An outage could then last until Monday.
- Rule: from 15, a risk goes to the steering committee.
- Next step: PM and Operations Lead write decision brief DB-008 today (AC-118).

## Kept under review (4)

| ID | Topic | Result |
|---|---|---|
| R-08 | Provider's test system is unstable | Fallback has run without problems since Monday. If that holds until the next review, probability goes from 4 to 3. |
| R-11 | Only one person can do the compliance review | Deputy has received the handover. Close once the deputy has completed one review task alone. |
| R-22 | Reconciliation tool not chosen yet | Brief DB-007 is ready. Decision on Friday. |
| R-27 | Time window for the data migration | Four hours confirmed in the test. No change. |

## Closed (3)

| ID | Topic | Reason |
|---|---|---|
| R-04 | Limit on interface calls | Provider confirmed ten times the capacity we need in writing |
| I-09 | Test data missing | Data loaded, test team confirmed on Monday |
| A-12 | Old system stays available until 2027 | Confirmed in writing by the IT director |

An item is closed when it can no longer happen or when there is written proof. Age alone is no reason.

## Opened (2)

| ID | Type | Description | Score | Owner |
|---|---|---|---|---|
| R-31 | Risk | Go-live weekend overlaps with a supplier payment run | 3 × 4 = 12 | Operations Lead |
| I-15 | Issue | Three minor defects have no owner | n/a | WS1 Lead |

## Postponed (4)

| ID | Topic | Until |
|---|---|---|
| R-19 | Provider's capacity after go-live | Week 21, when the contract amendment is due |
| A-14 | Order in which customers are moved | After the decision on DB-008 |
| R-25 | Exchange rate between euro and pound | Monthly review |
| D-018 | Training format for the operations team | 13 May, final date |

D-018 has now been postponed three times. On 13 May it is either decided or escalated.

## Result

| | Number |
|---|---|
| Escalated | 1 |
| Kept under review | 4 |
| Closed | 3 |
| Opened | 2 |
| Postponed | 4 |
| **Handled** | **14** |

Open items in the register: 87 − 3 + 2 = **86**

## Actions

| ID | Action | Owner | Due |
|---|---|---|---|
| AC-118 | Decision brief DB-008 for R-15 | PM | 2026-05-06, 14:00 |
| AC-119 | Deputy completes one review task alone | Compliance Lead | 2026-05-12 |
| AC-120 | Plan for R-31 | Operations Lead | 2026-05-08 |
| AC-121 | Assign the three open defects | WS1 Lead | 2026-05-08 |

Still open from earlier weeks: AC-102, draft of the reconciliation runbook, WS2 Lead. It was due on 30 April and is now due on 15 May.

**Next review:** Wednesday, 2026-05-13, 10:00

---

<sub>Armin K · fictional example from [project-operating-rhythm](https://github.com/armin-k-pm/project-operating-rhythm) · Template: [01 RAID log](https://github.com/armin-k-pm/pmo-playbooks/blob/main/templates/01-raid-log.md)</sub>
