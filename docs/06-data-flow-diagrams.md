# 6. Data Flow Diagrams (DFDs)

I used **Yourdon–DeMarco notation** throughout: external entities are rectangles, processes are numbered circles, data stores are pairs of parallel lines labelled D1 to D7, and every flow is a labelled arrow. A store drawn twice to avoid crossing lines has an extra line on its left. The stores match the classes in Figure 5.2 (D2 Menus for Menu, D4 Rebates for RebateApplication, and so on).

## 6.1 Context-Level DFD (Level 0 / Context Diagram)

![Context-Level DFD of the Hostel Mess Management System](../diagrams/exports/dfd-context.png)

*Figure 6.1: Context-Level DFD of the Hostel Mess Management System*

**Description of the diagram:**

Figure 6.1 shows the whole system as one process, 0.0, with the five external entities around it. Students send credentials, ratings, rebate applications, complaints and votes, and get back the menu, statuses and alerts. The committee sends menu and poll data, complaint updates and report requests, and receives complaints, poll results and reports. The warden gets pending applications and sends decisions, the contractor requests and receives reports, and the administrator sends account data and gets confirmations.

**Related use cases / requirements:**

All use cases; FR-01 to FR-17.

**Self-check:**

- [x] One process only
- [x] All external entities are shown
- [x] No data stores at this level

## 6.2 Level-0 / Level-1 DFD

![Level-0 DFD of the Hostel Mess Management System](../diagrams/exports/dfd-level0.png)

*Figure 6.2: Level-0 DFD of the Hostel Mess Management System*

**Description of the diagram:**

In Figure 6.2, process 0.0 splits into seven processes, one per module, each with its own store. Table 6.1 lists them with their stores and requirements. Two flows go between processes through stores: the poll outcome from D6 feeds 2.0 Manage menu, and the menu served from D2 feeds 3.0 Process ratings. Process 7.0 reads D3, D4 and D5 to build reports.

**Related use cases / requirements:**

UC-01 to UC-11; FR-01 to FR-17.

**Self-check:**

- [x] Inputs and outputs balance with the context diagram
- [x] Every process has at least one input and one output
- [x] No data flows directly between two stores or two entities

| Process | Data store | Main flows | Requirements |
|---|---|---|---|
| 1.0 Manage users | D1 Users | Login (Student), accounts (Administrator) | FR-01, FR-02 |
| 2.0 Manage menu | D2 Menus | Menu data (Committee), menu view (Student), poll outcome from D6 | FR-03 to FR-05 |
| 3.0 Process ratings | D3 Ratings | Rating (Student), menu served from D2 | FR-06, FR-07 |
| 4.0 Manage rebates | D4 Rebates | Application and decision (Student, Warden) | FR-10 to FR-13 |
| 5.0 Manage complaints | D5 Complaints | Complaint (Student), status update (Committee) | FR-14, FR-15 |
| 6.0 Conduct polls | D6 Polls | Polls (Committee), votes and result (Student) | FR-08, FR-09 |
| 7.0 Generate reports | D7 Reports | Reads D3, D4, D5; reports to Committee and Contractor | FR-16, FR-17 |

**Table 6.1: Level-0 processes and data stores**

## 6.3 Lower-Level DFD(s)

![Level-1 DFD for Process 4.0 Manage Rebates](../diagrams/exports/dfd-level1.png)

*Figure 6.3: Level-1 DFD for Process 4.0 Manage Rebates*

**Description of the diagram:**

Rebate management has the most steps, so that is the process I broke down in Figure 6.3. 4.1 receives the application. 4.2 validates the dates by reading existing applications from D4, and sends a rejection reason back if they fail. 4.3 records the application and acknowledges it, 4.4 is the warden's review, 4.5 works out the rebate days and writes the final record, and 4.6 notifies the student.

**Balancing.** Every flow in and out of 4.0 at Level 0 (application, decision, pending list) appears here. Checking balance across all levels also showed me that poll data and poll results were missing from the committee's flows in the context diagram, so I added them.

**Related use cases / requirements:**

UC-05, UC-06; FR-10 to FR-13; C2.

**Self-check:**

- [x] Balanced with its parent process 4.0
- [x] Data store D4 Rebates is named the same as in Level 0 and matches the RebateApplication class
