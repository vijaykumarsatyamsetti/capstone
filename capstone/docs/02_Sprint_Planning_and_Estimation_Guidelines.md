Northwind Digital Solutions Pvt. Ltd.

# Sprint Planning & Estimation Guidelines

*Project Orion – Customer Self-Service Portal*

## Document Control

|                      |                                                             |
|----------------------|-------------------------------------------------------------|
| **Document ID**      | ORN-AGL-002                                                 |
| **Document Title**   | Sprint Planning & Estimation Guidelines                     |
| **Version**          | 1.3                                                         |
| **Document Owner**   | Project Manager (Nikhil Verma) / Scrum Master (Priya Raman) |
| **Last Updated**     | 25-Nov-2026                                                 |
| **Status**           | Approved                                                    |
| **Approver**         | Delivery Manager (Arjun Mehta)                              |
| **Next Review Date** | 25-Feb-2027                                                 |
| **Classification**   | Internal                                                    |

## Revision History

| **Version** | **Date**    | **Author**                 | **Change Summary**                                        |
|-------------|-------------|----------------------------|-----------------------------------------------------------|
| 1.0         | 12-Jun-2026 | Nikhil Verma               | Initial version                                           |
| 1.2         | 30-Sep-2026 | Priya Raman                | Introduced focus factor and capacity template             |
| 1.3         | 25-Nov-2026 | Nikhil Verma / Priya Raman | Updated story point cap to 8; added spike rules; approved |

# 1. Purpose

These guidelines define how the Orion team plans a sprint, calculates capacity and estimates work, so that sprint commitments are realistic and predictable.

# 2. Inputs to Sprint Planning

- A Product Backlog ordered by the Product Owner, with at least 1.5 sprints' worth of stories meeting the Definition of Ready (ORN-AGL-003).

- Team capacity for the sprint (leave, holidays, training, support rota).

- Average velocity of the last 3 completed sprints (published in ORN-AGL-004).

- Carry-over items from the previous sprint and open defects of severity S1/S2.

- Outcome and action items from the latest retrospective.

# 3. Sprint Planning Agenda (3 hours)

| **Part**      | **Duration** | **Description**                                                                          | **Output**                   |
|---------------|--------------|------------------------------------------------------------------------------------------|------------------------------|
| Part 1 – Why  | 20 min       | PO presents business context and proposed Sprint Goal                                    | Draft Sprint Goal            |
| Part 2 – What | 70 min       | Team selects stories from the top of the backlog until forecast capacity is reached      | Sprint Backlog (stories)     |
| Break         | 10 min       | –                                                                                        | –                            |
| Part 3 – How  | 70 min       | Developers break stories into tasks of no more than 1 day each and identify dependencies | Task breakdown, risks        |
| Commit        | 10 min       | Team confirms the Sprint Goal and forecast; SM records it in Jira                        | Final Sprint Goal & forecast |

# 4. Capacity Calculation

Capacity is calculated in ideal hours and then converted to a story point forecast. Use the capacity sheet in Confluence (Orion › Sprint Capacity) before every Sprint Planning.

Formula: Available Hours = (Working Days – Leave Days – Holidays) × 6 productive hours per day. The 6-hour figure already excludes meetings and email (it is 75% of an 8-hour day).

Focus Factor = Average velocity of last 3 sprints ÷ Average available hours of those sprints. Forecast (points) = Available Hours this sprint × Focus Factor.

## 4.1 Worked Example – Sprint 15

| **Item**                               | **Value**         |
|----------------------------------------|-------------------|
| Team members (Developers + QA)         | 8                 |
| Working days in sprint                 | 10                |
| Total leave days (Sneha 2, Farhan 1)   | 3                 |
| Public holidays                        | 0                 |
| Available hours = (8 × 10 – 3) × 6     | 462 hours         |
| Average velocity, Sprints 12–14        | 41 points         |
| Average available hours, Sprints 12–14 | 468 hours         |
| Focus factor = 41 ÷ 468                | 0.088 points/hour |
| Forecast = 462 × 0.088                 | ≈ 40 points       |

## 4.2 Capacity Rules

- The forecast must not exceed the 3-sprint average velocity by more than 10% without Scrum Master agreement.

- Reserve 10% of capacity for production support and unplanned S1/S2 defects.

- A team member on the support rota contributes 50% capacity for that sprint.

- New joiners contribute 25% capacity in their first sprint and 50% in their second.

# 5. Estimation Approach

User stories are estimated in story points using the modified Fibonacci scale: 1, 2, 3, 5, 8, 13. Story points measure relative effort, complexity and uncertainty, not hours.

Tasks created in Part 3 of Sprint Planning are estimated in hours for tracking only; hours are never converted back into points.

## 5.1 Reference Stories

| **Points** | **Meaning**                             | **Reference Story**                             |
|------------|-----------------------------------------|-------------------------------------------------|
| 1          | Trivial change, well understood         | ORN-212: Change label text on login page        |
| 2          | Small, low risk                         | ORN-245: Add 'Remember me' checkbox             |
| 3          | Moderate, one component                 | ORN-198: Show order history list (existing API) |
| 5          | Several components or new API           | ORN-301: Download invoice as PDF                |
| 8          | Complex, cross-team or some unknowns    | ORN-276: Integrate SMS OTP provider             |
| 13         | Too large – must be split before sprint | –                                               |

## 5.2 Planning Poker

- Estimation is done with Planning Poker during Backlog Refinement, not in Sprint Planning wherever possible.

- The Product Owner explains the story and answers questions but does not estimate.

- All estimators reveal at the same time. If the highest and lowest estimates differ by more than one step on the scale, the two people explain their reasoning and the team votes again.

- After three rounds without consensus, the team takes the higher estimate and records the reason in the story's comments.

- Any story estimated at 13 points is returned to the Product Owner to be split. Stories larger than 8 points are not accepted into a sprint.

# 6. Spikes

A spike is a timeboxed research task used when a story cannot be estimated because of technical unknowns. Spikes are timeboxed to a maximum of 2 days, are not given story points, and are deducted from capacity in hours. Each spike must end with a written finding and a recommendation in Confluence.

# 7. Sprint Goal

Every sprint has one Sprint Goal written as a business outcome, for example: 'Customers can download any invoice from the last 12 months as a PDF.' Stories that do not support the goal may be included only if capacity remains after goal-related stories are planned.

# 8. Carry-over Rules

- Incomplete stories are returned to the Product Backlog at the end of the sprint; no partial points are credited.

- The PO decides whether a carried-over story is re-planned in the next sprint; it is re-estimated only if the remaining scope changed significantly.

- If carry-over exceeds 15% of the committed points for two sprints in a row, the Scrum Master raises it as a risk (see ORN-AGL-005).

# 9. Related Documents

- ORN-AGL-001 Scrum Process & Team Working Agreement

- ORN-AGL-003 Definition of Ready & Definition of Done

- ORN-AGL-004 Sprint Status, Velocity & Burndown Reports
