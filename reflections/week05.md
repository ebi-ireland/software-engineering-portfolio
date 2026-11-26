# Week 5 Portfolio
summry of week 5  
..


## Task 1
###　Scoreing Sheet

| Characteristic | Score (1-5) | Evidence |
|---|---|---|
| Functional Suitability | 4 | Search, walking routes and offline maps work well. However, bus times in rural Donegal are sometimes missing or wrong, so I check the operator's timetable as a workaround. |
| Performance Efficiency | **3** | During a 30-minute navigation, the battery drops quickly and the phone gets warm. On a weak mobile signal, the map tiles load slowly. |
| Compatibility | 4 | Addresses in my calendar and links in WhatsApp open directly in the app, and I can share my live location with friends. |
| Usability | **3** | Basic search is easy, but the main screen is crowded with buttons, layers and adverts for places. It took me a long time to find the setting for downloading offline maps. |
| Reliability | 4 | The app rarely crashes. Sometimes it loses my GPS position between tall buildings and gives a wrong turn instruction for a few seconds. |
| Security | 4 | My data is protected by my Google account with two-step verification. However, the app asks for location access "all the time", and the location history settings are hard to find. |
| Maintainability | 4 | I cannot see the code, so this score is based on indirect evidence only: there are frequent updates, and problems that I noticed were fixed within a few weeks. My confidence in this score is low. |
| Portability | 5 | The app works on Android, iOS and in a web browser, and my saved places sync across all of them. |

### The two weakest characteristics

1. **Performance Efficiency (3):** high battery use and slow loading on a weak signal
2. **Usability (3):** a crowded interface, and important settings are hard to find

### Which view of quality my scoring reflects

My score for usability mainly reflects the user view of quality: I judged the app by how well it fits *my* purpose when I use it, for example how quickly I can find a setting. This is different from the product view, which looks inside the product at its internal characteristics (such as the structure of the code), or the manufacturing view, which asks whether the product conforms to its specification. This also explains why my Maintainability score is weak: a fair maintainability score needs the product view, which means access to the code, and I do not have that.

## Task 2: Trade-off Recommendation

**Weak characteristic:** Performance Efficiency (battery use during navigation)

**Proposed improvement:** a "battery saver" navigation mode that updates the GPS position less often and draws a simpler map without 3D buildings or live traffic colours.

**Trade-off:** This would clearly improve performance efficiency, because the phone would use less power and processor time. However, it would cost some **functional suitability** and **reliability**. With fewer GPS updates, the blue dot would move less smoothly and a turn instruction might come a few seconds late, which is a real problem at a busy junction. Removing live traffic colours would also make route choices less accurate.

**Recommendation:** I think the trade-off is worth making, but only as an **optional mode** that switches on automatically when the battery falls below 20%, and not as the default. When the battery is low, the most important goal is to reach the destination before the phone dies, so a slightly late instruction is better than a dead phone and no map at all. When the battery is healthy, users should keep the full-accuracy mode. The app should also show clearly when battery saver is on, so that users understand why the map looks simpler.

## Task 3: QA or QC? Card Sort

**Definitions I used (from Handout B):**

- **Quality Assurance (QA)** is process-oriented and preventive. It defines the standards, procedures and methods that build quality in, and it checks that the process is followed.
- **Quality Control (QC)** is product-oriented and detective. It checks specific deliverables against the standards and requirements in order to find defects.

**Simple rule:** if the activity examines one particular deliverable to find defects, it is QC. If it defines, teaches, checks or improves the *way of working*, it is QA.

### Card sort

| # | Activity | QA or QC? | One-line reason |
|---|---|---|---|
| 1 | Writing a coding standard for the team | QA | It defines how work should be done, so it prevents defects before any code exists. |
| 2 | Running the unit test suite before a change is merged | QC | It checks one specific change for defects. |
| 3 | Auditing whether teams actually follow the review procedure | QA | It checks the process, not the product. |
| 4 | Peer review of one pull request | QC | The reviewer examines one specific deliverable to find defects. |
| 5 | Defining the steps of the change-control procedure | QA | It sets up a procedure, which is preventive. |
| 6 | Running a static-analysis tool over the code base | QC | It inspects the product (the code) to detect defects. |
| 7 | Training new starters in the team's testing approach | QA | It builds the team's ability to follow the process, which prevents future defects. |
| 8 | User acceptance testing of the finished feature | QC | It checks a finished deliverable against the users' requirements. |
| 9 | Deciding which quality characteristics matter most in the quality plan | QA | This is quality planning, which decides how quality will be built in. |
| 10 | Inspecting a design document against the team's template | QC | It checks one deliverable against a standard to find problems. |
| 11 | Collecting defect counts and reviewing them to change how the team works | QA | The data comes from the product, but the purpose is to improve the process. |
| 12 | Penetration testing the login page | QC | It tests a specific part of the product to detect security defects. |

### The hardest cards

- **Card 4** and **card 10:** Reviews are often described as part of quality assurance, because the team has a review *procedure*. However, the activity itself looks at one specific deliverable to find defects, so with the definitions above I placed both cards in **QC**. Creating or auditing the review procedure would be QA (cards 3 and 5).
- **Card 11:** Counting defects is a QC-type activity. However, the card says the counts are reviewed "to change how the team works", so the goal is preventive and process-oriented, and I placed it in **QA**.
- **Card 2:** The rule "tests must pass before a merge" is a process standard, which is QA. But running the tests on one change is checking the product, so I placed the card in **QC**.

### QA and QC pair for my weakest characteristic

**Weakest characteristic:** Performance Efficiency

- **QA activity (prevents the weakness):** add a *performance budget* to the team's design standard. Every new feature must state its maximum battery and CPU use, and design reviews use a performance checklist before coding starts.
- **QC activity (detects the weakness):** before each release, run a one-hour navigation test on two reference phones and compare the battery drain and loading times with the budget. Any release that is over the budget is not shipped.

## Task 4: Standards for a Small Team

**Scenario:** a four-person student team is building the next release of the Google Maps mobile app (an imaginary project for this task).

| Type | Standard | ISO/IEC 25010 characteristic it protects | How QA checks the standard is followed | How QC checks the product meets it |
|---|---|---|---|---|
| Product | Every screen uses the team's shared UI component library. Icons always have a text label, and the main map screen shows no more than five main buttons. | Usability | At each sprint review, one team member audits the new designs against the UI guide and records any screens that skipped the design review. | A short usability test with five users per release, for example "find the offline maps setting in under 30 seconds". At least four out of five users must succeed. |
| Product | Performance budget: navigation mode uses no more than an agreed amount of battery per hour on a reference phone, and the map screen loads in under two seconds on a 4G connection. | Performance Efficiency | During sprint planning, check that every new feature ticket includes a performance budget, and that the performance test step exists in the release checklist. | An automated test on real devices measures battery use and loading time for each release candidate, and compares them with the budget. |
| Process | Every change is reviewed by another team member through a pull request with a short checklist, which includes a privacy question: "Does this change collect or store location data?" | Security, Reliability | Once a month, one member checks a sample of merged pull requests to confirm that each one has an approval and a completed checklist. | A security scan and a test that checks location data never appears in the app's logs or crash reports. |
| Process | Every defect is logged in the issue tracker with a severity level. Defects are triaged every week, and any crash defect is fixed before new features are started. | Reliability | At the weekly triage meeting, check that every new defect has a severity and an owner, and that no open crash defect is older than one week. | Measure the crash-free session rate in the beta version (for example, at least 99.5%) before each public release. |
