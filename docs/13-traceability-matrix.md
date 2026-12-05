# 13. Traceability Matrix

The matrix traces each requirement back to the problem it solves, and forward to its use case, DFD process, classes and diagrams. I mainly used it as a check. Does every requirement have a use case? Does every DFD process cover a requirement? Is there anything in a diagram that no requirement asked for? If any answer was wrong, something needed fixing.

*Short forms:* UCD use case diagram, AD-R / AD-P rebate / poll activity diagram, SD/CoD sequence and collaboration diagrams, STM state chart.

**Table 13.1: Traceability of functional requirements**

| FR | Problem | Use case | DFD | Main classes | Diagrams |
|---|---|---|---|---|---|
| FR1 | All | UC-01, UC-11 | 1.0 | User + 5 subclasses | UCD |
| FR2 | All | UC-11 | 1.0 | Administrator | UCD |
| FR3 | P1 | UC-02 | 2.0 | Menu, MenuItem | UCD |
| FR4 | P1 | UC-03 | 2.0 | CommitteeMember, Menu | UCD |
| FR5 | P1 | UC-03 | 2.0 | Menu (version), Notification | UCD |
| FR6 | P3 | UC-04 | 3.0 | Rating (isDuplicate) | UCD |
| FR7 | P1, P3 | UC-04 | 3.0 | Rating, Menu (getAverageRating) | UCD |
| FR8 | P3 | UC-09 | 6.0 | Poll, PollOption, Vote | UCD, AD-P |
| FR9 | P1, P3 | UC-09 | 6.0, 2.0 | Poll (computeResult, actionTaken) | UCD, AD-P |
| FR10 | P2 | UC-05 | 4.1, 4.3 | Student, RebateApplication | AD-R, SD/CoD, STM |
| FR11 | P2 | UC-05 | 4.2 | RebateApplication (validateNotice) | AD-R, SD/CoD, STM |
| FR12 | P2 | UC-06 | 4.4, 4.5 | Warden, RebateApplication | AD-R, SD/CoD, STM |
| FR13 | P2 | UC-05, UC-06 | 4.6 | Notification, RebateApplication | AD-R, SD/CoD, STM |
| FR14 | P3 | UC-07 | 5.0 | Complaint | UCD (extend) |
| FR15 | P3 | UC-07, UC-08 | 5.0 | Complaint (updateStatus) | UCD |
| FR16 | P2, P3 | UC-08, UC-10 | 7.0 | Report, MenuItem | UCD (include) |
| FR17 | P3 | UC-10 | 7.0 | Contractor, Report | UCD |

**Table 13.2: Where non-functional requirements and constraints are handled**

| ID | Where it is handled in the design |
|---|---|
| NFR1 | UC-04 needs only a score; came from survey Q14 |
| NFR2 | Today's menu is read from one store, D2 Menus |
| NFR3 | User.passwordHash; approveRebate() only in Warden; Warden lane in AD-R |
| NFR4 | Acknowledgement is sent only after the record is stored (AD-R, DFD 4.3) |
| NFR5 | decidedOn, decisionRemark and handledBy attributes |
| NFR6 | Report shows only aggregates (UC-10) |
| C1 | UC-11, E2 |
| C2 | validateNotice(); first check in AD-R, SD and STM |
| C3 | Rating.isDuplicate(); UC-04 E1 and E2 |
| C4 | Free tools and institute hosting (Section 14.3) |
| C5 | Same as NFR3: approval exists only in the Warden class |
