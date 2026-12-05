# 14. Feasibility Analysis

I checked whether the system can be built, afforded, used and finished in time. The numbers below are rough estimates for a first working version built by me alone, not a quote.

## 14.1 Technical Feasibility

Nothing in the design needs unusual technology. A mobile-friendly web app covers NFR1, since students already check the menu on their phones. The plan is React for the interface, Node.js with Express for the server and PostgreSQL for the database, which I have already used in my DBMS project. All of these are free and open source, which meets C4. The main technical risk is logging in with institute accounts: if the institute doesn't allow single sign-on, the administrator creates accounts from the resident list instead (UC-11).

## 14.2 Size and Effort Estimate

I estimated the size from the 17 FRs and 11 use cases at roughly **3,000 lines of code** (3 KLOC) for a first version. Using the basic COCOMO model for an organic project (a small team working on a familiar kind of system):

**Table 14.1: Basic COCOMO estimate (organic mode, 3 KLOC)**

| Measure | Formula | Result |
|---|---|---|
| Effort | E = 2.4 × (KLOC)^1.05 | about 7.6 person-months |
| Development time | T = 2.5 × E^0.38 | about 5.4 months |
| Average team size | E ÷ T | about 1.4 people |

COCOMO assumes professional developers working full time, so for one student working part time this is a lower bound. That is why I plan to build the core modules first (Section 14.5).

## 14.3 Economic Feasibility

**Table 14.2: Estimated costs**

| Item | Plan | Cost |
|---|---|---|
| Software | React, Node.js, PostgreSQL, Git (all open source) | ₹0 |
| Hosting | Institute server, as required by C4 | ₹0 |
| Domain | Institute sub-domain or IP address | ₹0 |
| Development | Built by me as a student project | No cash cost |

On the benefit side, 13.7% of the survey had applied for a rebate. Across about 800 residents that is roughly 110 rebate forms. At about 10 minutes of office work each, handling that many forms online would save roughly **18 hours of manual work**, on rebates alone. The bigger gains, such as fewer repeated complaints and the committee having real data to show the caterer, are harder to put a number on.

## 14.4 Operational Feasibility

The survey suggests students would use it: 66.7% would rate meals if it is quick, and 52.9% would rather apply for rebates online. The real risk is adoption by the committee and warden, because the system is only useful if the menu and decisions are actually entered. A menu page on its own drew only 56.9% "yes", which is why the menu sits alongside ratings, polls and rebates instead of being the main feature.

## 14.5 Schedule Feasibility

**Table 14.3: Planned schedule for the first version**

| Phase | Work | Duration |
|---|---|---|
| Requirements and design | Survey, SRS, all diagrams (done, Sep to Nov 2026) | Completed |
| Database | Tables from the class diagram, sample data | 1 week |
| Backend | Login, menu, rating and rebate modules first, then the rest | 3 weeks |
| Frontend | Mobile-first screens, one per main use case | 3 weeks |
| Testing | Test each use case's main and exception flows | 1 week |
| Pilot | Trial with a few students and committee members | 1 week |

That is about 9 weeks for a first version with the core modules. Given the effort estimate above, polls, complaints and reports may follow in a second round.

## 14.6 Verdict

The system is feasible. It needs no money, uses tools I already know, and the survey shows students would use it. The two things to watch are the committee's willingness to enter data and how much time I can give it alongside coursework.
