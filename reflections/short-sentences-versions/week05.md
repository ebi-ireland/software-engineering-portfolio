# Week 5 Portfolio (Short Version)

This week, I scored a real application against ISO/IEC 25010, analysed a quality trade-off, sorted activities into QA and QC, and wrote quality standards for a small team.

**Edition used:** ISO/IEC 25010:2011 (eight characteristics).


## TASK 1 — Quality Scoring

**Application:** Microsoft Teams (Windows desktop app), which I use every week for classes and group work.

| Characteristic | Score (1–5) | Evidence |
| -- | -- | -- |
| Functional Suitability | 4 | Chat, video calls, file sharing and meetings all work. However, searching old chat messages often fails to find what I need. |
| Performance Efficiency | 2 | Start-up takes a long time on my laptop, and the app uses a lot of memory. Video calls lag when someone shares their screen. |
| Compatibility | 4 | Works well with OneDrive, Outlook and Word. Joining meetings from a personal account is sometimes difficult. |
| Usability | 3 | There are many tabs and menus. It is hard to know whether a file was shared in a chat or in a channel, and notifications are confusing. |
| Reliability | 4 | It rarely crashes, but messages sometimes do not sync until I restart the app. |
| Security | 4 | Login uses my university account with multi-factor authentication, and access to teams is controlled. |
| Maintainability | 4 | Inferred, not measured: frequent updates arrive smoothly and rarely break existing features. |
| Portability | 5 | Works on Windows, macOS, the web, iOS and Android with almost the same features. |

**Two weakest characteristics:** Performance Efficiency (2) and Usability (3).

**View of quality:** My Performance Efficiency score mainly reflects the **user view**. It is based on my own experience on my own laptop. A student with a new, powerful computer might give it a 4. A **manufacturing view** would instead compare the app against a written requirement, such as "start-up in under 5 seconds".


## TASK 2 — Trade-off Analysis

**Improvement:** To improve Performance Efficiency, Teams could use **lazy loading**: it would load only the chat or channel that is open, and load the others only when the user clicks on them. This would reduce memory use and start-up time.

**Cost:** This would hurt **Usability**. Each time a user opens an older chat, there would be a short delay. Also, less message history would be available offline.

**Recommendation:** I think the trade-off is worth making, but with a limit. Pinned and recently used chats should still be loaded at start-up, and only older chats should be lazy-loaded. Most users open the same few chats every day, so they would get a faster app and would rarely notice the delay.


## TASK 3 — QA or QC?

| # | Activity | QA / QC | Reason |
| -- | -- | -- | -- |
| 1 | Writing a coding standard for the team | QA | It defines how the team works, so it prevents defects. |
| 2 | Running the unit test suite before a merge | QC | It checks a specific change for defects. |
| 3 | Auditing whether teams follow the review procedure | QA | It checks the process, not the product. |
| 4 | Peer review of one pull request | QC (borderline) | It checks one piece of code. The rule that every change must be reviewed is QA. |
| 5 | Defining the steps of the change-control procedure | QA | It defines a process. |
| 6 | Running a static-analysis tool over the code base | QC (borderline) | Running it checks the product. Choosing the rules is QA. |
| 7 | Training new starters in the testing approach | QA | It helps people follow the process, so it prevents defects. |
| 8 | User acceptance testing of a finished feature | QC | It checks the finished product against user needs. |
| 9 | Deciding which quality characteristics matter most | QA | It plans what "good quality" means for the project. |
| 10 | Inspecting a design document against the template | QC | It checks one deliverable against a standard. |
| 11 | Collecting defect counts to change how the team works | QA (borderline) | The counts come from QC, but using them to improve the process is QA. |
| 12 | Penetration testing the login page | QC | It tests the product to find security weaknesses. |

**Hardest cards:** 4, 6 and 11. To decide, I used these definitions:
- **QA** is process-oriented and preventive. It sets standards and checks that the process is followed.
- **QC** is product-oriented and detective. It checks a specific deliverable to find defects.

So if an activity looks at one actual piece of work, I put it in QC. If it sets or improves the way the team works, I put it in QA.

**QA/QC pair for Performance Efficiency (weakest):**
- **QA (prevent):** Add a performance budget to the quality plan, for example "start-up under 5 seconds and memory under 1 GB on a standard student laptop", and check it in every design review.
- **QC (detect):** Before each release, run a start-up and memory benchmark on that laptop and log any failure as a defect.


## TASK 4 — Standards for a Small Team

A four-person student team building the next release of Microsoft Teams.

| Standard | Type | Protects | QA check (process) | QC check (product) |
| -- | -- | -- | -- | -- |
| All UI text and error messages follow a style guide: plain language and a clear next step for the user. | Product | Usability | The style guide is agreed at the start and reviewed every sprint. | Reviewers check new screens against the guide; three students try the feature in a short usability test. |
| Every new feature stays within the performance budget (start-up under 5 s, memory under 1 GB). | Product | Performance Efficiency | The budget is part of the Definition of Done and is checked at sprint planning. | An automated benchmark runs in CI on every pull request. |
| Every pull request is approved by another team member before merge. | Process | Reliability, Maintainability | Branch protection enforces it, and the team checks the merge history once a month. | The reviewer reads and tests the change itself. |
| Every defect is logged in the issue tracker with a severity and an owner, and triaged weekly. | Process | Reliability | The team checks that the weekly triage meeting happens and that no issue is missing a severity. | Regression tests confirm that fixed defects do not come back. |
