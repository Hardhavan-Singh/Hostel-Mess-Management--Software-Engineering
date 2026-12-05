# 8. Feasibility Analysis

Can this actually be built, paid for, used, finished in time, and run legally? I went through each question for this specific project. The numbers are rough. They're estimates for a first version that I'd build on my own, not quotes. Table 8.1 sums up all five types.

| Feasibility Type | Analysis Specific to This Project | Conclusion (Feasible / Partially / Not) |
|---|---|---|
| Technical | A mobile-friendly web app: React for the screens, Node.js with Express for the server, PostgreSQL for the database. I have used PostgreSQL before in my DBMS project. Everything is free and runs on an ordinary institute server. The one risk is logging in with institute accounts; if that isn't allowed, the administrator creates accounts from the resident list (UC-11). | Feasible |
| Economic | Software, hosting and domain all cost ₹0 (open source, institute server, institute sub-domain), which meets C4. On the benefit side, 13.7% of respondents had applied for a rebate, about 110 of 800 residents. At roughly 10 minutes of office work per form, that is about 18 hours of manual work saved, on rebates alone. | Feasible |
| Operational | 66.7% would rate meals if it took under 15 seconds, and 52.9% would rather apply for rebates online. No training is needed for students beyond a phone browser. The bigger risk is the committee and warden actually entering menus and decisions, so the pilot includes them. | Feasible, if the committee takes it up |
| Schedule / Time | Requirements and design are done (September to November 2026). A first version with the core modules needs about 9 weeks (Figure 8.1). | Partially feasible this semester; feasible over the next |
| Legal / Other | Stores names, roll numbers and opinions, so it must follow institute policy and the Digital Personal Data Protection Act, 2023 (C6). Ratings are only shown as averages (NFR-06) and passwords are hashed (NFR-02). All libraries use open-source licences (MIT or similar). | Feasible |

**Table 8.1: Feasibility analysis**

To check the schedule, I estimated the size at about **3,000 lines of code** for 17 FRs and 11 use cases, and used the basic COCOMO model in organic mode (a small team building a familiar kind of system). Table 8.2 shows the result.

| Measure | Formula | Result |
|---|---|---|
| Effort | E = 2.4 × (KLOC)^1.05 | about 7.6 person-months |
| Development time | T = 2.5 × E^0.38 | about 5.4 months |
| Average team size | E ÷ T | about 1.4 people |

**Table 8.2: Basic COCOMO estimate (organic mode, 3 KLOC)**

COCOMO assumes professionals working full time. I'm one student working around classes, so treat this as a lower bound. It's also the reason the plan below builds the core modules first and leaves the rest for later.

The schedule in Figure 8.1 starts after the design work in this report. One week goes on the database, built straight from the class diagram. Backend takes three weeks, with login, menu, rating and rebates first, so the core is usable by the end of week 4. Then three weeks of mobile-first screens, a week testing every use case's main and exception flows, and a one-week pilot with a few students and committee members.

![Planned schedule for the first version](images/gantt.png)

*Figure 8.1: Planned schedule for the first version*

## 8.1 Overall Feasibility Verdict

Yes, it should go ahead. It costs nothing, uses tools I already know, stays within the law if it handles data carefully, and the survey shows students would use it. Two things could slow it down: the committee not entering data, and how much time I can give it alongside coursework.
