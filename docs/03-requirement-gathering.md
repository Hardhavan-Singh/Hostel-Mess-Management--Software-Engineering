# 3. Requirement Gathering

I made a 15-question Google Form and shared it with Hostel D residents on 8 September 2026. **51 students** replied. Every question checks one of the three problems, and the full results are in the Appendix.

Why a survey? These are everyday problems that a lot of students share, and a survey is the easiest way to see how common each one is. The committee's side is different, since students never see it, so I'm planning a short interview with the committee next. Until that happens, I've marked the rebate and committee-side requirements as provisional.

**Limitation:** 51 replies is only about 6% of residents. The form also went out on WhatsApp, so it probably reached the students who are most active there, or who feel most strongly about the mess.

**Table 3.1: Stakeholders**

| Stakeholder | What they do in the system |
|---|---|
| Student | Views the menu, rates meals, votes in polls, raises complaints, applies for rebates |
| Mess Committee | Publishes the menu, runs polls, handles complaints |
| Warden | Approves or rejects rebates |
| Mess Contractor | Receives rating and complaint reports |
| Administrator | Creates and manages accounts |

**Table 3.2: What the survey showed and what I did about it**

| Finding (out of 51) | What it led to |
|---|---|
| 88.2% check the menu on WhatsApp; 58.8% have scrolled back to find it | A menu page that always shows today's meals (FR3) |
| 92.2% have found food different from the announced menu | Old menu versions are kept and students are alerted to changes (FR5) |
| Only 13.7% have applied for a rebate, but 52.9% would rather apply online and track it | Online rebate application with a visible status (FR10, FR13) |
| 37.3% got no reply or saw no change after giving feedback | Every complaint gets a reference number and a status (FR14, FR15) |
| 66.6% wouldn't bother giving feedback if they expect no reply | So the problem is the missing reply, not that students don't care |
| 66.7% would rate a meal if it took under 15 seconds | Rating needs only a score (NFR1) |

Most of the open answers were about taste, variety and long queues. Software can't cook better food or make a queue move faster, so those are out of scope. What it can do is collect opinions in one place and give the committee evidence to take to the caterer. One student summed up the whole problem: “Everything is cluttered they should be in one application.” Another mentioned that the committee once ran polls to remove disliked dishes, but nothing changed and the polls stopped. That answer is the reason I added the **Menu Poll** module.
