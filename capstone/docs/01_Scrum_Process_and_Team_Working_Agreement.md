Northwind Digital Solutions Pvt. Ltd.

# Scrum Process & Team Working Agreement

*Project Orion – Customer Self-Service Portal*

## Document Control

|                      |                                        |
|----------------------|----------------------------------------|
| **Document ID**      | ORN-AGL-001                            |
| **Document Title**   | Scrum Process & Team Working Agreement |
| **Version**          | 2.0                                    |
| **Document Owner**   | Scrum Master (Priya Raman)             |
| **Last Updated**     | 01-Dec-2026                            |
| **Status**           | Approved                               |
| **Approver**         | Delivery Manager (Arjun Mehta)         |
| **Next Review Date** | 01-Mar-2027                            |
| **Classification**   | Internal                               |

## Revision History

| **Version** | **Date**    | **Author**  | **Change Summary**                                                                         |
|-------------|-------------|-------------|--------------------------------------------------------------------------------------------|
| 1.0         | 05-Jun-2026 | Priya Raman | Initial version for Orion team formation                                                   |
| 1.1         | 18-Sep-2026 | Priya Raman | Added remote collaboration norms and core hours                                            |
| 2.0         | 01-Dec-2026 | Priya Raman | Updated ceremony timings, core hours and WIP limit; approved at retrospective of Sprint 14 |

# 1. Purpose

This document describes how the Project Orion Scrum team applies the Scrum framework and records the working agreement the team has committed to. It is the single reference for ceremonies, roles, communication norms and team behaviours.

All team members, including contractors and new joiners, must read this agreement during onboarding and confirm acceptance with the Scrum Master within their first week.

# 2. Scope

Applies to the Orion delivery team (Web, Mobile, API and QA streams) and to stakeholders who participate in Scrum events. It does not cover the release management process, which is defined in ORN-REL-004.

# 3. Team Composition and Roles

| **Role**         | **Name**                                      | **Key Responsibilities**                                                                                     |
|------------------|-----------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| Product Owner    | Kavya Nair                                    | Owns and orders the Product Backlog; accepts or rejects completed stories; defines Sprint Goal with the team |
| Scrum Master     | Priya Raman                                   | Facilitates Scrum events; removes impediments; coaches the team; publishes sprint reports                    |
| Technical Lead   | Rohit Sharma                                  | Owns technical design decisions, code review standards and the technical part of the DoD                     |
| Developers (6)   | Ananya, Vikram, Sneha, Farhan, Meera, Karthik | Design, build, test and deliver increments; estimate work; self-organise on tasks                            |
| QA Engineers (2) | Divya Iyer, Sameer Khan                       | Test design, automation, regression and acceptance test support                                              |
| Delivery Manager | Arjun Mehta                                   | Escalation point for cross-team, budget and timeline issues                                                  |

# 4. Sprint Cadence

Sprint length is two weeks (10 working days). Sprints start on Wednesday and end on Tuesday of the following week. Starting mid-week avoids planning on Mondays, when production support load is highest.

Sprint 15 starts on 02-Dec-2026 and ends on 15-Dec-2026. Sprint numbering continues sequentially and is never reset at the start of a release.

# 5. Scrum Events

| **Event**            | **When**                   | **Timebox** | **Facilitator**       | **Mandatory Attendees**           |
|----------------------|----------------------------|-------------|-----------------------|-----------------------------------|
| Sprint Planning      | Day 1 (Wed), 10:00 IST     | 3 hours     | Scrum Master          | PO, SM, Developers, QA            |
| Daily Scrum          | Every day, 10:00–10:15 IST | 15 minutes  | Developers (rotating) | Developers, QA; SM optional       |
| Backlog Refinement   | Day 6 (Wed), 15:00 IST     | 90 minutes  | Product Owner         | PO, Tech Lead, Developers, QA     |
| Sprint Review        | Day 10 (Tue), 14:00 IST    | 1 hour      | Product Owner         | Scrum team + invited stakeholders |
| Sprint Retrospective | Day 10 (Tue), 16:00 IST    | 75 minutes  | Scrum Master          | Scrum team only                   |

## 5.1 Daily Scrum Format

- Each person answers: progress towards the Sprint Goal since yesterday, plan for today, and any impediments.

- Detailed technical discussions are moved to a 'parking lot' held immediately after the Daily Scrum.

- Blockers raised in the Daily Scrum are logged on the team board with the label BLOCKED within 30 minutes (see ORN-AGL-005).

- Cameras on is expected for the Daily Scrum; members joining late post their update in the \#orion-standup channel.

# 6. Team Working Agreement

The team agreed the following norms at the Sprint 14 retrospective (01-Dec-2026). They are reviewed every quarter or whenever a team member requests it.

## 6.1 Availability and Core Hours

- Core collaboration hours are 11:00–17:00 IST, Monday to Friday. All team members are reachable during these hours.

- Planned leave must be updated in the team calendar at least 5 working days before Sprint Planning so it is reflected in capacity.

- Unplanned absence is reported to the Scrum Master and on \#orion-team before 10:00 IST.

- Hybrid model: Tuesdays and Wednesdays are office days for the Bengaluru team (Sprint Review/Planning days).

## 6.2 Communication

- Slack is the default channel for quick questions; expected response time is within 2 hours during core hours.

- Decisions affecting scope or design are recorded in Confluence (Orion › Decisions Log), not only in chat.

- Email is used for external stakeholders and formal approvals.

- Do-not-disturb focus time: 14:00–16:00 IST on non-ceremony days; meetings should not be scheduled in this window.

## 6.3 Engineering Practices

- Every pull request needs at least one approving review; changes to payment or authentication modules need two, including the Technical Lead.

- Pull requests should be reviewed within 4 working hours of being raised.

- Work in progress limit: no developer has more than 2 stories in 'In Progress' at the same time.

- A broken main branch build is fixed or reverted within 1 hour; fixing the build takes priority over new work.

## 6.4 Behaviours

- We commit to the Sprint Goal as a team, not to individual tasks.

- We raise risks early; no one is blamed for raising bad news.

- We disagree openly in meetings and support the decision once made ('disagree and commit').

- We start and end meetings on time; the facilitator may start without late attendees.

# 7. Changes During a Sprint

Scope is not added to a sprint once Sprint Planning ends, except for Priority 1 production incidents. If the Product Owner needs urgent new work, an item of equal or greater size must be removed by agreement with the Developers.

If the Sprint Goal becomes obsolete, only the Product Owner may cancel the sprint, after consulting the Scrum Master and Delivery Manager.

# 8. Tools

| **Purpose**                 | **Tool**                                               |
|-----------------------------|--------------------------------------------------------|
| Backlog and sprint board    | Jira (project key ORN)                                 |
| Documentation and decisions | Confluence – Orion space                               |
| Chat                        | Slack (#orion-team, \#orion-standup, \#orion-blockers) |
| Source control and CI       | GitHub + GitHub Actions                                |
| Video meetings              | Microsoft Teams                                        |

# 9. Related Documents

- ORN-AGL-002 Sprint Planning & Estimation Guidelines

- ORN-AGL-003 Definition of Ready (DoR) & Definition of Done (DoD)

- ORN-AGL-004 Sprint Status, Velocity & Burndown Reports

- ORN-AGL-005 Blocker, Risk & Escalation Management Guidelines
