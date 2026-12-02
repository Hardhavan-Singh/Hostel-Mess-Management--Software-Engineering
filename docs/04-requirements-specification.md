# 4. Software Requirements Specification

There are **17 functional requirements** across seven modules, **6 non-functional requirements** and **5 constraints**.

**Table 4.1: Functional requirements**

| ID | Module | Requirement |
|---|---|---|
| FR1 | Users | Users log in with a roll number or employee ID and see only their role's functions (student, committee, warden, contractor, administrator). |
| FR2 | Users | The administrator creates, edits and deactivates accounts. |
| FR3 | Menu | Students see today's menu for all three meals, and the menu of any past day. |
| FR4 | Menu | A committee member publishes the menu for a date and meal. |
| FR5 | Menu | A revised menu keeps its old version, and students are alerted if today's menu changes. |
| FR6 | Rating | A student rates a meal 1 to 5 on the day it is served, with an optional comment, once per meal. |
| FR7 | Rating | Each rating is linked to that day's menu, and students can see the average. |
| FR8 | Poll | A committee member creates a poll between menu items; each student votes once. |
| FR9 | Poll | Everyone sees the result, and the action taken is recorded against the next menu. |
| FR10 | Rebate | A student applies with a start date, end date and reason, and gets an instant acknowledgement. |
| FR11 | Rebate | An application is refused if it gives less than one day's notice or overlaps an existing one. |
| FR12 | Rebate | The warden sees pending applications and approves (fully or partly) or rejects them; who decided and when is recorded. |
| FR13 | Rebate | The student is told the decision and days credited, and can see the history of their applications. |
| FR14 | Complaint | A student registers a complaint under a category, with an optional photo; it gets a reference number and the status "open". |
| FR15 | Complaint | A committee member marks it "in progress" or "resolved" with a remark, and the student can see this. |
| FR16 | Reports | Reports for any period: average ratings and lowest-rated items, complaints by category and status, and approved rebate days. |
| FR17 | Reports | The contractor can view the rating and complaint reports. |

**Table 4.2: Non-functional requirements**

| ID | Type | Requirement |
|---|---|---|
| NFR1 | Usability | Rating a meal takes under 15 seconds; works on a phone browser. |
| NFR2 | Performance | Today's menu loads in under 3 seconds with 200 users at once at meal times. |
| NFR3 | Security | Passwords are stored hashed; only the warden can approve rebates. |
| NFR4 | Reliability | Nothing is lost once acknowledged; the system stays up around meal times. |
| NFR5 | Auditability | Every approval, rejection and status change is saved with who did it and when. |
| NFR6 | Privacy | The committee and contractor see only average ratings, never who gave them. |

**Table 4.3: Constraints**

| ID | Constraint |
|---|---|
| C1 | Only hostel residents can have a student account. |
| C2 | A rebate needs at least one day's notice (current hostel rule). |
| C3 | One rating per student per meal, only on the day it is served. |
| C4 | Must run on institute servers with no paid third-party services. |
| C5 | Only the warden can approve rebates; this can't be handed to anyone else. |

**Assumptions:** every resident has a smartphone with internet, the institute can share the list of residents, and the committee and contractor are willing to use the app. **Out of scope:** cooking, queues, buying supplies and the mess bill itself (though the rebate figures are meant for billing).
