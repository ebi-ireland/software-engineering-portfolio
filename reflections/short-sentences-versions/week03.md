# Week 3 Portfolio (Short Version)

This week, I traced how a mid-project change request affects a Waterfall project and a project using 2-week increments, and compared the cost of each.


## TASK 1
__Mid-Project Change Request — CampusEats__

### Re-work in a Waterfall process
| Step | What has to happen | Re-work triggered |
| -- | -- | -- |
| Change request | The client submits a formal change request. The team runs an impact analysis and re-estimates cost and time. | Implementation slows or pauses during the analysis. |
| Requirements | Add split orders, split payments, partial refunds and notifications. | The catering office must approve the requirements again. |
| Design | Update the order data model, payment and notification design, and affected UI screens. | Design review and approval must be repeated. |
| Implementation | Change the database schema, order service, payment module, kitchen notifications and finished cart, checkout and order-status screens, plus their unit tests. | Weeks of finished work are partly thrown away and rebuilt. |
| Test planning | Add new test cases to the Month 5 test plan, e.g. one restaurant rejecting its part of an order, or a partial refund. | Test documents are rewritten and may need approval again. |
| Testing | Run full regression tests, because the data model change affects almost every part. | Mistakes are only found late, in Month 5. |
| Schedule and contract | System testing and go-live move back. The contract, budget or scope may need renegotiation. | The client must approve the new plan and cost. |


### Re-work with 2-week increments
| Step | What has to happen | Re-work triggered |
| -- | -- | -- |
| Discovery | The need would likely appear earlier, e.g. when the client sees the checkout demo in Month 2. | Less code has been built on the old data model. |
| Backlog | The request becomes new user stories with acceptance criteria. No large document to rewrite. | Only a few user stories are written. |
| Prioritisation | The client sets the priority with MoSCoW at the next planning meeting. Lower-priority stories can be moved out to keep the go-live date. | The client agrees on priorities in the meeting. |
| Implementation | The data model, payment logic, notifications and screens still change, but the work is planned into one or two increments. | Real re-work, but in small, controlled steps. |
| Testing | Automated tests from earlier increments quickly show what broke. The new feature is tested in the same increment. | Problems are found within two weeks, not at the end. |
| Acceptance | The client checks the feature at the increment demo and accepts it or asks for small changes. | Feedback goes straight into the next increment. |


### Cost and effort comparison
| Aspect | Waterfall | 2-week increments |
| -- | -- | -- |
| Documents to update | Requirements, design documents, test plan | A few user stories |
| Sign-offs repeated | Requirements, design, new schedule | None |
| Re-testing | Test plan rewritten; problems found late in Month 5 | Tested within the same increment |
| Schedule | Go-live in Month 6 at risk | Absorbed in 1–2 increments |
| Extra effort | High: several weeks of re-work plus overhead | Moderate: 2–4 weeks, little overhead |


## TASK 2
