# 5. Software Modelling and Design (UML)

I drew every diagram in draw.io, which our faculty allowed in place of RSA or Lucid, and exported each one at high resolution so the labels stay readable. Actors, classes and processes keep the same names in every diagram. That way you can follow, say, RebateApplication from the class diagram through the sequence diagram and into the DFDs without it changing name.

## 5.1 Use Case Diagram

![Use Case Diagram of the Hostel Mess Management System](../diagrams/exports/use-case-diagram.png)

*Figure 5.1: Use Case Diagram of the Hostel Mess Management System*

**Description of the diagram:**

The diagram shows five actors around the system boundary and the eleven use cases from Chapter 4, numbered UC-01 to UC-11. Students and the administrator sit on the left. The contractor, mess committee and warden are on the right.

All five actors connect to Log in, because every role has to sign in first. Conduct menu poll is the only use case with two actors: the committee creates the poll and students vote. Generate feedback report always includes Aggregate ratings, so that is an «include». Attach photograph and Partial approval only happen sometimes, so they «extend» Register complaint and Process rebate application.

**Related use cases / requirements:**

UC-01 to UC-11; FR-01 to FR-17.

**Self-check:**

- [x] All actors from Table 3.1 that use the system are shown
- [x] Use case names match Chapter 4 exactly
- [x] System boundary is drawn and named
- [x] «include» and «extend» are used correctly, not as a flowchart

## 5.2 Class Diagram

![Class Diagram of the Hostel Mess Management System](../diagrams/exports/class-diagram.png)

*Figure 5.2: Class Diagram of the Hostel Mess Management System*

**Description of the diagram:**

The classes came from the nouns in my use case narratives. Anything that turned out to be just an attribute, or something outside the system, I dropped. Every attribute has a type, and every operation lists its parameters.

User is abstract, because nobody is just a "user". Student, CommitteeMember, Warden, Contractor and Administrator inherit from it. Poll to PollOption is the one composition: delete a poll and its options go too, and a poll needs at least two (2..*). Menu to MenuItem is a plain many-to-many association, since a dish like paneer butter masala appears on many menus. RebateApplication keeps daysClaimed and daysApproved separately so a partial approval keeps both numbers, and approveRebate() exists only in Warden, which is how NFR-02 and C5 show up in the design. Table 5.1 lists every relationship with its multiplicity.

**Related use cases / requirements:**

UC-01 to UC-11; FR-01 to FR-17; NFR-02, NFR-05.

**Self-check:**

- [x] Classes come from the nouns in the requirements
- [x] Attributes and operations are listed with types and parameters
- [x] Multiplicity is shown on associations
- [x] Relationship types are chosen correctly

| From | Relationship | To | Multiplicity | Label |
|---|---|---|---|---|
| User | Generalisation | 5 role classes | - | is a |
| CommitteeMember | Association | Menu | 1 to 0..* | publishes |
| Menu | Association | MenuItem | 0..* to 1..* | contains |
| Student | Association | Rating | 1 to 0..* | submits |
| Menu | Association | Rating | 1 to 0..* | receives |
| Student | Association | RebateApplication | 1 to 0..* | submits |
| Warden | Association | RebateApplication | 1 to 0..* | decides |
| Student | Association | Complaint | 1 to 0..* | registers |
| CommitteeMember | Association | Complaint | 1 to 0..* | handles |
| Complaint | Association | Menu | 0..* to 0..1 | concerns |
| CommitteeMember | Association | Poll | 1 to 0..* | creates |
| Poll | **Composition** | PollOption | 1 to 2..* | offers |
| Student | Association | Vote | 1 to 0..* | casts |
| PollOption | Association | Vote | 1 to 0..* | receives |
| CommitteeMember / Contractor | Association | Report | 1 to 0..* | generates / views |
| User | Association | Notification | 1 to 0..* | receives |

**Table 5.1: Relationships in the class diagram**

## 5.3 Activity Diagram(s)

I drew two of these. The rebate one was an easy pick, since it has the most rules. The menu poll was chosen for a different reason: it's the only workflow with steps that genuinely happen in parallel, plus a loop, so between the two diagrams every main notation gets used.

![Activity Diagram for Applying for and Processing a Rebate](../diagrams/exports/activity-diagram.png)

*Figure 5.3: Activity Diagram for Applying for and Processing a Rebate*

**Description of the diagram:**

There are three swimlanes: Student, System and Warden. First the system checks the notice period, then it checks for overlapping dates. Fail either one and the activity ends there with a rejection. A valid application is stored as Pending and acknowledged, then moves to the warden's lane.

The warden's decision node has three guarded branches, [approve full], [approve partial] and [reject]. They meet again at a merge node before the system notifies the student. The flow matches the main flow and exceptions of UC-05 and UC-06 step for step.

**Related use cases / requirements:**

UC-05, UC-06; FR-10 to FR-13; C2.

**Self-check:**

- [x] Single start node and proper end nodes
- [x] Every decision node has guard conditions
- [x] Matches the main and alternate flows of UC-05 and UC-06

![Activity Diagram for Conducting a Menu Poll](../diagrams/exports/activity-diagram-for-poll-voting.png)

*Figure 5.4: Activity Diagram for Conducting a Menu Poll*

**Description of the diagram:**

The lanes are Mess Committee, System and Student. If the poll details are invalid, only that branch ends, at a flow final node. Once the poll is stored, a fork lets the system notify students and schedule the closing time in parallel, and a join waits for both.

Voting is a loop that runs while the poll is open. When it closes there are three outcomes: [no votes], [tie] or [clear winner]. A second fork lets the committee act on the result while the system publishes it, which is drawn as a send-signal action.

**Related use cases / requirements:**

UC-09; FR-08, FR-09.

**Self-check:**

- [x] Single start node and proper end nodes
- [x] Fork and join used for the parallel steps
- [x] Matches UC-09, including the tie and invalid-poll flows

## 5.4 Sequence Diagram(s)

There are two sequence diagrams: the rebate scenario in Figure 5.5, and the menu poll in Figure 5.6. Between them they use both alt and loop fragments, with guards on every branch.

![Sequence Diagram for Applying for and Processing a Rebate](../diagrams/exports/sequence-diagram.png)

*Figure 5.5: Sequence Diagram for Applying for and Processing a Rebate*

**Description of the diagram:**

This shows UC-05 and UC-06 as messages between four objects, one each of Student, RebateApplication, Notification and Warden. I chose this scenario because it has two decisions and creates objects partway through, and because it can be checked against the activity diagram and the Level-1 DFD.

The RebateApplication and Notification lifelines start lower down, because «create» messages bring them into existence mid-way. Calls are solid lines with filled arrowheads and returns are dashed. Two alt fragments show the branches: valid or invalid application, then approve or reject. Every message is an operation of a class in Figure 5.2.

**Related use cases / requirements:**

UC-05, UC-06; FR-10 to FR-13; NFR-02; C2.

**Self-check:**

- [x] Every object exists in the class diagram
- [x] Every message matches an operation in the class diagram
- [x] Follows the main flow of UC-05 and UC-06

| No. | From → To | Message | Requirement |
|---|---|---|---|
| 1 | Student → Student | applyRebate(start, end, reason) | FR-10 |
| 2 | Student → RebateApplication | «create» submit() | FR-10 |
| 3 | RebateApplication → itself | validateNotice() | FR-11, C2 |
| 4 | RebateApplication → itself | [valid] calculateDays(); returns applicationId, Pending | FR-10 |
| 5 | Warden → Warden | viewPendingApplications() | FR-12 |
| 6a / 6b | Warden → RebateApplication | [approve] approve(days, remark, by) / [reject] reject(remark, by) | FR-12, NFR-02 |
| 7 | RebateApplication → Notification | «create» send() | FR-13 |
| 8 | Student → Notification | markRead() | FR-13 |

**Table 5.2: Messages in the rebate sequence diagram and the communication diagram**

![Sequence Diagram for Conducting a Menu Poll](../diagrams/exports/sequence-diagram-menu-poll.png)

*Figure 5.6: Sequence Diagram for Conducting a Menu Poll*

**Description of the diagram:**

The second sequence diagram covers UC-09, and I picked it because it needs the two fragments the rebate scenario doesn't: a loop and a nested alt. Six objects take part. The committee member creates the poll, which creates its options (at least two, matching the 2..* in the class diagram) and a notification for students.

Voting sits inside a loop that runs while isOpen() is true. Each vote creates a Vote object that checks isDuplicate(student, poll), and the inner alt decides between "vote recorded" and "already voted". Once the poll closes, computeResult() asks every PollOption for its count, the result goes back to the committee and out to students, and reviseMenu() records what was done about it.

**Related use cases / requirements:**

UC-09; FR-08, FR-09; Figure 5.4.

**Self-check:**

- [x] Every object exists in the class diagram
- [x] Every message matches an operation in the class diagram
- [x] Uses alt and loop fragments, and follows the main and exception flows of UC-09

## 5.5 Collaboration / Communication Diagram(s)

![Communication Diagram Corresponding to Figure 5.5](../diagrams/exports/collaboration-diagram.png)

*Figure 5.7: Communication Diagram Corresponding to Figure 5.5*

**Description of the diagram:**

Figure 5.7 shows the same interaction as Figure 5.5, arranged around links instead of time. It has the same four objects and the same message numbers, 1 to 8 with 6a and 6b, so any message can be matched with the sequence diagram using Table 5.2.

A link is drawn only between objects that actually message each other. Self-links carry messages 1, 3, 4 and 5, and guards like [valid] and [approve] replace the alt fragments. What stands out is that the student never talks to the warden directly. Every decision reaches the student through RebateApplication and Notification, and that is the step the paper form is missing today.

**Related use cases / requirements:**

UC-05, UC-06; FR-10 to FR-13.

**Self-check:**

- [x] Corresponds to the sequence diagram in Figure 5.5
- [x] Messages are numbered in the correct order
- [x] Links exist only between objects that exchange messages
