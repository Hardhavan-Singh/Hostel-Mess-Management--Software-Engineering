# 8. Activity Diagrams

I drew two activity diagrams. I picked the rebate workflow because it has the most rules, and the menu poll because it needs parallel steps and a loop. Together they use all the main notations.

## 8.1 Rebate Application and Processing

![Activity diagram for a mess rebate (UC-05, UC-06)](../diagrams/exports/activity-diagram.png)

*Figure 8.1: Activity diagram for a mess rebate (UC-05, UC-06)*

The swimlanes are Student, System and Warden. The system makes two checks in a row, notice and then overlap, and failing either ends the activity with a rejection. A valid application is stored as Pending, acknowledged and passed to the warden. The warden's decision node has three guarded branches, **[approve full]**, **[approve partial]** and **[reject]**, which meet again at a merge node before the student is notified.

## 8.2 Menu Poll

![Activity diagram for a menu poll (UC-09)](../diagrams/exports/activity-diagram-for-poll-voting.png)

*Figure 8.2: Activity diagram for a menu poll (UC-09)*

The lanes are Mess Committee, System and Student. Invalid poll details end only that branch at a **flow final** node. After the poll is stored, a **fork** sends the notification and schedules the closing time in parallel, and a **join** waits for both. Voting runs in a **loop** while the poll is open. The outcome node has three branches, [no votes], [tie] and [clear winner]. A second fork lets the committee act on the result while the system publishes it (a **send-signal** action).
