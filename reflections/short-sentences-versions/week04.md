# Week 4 Portfolio (Short Version)

This week, I simulated a one-day Scrum sprint on a Kanban board, wrote user stories with acceptance criteria, and connected an XP practice (TDD) to the simulation.


## TASK 1 — Backlog, Sprint & Kanban Simulation

### Estimated and prioritised backlog (PitchPerfect)
| # | User story (short) | Size | Priority (MoSCoW) |
| -- | -- | -- | -- |
| 1 | Player sees a calendar of available slots | M | Must |
| 2 | Player books a slot for a date and time | M | Must |
| 3 | Player cancels a booking | S | Must |
| 4 | Player gets a confirmation email | S | Must |
| 8 | Manager blocks a pitch for maintenance | S | Should |
| 9 | Manager sees a daily schedule of all bookings | M | Should |
| 5 | Returning player sees past bookings | S | Should |
| 6 | Player pays online | L | Should |
| 7 | Organiser invites players with a link | M | Could |
| 10 | Player filters slots by pitch size and surface | S | Could |
| 11 | Player gets a reminder one hour before | M | Could |
| 12 | Manager sets peak and off-peak prices | M | Could |
| 13 | Player rates the pitch condition | S | Could |
| 14 | Manager exports a monthly report | L | Won't (this sprint) |

I put the four "Must" stories first because without them the app cannot take a booking at all. Online payment (6) is important, but it is large and depends on booking (2), so it can wait for a later sprint.

### Sprint goal and board
**Sprint goal:** "A player can find a free slot, book it and receive a confirmation email."

**Selected stories:** 1 → 2 → 4. Story 3 (cancel) is a stretch goal if time allows.

**Board columns:** To Do | In Progress (**WIP limit 2**) | Testing | Done

| To Do | In Progress (max 2) | Testing | Done |
| -- | -- | -- | -- |
| 3 (stretch) | 2, 4 | – | 1 |

*(Board state at the midpoint. A photo of my paper board goes here.)*

### Mid-point daily scrum
"Story 1 (calendar) is done. Story 2 (booking) and Story 4 (email) are in progress. Next, I will finish the booking logic and then connect it to the email. The only blocker is that Story 4 needs the booking data from Story 2, so for now I can only prepare the email template."

### Retrospective
- **Went well:** The small sprint goal was realistic, and all three selected stories reached Done. The WIP limit stopped me from starting Story 3 before the others were finished.
- **Didn't go well:** Story 2 was bigger than I expected. I had not thought about two players booking the same slot at the same time, so I had to add a check for double booking during the sprint.
- **Action for next time:** Before sizing a story, list its edge cases (such as double booking) so that the estimate is more accurate.


## TASK 2 — Writing User Stories (StudentHub)

1. As a **student**, I want to see my weekly timetable on one page, so that I know when and where each class is.
2. As a **student**, I want to see the room and lecturer for each class, so that I can find the right place and person.
3. As a **student**, I want to get a notification when a class is moved or cancelled, so that I do not go to an empty room.
4. As a **student**, I want to swap to another lab or tutorial slot when mine clashes with something else, so that I can attend every module.
5. As a **student**, I want to export my timetable to my phone's calendar, so that I do not need to type it in by hand.
6. As a **lecturer**, I want to mark one class as cancelled or moved to a new room, so that students are told automatically.
7. As an **administrator**, I want to see which slots are over capacity, so that I can move classes to bigger rooms in time.

### Acceptance criteria — Story 5 (export to calendar)
- **Given** a student is logged in, **when** they click "Export to calendar", **then** they can download an `.ics` file or subscribe with a link.
- Each event includes the module name, room, lecturer, start time and end time.
- **When** a class is changed in StudentHub, **then** the subscribed calendar shows the change within 24 hours.

### Acceptance criteria — Story 6 (lecturer cancels or moves a class)
- **Given** a lecturer opens one of their own classes, **when** they choose "Cancel" or "Move" and save, **then** the timetable is updated for all enrolled students.
- For "Move", the lecturer must enter a new room or time before saving.
- A lecturer cannot change a class that they do not teach.

### Review notes (INVEST)
*(These are my own review notes. They should be checked with a classmate in the lab.)*
- **Independent:** Story 3 depends on Story 6, because a notification is only sent after a lecturer changes a class. This is a small dependency; Story 3 can still be built and tested with test data.
- **Negotiable:** Story 6 does not say how the lecturer changes the class (a button, a form, or a bulk change), so the details can be discussed.
- **Valuable:** Every story has a clear user and a clear benefit. None of them is just a technical task.
- **Estimable:** Story 4 is hard to estimate, because it does not say whether the new slot must also be checked for clashes.
- **Small:** Story 4 is probably too big for one sprint. It could be split into "see other available slots" and "confirm a swap".
- **Testable:** Stories 5 and 6 are easy to test because they have acceptance criteria. The other stories need criteria before they are estimated.


## TASK 3 — Connecting an Engineering Practice: TDD

**Real-world example:** Nagappan et al. (2008) studied four industrial teams at Microsoft and IBM that used Test-Driven Development. Their pre-release defect density fell by about 40–90% compared with similar projects without TDD. However, the teams spent about 15–35% more time on initial development.

**How TDD would help my sprint:** In TDD, I write a failing test first, then write just enough code to pass it, and then refactor (Red-Green-Refactor). In my sprint, I could turn each acceptance criterion into a test before coding, so the double-booking problem in Story 2 would have appeared before the sprint, not during it. A story would only move to "Done" when all its tests pass, which makes the board more honest. As more stories are added in later sprints, the tests catch regressions quickly, so the team can keep moving fast without breaking older features.

**Source**
Nagappan, N., Maximilien, E.M., Bhat, T. and Williams, L. (2008) 'Realizing quality improvement through test driven development: results and experiences of four industrial teams', *Empirical Software Engineering*, 13(3), pp. 289–302.
