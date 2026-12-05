# 4. Use Case Narratives

I wrote narratives for all eleven use cases in the use case diagram (Figure 5.1), using the same names. Steps alternate between the actor and the system. Alternate flows are numbered by the step they branch from (for example, 3a), and exception flows are numbered E1, E2 and so on. The narratives are in Tables 4.1 to 4.11.

## 4.1 UC-01: Log In

| Field | Details |
|---|---|
| Use Case ID | UC-01 |
| Use Case Name | Log In |
| Primary Actor | Student, Mess Committee Member, Warden, Contractor or Administrator |
| Secondary Actor(s) | None |
| Purpose / Objective | Let a user sign in and see only the functions of their role |
| Related Requirements | FR-01, NFR-02 |
| Preconditions | The user has an account. |
| Trigger | The user opens the app. |
| Main Flow (Basic Path) | 1. User enters their roll number or employee ID and password.<br>2. System checks the credentials against the stored account.<br>3. System reads the role on the account.<br>4. System opens the home screen for that role. |
| Alternate Flow(s) | 2a. If the password is wrong, the system shows an error and the user tries again from step 1. |
| Exception Flow(s) | E1. If the account is deactivated, the system refuses access and asks the user to contact the administrator. |
| Postconditions | The user is signed in under exactly one role. |
| Business Rules / Notes | Passwords are stored as salted hashes (NFR-02). |

**Table 4.1: Use case narrative: UC-01**

## 4.2 UC-02: View Daily Menu

| Field | Details |
|---|---|
| Use Case ID | UC-02 |
| Use Case Name | View Daily Menu |
| Primary Actor | Student |
| Secondary Actor(s) | None |
| Purpose / Objective | Let a student check what is being served |
| Related Requirements | FR-03, NFR-01, NFR-03 |
| Preconditions | The student is logged in. |
| Trigger | The student opens the menu screen. |
| Main Flow (Basic Path) | 1. Student opens the menu screen.<br>2. System finds today's date and the next meal.<br>3. System shows the items and serving time.<br>4. System marks the menu "revised" if it changed after publishing. |
| Alternate Flow(s) | 1a. Student picks a past date, and the system shows the menu served that day. |
| Exception Flow(s) | E1. If no menu has been published, the system says so. |
| Postconditions | The menu is shown. No data changes. |
| Business Rules / Notes | Past menus are read-only. |

**Table 4.2: Use case narrative: UC-02**

## 4.3 UC-03: Publish or Revise Menu

| Field | Details |
|---|---|
| Use Case ID | UC-03 |
| Use Case Name | Publish or Revise Menu |
| Primary Actor | Mess Committee Member |
| Secondary Actor(s) | Student (receives the change alert) |
| Purpose / Objective | Record the menu for a date and meal, and any later change to it |
| Related Requirements | FR-04, FR-05 |
| Preconditions | The committee member is logged in. |
| Trigger | The committee agrees a menu or needs to change one. |
| Main Flow (Basic Path) | 1. Member picks a date and meal.<br>2. System shows the existing menu for it, if there is one.<br>3. Member enters or edits the items and submits.<br>4. System saves the menu with the author and time.<br>5. If it is a revision, system keeps the old version.<br>6. If it is today's menu, system alerts students. |
| Alternate Flow(s) | 3a. Member withdraws a published menu. It is marked withdrawn, not deleted. |
| Exception Flow(s) | E1. If the date has already passed, the system refuses the change. |
| Postconditions | The menu is saved and every older version is kept. |
| Business Rules / Notes | What was served can't be changed afterwards. |

**Table 4.3: Use case narrative: UC-03**

## 4.4 UC-04: Submit Meal Rating

| Field | Details |
|---|---|
| Use Case ID | UC-04 |
| Use Case Name | Submit Meal Rating |
| Primary Actor | Student |
| Secondary Actor(s) | None |
| Purpose / Objective | Record a student's rating of a meal against the menu that was served |
| Related Requirements | FR-06, FR-07, NFR-03, NFR-06, C3 |
| Preconditions | The student is logged in and the meal has been served. |
| Trigger | The student finishes a meal. |
| Main Flow (Basic Path) | 1. Student opens the rating screen for the meal.<br>2. System shows that meal's menu.<br>3. Student picks a score from 1 to 5, may add a comment, and submits.<br>4. System checks the student hasn't already rated this meal.<br>5. System saves the rating against the day's menu.<br>6. System shows the meal's average rating. |
| Alternate Flow(s) | 3a. Student skips the comment, and the score is saved on its own. |
| Exception Flow(s) | E1. If the student has already rated this meal, the system refuses and shows the earlier rating.<br>E2. If the day is over, the system refuses the rating. |
| Postconditions | The rating is saved and counted in the average. |
| Business Rules / Notes | One rating per meal, same day only (C3). Names never appear in averages (NFR-06). |

**Table 4.4: Use case narrative: UC-04**

## 4.5 UC-05: Apply for Mess Rebate

| Field | Details |
|---|---|
| Use Case ID | UC-05 |
| Use Case Name | Apply for Mess Rebate |
| Primary Actor | Student |
| Secondary Actor(s) | Warden (receives the application) |
| Purpose / Objective | Let a student claim a rebate for days away from the hostel |
| Related Requirements | FR-10, FR-11, FR-13, C2 |
| Preconditions | The student is logged in. |
| Trigger | The student plans to be away. |
| Main Flow (Basic Path) | 1. Student opens the rebate form.<br>2. Student enters the start date, end date and reason, and submits.<br>3. System checks there is at least one day's notice.<br>4. System checks the dates don't overlap an existing application.<br>5. System saves the application as Pending with a reference number.<br>6. System shows an acknowledgement with the reference and days claimed, and sends it to the warden. |
| Alternate Flow(s) | 6a. If the student withdraws it before the warden decides, it is marked Withdrawn. |
| Exception Flow(s) | E1. Less than one day's notice: the system refuses and states the rule.<br>E2. Overlapping dates: the system refuses and shows the existing application. |
| Postconditions | A pending application is visible to the student and the warden. |
| Business Rules / Notes | At least one day's notice (C2). No overlapping applications (FR-11). |

**Table 4.5: Use case narrative: UC-05**

## 4.6 UC-06: Process Rebate Application

| Field | Details |
|---|---|
| Use Case ID | UC-06 |
| Use Case Name | Process Rebate Application |
| Primary Actor | Warden |
| Secondary Actor(s) | Student (receives the decision) |
| Purpose / Objective | Record the warden's decision on a rebate and tell the student |
| Related Requirements | FR-12, FR-13, NFR-02, NFR-05, C5 |
| Preconditions | The warden is logged in and at least one application is pending. |
| Trigger | Applications are waiting for a decision. |
| Main Flow (Basic Path) | 1. Warden opens the list of pending applications.<br>2. System shows each one with the student, dates, days and reason.<br>3. Warden selects one and approves or rejects it, adding a remark if needed.<br>4. System records the decision, the warden's ID and the time.<br>5. If approved, system calculates the days credited.<br>6. System sets the final status and notifies the student. |
| Alternate Flow(s) | 3a. Partial approval: the warden approves fewer days than claimed, and both numbers are stored. |
| Exception Flow(s) | E1. If the student withdrew it in the meantime, the system says so and returns to step 1. |
| Postconditions | The application has a final status and the student has been told. |
| Business Rules / Notes | Only the warden can decide (C5, NFR-02). A decision can't be changed later. |

**Table 4.6: Use case narrative: UC-06**

## 4.7 UC-07: Register Complaint

| Field | Details |
|---|---|
| Use Case ID | UC-07 |
| Use Case Name | Register Complaint |
| Primary Actor | Student |
| Secondary Actor(s) | Mess Committee Member |
| Purpose / Objective | Record a complaint and let the student follow it |
| Related Requirements | FR-14, FR-15 |
| Preconditions | The student is logged in. |
| Trigger | The student has a problem with the food or service. |
| Main Flow (Basic Path) | 1. Student opens the complaint form.<br>2. Student picks a category and writes a description.<br>3. Student may attach a photo, then submits.<br>4. System saves the complaint with a reference number and the status "open".<br>5. System shows the reference and passes the complaint to the committee. |
| Alternate Flow(s) | 2a. Student links the complaint to a meal served that day. |
| Exception Flow(s) | E1. If the photo is larger than 5 MB, the system refuses the photo, and the complaint can be sent without it. |
| Postconditions | An open complaint is visible to the student and the committee. |
| Business Rules / Notes | Attaching a photo is optional, shown as «extend» in Figure 5.1. |

**Table 4.7: Use case narrative: UC-07**

## 4.8 UC-08: Update Complaint Status

| Field | Details |
|---|---|
| Use Case ID | UC-08 |
| Use Case Name | Update Complaint Status |
| Primary Actor | Mess Committee Member |
| Secondary Actor(s) | Student (raised the complaint) |
| Purpose / Objective | Record what was done about a complaint and close the loop |
| Related Requirements | FR-15, FR-16, NFR-05 |
| Preconditions | An open or in-progress complaint exists. |
| Trigger | The committee acts on a complaint. |
| Main Flow (Basic Path) | 1. Member opens the complaint list.<br>2. System shows the complaints, with a count for each category.<br>3. Member selects one and sets it to "in progress" or "resolved".<br>4. Member writes a remark on the action taken.<br>5. System saves the change with the member's ID and the time.<br>6. System notifies the student. |
| Alternate Flow(s) | 1a. Member filters the list by category or status to see which problems come up most. |
| Exception Flow(s) | E1. If the status is set to "resolved" without a remark, the system refuses the change. |
| Postconditions | The complaint has a new status and a remark, and the student knows. |
| Business Rules / Notes | A complaint can't be closed without saying what was done. |

**Table 4.8: Use case narrative: UC-08**

## 4.9 UC-09: Conduct Menu Poll

| Field | Details |
|---|---|
| Use Case ID | UC-09 |
| Use Case Name | Conduct Menu Poll |
| Primary Actor | Mess Committee Member |
| Secondary Actor(s) | Student (votes) |
| Purpose / Objective | Find out which dish students prefer, and record what was done about it |
| Related Requirements | FR-08, FR-09 |
| Preconditions | The committee member is logged in. |
| Trigger | The committee wants to change or test a dish. |
| Main Flow (Basic Path) | 1. Member enters a question, the options and a closing date.<br>2. System checks the details and publishes the poll.<br>3. Each student votes once.<br>4. System records each vote, checking for duplicates.<br>5. At the closing date, system closes the poll and counts the votes.<br>6. System shows the result to all students.<br>7. Member records the action taken against the next menu. |
| Alternate Flow(s) | 5a. Tie: the system flags it and the member decides at step 7. |
| Exception Flow(s) | E1. Fewer than two options, or a closing date in the past: the poll is not created.<br>E2. A second vote from the same student is refused.<br>E3. No votes: the poll closes with "no preference". |
| Postconditions | The result is visible and the action taken is recorded. |
| Business Rules / Notes | At least two options. One vote per student. |

**Table 4.9: Use case narrative: UC-09**

## 4.10 UC-10: Generate Feedback Report

| Field | Details |
|---|---|
| Use Case ID | UC-10 |
| Use Case Name | Generate Feedback Report |
| Primary Actor | Mess Committee Member |
| Secondary Actor(s) | Contractor (receives the report) |
| Purpose / Objective | Turn ratings and complaints into evidence for the caterer |
| Related Requirements | FR-16, FR-17, NFR-06 |
| Preconditions | Ratings or complaints exist for the chosen period. |
| Trigger | A weekly review or a meeting with the caterer. |
| Main Flow (Basic Path) | 1. Member picks a period and a report type.<br>2. System collects the ratings, complaints or rebate records for it.<br>3. System aggregates the ratings and finds the lowest-rated items.<br>4. System shows the report without any student names.<br>5. Member shares it with the contractor. |
| Alternate Flow(s) | 5a. The contractor logs in and opens the report directly. |
| Exception Flow(s) | E1. If there is no data for the period, the system says so and makes no report. |
| Postconditions | The report is available to the committee and the contractor. |
| Business Rules / Notes | Aggregates only (NFR-06). Aggregate ratings is an «include» in Figure 5.1. |

**Table 4.10: Use case narrative: UC-10**

## 4.11 UC-11: Manage User Accounts

| Field | Details |
|---|---|
| Use Case ID | UC-11 |
| Use Case Name | Manage User Accounts |
| Primary Actor | Administrator |
| Secondary Actor(s) | None |
| Purpose / Objective | Create, change and deactivate accounts |
| Related Requirements | FR-01, FR-02, NFR-05, C1 |
| Preconditions | The administrator is logged in. |
| Trigger | Someone joins or leaves the hostel or staff. |
| Main Flow (Basic Path) | 1. Admin enters the person's details and picks a role.<br>2. System checks no account exists for that ID.<br>3. System checks that a student is on the resident list.<br>4. System creates the account with a temporary password.<br>5. System confirms it. |
| Alternate Flow(s) | 1a. Admin changes the role of an existing account, for example when a student joins the committee.<br>1b. Admin deactivates an account. The records stay, but the person can't log in. |
| Exception Flow(s) | E1. Duplicate ID: the system shows the existing account.<br>E2. Not a resident: the system refuses a student account (C1). |
| Postconditions | The account exists with one role, or has been changed or deactivated. |
| Business Rules / Notes | Only residents get student accounts (C1). Every change is logged (NFR-05). |

**Table 4.11: Use case narrative: UC-11**
