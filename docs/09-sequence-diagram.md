# 9. Sequence Diagram

Both the sequence and collaboration diagrams show one scenario, where a student applies for a rebate and the warden decides on it. I picked it because it has two decisions and creates new objects partway through. It also follows the same flow as the rebate activity diagram and the Level-1 DFD, so I could check all three against each other.

![Sequence diagram for applying for and processing a rebate](../diagrams/exports/sequence-diagram.png)

*Figure 9.1: Sequence diagram for applying for and processing a rebate*

**Table 9.1: Messages in the sequence diagram**

| No. | From → To | Message | Req. |
|---|---|---|---|
| 1 | Student → Student | applyRebate(start, end, reason) | FR10 |
| 2 | Student → RebateApplication | «create» submit() | FR10 |
| 3 | RebateApplication → itself | validateNotice() | FR11, C2 |
| 4 | RebateApplication → itself | [valid] calculateDays(); returns applicationId, Pending | FR10 |
| 5 | Warden → Warden | viewPendingApplications() | FR12 |
| 6a / 6b | Warden → RebateApplication | [approve] approve(days, remark, by) / [reject] reject(remark, by) | FR12, NFR3 |
| 7 | RebateApplication → Notification | «create» send() | FR13 |
| 8 | Student → Notification | markRead() | FR13 |

**Notation.** Lifelines are dashed and activation bars show when an object is working. RebateApplication and Notification start lower down because they are created mid-way by «create» messages. Calls are solid lines with filled arrowheads, and returns are dashed. Two **alt** fragments show the branches: valid versus invalid application, and approve versus reject. Every message is an operation in the class diagram.
