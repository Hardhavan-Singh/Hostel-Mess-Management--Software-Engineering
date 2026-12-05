# 8. Feasibility Analysis

Can this actually be built, paid for, used, finished in time, and run legally? I went through each question for this specific project. The numbers are rough. They're estimates for a first version that I'd build on my own, not quotes. Table 8.1 sums up all five types.

| Feasibility Type | Analysis Specific to This Project | Conclusion (Feasible / Partially / Not) |
|---|---|---|
| Technical | A mobile-friendly web app: React for the screens, Node.js with Express for the server, PostgreSQL for the database. I have used PostgreSQL before in my DBMS project. Everything is free and runs on an ordinary institute server. The one risk is logging in with institute accounts; if that isn't allowed, the administrator creates accounts from the resident list (UC-11). | Feasible |
| Economic | Software, hosting and domain all cost ₹0 (open source, institute server, institute sub-domain), which meets C4. On the benefit side, 13.7% of respondents had applied for a rebate, about 110 of 800 residents. At roughly 10 minutes of office work per form, that is about 18 hours of manual work saved, on rebates alone. | Feasible |
| Operational | 66.7% would rate meals if it took under 15 seconds, and 52.9% would rather apply for rebates online. No training is needed for students beyond a phone browser. The bigger risk is the committee and warden actually entering menus and decisions, so the pilot includes them. | Feasible, if the committee takes it up |
| Schedule / Time | Requirements and design are done (September to November 2026). A first version with the core modules needs about 9 weeks (Table 8.3). | Partially feasible this semester; feasible over the next |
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

| Phase | Work | Duration |
|---|---|---|
| Requirements and design | Survey, SRS and all diagrams | Completed |
| Database | Tables from the class diagram, sample data | 1 week |
| Backend | Login, menu, rating and rebate modules first, then the rest | 3 weeks |
| Frontend | Mobile-first screens, one per main use case | 3 weeks |
| Testing | Main and exception flows of every use case | 1 week |
| Pilot | Trial with a few students and committee members | 1 week |

**Table 8.3: Planned schedule for the first version**

## 8.1 Overall Feasibility Verdict

Yes, it should go ahead. It costs nothing, uses tools I already know, stays within the law if it handles data carefully, and the survey shows students would use it. Two things could slow it down: the committee not entering data, and how much time I can give it alongside coursework.
