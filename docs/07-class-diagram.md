# 7. Class Diagram

I found the classes by going through the use case narratives and picking out the nouns. Some turned out to be attributes, some were duplicates, and a few were outside the system, so I dropped them. The operations come from the steps in the narratives and from the messages in the sequence diagram.

![Class diagram](../diagrams/exports/class-diagram.png)

*Figure 7.1: Class diagram*

## 7.1 Key Design Decisions

- **User is abstract.** Every user is one of five roles, so User only holds what they share (ID, name, password hash, role, login). The subclasses are linked to it by generalisation.
- **Poll to PollOption is composition.** An option means nothing without its poll, and deleting the poll deletes its options. Every poll has at least two options (2..*).
- **Menu to MenuItem is a plain association (0..* to 1..*).** A dish like paneer butter masala exists on its own and appears on many menus, which is also why the lowest-rated *items* can be found.
- **RebateApplication stores both daysClaimed and daysApproved**, so a partial approval keeps both numbers. Its status is one of the states in the state chart (Section 12).
- **approveRebate() exists only in Warden.** This is how NFR3 and C5 appear in the design.

**Table 7.1: Relationships in the class diagram**

| From | Relationship | To | Multiplicity | Label |
|---|---|---|---|---|
| User | Generalisation | 5 role classes | - | is a |
| CommitteeMember | Association | Menu | 1 to 0..* | publishes |
| Menu | Association | MenuItem | 0..* to 1..* | contains |
| Student | Association | Rating | 1 to 0..* | submits |
| Menu | Association | Rating | 1 to 0..* | receives |
| Student | Association | RebateApplication | 1 to 0..* | submits |
| Warden | Association | RebateApplication | 1 to 0..* | decides |
| Student | Association | Complaint | 1 to 0..* | registers |
| CommitteeMember | Association | Complaint | 1 to 0..* | handles |
| Complaint | Association | Menu | 0..* to 0..1 | concerns |
| CommitteeMember | Association | Poll | 1 to 0..* | creates |
| Poll | **Composition** | PollOption | 1 to 2..* | offers |
| Student | Association | Vote | 1 to 0..* | casts |
| PollOption | Association | Vote | 1 to 0..* | receives |
| CommitteeMember / Contractor | Association | Report | 1 to 0..* | generates / views |
| User | Association | Notification | 1 to 0..* | receives |
