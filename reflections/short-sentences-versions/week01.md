# Week 1 Portfolio (Short Version)

This repository contains my weekly lab write-ups, code and reflections for the Software Engineering module.


## Task 1 — First Reflection

### Question 1
What is 'software', and what does 'engineering' add to it? (150–200 words)

### My Answer
Software is more than a single programme. It includes applications and scripts, and also the data, configuration files and documentation that allow them to run and be used. The operating system is software too, because it manages hardware resources such as the CPU, memory, storage, input/output devices and networking.

Engineering adds a professional and systematic approach to building software. In particular, software engineering uses suitable theories, methods and tools to solve real problems while considering organisational and financial limits. It covers every stage of production: not only coding, but also project management and the tools that support it. For example, my own platform, Will Abroad, works well because I planned its purpose before coding, while an aircraft game I started was never finished because it had no clear goal. Whereas computer science asks what is computable, software engineering asks how to deliver a working, maintainable system on time and on budget.


### Question 2
Two examples (success or failure) from my own experience, and what could have been done differently.

### My Answer
**Success:**
Will Abroad is a full-stack education and admissions consulting platform that I built and run by myself. It succeeded because its goal was clear from the start: to help students find suitable universities and scholarships. This made it easy to decide which features to build and how to design the database.

**Failure:**
An aircraft game I made failed because there was no concrete plan. The goal changed almost every time I wrote new code, so I kept rewriting parts and never finished it. I should have defined the requirements and main goal first, kept the first version small, and added new ideas in later versions.


## Task 2 — Applying the Four Process Activities (RetailSync)

### Case Summary
- **Stage 1 — Kickoff (Week 1):** Requirements were given in one short meeting and never written down. The developer started designing the database schema the same afternoon.
- **Stage 2 — Development (Months 1–5):** Three developers worked separately with no coding standards or code review. They pushed code to a shared network folder and sometimes overwrote each other's work. Warehouse staff were never consulted.
- **Stage 3 — A Change of Plan (Month 4):** A second warehouse with a different barcode scheme was added informally. The design was not reviewed; the new needs were patched onto the existing schema.
- **Stage 4 — Testing (Month 6):** The developers tested for two days, fixed the crashes they found and called it "basically working". There were no written test cases and no user testing.
- **Stage 5 — Go-Live (Month 9):** Transfer screens did not match real work, second-warehouse barcodes were rejected, and simultaneous users corrupted stock counts. The system was pulled within a week, and the project was extended by three months.

### The Four Process Activities

| Stage | Specification | Development | Validation | Evolution |
|---|---|---|---|---|
| 1. Kickoff | Weak | Started too early | Missing | N/A |
| 2. Development | Missing | Weak | Missing | N/A |
| 3. A Change of Plan | Weak | Weak | Missing | Weak |
| 4. Testing | Missing | Present | Weak | N/A |
| 5. Go-Live | Missing | Weak | Weak | Weak |

- **Kickoff:** Requirements were only spoken, and design started before they were checked or agreed.
- **Development:** There were no coding standards, version control or code review, so work was overwritten. Users were never asked, so requirements were never refined.
- **A Change of Plan:** A major new requirement was not recorded and was patched onto the old schema without a design review.
- **Testing:** Only developers tested, for two days, with no test cases and no user acceptance testing.
- **Go-Live:** Users found the real problems in live use, so the fixes were reactive rather than planned evolution.

### The Most Damaging Failure
In my view, the most damaging failure was the missing written specification at kickoff, because most later problems came from it. Without documented requirements, the developers had nothing to coordinate around and never checked their assumptions with warehouse staff. The second warehouse looked like a small addition because there was no scope to compare it with, and no test cases could be written. The go-live problems, such as the wrong transfer screens and no support for simultaneous users, should have been found early, when they were much cheaper to fix.


## Task 3 — Researching a Different Software Failure

**Knight Capital trading loss**
On 1 August 2012, Knight Capital, a major US share-trading firm, lost more than $460 million in about 45 minutes. Its automated order router sent over 4 million orders while trying to fill only 212 customer orders. According to the SEC, the root cause was old, unused "Power Peg" code that had never been removed. When Knight deployed new code for an NYSE programme, a technician did not copy it to one of its eight servers, and nobody checked the deployment. That server ran the old code, which could not recognise that orders were already filled. Knight was later fined $12 million.

**Link to the lecture: "software evolves, with ongoing costs"**
This failure happened not when the system was built, but when a live system was changed. Old code left inside for years was woken up by a careless deployment. This shows that most of the lifetime cost and risk of software comes from changing it after release.

**Sources**
1. U.S. Securities and Exchange Commission (2013) SEC Charges Knight Capital With Violations of Market Access Rule. Available at: https://www.sec.gov/news/press-release/2013-222
2. U.S. Securities and Exchange Commission (2013) Order Instituting Proceedings: Knight Capital Americas LLC, Release No. 34-70694. Available at: https://www.sec.gov/litigation/admin/2013/34-70694.pdf


## Is There Still a Software Crisis?

**An additional fact about the NATO conference**
The first conference was held in Garmisch, Germany, from 7 to 11 October 1968, sponsored by the NATO Science Committee. Brian Randell, who co-edited the report with Peter Naur, said the name "software engineering" was chosen to be provocative: it described a need, not a reality. The report was also written for policy makers, so that governments would understand how serious the problems were. A follow-up conference was held in Rome in 1969.

**My View**
A software crisis still exists today, but in a different form. In the 1960s, programming methods could not keep up with the size of new systems. Today, methods and tools are much better, but systems are bigger and more connected, so one small mistake can spread very quickly. Knight Capital lost over $460 million in under an hour because of one faulty deployment. However, many projects succeed every day, and failures like this are famous partly because they are rare. So I believe the crisis has not disappeared; it has moved from building software to changing and releasing it safely.

**Source**
Randell, B. (2018) Fifty Years of Software Engineering, or The View from Garmisch. Available at: https://arxiv.org/abs/1805.02742
