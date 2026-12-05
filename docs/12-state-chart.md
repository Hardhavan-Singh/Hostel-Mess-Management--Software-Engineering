# 12. State Chart

The class diagram only says RebateApplication has a status. The state chart shows which status can follow which. I chose this class because it has the most states and rules. A complaint, by comparison, just goes from open to in progress to resolved.

![State chart for RebateApplication](../diagrams/exports/state-chart-rebate.png)

*Figure 12.1: State chart for RebateApplication*

**Table 12.1: States of a rebate application**

| State | Meaning | Action |
|---|---|---|
| Validating | Just submitted, being checked | do / validateNotice() |
| Declined | Refused by the system: short notice or overlapping dates | entry / return reason |
| Pending | Waiting for the warden | entry / send acknowledgement |
| Approved | All days claimed were approved | entry / credit full days |
| Partially approved | Fewer days approved than claimed | entry / credit approved days |
| Rejected | Turned down by the warden | entry / record remark |
| Withdrawn | Cancelled by the student while pending | None |

Transitions are written as *event [guard] / action*, and every event is an operation of the class. **approve(days, remark, by)** leads to Approved when [days = daysClaimed] and to Partially approved when [days < daysClaimed]. **withdraw()** is possible only from Pending, so once the warden decides, the application cannot be changed. **Declined** and **Rejected** are separate states because they mean different things. Declined is the system applying the notice rule, while Rejected is the warden's own decision.
