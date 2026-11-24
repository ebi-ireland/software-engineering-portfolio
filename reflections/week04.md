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


## Task 2


### User stories

| # | Role | User story |
|---|---|---|
| US1 | Student | As a student, I want to view my personal weekly timetable, so that I know where I need to be each day. |
| US2 | Student | As a student, I want to see the room and the lecturer for each class, so that I can find the right place and contact the right person. |
| US3 | Student | As a student, I want to get a notification when one of my classes is rescheduled or cancelled, so that I do not travel to campus for nothing. |
| US4 | Student | As a student, I want to swap into another lab or tutorial slot when mine clashes with another commitment, so that I can still attend every class. |
| US5 | Student | As a student, I want to export my timetable to my phone's calendar app, so that I can see my classes together with my other plans. |
| US6 | Lecturer | As a lecturer, I want to mark a class as cancelled or relocated, so that my students get the correct information quickly. |
| US7 | Administrator | As an administrator, I want to see which timetable slots are over capacity, so that I can add rooms or move students before it becomes a problem. |

## Acceptance criteria

**US3: Notification when a class changes**

1. Given I am enrolled in a class, when the lecturer marks it as cancelled or relocated, then I receive a notification within five minutes.
2. The notification shows the module name, the original date and time, and the new time or room if the class was moved.
3. Students who are not enrolled in that class do not receive the notification.
4. If I have turned notifications off, the change is still highlighted in my timetable.

**US4: Swap into another lab or tutorial slot**

1. I can only see other slots for the same module that still have free places.
2. When I choose a new slot, my timetable updates immediately and my place in the old slot is released.
3. I cannot choose a slot that clashes with another of my classes, and the system explains why.
4. If the slot becomes full while I am choosing, I see a clear message and no change is made.

## INVEST self-check

| Story | I | N | V | E | S | T | Note |
|---|---|---|---|---|---|---|---|
| US1 | Yes | Yes | Yes | Yes | Yes | Yes | A good first story, because many other stories build on it. |
| US2 | Yes | Yes | Yes | Yes | Yes | Yes | Could be combined with US1 if the team finds it too small. |
| US3 | Partly | Yes | Yes | Yes | Yes | Yes | Depends on US6, because a lecturer must mark the change first. |
| US4 | Yes | Yes | Yes | Partly | **No** | Yes | Probably too large. It could be split into "see free alternative slots" and "confirm a swap". |
| US5 | Yes | Yes | Yes | Partly | Yes | Yes | Hard to estimate until the team chooses a calendar format (for example, iCal). |
| US6 | Yes | Yes | Yes | Yes | Yes | Yes | |
| US7 | Yes | Yes | Yes | Yes | Yes | Yes | |

I = Independent, N = Negotiable, V = Valuable, E = Estimable, S = Small, T = Testable


## Task 3

### The practice

In Test-Driven Development (TDD), the developer writes a small automated test **before** writing the code. The cycle is called **Red, Green, Refactor**:

1. **Red:** write a test for the next small piece of behaviour and watch it fail.
2. **Green:** write just enough code to make the test pass.
3. **Refactor:** clean up the code while all the tests still pass.

The discipline that TDD adds is that every piece of behaviour has a test from the start. When tests are written afterwards, they are often skipped when the team is busy.

### A real-world example

Nagappan and colleagues (2008) studied four industrial teams that adopted TDD, three at Microsoft and one at IBM. Compared with similar projects that did not use TDD, the pre-release defect density of the four products fell by roughly 40% to 90%. However, the teams' managers estimated that the initial development time increased by about 15% to 35%.

### How TDD would help my sprint stay sustainable at speed

In my simulation, story 2 (booking a slot) grew because of a hidden problem with double bookings. With TDD, I would start by writing a failing test such as "two players cannot book the same slot", so the hidden rule would appear at the beginning of the work instead of in the middle of the sprint. The tests then act as a safety net, so later stories like cancelling or blocking a pitch can change the booking code without breaking it, and the team can keep a constant pace instead of slowing down to fix bugs. The cost is extra time at the start, so the sprint plan and the WIP limit should include time for writing tests.

### Source

Nagappan, N., Maximilien, E.M., Bhat, T. and Williams, L. (2008) 'Realizing quality improvement through test driven development: results and experiences of four industrial teams', *Empirical Software Engineering*, 13(3), pp. 289–302. Available at: <https://doi.org/10.1007/s10664-008-9062-z>
