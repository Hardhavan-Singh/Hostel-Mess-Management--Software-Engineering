# 8. Activity Diagrams

I drew two activity diagrams. I picked the rebate workflow because it has the most rules, and the menu poll because it needs parallel steps and a loop. Together they use all the main notations.

## 8.1 Rebate Application and Processing

![Activity diagram for a mess rebate (UC-05, UC-06)](../diagrams/exports/activity-diagram.png)

*Figure 8.1: Activity diagram for a mess rebate (UC-05, UC-06)*

The swimlanes are Student, System and Warden. First the system checks the notice period, then it checks for overlapping dates. Fail either one and the activity ends with a rejection. A valid application gets stored as Pending, the student gets an acknowledgement, and it moves on to the warden. The warden's decision node has three guarded branches, **[approve full]**, **[approve partial]** and **[reject]**. They come together again at a merge node, and then the student is notified.

## 8.2 Menu Poll

![Activity diagram for a menu poll (UC-09)](../diagrams/exports/activity-diagram-for-poll-voting.png)

*Figure 8.2: Activity diagram for a menu poll (UC-09)*

The lanes here are Mess Committee, System and Student. If the poll details are invalid, only that branch ends, at a **flow final** node. Once the poll is stored, a **fork** lets the system notify students and schedule the closing time in parallel, and a **join** waits for both. Voting is a **loop** that runs while the poll is open. When it closes, there are three outcomes: [no votes], [tie] or [clear winner]. A second fork then lets the committee act on the result while the system publishes it, shown as a **send-signal** action.
