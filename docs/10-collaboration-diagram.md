# 10. Collaboration Diagram

![Collaboration diagram corresponding to Figure 9.1](../diagrams/exports/collaboration-diagram.png)

*Figure 10.1: Collaboration diagram corresponding to Figure 9.1*

This shows the same interaction organised around links instead of time. It uses the **same four objects and the same message numbers** (1 to 8, with 6a and 6b), so each message matches the sequence diagram directly. Links join only objects that message each other, self-links carry messages 1, 3, 4 and 5, and guards such as [valid] and [approve] replace the alt fragments. Return messages are left out.

The diagram makes one design point obvious: the student never talks to the warden directly. Every decision reaches the student through RebateApplication and Notification, which is exactly the hand-off the paper form is missing today.
