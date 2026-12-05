# 9. Consolidated Findings and Conclusion

## 9.1 Major Problems Identified

The mess runs on three channels that don't talk to each other. The menu is never recorded (P1), rebate forms can't be tracked (P2), and feedback goes unanswered (P3). On top of that, students lost their say in menu changes when polls stopped (P4). The survey backed all of this up: 92.2% had found the food different from the announced menu.

## 9.2 Requirements Gathered (Summary)

From a survey of 51 residents, I wrote 17 functional requirements across seven modules: users, menu, ratings, polls, rebates, complaints and reports. There are 6 measurable non-functional requirements covering performance, security, usability, reliability, auditability and privacy, plus 6 constraints. Every requirement traces to a problem.

## 9.3 Proposed Software Solution

One role-based web app, built mobile-first, for students, the mess committee, the warden, the contractor and an administrator. It records every menu with its versions, takes ratings and complaints linked to the day's menu, handles rebates from application to decision, runs menu polls, and produces summary reports.

## 9.4 Major Design Decisions

User is an abstract class with five roles, and approval exists only in Warden. Poll to PollOption is a composition. RebateApplication stores both the days claimed and the days approved, and its life is controlled by a state chart that keeps Declined (system) separate from Rejected (warden). Rebates were chosen for the sequence diagram, communication diagram and Level-1 DFD because they carry the most rules.

## 9.5 Expected Benefits

Students get one place for the menu and can always see where their rebate or complaint stands. The warden's office saves around 18 hours of manual work on rebate forms. The committee gets real numbers to show the caterer, and the caterer finally learns which dishes students dislike and how much.

## 9.6 Limitations

The survey covers only about 6% of residents and probably leans towards active WhatsApp users. The committee interview hasn't happened yet, so the rebate and committee-side requirements are still provisional. The system also depends on the committee and warden actually using it, and the estimates in Chapter 8 are rough.

## 9.7 Scope for Future Development

The obvious next step is to build it, starting with the menu, rating and rebate modules. After that, it could link rebate days directly to the mess bill, log in with institute accounts, send push notifications, and track attendance so ratings come only from students who actually ate. Other hostels at TIET could use the same design.
