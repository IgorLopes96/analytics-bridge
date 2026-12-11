# Analytics Bridge: A Free Path into Analytics and Project Management

**Live site:** [analytics-bridge.netlify.app](https://analytics-bridge.netlify.app/)

Analytics Bridge is a free, self-paced learning site for future graduate students, career switchers and the curious. It offers short lessons in statistics, Excel, SQL and project management, plus a first portfolio project built on data about something the learner loves. It is available in English, Portuguese, Spanish and French, with no sign-up needed to read the lessons.

I built it as my final project for **OPIM 5270: Project Management** at the University of Connecticut. This repository documents how I planned and managed it as a project, not just the site itself.

## Why I built it

I came to graduate study from a non-analytics background and spent six months teaching myself the basics. I wanted to give others the structured path I wished I had, so they can test-drive analytics before they commit.

## Project at a glance

| | |
|---|---|
| **Role** | Project manager and sole team member (with an AI coding agent for the build) |
| **Planned dates** | 10/01/2026 to 12/01/2026 |
| **Sponsor** | Graduate Program Administration |
| **Scope** | 3 modules (Analytics Fundamentals, Project Management Fundamentals, Your First Portfolio Project), 18 lessons, module quizzes, practice exercises, site launch |
| **Out of scope** | One-on-one tutoring, advanced coursework, accredited courses |
| **Constraint ranking** | Scope (most constrained), time, cost (least constrained) |
| **Budget (fictional)** | $4,700 across 8 work packages + 10% contingency = $5,170. These are made-up estimates for the course planning exercise; no real money was spent or raised |
| **Tools** | Jira, Excel, GitHub, Netlify |

## Project management deliverables

| Deliverable | File |
|---|---|
| Elevator pitch and business case | [intro-to-pm/project-pitch.pdf](project-pitch.pdf) |
| Project charter | [intro-to-pm/project-charter.pdf](project-charter.pdf) |
| Work breakdown structure and budget | [PDF](intro-to-pm/budget-and-wbs.pdf) · [Excel](budget-and-wbs.xlsx) |
| Risk register (13 risks, scored by probability and impact) | [intro-to-pm/risk-register.pdf](risk-register.pdf) |
| Jira dashboard (26 work items: 2 epics, 24 tasks) | [intro-to-pm/jira-dashboard.pdf](dashboard.pdf) |
| Final presentation | [intro-to-pm/final-presentation.pdf](Analytics_Bridge_Presentation.pdf) |

## How I managed it

1. **Pitch and business case.** Defined the problem (uneven preparation for graduate study) and success measures: platform launched, core modules completed, positive user feedback.
2. **Charter.** Set objectives, assumptions, dependencies and a milestone plan, and ranked scope, time and cost to guide trade-offs.
3. **Jira schedule.** Mapped the work into epics and tasks, and completed Atlassian's "Get the most out of Jira" learning path before building it.
4. **Budget, WBS and risks.** Estimated cost bottom-up by work package and scored 13 risks (2 high, 8 medium, 3 low), each with a trigger, response plan and contingency plan.

## Key decision: protecting scope

The most important decision was to keep scope fixed and narrow. Excluding tutoring, advanced coursework and certificates protected the timeline, but limited what the first release could offer. I also chose free hosting and tools, which fit the low-cost goal but made the project depend on outside platforms.

## Top risks

- Limited time for content development (one-person team balancing coursework)
- Technical issues with website deployment
- Low user adoption after launch
- Scope expansion beyond the plan

I also used an AI coding agent during the build. Because of that, the risk register includes a risk for bugs or hard-to-maintain code, and I reviewed and tested every change before deploying it.

## Results and what I would change

All 26 Jira work items were completed, with 4 closed in October, 5 in November and 17 in December. The compressed timeline pushed much of the content work into the final weeks before go-live, which left less room for validation than I had planned.

If I ran this project again, I would:
1. **Validate assumptions earlier.** Secure pilot users before finalizing the content plan, not late in the schedule.
2. **Start with a smaller first release.** Set a firm scope boundary and treat extra modules as a later phase.
3. **Make risk reviews recurring.** Review the risk register at each milestone so mitigation plans keep up with conditions.

## After the course

The email sign-up for founding members and the idea of a future premium tier were added after the charter. They sit outside the charter's original scope, whose MVP was login-free (see risk R13 in the register).

<!-- TODO: add GoatCounter results here once there is enough traffic to report (visits, languages, top pages). -->

## Media

Short promotional clips for the site are in [media/](media/).

## Related

The [tech-communication]([README.md](https://github.com/IgorLopes96/Technical-Communication-How-AI-Is-Transforming-Business-Analytics-and-Project-Management)) folder holds a group presentation from my Technical Communication course on how AI is changing analytics and project management.

---
**Igor M. Lopes**, CAPM® · MS Business Analytics and Project Management, University of Connecticut · [LinkedIn](https://linkedin.com/in/usbr-igorlopes) · [Kaggle](https://www.kaggle.com/igormlopes)
