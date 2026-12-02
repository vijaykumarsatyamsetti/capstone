Northwind Digital Solutions Pvt. Ltd.

# Definition of Ready (DoR) & Definition of Done (DoD)

*Project Orion – Customer Self-Service Portal*

## Document Control

|                      |                                                            |
|----------------------|------------------------------------------------------------|
| **Document ID**      | ORN-AGL-003                                                |
| **Document Title**   | Definition of Ready (DoR) & Definition of Done (DoD)       |
| **Version**          | 1.4                                                        |
| **Document Owner**   | Product Owner (Kavya Nair) / Technical Lead (Rohit Sharma) |
| **Last Updated**     | 20-Nov-2026                                                |
| **Status**           | Approved                                                   |
| **Approver**         | Delivery Manager (Arjun Mehta)                             |
| **Next Review Date** | 20-Feb-2027                                                |
| **Classification**   | Internal                                                   |

## Revision History

| **Version** | **Date**    | **Author**                | **Change Summary**                                           |
|-------------|-------------|---------------------------|--------------------------------------------------------------|
| 1.0         | 10-Jun-2026 | Kavya Nair                | Initial DoR and DoD                                          |
| 1.3         | 14-Oct-2026 | Rohit Sharma              | Raised unit test coverage target to 80%; added security scan |
| 1.4         | 20-Nov-2026 | Kavya Nair / Rohit Sharma | Added accessibility criteria and release-level DoD; approved |

# 1. Purpose

The Definition of Ready (DoR) states when a backlog item is clear enough to be pulled into a sprint. The Definition of Done (DoD) states when an increment is complete and can be released. Together they ensure shared understanding between the Product Owner, Developers and QA.

# 2. Ownership

- The Product Owner owns the DoR and is accountable for stories meeting it before Sprint Planning.

- The Technical Lead owns the technical criteria of the DoD; the Product Owner owns the acceptance criteria.

- Changes to either definition are proposed in a retrospective and approved by both owners.

# 3. Definition of Ready (User Story)

A story is Ready only when every item below is true. The Scrum Master checks the DoR checklist in Jira during Backlog Refinement; stories that fail are not taken into Sprint Planning.

| **\#** | **Criterion**                                                              | **Checked by**   |
|--------|----------------------------------------------------------------------------|------------------|
| R1     | Written in the format: As a \<user\>, I want \<goal\>, so that \<benefit\> | Product Owner    |
| R2     | Has at least 3 testable acceptance criteria in Given/When/Then format      | PO + QA          |
| R3     | Estimated by the team; estimate is 8 story points or less                  | Developers       |
| R4     | UI designs / wireframes attached and approved (for UI stories)             | PO + UX Designer |
| R5     | Dependencies on other teams or vendors identified, with an agreed date     | Scrum Master     |
| R6     | API contracts available in Swagger (for integration stories)               | Technical Lead   |
| R7     | Test data needs identified                                                 | QA               |
| R8     | Business value and priority set by the PO                                  | Product Owner    |
| R9     | No open questions marked 'Needs clarification'                             | Product Owner    |

## 3.1 DoR for Defects

- Steps to reproduce, expected result and actual result are documented.

- Severity (S1–S4) and environment are recorded.

- Screenshots or logs are attached.

- S1 defects bypass the DoR and are worked on immediately (see ORN-AGL-005).

## 3.2 INVEST Check

During refinement the team also checks the story against INVEST: Independent, Negotiable, Valuable, Estimable, Small and Testable. A story that fails 'Small' or 'Estimable' must be split or preceded by a spike.

# 4. Definition of Done

The DoD applies at three levels. A story is not counted towards velocity, and is not demonstrated in the Sprint Review, until all story-level criteria are met.

## 4.1 Story-level DoD

| **\#** | **Criterion**                                                                                               |
|--------|-------------------------------------------------------------------------------------------------------------|
| D1     | Code complete and merged to the main branch via an approved pull request                                    |
| D2     | Code reviewed by at least one peer (two, including the Tech Lead, for payment/authentication code)          |
| D3     | Unit tests written and passing; line coverage of new code is at least 80%                                   |
| D4     | No new critical or high issues in SonarQube; no new critical/high vulnerabilities in the Snyk security scan |
| D5     | All acceptance criteria verified by QA in the QA environment                                                |
| D6     | Automated regression tests added or updated for the story's main flow                                       |
| D7     | No open S1 or S2 defects linked to the story                                                                |
| D8     | UI meets WCAG 2.1 AA checks (keyboard navigation, contrast, alt text)                                       |
| D9     | API documentation (Swagger) and Confluence pages updated                                                    |
| D10    | Product Owner has reviewed and accepted the story in Jira                                                   |

## 4.2 Sprint-level DoD

- All stories in the increment meet the story-level DoD.

- Full automated regression suite passes in the staging environment (pass rate 100% or failures triaged and accepted by the PO).

- Increment deployed to staging and demonstrated at the Sprint Review.

- Sprint report published (ORN-AGL-004).

## 4.3 Release-level DoD

- Performance test completed: 95th percentile page response under 2 seconds at 500 concurrent users.

- Penetration test findings of severity High or Critical are fixed.

- Release notes and rollback plan approved by the Release Manager.

- User Acceptance Testing sign-off received from the business owner.

- Production deployment approved by the Change Advisory Board (CAB).

# 5. Handling Items That Are Not Done

- A story that misses any DoD item at sprint end is 'Not Done' — it gets zero points for that sprint and returns to the backlog.

- Known technical debt accepted to meet a deadline must be logged as a separate backlog item with the label TECH-DEBT, and approved by the Technical Lead.

- The DoD may not be relaxed for an individual story without written approval from both the Product Owner and Technical Lead.

# 6. Related Documents

- ORN-AGL-001 Scrum Process & Team Working Agreement

- ORN-AGL-002 Sprint Planning & Estimation Guidelines

- ORN-QA-002 Test Strategy
