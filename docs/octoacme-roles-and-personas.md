# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Change Manager

### Role Summary
Change Managers assess, communicate, and coordinate the people and process impact of project changes. This role is especially valuable for changes that affect workflows, customer operations, or adoption.

### Responsibilities
- Assess readiness and the impact of changes on teams and stakeholders
- Plan communications, training, and adoption activities
- Coordinate change activities with delivery milestones
- Track adoption issues and define mitigation actions

### Interactions with Existing Roles
- Works with the Project Manager to integrate change activities into plans, dependencies, risks, and schedules.
- Partners with Product Managers on stakeholder needs, customer impact, and prioritization.
- Coordinates with Developers and Delivery Leads on technical changes and rollout sequencing.
- Provides stakeholders with clear messaging and gathers feedback for the project team.

---

## UX/Design Lead

### Role Summary
UX/Design Leads translate customer and usability needs into experience requirements and validate the resulting designs.

### Responsibilities
- Research and document user needs and usability constraints
- Create and review flows, prototypes, and design specifications
- Define accessibility and interaction standards
- Validate designs and gather usability feedback

### Interactions with Existing Roles
- Partners with Product Managers on problem statements, priorities, and success criteria.
- Works with Developers and Delivery Leads to ensure designs are feasible and implemented accurately.
- Collaborates with QA/Test Leads on usability acceptance criteria and test scenarios.
- Uses Project Manager coordination to plan design reviews and resolve delivery dependencies.

---

## QA/Test Lead

### Role Summary
QA/Test Leads own test strategy and quality evidence across the delivery lifecycle. They help teams identify defects early and make release-readiness decisions visible.

### Responsibilities
- Define test strategy, coverage, quality gates, and acceptance evidence
- Coordinate test planning, defect triage, and regression activities
- Identify quality risks and escalate unresolved release blockers
- Promote testing practices that prevent recurring defects

### Interactions with Existing Roles
- Collaborates with Developers on testability, defect prevention, reproduction, and resolution.
- Works with Product Managers to clarify acceptance criteria and expected behavior.
- Gives Project Managers timely schedule and risk visibility for quality activities.
- Coordinates with Release Managers on release evidence and go/no-go readiness.

---

## Security Lead

### Role Summary
Security Leads define security requirements and ensure that delivery decisions account for threats, compliance obligations, and operational risk.

### Responsibilities
- Define security and compliance requirements
- Review architecture, implementation, and operational controls
- Assess threats and track security risks or exceptions
- Participate in release-readiness and escalation decisions

### Interactions with Existing Roles
- Advises Developers and Delivery Leads on secure design and remediation.
- Works with Project Managers to surface security risks, dependencies, and schedule impacts.
- Coordinates with QA/Test Leads on security testing and verification evidence.
- Escalates unresolved concerns to Product Managers and relevant stakeholders for a risk decision.

---

## Data/Analytics Lead

### Role Summary
Data/Analytics Leads define success metrics and instrumentation so teams can measure outcomes and make evidence-based decisions.

### Responsibilities
- Define measures, data definitions, and reporting requirements
- Review instrumentation and validate that reports represent intended outcomes
- Analyze delivery or adoption trends and communicate findings
- Identify data-quality and measurement risks

### Interactions with Existing Roles
- Partners with Product Managers on success metrics, experiments, and outcome interpretation.
- Works with Developers to add and validate telemetry and data pipelines.
- Coordinates with Project Managers on analytics dependencies and reporting milestones.
- Shares validated findings with stakeholders and delivery leads to support decisions.

---

## Operations/Support Lead

### Role Summary
Operations/Support Leads prepare teams for operational ownership after launch and connect live-service experience back into product and delivery work.

### Responsibilities
- Define support, monitoring, runbook, and incident-readiness requirements
- Plan operational handoff and on-call or escalation coverage
- Analyze recurring customer issues and operational trends
- Coordinate post-release feedback and follow-up improvements

### Interactions with Existing Roles
- Works with Release Managers on deployment readiness, rollback, and handoff.
- Provides Developers and Delivery Leads with operational evidence and incident feedback.
- Partners with Product Managers to prioritize recurring customer issues and improvements.
- Uses Project Manager coordination to plan readiness activities and track unresolved risks.

---

## Stakeholder Liaison / Customer Representative

### Role Summary
Stakeholder Liaisons represent a defined stakeholder or customer perspective, clarify needs, and communicate project decisions back to their community.

### Responsibilities
- Gather and communicate stakeholder priorities, constraints, and feedback
- Validate scenarios and proposed trade-offs
- Support change adoption and decision communication
- Surface stakeholder risks and unresolved expectations

### Interactions with Existing Roles
- Works with Product Managers to clarify needs and validate scope or prioritization.
- Works with Project Managers on stakeholder engagement, dependencies, and status communication.
- Provides UX/Design Leads with customer context and participates in review activities.
- Escalates agreed decisions and unresolved concerns through the project communication path.

---

## Responsibility mapping

For complex projects, use a simple responsibility mapping for activities that span multiple personas:

| Activity | Accountable lead | Supporting roles |
|---|---|---|
| Delivery plan and schedule | Project Manager | Delivery Lead, Product Manager, QA/Test Lead |
| Product scope and outcomes | Product Manager | UX/Design Lead, Stakeholder Liaison, Data/Analytics Lead |
| Implementation and technical quality | Delivery Lead / Developers | UX/Design Lead, QA/Test Lead, Security Lead |
| Quality gates and release evidence | QA/Test Lead | Developers, Security Lead, Release Manager |
| Security risk and remediation | Security Lead | Developers, Project Manager, Product Manager |
| Adoption and operational readiness | Change Manager / Operations & Support Lead | Project Manager, Release Manager, Stakeholder Liaison |
| Outcome measurement | Data/Analytics Lead | Product Manager, Developers |

Accountability can be assigned to only one role for each activity, while supporting roles may be responsible for specific tasks. Teams should document decision rights and escalation paths in the project plan rather than relying on this mapping alone.

## Scaling for smaller teams

Roles may be assigned to one person, shared across team members, or combined with a role already defined in this document. A single person must not own contradictory decisions, such as defining and independently approving the same control. Where a role is combined or shared, name the responsible person and time allocation explicitly in project documentation.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

