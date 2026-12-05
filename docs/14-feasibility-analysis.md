# 14. Feasibility Analysis

This section checks whether the system can be built, paid for, used and finished in time. The numbers are rough estimates for a first version that I would build on my own.

## 14.1 Technical Feasibility

Nothing here needs unusual technology. Students already check the menu on their phones, so a mobile-friendly web app makes sense (NFR1). I'd use React for the screens, Node.js with Express for the server and PostgreSQL for the database, which I've already worked with in my DBMS project. All of it is free and open source, so C4 is met. The one real technical risk is logging in with institute accounts. If that isn't allowed, the administrator can create accounts from the resident list instead (UC-11).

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

On the benefit side, 13.7% of survey respondents had applied for a rebate. Scaled to about 800 residents, that's roughly 110 forms. If each takes about 10 minutes of office work, moving them online saves around **18 hours of manual work**, just on rebates. The bigger gains are harder to measure, like fewer repeated complaints and the committee finally having data to show the caterer.

## 14.4 Operational Feasibility

Would students actually use it? The survey says yes: 66.7% would rate meals if it's quick, and 52.9% would rather apply for rebates online. The bigger risk is whether the committee and warden will use it, because the app is only useful if they enter the menu and their decisions. Also, a menu page on its own got only 56.9% "yes". That's why the menu sits next to ratings, polls and rebates instead of being the main feature.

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

So, is it feasible? Yes. It costs nothing, it uses tools I already know, and the survey suggests students would use it. Two things could slow it down: the committee not entering data, and how much time I can spare alongside coursework.
