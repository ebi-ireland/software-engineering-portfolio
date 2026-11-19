# Week 4 Portfolio
summry of week 4  
.

## 1. Estimated and prioritised backlog

T-shirt sizes:

- **S (small):** simple and well understood in a few hours of work
- **M (medium):** one or two days of work with some unknowns
- **L (large):** several days and risky, so it should be split before it goes into

| Priority | # | User Story  | Size | MoSCoW | Reason |
|---|---|---|---|---|---|
| 1 | 1 | See a calendar of available slots | M | Must | Players cannot do anything else until they can see free slots. |
| 2 | 2 | Book a slot | M | Must | This is the core value of the app. |
| 3 | 8 | Manager blocks a pitch for maintenance | S | Must | It stops players booking a pitch that cannot be used, which protects trust from the first day. |
| 4 | 3 | Cancel a booking | S | Must | Players need a way to cancel, otherwise the centre gets no-shows. |
| 5 | 4 | Confirmation email | S | Should | Gives proof of the booking. At first, a confirmation on screen is enough. |
| 6 | 6 | Pay online | L | Should | Important for the business, but large (payment provider, security). It should be split, for example into "pay by card" and "get a refund". |
| 7 | 9 | Manager's daily schedule | M | Should | Needed for staffing once real bookings exist. |
| 8 | 11 | Reminder one hour before | M | Should | Reduces no-shows, but needs a scheduled job and notifications. |
| 9 | 7 | Invite players with a link | M | Could | Nice for groups, but players can share the details in other ways. |
| 10 | 5 | See past bookings | S | Could | A convenience for returning players. |
| 11 | 10 | Filter by pitch size and surface | S | Could | Only useful when there are many pitches and slots. |
| 12 | 12 | Peak and off-peak prices | M | Could | Depends on online payment (story 6) being finished first. |
| 13 | 14 | Monthly bookings report | M | Could | Finance can use the daily schedule until this is built. |
| 14 | 13 | Rate the pitch condition | S | Won't (this time) | The lowest value for the first release. |

## 2. Sprint plan

**Sprint goal:** *A player can find a free slot, book it and cancel it, and the centre manager can block a pitch so that nobody books it during repairs.*

**Selected stories:** 1 (M), 2 (M), 8 (S) and 3 (S).

These four stories together make one small flow that a real user could try. Two medium stories and two small ones felt realistic for one sprint. I did not select story 6 (L), because it is too large and depends on an outside payment provider.

**WIP limit:** 2 stories in the "In Progress" column.

## 3. The board

![Kanban board at the end of the sprint](image-1.png)

| To Do | In Progress (WIP limit: 2) | Done |
|---|---|---|
| (empty) | 3. Cancel a booking | 1. Calendar of available slots |
| | | 2. Book a slot |
| | | 8. Block a pitch for maintenance |

## 4. Mock daily scrum (midpoint)

- **Done so far:** Story 1 is finished. The calendar shows the free slots for each pitch.
- **Next:** I am working on story 2 (booking), and I have also started story 8, so the In Progress column is full (2 of 2). I will not pull story 3 until one of them is done.
- **Blockers:** Story 2 is bigger than I expected. I need a rule for what happens when two players try to book the same slot at the same time. I also need the "blocked" status from story 8, so that the calendar can hide blocked slots.

## 5. Demo and retrospective

**Demo** *(fill in after the lab)*: I showed stories 1, 2 and 8 to [classmate's name], who acted as the centre manager. Their feedback was that [their feedback].

**Retrospective:**

- **What went well:** The WIP limit stopped me from starting too many stories at once. As a result, three stories were fully finished, instead of four stories being half finished. The sprint goal also helped me decide what was important.
- **What did not go well:** I under-estimated story 2. Double bookings were a hidden problem, so story 3 was not finished and the sprint goal was only partly met.
- **One action for next time:** Before estimating, I will write two or three acceptance criteria for each story. This should reveal hidden work, such as double bookings, during planning instead of in the middle of the sprint.
