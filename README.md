# Sprout · Family chores for iPhone

**Sergio Hernandez** · SwiftUI, Python, FastAPI, SQLite · Working prototype

![Sprout family dashboard with one approved chore and one waiting for review](sprout.png)

[View the illustrated walkthrough](Sprout.mp4) · [Engineering decisions](#engineering-decisions) · [Testing](#testing)

I wanted a child to be able to say “I’m done” while leaving the final decision to a parent. In Sprout, that distinction drives the interface, the server permissions and the reward history.

## A chore from start to finish

1. A parent puts setting the table ahead of watering the plants. The child sees which step is available.
2. The child submits the chore for review and can attach photos. A parent can approve it or ask for another try.
3. After the basics are approved, a $5 offer to wash the car appears. Accepting it starts a separate work timer.
4. Approval adds $5 to the unpaid balance. A parent sends the money separately and records the payment in Sprout.

![Illustrated example of the separate time limits for accepting and finishing a bonus chore](offer.png)

## Engineering decisions

| Problem | How I handled it |
| --- | --- |
| A parent might take an hour to review a five-minute task. | The child’s deadline applies to submission. Waiting for a parent does not use up work time. A returned chore gets a new deadline. |
| Two parents may review the same reward. | The server checks the current state and rejects a second payment record. External money transfers remain separate. |
| Children want to clear old rewards while parents need a record. | A child’s timer hides the receipt from their view. The parent keeps the payment history. |
| A phone may still show yesterday’s chore. | The server tracks each occurrence by date and checks the revision before a change. |

## Architecture

```mermaid
flowchart TD
    A[Parent · SwiftUI] <-->|Review and schedule| C[Python · FastAPI]
    B[Child · SwiftUI] <-->|Submit and retry| C
    C <-->|Chores, reviews and rewards| D[(SQLite)]
```

The prototype runs one household per database. Parent and child sessions have different permissions. The server enforces those permissions independently of which buttons appear on screen.

## Testing

The backend passed 13 groups of automated checks using a temporary database and simulated mail. Examples include a rejected child payment request, simultaneous family workflows, a timed task crossing midnight, and restoring an encrypted backup without session data.

I used AI-assisted development to build and refine the prototype. I defined the parent and child workflows, tested them in iPhone simulators and revised the design when testing exposed confusing behavior. One example was a returned chore with a disabled submit button. The revised flow gives the child a fresh timer and an explicit **Send back for review** action.

## Project status

The media uses fictional data and illustrated screens. The app is in private development. Live notification delivery, real-device testing of the latest security changes and isolation between unrelated households remain release work. Sprout records payments manually and does not process money.

The implementation stays private. I can walk through the review flow, data model and test cases in an interview.

© 2026 Sergio Hernandez. All rights reserved.
