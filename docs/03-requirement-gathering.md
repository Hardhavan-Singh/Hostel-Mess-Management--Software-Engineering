# 3. Requirement Gathering

I made a 15-question Google Form and shared it with Hostel D residents on 8 September 2026. **51 students** replied. Each question checks one of the three problems. The questions and full results are in the Appendix.

I chose a survey because the students' problems are everyday ones shared by many people, and a survey shows how common each one is. The warden's and committee's side is something students don't see, so I plan a short interview with the committee as the next step. Until then, the rebate and committee-side requirements are provisional.

**Limitation:** 51 replies is about 6% of residents, and since the form went out on WhatsApp, it probably reached students who are more active there or feel strongly about the mess.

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

Most open answers were about taste, variety and queues. Software can't fix the cooking or shorten a queue, so these are out of scope. What it can do is record opinions in one place, so the committee has evidence to show the caterer. One student wrote: *"Everything is cluttered they should be in one application."* Another said the committee used to run polls to remove disliked dishes, but nothing changed and the polls stopped. That reply is why I added the **Menu Poll** module.
