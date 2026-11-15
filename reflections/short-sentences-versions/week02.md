# Week 2 Portfolio (Short Version)

This week, I chose suitable development models (Waterfall, RAD and Incremental) for three project briefs, and justified an incremental approach for a scholarship search website.


## TASK 1

### Brief A — Waterfall
| Criterion | Level | Analysis |
| -- | -- | -- |
| Requirement stability | Very High | Failure modes and warnings are defined before coding and are unlikely to change. |
| Risk / safety | Very High | One defect could endanger lives, so each stage must be reviewed and approved. |
| Timeline | Flexible | A 12–18 month certification process means a slow pace is not a problem. |
| Customer involvement | Formal | The client's QA team needs documents at each stage rather than frequent contact. |
| Documentation / audit | Required | Certification needs full traceability from requirements to code and tests. |

__Justification__
Waterfall fits because the requirements are clear, stable and must be fully documented. The risks are high but already well understood, and the timeline is not tight, so the extra cost of Spiral's repeated risk analysis is not needed.

__Risk of This Model__
Testing happens late, so a warning defect found near the end could be costly and delay certification. To reduce this, the team can write test cases during the requirements phase and review each document carefully before sign-off.


### Brief B — RAD
| Criterion | Level | Analysis |
| -- | -- | -- |
| Requirement stability | Low | The owner often changes her mind about the visual style, but the core functions are small and clear. |
| Risk / safety | Very Low | No legal or safety rules, and the project is technically simple. |
| Timeline | Tight | The site must launch within three weeks, before the food festival. |
| Customer involvement | High | The owner can give feedback every day. |
| Documentation / audit | Not needed | Detailed reports would cost more than the website itself. |

__Justification__
RAD fits because it uses quick prototypes and reusable parts to deliver small projects fast. The team can use a template for the layout and contact form and show working pages every few days. Since the owner only knows what she wants after seeing it, real designs work better than a written document.

__Risk of This Model__
The main risk is scope creep: the owner may keep asking for small visual changes and put the launch date at risk. To prevent this, feedback rounds should be time-boxed and requirements sorted with MoSCoW, so must-have features go live first and minor changes come after launch.


### Brief C — Incremental
| Criterion | Level | Analysis |
| -- | -- | -- |
| Requirement stability | Low | The founders only have a basic idea and expect many changes after students use the app. |
| Risk / safety | Medium | No strict industry rules, but students' personal data must be protected. |
| Timeline | Tight | A working app is needed within a month, before term starts and before a rival launches. |
| Customer involvement | Very High | The founders work with the developers, and students give feedback on every update. |
| Documentation / audit | Not needed | A team of four in one room can share ideas without long reports. |

__Justification__
Incremental development fits because it delivers working features step by step. The first release can focus on browsing clubs and event sign-ups within a month. Later features, such as in-app chat, can be added after seeing how students use the app. It also suits a small team working closely together.

__Risk of This Model__
Adding features quickly in many small releases can make the system structure messy, so later changes become slow and costly. To reduce this, the team should plan time for refactoring in each increment and build data protection into the first release.


## TASK 3
My project is a website that helps students find domestic and international scholarships for university. Users can search by home country, study destination, subject and deadline, and save the ones they like.

First, the requirements are only partly clear, but the core feature is a searchable list. Second, the risk is low: there are no safety issues, although personal data must be protected. Third, deadlines follow the academic year, so a basic version should go live quickly and then improve. Finally, real students can test each increment.

The first increment would be a simple search page, followed by a saved list and email reminders. The main risk is having to rework the data model later, so I would design it carefully at the start.
