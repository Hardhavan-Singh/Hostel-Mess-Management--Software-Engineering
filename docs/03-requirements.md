# 3. Requirement Gathering and Analysis

## 3.1 Method of Requirement Gathering

I used a **questionnaire**. I made a 15-question Google Form, the "Hostel Mess Experience Survey", and shared it on the Hostel D WhatsApp groups on 8 September 2026. **51 residents** replied. Every question was written to test one of the problems, so the answers could back up the requirements. A few of the questions:

- "Have you ever reached the mess and found the food different from what was announced?"
- "Have you ever been unsure how many rebate days were finally credited to you?"
- "How likely are you to submit feedback if you expect no response?" (scale of 1 to 5)
- "Would you rate individual meals if doing so took less than fifteen seconds?"

Why a survey? These are everyday problems shared by many students, and a survey is the quickest way to see how common each one is. The committee's side is different, since students never see it, so a short interview with committee members is planned as the next step. Until then, the rebate and committee-side requirements are provisional. The full questionnaire, all responses and a chart are in Appendix B.

> **SURVEY AT A GLANCE**
>
> **51** responses  ·  **15** questions  ·  shared on **8 September 2026**
>
> Headline result: **92.2%** had found the food different from the announced menu

**Limitation:** 51 replies is only about 6% of residents, and since the form went out on WhatsApp, it probably reached the students most active there.

Three answers stood out, and Figure 3.1 puts them side by side. Each one ended up shaping a requirement: menu versions (FR-05), online rebates (FR-10) and a rating that takes seconds (NFR-03).

![Three survey results that shaped the requirements](images/survey-donuts.png)

*Figure 3.1: Three survey results that shaped the requirements*

One open answer described the whole problem in a line: “Everything is cluttered they should be in one application.” Another led directly to the menu poll module (P4).

## 3.2 Intended Users / Stakeholders

| Stakeholder / User | Role and Responsibilities | Interest in the System |
|---|---|---|
| Student | Eats in the mess; views the menu, rates meals, votes in polls, raises complaints, applies for rebates | Knowing what is served, being heard, getting rebates without chasing the office |
| Mess Committee Member | Publishes and revises the menu, runs polls, handles complaints, generates reports | Real data to take to the caterer; less time collecting feedback by hand |
| Warden | Approves or rejects rebate applications | No paper forms; a record of every decision |
| Mess Contractor (Sodexo) | Cooks and serves; receives rating and complaint reports | Knowing which dishes students dislike, with numbers |
| Administrator | Creates accounts, assigns roles, deactivates accounts | Only real residents and staff can use the system |

**Table 3.1: Stakeholders**

## 3.3 Functional Requirements

Table 3.2 lists the functional requirements. Priority is High (H), Medium (M) or Low (L), and the last column shows which problem each one solves.

| ID | Functional Requirement | Priority (H/M/L) | Addresses Problem |
|---|---|---|---|
| FR-01 | The system shall let a user log in with a roll number or employee ID and a password, and show only the functions of their role. | H | All |
| FR-02 | The system shall let the administrator create, edit and deactivate user accounts. | M | All |
| FR-03 | The system shall display the menu for all three meals of the current day, and the menu served on any past date. | H | P1 |
| FR-04 | The system shall let a committee member publish the menu for a chosen date and meal. | H | P1 |
| FR-05 | The system shall keep the previous version when a menu is revised, and notify students when the current day's menu changes. | M | P1 |
| FR-06 | The system shall let a student rate a meal from 1 to 5, with an optional comment, once per meal and only on the day it is served. | H | P3 |
| FR-07 | The system shall link every rating to that day's menu and display the average rating to students. | M | P1, P3 |
| FR-08 | The system shall let a committee member create a poll between menu items and allow each student one vote. | M | P4 |
| FR-09 | The system shall display the poll result to all students and record the action taken against the next menu. | M | P4 |
| FR-10 | The system shall let a student apply for a rebate with a start date, end date and reason, and acknowledge it immediately. | H | P2 |
| FR-11 | The system shall reject a rebate application made less than one day before the start date, or one that overlaps an existing application. | H | P2 |
| FR-12 | The system shall show pending applications to the warden for full approval, partial approval or rejection, and record who decided and when. | H | P2 |
| FR-13 | The system shall notify the student of the decision and days credited, and show the status and history of their applications. | H | P2 |
| FR-14 | The system shall let a student register a complaint under a category with an optional photo, and give it a reference number and the status "open". | H | P3 |
| FR-15 | The system shall let a committee member set a complaint to "in progress" or "resolved" with a remark, visible to the student. | M | P3 |
| FR-16 | The system shall generate reports for a chosen period: average ratings and lowest-rated items, complaints by category and status, and approved rebate days. | M | P2, P3 |
| FR-17 | The system shall make the rating and complaint reports available to the contractor. | L | P3 |

**Table 3.2: Functional requirements**

Rebates carry the most high-priority requirements, which makes sense: that's where a lost form actually costs a student money. Figure 3.2 shows how the requirements spread across modules.

![Functional requirements by module and priority](images/fr-modules.png)

*Figure 3.2: Functional requirements by module and priority*

## 3.4 Non-Functional Requirements

Table 3.3 gives each category one measurable target, so every NFR can actually be tested rather than just claimed.

| ID | Category | Non-Functional Requirement |
|---|---|---|
| NFR-01 | Performance | The current day's menu shall load within 3 seconds, with at least 200 users logged in at meal times. |
| NFR-02 | Security | Passwords shall be stored only as salted hashes, and only a user with the warden role shall be able to approve a rebate. |
| NFR-03 | Usability | A student shall be able to submit a meal rating in under 15 seconds on a mobile browser 360 px or wider. |
| NFR-04 | Reliability / Availability | The system shall be available 99% of the time between 7 AM and 10 PM, and no acknowledged submission shall be lost. |
| NFR-05 | Auditability | Every approval, rejection and status change shall be logged with the user ID and a timestamp. |
| NFR-06 | Privacy | Ratings and comments shall be shown to the committee and contractor only as averages of at least 5 responses, never per student. |

**Table 3.3: Non-functional requirements**

## 3.5 Constraints and Assumptions

Most of the constraints in Table 3.4 come straight from existing hostel rules. C4 is about budget and C6 is the legal one.

| ID | Type | Constraint |
|---|---|---|
| C1 | Policy | Only registered residents of the hostel can hold a student account. |
| C2 | Policy | A rebate must be applied for at least one day in advance (current hostel rule). |
| C3 | Policy | A meal can be rated once per student, and only on the day it is served. |
| C4 | Budget / Platform | No budget: the system must run on institute servers with free, open-source software and no paid third-party services. |
| C5 | Policy | Rebate approval rests with the warden and cannot be delegated. |
| C6 | Legal | Student data must be handled in line with institute policy and India's Digital Personal Data Protection Act, 2023. |

**Table 3.4: Constraints**

**Assumptions.** Every resident has a smartphone with internet access. The institute can share the list of residents for creating accounts. The committee and the contractor are willing to use the app instead of WhatsApp and paper.
