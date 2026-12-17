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

## UX / Design Lead

### Role Summary
The UX / Design Lead represents customer needs in the design of useful, usable, and accessible experiences.

### Responsibilities
- Lead user research and translate findings into workflows and designs
- Maintain design standards and accessibility requirements
- Define usability acceptance criteria
- Validate designs with users and relevant stakeholders
- Coordinate design reviews and communicate trade-offs

### Goals
- Improve usability, accessibility, and customer satisfaction
- Resolve ambiguous experience requirements early
- Keep implementation consistent with approved designs

### Interactions with Existing Roles
- With Product Managers, clarifies customer problems, success outcomes, and scope trade-offs.
- With Developers, discusses feasibility, implementation details, and design changes.
- With Project Managers, identifies design dependencies and participates in planning and risk reviews.

### Typical Communication
- Design critiques and usability reviews
- Prototypes and acceptance criteria
- Research summaries and accessibility notes

---

## Quality Assurance / Test Lead

### Role Summary
The Quality Assurance / Test Lead owns test strategy and communicates confidence in the readiness of a release.

### Responsibilities
- Define test plans and quality gates
- Coordinate automated, exploratory, and regression testing
- Track defects and verify fixes
- Report quality risks and test coverage
- Contribute to acceptance criteria and release readiness decisions

### Goals
- Increase defect detection before release
- Make quality risks visible and actionable
- Provide consistent release-confidence signals

### Interactions with Existing Roles
- With Developers, coordinates testability, defect triage, and verification.
- With Product Managers, confirms acceptance criteria and clarifies risk-based trade-offs.
- With Project Managers, plans testing capacity, milestones, dependencies, and release readiness.

### Typical Communication
- Test plans and quality dashboards
- Defect triage and verification updates
- Release-readiness reports

---

## Release / Delivery Manager

### Role Summary
The Release / Delivery Manager coordinates releases and operational readiness across teams and environments.

### Responsibilities
- Plan releases and coordinate deployments
- Manage environment and cross-team release dependencies
- Define rollback and recovery expectations
- Facilitate go/no-go decisions
- Communicate release status and post-release outcomes

### Goals
- Deliver releases predictably and safely
- Reduce deployment delays and rollback risk
- Ensure operational teams are prepared for each change

### Interactions with Existing Roles
- With Developers and the QA / Test Lead, confirms implementation, test, and defect readiness.
- With Project Managers, tracks release milestones, dependencies, and schedule risks.
- With Product Managers, aligns release scope and stakeholder communication.
- With Support / Operations personas, prepares handoffs, known-issue guidance, and incident procedures.

### Typical Communication
- Release plans and go/no-go checklists
- Deployment schedules and dependency updates
- Operational readiness and incident communications

---

## Security Lead

### Role Summary
The Security Lead provides security requirements and risk guidance throughout planning and delivery.

### Responsibilities
- Facilitate threat modeling and security reviews
- Define applicable security and compliance requirements
- Prioritize vulnerabilities and coordinate remediation
- Validate security test coverage
- Escalate material risks and exceptions

### Goals
- Reduce exploitable risk and security debt
- Embed security decisions early in delivery
- Maintain evidence of required controls and remediation

### Interactions with Existing Roles
- With Developers, reviews designs and code, and supports secure implementation and remediation.
- With the QA / Test Lead, identifies appropriate security testing and evidence.
- With Product Managers, explains risk trade-offs and helps prioritize remediation.
- With Project Managers, records security dependencies, approvals, and escalation deadlines.

### Typical Communication
- Threat models and security review findings
- Risk and remediation reports
- Compliance and exception records

---

## Business / Stakeholder Representative

### Role Summary
The Business / Stakeholder Representative provides organizational context, validates outcomes, and confirms stakeholder alignment.

### Responsibilities
- Communicate business needs and constraints
- Identify affected stakeholders and decision makers
- Validate proposed outcomes against business goals
- Provide timely decisions and feedback
- Confirm acceptance from represented stakeholder groups

### Goals
- Keep solutions aligned with operational and business needs
- Reduce late requirement changes and unresolved stakeholder disagreements
- Establish clear acceptance and decision ownership

### Interactions with Existing Roles
- With Product Managers, provides domain context, validates priorities, and resolves requirement questions.
- With Project Managers, communicates decisions, dependencies, and stakeholder availability.
- With UX / Design and Delivery roles, validates workflows, constraints, and readiness expectations.

### Typical Communication
- Stakeholder reviews and decision records
- Business requirements and acceptance feedback
- Status briefings and escalation discussions

---

## Support / Customer Success Representative

### Role Summary
The Support / Customer Success Representative represents operational experience and customer feedback across the project lifecycle.

### Responsibilities
- Surface support trends and recurring customer issues
- Explain adoption barriers and customer impact
- Review customer-facing documentation and support readiness
- Help prioritize fixes and feedback for future work
- Support post-release monitoring and issue communication

### Goals
- Improve customer adoption and satisfaction
- Reduce avoidable support volume
- Shorten feedback loops from customers to the delivery team

### Interactions with Existing Roles
- With Product Managers, contributes customer evidence to priorititation and success measures.
- With Developers, shares reproducible issue patterns and validates fixes.
- With Project Managers, identifies operational risks and support dependencies.
- With Release / Delivery Managers, confirms support readiness, known-issue guidance, and incident communications.

### Typical Communication
- Customer feedback summaries and issue trends
- Support-readiness reviews
- Post-release updates and escalation notices

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
