# 11. Data Flow Diagrams

The DFDs follow the data: where it comes from, which process changes it, where it gets stored and where it ends up. They're logical DFDs. Nothing in them depends on technology. Entities are rectangles, processes are numbered, stores are open-ended boxes (D1 to D7), and flows are labelled arrows.

## 11.1 Context Diagram

![Context diagram](../diagrams/exports/dfd-context.png)

*Figure 11.1: Context diagram*

The whole system is one process, 0.0, with the five external entities around it and no data stores.

## 11.2 Level-0 DFD

![Level-0 DFD](../diagrams/exports/dfd-level0.png)

*Figure 11.2: Level-0 DFD*

**Table 11.1: Level-0 processes and data stores**

| Process | Data store | Main flows |
|---|---|---|
| 1.0 Manage users | D1 Users | Login (Student), accounts (Administrator) |
| 2.0 Manage menu | D2 Menus | Menu data (Committee), menu view (Student), poll outcome from D6 |
| 3.0 Process ratings | D3 Ratings | Rating (Student), menu served from D2 |
| 4.0 Manage rebates | D4 Rebates | Application and decision (Student, Warden) |
| 5.0 Manage complaints | D5 Complaints | Complaint (Student), status update (Committee) |
| 6.0 Conduct polls | D6 Polls | Polls (Committee), votes and result (Student) |
| 7.0 Generate reports | D7 Reports | Reads D3, D4, D5; reports to Committee and Contractor |

## 11.3 Level-1 DFD for Process 4.0

![Level-1 DFD for 4.0 Manage rebates](../diagrams/exports/dfd-level1.png)

*Figure 11.3: Level-1 DFD for 4.0 Manage rebates*

Rebate management has the most steps, so that's the process I broke down. **4.1** receives the application. **4.2** validates the dates by reading existing applications from D4. **4.3** records the application and sends an acknowledgement, **4.4** is the warden's review, **4.5** works out the rebate days and writes the final record, and **4.6** notifies the student.

## 11.4 Balancing

Every flow in and out of 0.0 shows up in the Level-0 DFD, and every flow in and out of 4.0 shows up in Level 1. Checking this turned out to be useful. It showed that poll data and poll results were missing from the committee's flows in the context diagram, so I added them. There are no flows directly between two entities, two stores, or a store and an entity.
