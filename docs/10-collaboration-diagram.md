# 10. Collaboration Diagram

![Collaboration diagram corresponding to Figure 9.1](../diagrams/exports/collaboration-diagram.png)

*Figure 10.1: Collaboration diagram corresponding to Figure 9.1*

This is the same interaction as Figure 9.1, but arranged by links instead of time. It has the **same four objects and the same message numbers** (1 to 8, with 6a and 6b), so any message can be matched with the sequence diagram. A link is drawn only between objects that message each other. The self-links carry messages 1, 3, 4 and 5, and guards like [valid] and [approve] take the place of the alt fragments. I left out the return messages.

One thing this diagram makes clear is that the student never talks to the warden directly. Every decision reaches the student through RebateApplication and Notification. That is the step missing from the paper form today.
