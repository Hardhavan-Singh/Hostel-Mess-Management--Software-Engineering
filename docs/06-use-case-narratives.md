# 6. Use Case Narratives

In each table, an alternate flow (A) still reaches the goal another way, while an exception flow (E) means the goal isn't reached.

**Table 6.1: UC-01 Log In**

| Field | Description |
|---|---|
| Actors | Student, Committee Member, Warden, Contractor, Administrator |
| Requirements | FR1, NFR3 |
| Precondition | The user has an account. |
| Main flow | 1. User enters ID and password.<br>2. System checks the credentials.<br>3. System finds the user's role.<br>4. System shows the home screen for that role. |
| Alternate / exception flows | A1 Wrong password: error shown, back to step 1.<br>E1 Account deactivated: access denied, contact the administrator. |
| Postcondition | User is logged in under their role. |

**Table 6.2: UC-02 View Daily Menu**

| Field | Description |
|---|---|
| Actors | Student |
| Requirements | FR3, NFR1, NFR2 |
| Precondition | Student is logged in. |
| Main flow | 1. Student opens the menu.<br>2. System picks today's date and the next meal.<br>3. System shows the items and serving time.<br>4. System marks the menu if it has been revised. |
| Alternate / exception flows | A1 Other date: student picks a past date and sees that day's menu.<br>E1 No menu published: system says so. |
| Postcondition | Menu is shown; no data changes. |

**Table 6.3: UC-03 Publish or Revise Menu**

| Field | Description |
|---|---|
| Actors | Committee Member (Student receives the alert) |
| Requirements | FR4, FR5 |
| Precondition | Committee member is logged in. |
| Main flow | 1. Member selects a date and meal.<br>2. Member enters or edits the items and submits.<br>3. System stores the menu with author and time.<br>4. If it is a revision, system keeps the old version.<br>5. If it is today's menu, system notifies students. |
| Alternate / exception flows | A1 Withdraw: a menu can be withdrawn; it is marked, not deleted.<br>E1 Past date: refused, since what was served must not be changed later. |
| Postcondition | Menu is recorded and old versions are kept. |

**Table 6.4: UC-04 Submit Meal Rating**

| Field | Description |
|---|---|
| Actors | Student |
| Requirements | FR6, FR7, NFR1, NFR6, C3 |
| Precondition | Student is logged in and the meal has been served. |
| Main flow | 1. Student opens the rating screen for the meal.<br>2. Student picks a score from 1 to 5, and may add a comment.<br>3. System checks the student has not rated this meal.<br>4. System stores the rating against the day's menu.<br>5. System shows the meal's average rating. |
| Alternate / exception flows | A1 No comment: rating is stored alone.<br>E1 Already rated: refused, earlier rating shown.<br>E2 Rating window closed: refused. |
| Postcondition | Rating is stored and counted in the average. |

**Table 6.5: UC-05 Apply for Mess Rebate**

| Field | Description |
|---|---|
| Actors | Student (Warden receives it) |
| Requirements | FR10, FR11, FR13, C2 |
| Precondition | Student is logged in. |
| Main flow | 1. Student enters start date, end date and reason, and submits.<br>2. System checks there is at least one day's notice.<br>3. System checks the dates don't overlap an existing application.<br>4. System stores it as "Pending" with a reference.<br>5. System shows an acknowledgement and sends it to the warden. |
| Alternate / exception flows | E1 Short notice: refused with the rule stated.<br>E2 Overlapping dates: refused, existing application shown. |
| Postcondition | A pending application is visible to the student and warden. |

**Table 6.6: UC-06 Process Rebate Application**

| Field | Description |
|---|---|
| Actors | Warden (Student receives the decision) |
| Requirements | FR12, FR13, NFR3, NFR5, C5 |
| Precondition | Warden is logged in; at least one application is pending. |
| Main flow | 1. Warden opens the pending list and selects an application.<br>2. Warden approves or rejects it, with an optional remark.<br>3. System records the decision, the warden and the time.<br>4. If approved, system calculates the days credited.<br>5. System notifies the student. |
| Alternate / exception flows | A1 Partial approval: warden approves fewer days; both numbers are stored.<br>E1 Withdrawn: student withdrew it meanwhile; warden goes back to the list. |
| Postcondition | Application has a final status and the student is told. |

**Table 6.7: UC-07 Register Complaint**

| Field | Description |
|---|---|
| Actors | Student (Committee receives it) |
| Requirements | FR14, FR15 |
| Precondition | Student is logged in. |
| Main flow | 1. Student picks a category and writes a description.<br>2. Student may attach a photo, then submits.<br>3. System stores it with a reference and status "open".<br>4. System shows the reference and sends it to the committee. |
| Alternate / exception flows | A1 About a meal: complaint is linked to that day's menu.<br>E1 Photo too large: photo refused, complaint can go without it. |
| Postcondition | Complaint is "open" and visible to the student and committee. |

**Table 6.8: UC-08 Update Complaint Status**

| Field | Description |
|---|---|
| Actors | Committee Member (Student is told) |
| Requirements | FR15, FR16, NFR5 |
| Precondition | An open or in-progress complaint exists. |
| Main flow | 1. Member opens the complaint list, filtered by status or category.<br>2. Member selects a complaint and sets "in progress" or "resolved".<br>3. Member writes a remark on the action taken.<br>4. System stores the change with author and time.<br>5. System notifies the student. |
| Alternate / exception flows | E1 No remark: a complaint cannot be resolved without one. |
| Postcondition | Status is updated with a remark and the student is told. |

**Table 6.9: UC-09 Conduct Menu Poll**

| Field | Description |
|---|---|
| Actors | Committee Member, Student |
| Requirements | FR8, FR9 |
| Precondition | Committee member is logged in. |
| Main flow | 1. Member creates a poll with a question, options and closing date.<br>2. System publishes it to students.<br>3. Each student votes once.<br>4. At the closing date, system closes the poll and counts votes.<br>5. System shows the result to all students.<br>6. Member records the action taken against the next menu. |
| Alternate / exception flows | A1 Tie: system flags it and the member decides.<br>E1 Second vote: refused.<br>E2 No votes: poll closes with "no preference".<br>E3 Fewer than two options or a past closing date: poll not created. |
| Postcondition | Result is visible and the action taken is recorded. |

**Table 6.10: UC-10 Generate Feedback Report**

| Field | Description |
|---|---|
| Actors | Committee Member (Contractor receives it) |
| Requirements | FR16, FR17, NFR6 |
| Precondition | Data exists for the chosen period. |
| Main flow | 1. Member picks a period and report type.<br>2. System collects the ratings, complaints or rebate records.<br>3. System calculates averages and finds the lowest-rated items.<br>4. System shows the report without student names.<br>5. Member shares it with the contractor. |
| Alternate / exception flows | A1 Contractor opens the report directly.<br>E1 No data for the period: no report produced. |
| Postcondition | Report is available to the committee and contractor. |

**Table 6.11: UC-11 Manage User Accounts**

| Field | Description |
|---|---|
| Actors | Administrator |
| Requirements | FR1, FR2, C1, NFR5 |
| Precondition | Administrator is logged in. |
| Main flow | 1. Admin enters the person's details and picks a role.<br>2. System checks no account exists for that ID.<br>3. System creates the account with a temporary password.<br>4. System confirms it. |
| Alternate / exception flows | A1 Change role: e.g. a student joins the committee.<br>A2 Deactivate: e.g. a student leaves; records are kept, login stops.<br>E1 Duplicate ID: existing account shown.<br>E2 Not a resident: student account refused (C1). |
| Postcondition | Account exists with one role, or is updated or deactivated. |
