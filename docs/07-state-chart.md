# 12. Other Relevant Diagram: State Chart for RebateApplication

## Why this diagram

A rebate application changes status several times before it is finished with.
It is submitted, checked, left waiting for the warden, and then approved, partly
approved or rejected. The student can also withdraw it while it is still
waiting. The class diagram only shows that RebateApplication has a `status`
attribute. It does not show which status can follow which. That is what this
state chart adds, so it answers a real question about the design rather than
filling a page.

I picked RebateApplication over the other classes because it has the most
states and the most rules attached to them. Complaint also has a status
(open, in progress, resolved), but its life cycle is a straight line and would
not tell the reader much more than the use case narrative already does.

## States

| State | What it means | Entry / do action |
|---|---|---|
| Validating | Application has just been submitted and is being checked | do / validateNotice() |
| Declined | Failed the check: less than one day's notice, or dates clash with another application | entry / return rejection reason |
| Pending | Passed the check and is waiting for the warden | entry / send acknowledgement |
| Approved | Warden approved all the days claimed | entry / credit full days |
| Partially approved | Warden approved fewer days than claimed | entry / credit approved days |
| Rejected | Warden turned it down | entry / record remark |
| Withdrawn | Student cancelled it before the warden decided | — |

Declined and Rejected are kept apart on purpose. Declined is the system refusing
an application that breaks the hostel's notice rule, before any person sees it.
Rejected is a decision made by the warden. They mean different things to a
student and they are recorded differently.

## Transitions

Every event on the chart is an operation from the class diagram, and the
guards are the same conditions used elsewhere:

- `submit()` creates the application and starts validation.
- `[notice < 1 day or dates overlap]` and `[valid] / calculateDays()` are the
  two outcomes of validation. They match the first `alt` fragment in the
  sequence diagram and the first two decision nodes in the rebate activity
  diagram.
- `approve(days, remark, by)` leads to two different states depending on the
  guard: `[days = daysClaimed]` goes to Approved and `[days < daysClaimed]` goes
  to Partially approved. This is why the class diagram stores `daysClaimed` and
  `daysApproved` as separate attributes.
- `reject(remark, by)` leads to Rejected.
- `withdraw()` is only possible from Pending. Once the warden has decided,
  there is no transition back, which is the rule that stops a decided
  application being changed.

Approved, Partially approved, Rejected, Declined and Withdrawn all end in a
final state, because nothing else happens to the application after that.

## Notation used

Initial state (filled circle), final states (bullseye), states with a name
compartment and an internal-activity compartment (`entry /` and `do /`), and
transitions labelled in the standard `event [guard] / action` form.
