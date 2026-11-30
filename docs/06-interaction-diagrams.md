# 9. Sequence Diagram and 10. Collaboration Diagram

## Scenario modelled

Both interaction diagrams model the same scenario: a student applying for a mess
rebate (UC-05) and the warden deciding on it (UC-06). This scenario was chosen
because it involves three actors' worth of objects, two decision points and the
creation of new objects during the interaction, and because the same workflow is
already shown in the activity diagram and the Level-1 DFD. Modelling it a third
time from the point of view of object interaction lets the three views be checked
against each other.

## Objects

Every object in both diagrams is an instance of a class in the class diagram
(Section 7). No object appears that is not defined there.

| Object | Class | Role in the scenario |
|---|---|---|
| `:Student` | Student | Applies for the rebate and later reads the decision |
| `:RebateApplication` | RebateApplication | Created on submission; validates itself, computes days, records the decision |
| `:Warden` | Warden | Reviews pending applications and decides |
| `:Notification` | Notification | Created to carry the decision to the student |

`:RebateApplication` and `:Notification` do not exist when the interaction
begins. Their lifelines therefore start lower down, at the point where the
«create» message reaches them.

## Messages

Each numbered message is an operation defined in the class diagram, and each is
traced to the requirement it implements.

| No. | From → To | Message | Class operation | Requirement |
|---|---|---|---|---|
| 1 | Student → Student | applyRebate(start, end, reason) | Student.applyRebate() | FR19 |
| 2 | Student → RebateApplication | «create» submit() | RebateApplication.submit() | FR19, FR20 |
| 3 | RebateApplication → itself | validateNotice() | RebateApplication.validateNotice() | FR21, C2 |
| 4 | RebateApplication → itself | [valid] calculateDays() | RebateApplication.calculateDays() | FR24 |
| — | RebateApplication → Student | return: applicationId, status = Pending | — | FR20 |
| 5 | Warden → Warden | viewPendingApplications() | Warden.viewPendingApplications() | FR22 |
| 6a | Warden → RebateApplication | [approve] approve(days, remark, by) | RebateApplication.approve() | FR23, FR24, NFR6 |
| 6b | Warden → RebateApplication | [reject] reject(remark, by) | RebateApplication.reject() | FR23, NFR6 |
| 7 | RebateApplication → Notification | «create» send() | Notification.send() | FR24 |
| 8 | Student → Notification | markRead() | Notification.markRead() | FR24, FR25 |

Partial approval (UC-06 alternate flow A1) is covered by message 6a: the warden
passes a number of days smaller than the number claimed, and both values are
held on the RebateApplication object.

## Sequence diagram

The sequence diagram shows the messages in time order from top to bottom.

- **Lifelines** are drawn for the four objects; the rectangles on them are
  **activation bars**, showing when each object is executing.
- **Synchronous calls** use a solid line with a filled arrowhead. **Returns**
  and **«create»** messages use a dashed line with an open arrowhead.
- **Self-calls** (messages 1, 3, 4 and 5) loop back to the same lifeline with a
  nested activation bar.
- The first **alt fragment** has two operands: if the notice period is at least
  one day and the dates do not overlap an existing application, the days are
  calculated and the application reference is returned; otherwise a rejection
  reason is returned. This is the same pair of checks as the two decision nodes
  in the rebate activity diagram.
- The second **alt fragment** separates the warden's two outcomes, approve (full
  or partial) and reject, matching the decision node in the activity diagram.

## Collaboration (communication) diagram

The collaboration diagram shows the same interaction organised around the links
between objects rather than around time. It uses the same objects and the same
message numbers, so each message can be matched directly to the sequence
diagram: message 6a in one diagram is message 6a in the other.

- **Links** (plain lines) connect objects that send messages to each other. A
  link exists between two objects only if a message passes between them.
- Each **message** is written beside its link with its sequence number and an
  arrow showing direction. The numbers replace the vertical time axis of the
  sequence diagram.
- **Self-links** (loops) on `:Student`, `:RebateApplication` and `:Warden` carry
  messages 1, 3, 4 and 5.
- **Guards** in square brackets, as in `[valid]`, `[approve]` and `[reject]`,
  carry the conditions that the alt fragments show in the sequence diagram.
- Return messages are omitted, as is conventional, since the diagram's purpose
  is to show which objects collaborate.

## When to prefer each

The sequence diagram is better for understanding the order of events and the
conditional branches. The collaboration diagram is better for seeing which
objects depend on which: it makes immediately visible that `:Student` never
communicates with `:Warden` directly, and that every decision reaches the
student only through `:RebateApplication` and `:Notification`.
