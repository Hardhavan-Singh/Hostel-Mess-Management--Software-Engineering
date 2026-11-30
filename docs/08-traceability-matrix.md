# Traceability Matrix

This table follows each functional requirement back to the problem it solves and
forward to the use case and diagrams where it shows up. I used it as a check
while making the diagrams: if a requirement had no use case, or a diagram showed
something no requirement asked for, one of them was wrong.

**Problems (from Section 3)**

- **P1**: The menu is announced on WhatsApp but never recorded.
- **P2**: Rebate applications on paper cannot be tracked.
- **P3**: Feedback through the QR form goes in, but nothing comes back.

User management does not solve one problem by itself. It is what lets every
other function know who the user is, so it is marked "All".

**Short forms used in the table**

- **UCD**: use case diagram. **CD**: class diagram.
- **AD-R**: rebate activity diagram. **AD-P**: menu poll activity diagram.
- **SD/CoD**: sequence and collaboration diagrams. **STM**: state chart.
- **DFD process**: the process number in the Level-0 DFD.

## Functional requirements

| FR | Requirement (short) | Problem | Use case | DFD process | Main classes | Other diagrams |
|---|---|---|---|---|---|---|
| FR1 | Log in with roll no. / employee ID | All | UC-01 | 1.0 | User | UCD |
| FR2 | One of five roles per user | All | UC-01, UC-11 | 1.0 | User + 5 subclasses | UCD |
| FR3 | Functions limited by role | All | UC-01, UC-11 | 1.0 | User | UCD |
| FR4 | Admin creates / edits / deactivates accounts | All | UC-11 | 1.0 | Administrator, User | UCD |
| FR5 | Show today's menu, all three meals | P1 | UC-02 | 2.0 | Menu, MenuItem | UCD |
| FR6 | Committee publishes a menu | P1 | UC-03 | 2.0 | CommitteeMember, Menu | UCD |
| FR7 | Revisions keep the old version | P1 | UC-03 | 2.0 | Menu (version, status) | UCD |
| FR8 | Past menus can be looked up | P1 | UC-02, UC-03 | 2.0 | Menu | UCD |
| FR9 | Students told when today's menu changes | P1 | UC-03 | 2.0 | Notification | UCD |
| FR10 | Rate a meal 1 to 5 on the day | P3 | UC-04 | 3.0 | Rating | UCD |
| FR11 | Optional comment with rating | P3 | UC-04 | 3.0 | Rating | UCD |
| FR12 | One rating per student per meal | P3 | UC-04 | 3.0 | Rating (isDuplicate) | UCD |
| FR13 | Rating linked to that day's menu | P1, P3 | UC-04 | 3.0 | Rating, Menu | UCD |
| FR14 | Students see average rating | P3 | UC-04 | 3.0 | Menu (getAverageRating) | UCD |
| FR15 | Committee creates a menu poll | P3 | UC-09 | 6.0 | Poll, PollOption | UCD, AD-P |
| FR16 | One vote per student per poll | P3 | UC-09 | 6.0 | Vote (isDuplicate) | UCD, AD-P |
| FR17 | Poll result shown to everyone | P3 | UC-09 | 6.0 | Poll (computeResult) | UCD, AD-P |
| FR18 | Action taken on result is recorded | P1, P3 | UC-09 | 6.0 → 2.0 | Poll (actionTaken) | UCD, AD-P |
| FR19 | Apply for rebate with dates and reason | P2 | UC-05 | 4.0 (4.1) | Student, RebateApplication | UCD, AD-R, SD/CoD, STM |
| FR20 | Instant acknowledgement | P2 | UC-05 | 4.0 (4.3) | RebateApplication | AD-R, SD/CoD, STM |
| FR21 | Refuse if under one day's notice or dates overlap | P2 | UC-05 | 4.0 (4.2) | RebateApplication (validateNotice) | AD-R, SD/CoD, STM |
| FR22 | Pending list shown to warden | P2 | UC-06 | 4.0 (4.4) | Warden | UCD, AD-R, SD/CoD |
| FR23 | Record who decided and when | P2 | UC-06 | 4.0 (4.5) | RebateApplication (decidedOn) | AD-R, SD/CoD |
| FR24 | Tell student the decision and days | P2 | UC-06 | 4.0 (4.6) | Notification | AD-R, SD/CoD, STM |
| FR25 | Student sees status and history | P2 | UC-05 | 4.0 | RebateApplication | UCD |
| FR26 | Register complaint, optional photo | P3 | UC-07 | 5.0 | Complaint (photoPath) | UCD (extend) |
| FR27 | Complaint gets reference, status "open" | P3 | UC-07 | 5.0 | Complaint | UCD |
| FR28 | Committee updates status with remark | P3 | UC-08 | 5.0 | Complaint (updateStatus) | UCD |
| FR29 | Student sees complaint status | P3 | UC-07, UC-08 | 5.0 | Complaint | UCD |
| FR30 | Complaint counts by category | P3 | UC-08 | 5.0 | Complaint | UCD |
| FR31 | Average ratings report | P3 | UC-10 | 7.0 | Report | UCD (include) |
| FR32 | Lowest-rated meals and items | P3 | UC-10 | 7.0 | Report, MenuItem | UCD |
| FR33 | Complaint summary | P3 | UC-10 | 7.0 | Report | UCD |
| FR34 | Approved rebate days report | P2 | UC-10 | 7.0 | Report | UCD |
| FR35 | Reports available to contractor | P3 | UC-10 | 7.0 | Contractor, Report | UCD |

Every FR traces to at least one use case, and every DFD process covers at least
one FR. Each of the eleven main use cases in the use case diagram has a
narrative. The three smaller ones (Aggregate ratings, Attach photograph, Partial
approval) are covered as a step or an alternate flow inside UC-10, UC-07 and
UC-06. No diagram contains a function that is not in this table.

## Non-functional requirements and constraints

These do not map to one use case each, so I have listed where in the design
each one is handled.

| ID | Requirement (short) | Where it is handled |
|---|---|---|
| NFR1 | Rating in under 15 seconds | UC-04 has only one required input (the score). Came from survey Q14 |
| NFR2 | Works on a mobile browser | Design choice for the interface |
| NFR3 | Menu loads within 3 seconds | Today's menu comes from a single store (D2 Menus) |
| NFR4 | 200 users at once | Sizing for meal times |
| NFR5 | Passwords stored hashed | User.passwordHash in the class diagram |
| NFR6 | Only the warden approves rebates | approveRebate() exists only in the Warden class; Warden lane in AD-R |
| NFR7 | Nothing lost once acknowledged | Acknowledgement is sent only after the record is stored (AD-R, DFD 4.3) |
| NFR8 | Available especially at meal times | Deployment requirement |
| NFR9 | Every decision logged with author and time | decidedOn, handledBy, decisionRemark attributes |
| NFR10 | Ratings shown only as averages | UC-10 step 5; Report shows aggregates |
| C1 | Only residents get student accounts | UC-11, E2 |
| C2 | One day's notice for rebates | validateNotice(); first guard in AD-R, SD and STM |
| C3 | One rating per meal, same day | Rating.isDuplicate(); UC-04 E1 and E2 |
| C4 | No paid third-party services | Feasibility analysis |
| C5 | Warden's approval cannot be delegated | Same as NFR6 |
