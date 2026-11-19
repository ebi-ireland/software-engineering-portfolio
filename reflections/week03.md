# Week 3 Portfolio
This week, I compared how waterfall and 2-week increments handle a mid-project change at CampusEats. In waterfall, documents, sign-offs and tests must all be redone, and mistakes are found late. Increments absorb the change with a few user stories and quick testing. I also analysed QuickBuild, whose problems come from having no process, and suggested low-cost fixes: user stories, code review and a changelog.
.

## TASK 1
__Mid-Project Change Request — CampusEats__  
__Map out, step by step, what re-work is triggered in a waterfall process (docs, sign-offs, re-testing)__
| Step | What has to happen | Re-work triggered |
| -- | -- | -- |
| Change Request | The client submits a formal chage request. The team stops and carries out an impact analaysis, and the project estimates cost and time again. | Implementation slows down or pauses while the change is analysed. |  
| Requirement | Update with new requirements for split orders, split payments, partial refunds and notifications. | The catering office must review and approve the requirements again. |  
| Design | The order data model, the payment design, the notification design, and the affected UI sreen designs. | The design review and approval must be done again. |  
| Implementation | Comments that are already build must be changed for the database schema and order data model, the order service, the payment module, the kitchen notification system, and the finished cart, checkout and order-status screens. Also, these unit tests must be written. | Several weeks of already finished work are partly thrown away and rebuilt. |  
| Test Planning | The system test plan for Month 5 is updated with new test cases. For example, when one restaurant rejects its part of an order or when only part of a payment is refunded. | Test documents must be rewritten, and the plan may need approval again. |  
| Test | All changed componets need full regression testing, because the data model change affects almost every part of the system. | Because waterfall tests late, any mistakes in the change are only found in Month 5. |  
| Schedule and Contract | Implementation runs longer, so system testing and go-live move back. The contract, budget or scope may need to be renegotiated. | The client must approve the new plan and cost. |

    
.  




__Assume the same team was working in 2-week increments — re-trace the impact__
| Step | What has to happen | Re-work triggered |
| -- | -- | -- |
| Discovery | The need for split orders would probably appear earlier because the client gives feedback every two weeks, for instance, the clients saw the checkout demo in Month 2.  | If it is found early, much less code has been built on the old data model. |  
| Backlog | The request is written as new user stories with acceptance criteria and added to the product backlog. There is no large document to rewrite. | Only a few user stories are written. |  
| Prioritisation | At the next meeting for building plan, the client decides its priority using MosCow. To keep the go-live-date, lower-priority stories can be moved out. | The client agrees on the priorities in the meeting. |  
| Implementation | The order data model, payment logic, notifications and screens still need to change.The rivise code does not disapper, but it is planned into one or two increments. | Real work on the same components, but in small and controlled steps. |  
| Test | Automated tests from earlier increments help to show quickly what the change has broken. The new feature is tested within the same increment. | Problems are found within two weeks, not at the end of the project. |  
| Acceptance | The client checks the feature at the end of increment demo and accepts it, or asks for small adjustment. | Feedback goes straight into the next increment. |  

.



__Compare the cost/effort of the change under each approach__
| Aspect | Waterfall | 2-week increments |
| -- | -- | -- |
| Documents to update | Requirements specification, design documents, test plan | A few user stories |
| Sign-offs repeated | Requirements, design, new schedule | None |
| Re-testing | Test plan rewritten: problems found late in Month 5 | Tested within the same increment |
| Schedule | Go-live in Month 6 at risk | Absorbed in 1–2 increments |
| Extra effort | High: several weeks of re-work plus overhead | Moderate: 2–4 weeks, little overhead |
  
.


## TASK 2
### Overall 

At first, QuickBuild might look like a "lightweight" or agile team, because it has almost no documentation. However, the lecture explained that a lightweight process still has discipline. It relies on tacit knowledge that is shared through constant, face-to-face contact between the team and the customer, and on frequent delivery and feedback. At QuickBuild, the knowledge is only in the team lead's head, developers never talk to the client, and there is no regular check on the work. So, in my view, most of QuickBuild's problems come from **having no process at all**, not from choosing the wrong kind of process. The answer is not a heavyweight process with large documents and formal sign-offs, which would be too expensive for a four-person team, but a small amount of agile discipline.

## Weakness 1: Requirements are only passed on verbally and from memory

**What happens:** the client tells the team lead what they want, and the team lead repeats it to the developers from memory in a Monday chat message. There is no shared written specification, so developers either guess or ask the team lead, who may not remember correctly. As a result, several features were shipped late because a "bug" was really a misunderstood requirement.

**Diagnosis: absence of any process.** This is not a case of "working software over comprehensive documentation". Agile reduces documentation, but it replaces it with direct communication: the principles say that business people and developers must work together daily, and that face-to-face conversation is the best way to share information. At QuickBuild, the developers never speak to the client, and the requirement passes through one person's memory, so information is lost. A disciplined agile process would prevent this by writing each requirement as a short user story with acceptance criteria and by showing the client working software regularly.

**Low-cost improvement:** write every requirement as a user story with two or three acceptance criteria on a free shared board (for example, GitHub Issues or Trello), and ask the client to confirm it by email or in a short call before work starts.

## Weakness 2: No code review and almost no testing

**What happens:** code is pushed directly to the main branch and goes live without another developer looking at it. Testing is only the original developer trying the feature once before moving on.

**Diagnosis: absence of any process.** This is a missing validation activity, one of the four basic process activities from Week 1. Agile does not mean less quality. The Manifesto says that quality must be retained while embracing change, and one of the principles is "continuous attention to technical excellence and good design". Agile methods such as XP use practices like pair programming, test-first development and continuous integration for this reason. A disciplined lightweight process would therefore catch most of these defects before they reach the client.

**Low-cost improvement:** protect the main branch so that every change needs a pull request approved by one other developer, and add a simple "definition of done": the reviewer checks the feature against its acceptance criteria before it is merged. GitHub branch protection is free and takes only a few minutes to set up.

## Weakness 3: No changelog or release notes

**What happens:** clients sometimes only find out that a feature has changed when it behaves differently.

**Diagnosis: absence of any process.** This is a weakness in managing evolution and in communication with the customer. An agile process values customer collaboration and delivers working software frequently, usually with a demo or review at the end of each iteration, so the client would see every change before or when it is released. QuickBuild has neither the documents of a heavyweight process nor the regular customer contact of a lightweight one.

**Low-cost improvement:** keep a short `CHANGELOG.md` file in the repository, updated in every pull request, and send the client a few lines of release notes (or give a 15-minute demo) with each release.

## Prioritised recommendations (MoSCoW)

| Priority | Improvement | Reason |
|---|---|---|
| **Must have** | Written user stories with acceptance criteria, confirmed by the client | This is the root cause of the late features. It also supports the other two improvements, because reviewers need criteria to check against and release notes can be written from the stories. |
| **Should have** | Pull requests with one reviewer and a simple definition of done | This will stop many defects from reaching the client, but the team can still deliver without it in the short term. |
| **Could have** | Changelog and short release notes for the client | Useful for trust and transparency, and cheap to do, but the problem will already be smaller once the client confirms each story. |

**Which one I would make first:** the user stories, because misunderstood verbal requirements are the only weakness that the handout links directly to late delivery. It also costs almost nothing: a free tool and about ten minutes per feature.

