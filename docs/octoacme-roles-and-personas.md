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

### Interactions with other roles
- Work with UX/Design on customer needs and usability trade-offs.
- Partner with Data/Analytics on success measures and outcome evidence.
- Coordinate with QA on acceptance criteria and defects.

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

### Interactions with other roles
- Align Release Managers and Operations/SRE Leads on milestones and operational readiness.
- Track Quality, Security, Support, and Analytics risks and escalations.
- Keep stakeholders informed of decisions and cross-team dependencies.

---

## Release Manager / Release Coordinator

### Role Summary
The Release Manager / Release Coordinator owns release readiness across the team and coordinates a controlled deployment and communication process.

### Responsibilities
- Coordinate release readiness, deployment windows, and environment dependencies
- Prepare rollback and mitigation plans
- Organize release communications and stakeholder announcements
- Coordinate post-release verification and follow-up actions

### Goals
- Complete predictable, low-risk releases
- Ensure rollback and incident readiness is confirmed before deployment
- Provide clear, timely release information

### Typical Communication
- Release readiness reviews and go/no-go checkpoints
- Deployment plans, release notes, and rollback procedures
- Post-release verification reports

### Interactions with existing roles
- Work with the Project Manager on milestones and stakeholder updates.
- Coordinate Developers on deployment readiness and rollback steps.
- Gather test evidence from QA and operational readiness from Operations/SRE.
- Partner with Support to prepare launch communications and known-issue guidance.

---

## Quality Assurance Lead

### Role Summary
The Quality Assurance (QA) Lead defines and coordinates the test approach so that product behavior is validated consistently against agreed requirements.

### Responsibilities
- Define test strategy, planning, and execution priorities
- Coordinate functional, integration, and end-to-end test evidence
- Validate acceptance criteria and identify quality risks
- Coordinate defect triage and confirm fixes
- Provide clear release-quality evidence and sign-off recommendations

### Goals
- Prevent defects from reaching production
- Make quality risk and evidence visible
- Ensure acceptance criteria are testable and validated

### Typical Communication
- Test plans and quality-risk summaries
- Defect reports and triage sessions
- Release readiness and acceptance updates

### Interactions with existing roles
- Partner with Developers on testability and defect resolution.
- Confirm acceptance criteria and priority with the Product Manager.
- Coordinate quality milestones and blockers with the Project Manager.
- Work with UX/Design on usability validation, Security on security test coverage, Operations/SRE on smoke testing, and Data/Analytics on data validation.

---

## UX/Design Lead

### Role Summary
The UX/Design Lead represents customer needs in interaction and visual design, ensuring solutions are usable, coherent, and implementable.

### Responsibilities
- Lead discovery research, interaction design, and visual design
- Define usability requirements and design consistency standards
- Validate prototypes and user flows
- Review implementation for design fidelity and accessibility

### Goals
- Improve usability and customer value
- Reduce rework caused by unclear or inconsistent designs
- Align teams around evidence-based design decisions

### Typical Communication
- Design critiques and research readouts
- Wireframes, prototypes, and design specifications
- Usability findings and approved design changes

### Interactions with existing roles
- Work with the Product Manager to clarify customer needs and prioritize design work.
- Partner with Developers to ensure designs are implementable and technically feasible.
- Collaborate with QA to validate usability and acceptance criteria.
- Communicate design decisions and trade-offs to stakeholders.

---

## Security Lead

### Role Summary
The Security Lead identifies security requirements and risks, advises delivery teams, and coordinates controls and reviews throughout the project lifecycle.

### Responsibilities
- Identify security requirements, threats, and mitigations
- Advise on secure implementation and architectural controls
- Coordinate security scans, reviews, and remediation
- Participate in incident and release readiness decisions
- Track security findings through closure

### Goals
- Reduce security risk and exposure
- Make security gates and findings transparent
- Enable secure, resilient delivery

### Typical Communication
- Threat and risk assessments
- Security review findings and remediation plans
- Release and incident escalation updates

### Interactions with existing roles
- Advise Developers on secure implementation and review technical decisions.
- Work with QA to define security test coverage and validate findings.
- Inform the Project Manager of security risks, dependencies, and gates.
- Coordinate escalation with Operations/SRE or incident responders when required.

---

## Operations / SRE Lead

### Role Summary
The Operations / Site Reliability Engineering (SRE) Lead ensures the project is operationally ready and can be deployed, monitored, supported, and recovered safely.

### Responsibilities
- Define availability, capacity, observability, and reliability requirements
- Prepare runbooks, dashboards, alerts, and operational procedures
- Support deployment, monitoring, incident response, and recovery
- Define operational readiness and post-release verification

### Goals
- Improve availability and observability
- Reduce operational risk and recovery time
- Keep deployments and on-call handoffs predictable

### Typical Communication
- Operational readiness reviews
- Runbooks, dashboards, alerts, and capacity plans
- Incident updates and recovery summaries

### Interactions with existing roles
- Coordinate deployability and rollback plans with Developers and the Release Manager.
- Partner with QA on end-to-end smoke testing and critical failure scenarios.
- Work with the Project Manager on operational milestones and risks.
- Coordinate incident handoffs with Security, Support, and the Release Manager.

---

## Support Lead

### Role Summary
The Support Lead represents customer-support needs and ensures teams are prepared to answer customer questions and respond to launch issues.

### Responsibilities
- Prepare support documentation and training for launches
- Maintain known-issue and escalation information
- Gather customer feedback and recurring incident patterns
- Coordinate support communication and feedback with delivery teams

### Goals
- Improve customer readiness and issue resolution
- Reduce avoidable support escalations
- Surface customer and usability patterns for prioritization

### Typical Communication
- Launch readiness briefings and support content
- Known-issue updates and customer-impact summaries
- Recurring defect and feedback reports

### Interactions with existing roles
- Coordinate customer impact and prioritization with the Product Manager.
- Share defects and known issues with Developers and QA.
- Partner with the Release Manager and Operations/SRE on launch readiness and incident communications.
- Escalate recurring usability or reliability concerns to UX/Design and Operations/SRE.

---

## Data / Analytics Lead

### Role Summary
The Data / Analytics Lead defines how outcomes will be measured and ensures project decisions are supported by trustworthy data.

### Responsibilities
- Define success measures and instrumentation requirements
- Validate data quality, definitions, and reporting readiness
- Analyze adoption, impact, and delivery outcomes
- Communicate evidence and recommendations to delivery teams and stakeholders

### Goals
- Make outcomes measurable and data-informed
- Ensure instrumentation supports reliable reporting
- Improve prioritization and retrospective evidence

### Typical Communication
- Metrics plans and reporting dashboards
- Data-quality findings and validation results
- Outcome reviews and experimentation summaries

### Interactions with existing roles
- Partner with the Product Manager on success metrics and reporting questions.
- Coordinate telemetry requirements with Developers.
- Work with QA to validate events and data accuracy.
- Provide outcome evidence to the Project Manager and stakeholders.

---

## Role assignment and responsibility summary

Roles may be filled by a dedicated person or combined across team members when appropriate. Core delivery roles—Product Manager, Project Manager, Developers, and QA/Testing—remain accountable across most projects. Specialist roles should be assigned explicitly for work involving release coordination, regulated or sensitive systems, significant design work, operational scale, customer support transitions, or outcome measurement. Team size and risk determine whether an individual or a team is responsible, but ownership must not remain implicit.

| Activity | Accountable owner | Supporting roles |
|---|---|---|
| Release readiness and go/no-go | Release Manager / Release Coordinator | PM, Developers, QA, Operations/SRE, Support, Security |
| Acceptance and quality evidence | Quality Assurance Lead | Product Manager, Developers, UX/Design, Data/Analytics |
| Security requirements and review | Security Lead | Developers, QA, PM, Operations/SRE |
| Operational readiness and recovery | Operations / SRE Lead | Developers, Release Manager, QA, Support |
| Customer launch readiness | Support Lead | Product Manager, Release Manager, Operations/SRE, Developers, QA |
| Success measures and outcome reporting | Data / Analytics Lead | Product Manager, Developers, QA, stakeholders |
| Project plan, risks, and communication | Project Manager | Product Manager, all delivery roles, stakeholders |
| Usability and design consistency | UX/Design Lead | Product Manager, Developers, QA, stakeholders |

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Apply roles proportionately to project size and risk, while preserving clear handoffs and escalation paths.
