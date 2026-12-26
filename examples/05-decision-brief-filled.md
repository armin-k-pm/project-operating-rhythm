# Decision brief DB-007: reconciliation tool

> Fictional example. One page on which the steering committee can decide.

**Project:** Atlas, payment provider migration
**Date:** 2026-05-05
**Author:** PM
**Decision by:** steering committee, Friday, 2026-05-08, 14:00
**Decision maker:** Sponsor

## 1. What has to be decided?

Which vendor supplies the tool that compares our bookings with the payments of the new provider? The order has to go out by 11 May.

## 2. Background

The new provider sends its settlement data in a different format from the old one. Without a tool, differences would have to be found by hand every day. Two vendors were tested, both meet the mandatory requirements.

## 3. Options

| | Vendor A | Vendor B |
|---|---|---|
| Cost per year | 72,000 euros | 48,000 euros |
| Time until ready, if ordered on 11 May | 6 weeks, 22 June | 4 weeks, 8 June |
| Ready before go-live on 12 June | No | Yes |
| Requirements met | All | All except one optional function |
| Help in case of an incident | Within 1 hour, day and night | Within 2 hours in office hours, otherwise 4 hours |
| Minimum contract term | 3 years | 1 year |

Doing nothing would mean comparing by hand from the first day. Operations does not have the staff for that.

## 4. Recommendation

**Vendor B.**

1. It is the only option that is ready before go-live, with four days to spare.
2. It costs 24,000 euros less per year.
3. After one year we can change the vendor.

What we accept: slower help at night and at the weekend. The standby team from brief DB-008 covers this for the go-live weekend. The missing function, netting across currencies, is needed in the fourth quarter at the earliest.

## 5. Cost

| | Year 1 | Three years |
|---|---|---|
| Vendor A | 72,000 euros | 216,000 euros |
| Vendor B | 48,000 euros | 144,000 euros |
| Difference | 24,000 euros | 72,000 euros |

## 6. Risks of the recommendation

| Risk | Probability | Impact | Response |
|---|---|---|---|
| Set-up takes longer than four weeks | 2 | 4 | Weekly checkpoint, manual comparison prepared for the first two weeks |
| Incident at night after go-live | 2 | 3 | Standby team (DB-008) |
| Missing function needed earlier | 2 | 2 | Delivery date agreed in the contract |

## 7. Who was asked?

- WS2 Lead: in favour of Vendor B
- Operations Lead: in favour, if DB-008 is approved
- Compliance Lead: no objection to either vendor
- Procurement: terms of both offers checked

## 8. Result (added after the meeting)

**Approved on 2026-05-08: Vendor B.** Recorded as D-021. The PM sends the purchase order by 11 May (AC-123).

---

<sub>Armin K · fictional example from [project-operating-rhythm](https://github.com/armin-k-pm/project-operating-rhythm) · Template: [03 Decision brief](https://github.com/armin-k-pm/pmo-playbooks/blob/main/templates/03-decision-brief.md)</sub>
