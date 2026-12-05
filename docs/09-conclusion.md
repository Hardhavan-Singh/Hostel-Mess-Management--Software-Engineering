# 9. Consolidated Findings and Conclusion

## 9.1 Major Problems Identified

The mess runs on three channels that don't talk to each other. The menu is never recorded (P1), rebate forms can't be tracked (P2), and feedback goes unanswered (P3). On top of that, students lost their say in menu changes when polls stopped (P4). The survey backed all of this up: 92.2% had found the food different from the announced menu.

## 9.2 Requirements Gathered (Summary)

The survey of 51 residents turned into 17 functional requirements across seven modules (Figure 2.1). On top of those sit 6 non-functional requirements, each with a number you can test against, and 6 constraints. Every single requirement traces back to a problem.

## 9.3 Proposed Software Solution

A single mobile-first web app with five roles. It keeps every menu and its older versions. Ratings and complaints are tied to the day's menu. Rebates go from application to decision without paper, polls finally lead somewhere, and the committee gets reports it can actually use.

## 9.4 Major Design Decisions

User is an abstract class with five roles, and only Warden can approve rebates. Poll to PollOption is a composition. RebateApplication stores the days claimed and approved separately, and a state chart keeps Declined (system) apart from Rejected (warden). I modelled rebates in the most detail because they carry the most rules.

## 9.5 Expected Benefits

Students get one place for the menu and can always see where their rebate or complaint stands. The warden's office saves around 18 hours of manual work on rebate forms. The committee gets real numbers to show the caterer, and the caterer finally learns which dishes students dislike and how much.

## 9.6 Limitations

The survey covers only about 6% of residents and probably leans towards active WhatsApp users. The committee interview hasn't happened yet, so the rebate and committee-side requirements are still provisional. The system also depends on the committee and warden actually using it, and the estimates in Chapter 8 are rough.

## 9.7 Scope for Future Development

The obvious next step is to build it, starting with the menu, rating and rebate modules. After that, it could link rebate days directly to the mess bill, log in with institute accounts, send push notifications, and track attendance so ratings come only from students who actually ate. Other hostels at TIET could use the same design.
