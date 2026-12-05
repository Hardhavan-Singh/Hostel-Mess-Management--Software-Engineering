# 7. Other Relevant Diagrams

I added one: a **state chart for RebateApplication** (Figure 7.1), with its states described in Table 7.1. The class diagram only says a rebate application has a status. It doesn't say which status can follow which, and that's where the real rules of the rebate process sit. I didn't draw one for Complaint because its life is a straight line from open to resolved, so it wouldn't add anything.

![State Chart for RebateApplication](../diagrams/exports/state-chart-rebate.png)

*Figure 7.1: State Chart for RebateApplication*

| State | Meaning | Action |
|---|---|---|
| Validating | Just submitted, being checked | do / validateNotice() |
| Declined | Refused by the system: short notice or overlapping dates | entry / return reason |
| Pending | Waiting for the warden | entry / send acknowledgement |
| Approved | All days claimed were approved | entry / credit full days |
| Partially approved | Fewer days approved than claimed | entry / credit approved days |
| Rejected | Turned down by the warden | entry / record remark |
| Withdrawn | Cancelled by the student while pending | None |

**Table 7.1: States of a rebate application**

Transitions follow the form *event [guard] / action*. approve(days, remark, by) leads to Approved when [days = daysClaimed] and to Partially approved when [days < daysClaimed]. withdraw() only works from Pending, so a decided application can't change. Declined (the system's notice rule) and Rejected (the warden's call) are kept as separate states.
