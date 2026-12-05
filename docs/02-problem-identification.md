# 2. Sub-Domain and Problem Identification

## 2.1 Sub-Domain Selected

**Mess management in a university hostel:** publishing the menu, collecting feedback on meals, running menu polls and handling mess rebates, for Hostel D (Neeram Hall), TIET.

## 2.2 Existing System / Process

This is how the mess works today, from a student's side:

1. The committee agrees the menu with the caterer and posts it on the hostel WhatsApp group.
2. If the menu changes, a new message is posted. It looks the same as the first one.
3. To claim a rebate, a student collects a printed form, fills in the dates and reason, and drops it at the warden's office.
4. The office approves or rejects it on paper, and the rebate days are adjusted in the mess bill later.
5. To complain or give feedback, a student scans the QR code in the mess and fills in a web form.
6. The committee reads the responses, if it reads them at all. Nothing is sent back to the student.

## 2.3 Limitations of the Existing System

- The menu isn't stored anywhere, so there is no record of what was actually served on a given day.
- Rebate forms give no acknowledgement and no status. A lost form leaves no proof that it was ever submitted.
- Feedback can't be added up, so the committee can't tell a problem many students have from one that only one student has.
- The three channels share no data, so a complaint can't be linked to the menu it is about.

## 2.4 Problems to be Addressed

Table 2.1 lists the four problems, each with the survey evidence behind it (see Section 3.1 and Appendix B).

| ID | Problem Statement | Evidence / Source (survey, interview, observation) |
|---|---|---|
| P1 | The menu is announced on WhatsApp but never recorded, and changes are not visible. | Survey: 88.2% check the menu on WhatsApp, 58.8% have scrolled back to find it, and 92.2% have found the food different from what was announced. |
| P2 | Rebate applications on paper cannot be tracked by the student. | Survey: 15.7% were unsure how many rebate days were credited, and 52.9% would prefer to apply online and track it. |
| P3 | Feedback is collected but never answered or summarised. | Survey: 37.3% got no reply or saw no change after feedback, and 66.6% would not bother giving feedback if they expected no reply. |
| P4 | Students have no say in menu changes once polls stopped. | Open survey answer: the committee once ran polls to drop disliked dishes, but nothing changed and the polls stopped. |

**Table 2.1: Problems identified**

## 2.5 Proposed Solution (Brief)

I propose one role-based app for the mess, used by students, the committee, the warden, the contractor and an administrator. It keeps every published menu, with old versions, which fixes P1. Rebates are applied for online and carry a status from submission to decision, which fixes P2. Ratings and complaints are linked to the day's menu, every complaint gets a status, and the committee gets summary reports, which fixes P3. Menu polls with a recorded outcome address P4. Figure 2.1 shows how this splits into seven modules.

![The seven modules of the proposed system](images/modules.png)

*Figure 2.1: The seven modules of the proposed system*
