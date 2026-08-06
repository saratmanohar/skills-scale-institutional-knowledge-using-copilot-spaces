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

## QA/Testing Lead

### Role Summary
QA/Testing Leads define quality standards, develop test strategies, and validate that solutions meet acceptance criteria and quality requirements before release.

### Responsibilities
- Define and maintain quality standards and acceptance criteria
- Develop comprehensive test plans aligned to feature scope
- Lead manual and automated testing efforts
- Collaborate with developers on testability and CI/CD pipelines
- Triage and track defects; prioritize rework and retesting
- Conduct smoke tests and regression testing before releases
- Provide quality metrics and risk assessment to PM

### Goals
- Ensure features meet acceptance criteria and user expectations
- Prevent defects from reaching production
- Reduce rework cycles through early quality feedback

### Typical Communication
- Acceptance criteria review in sprint planning
- QA status in daily standups and weekly delivery syncs
- Defect escalation and risk flags to PM and tech lead
- Test report and sign-off before release

### Interaction with Other Roles
- **Developers**: Collaborate on test coverage, API contracts, and testability requirements
- **Product Manager**: Align on acceptance criteria and scope changes
- **Project Manager**: Escalate quality risks and timeline impacts
- **Technical Lead**: Discuss technical approach to automation and infrastructure

---

## Technical Lead/Architect

### Role Summary
Technical Leads provide architectural guidance, conduct design reviews, and help teams anticipate technical risks and dependencies.

### Responsibilities
- Review technical designs and architecture decisions
- Identify technical risks, dependencies, and scalability concerns
- Guide technology selection and integration strategies
- Mentor developers on best practices and coding standards
- Coordinate technical work across team boundaries
- Contribute to Definition of Done and code quality standards

### Goals
- Ensure solutions are maintainable, scalable, and aligned with standards
- Reduce rework by catching technical issues early
- Share knowledge and raise team capability

### Typical Communication
- Design review sessions during planning phase
- Technical risk identification in risk registers
- Code review guidance and mentoring
- Architectural decision documentation

### Interaction with Other Roles
- **Developers**: Collaborate on design and code reviews; provide technical mentoring
- **QA Lead**: Discuss testability and integration test approach
- **Project Manager**: Flag technical risks and timeline impacts
- **Product Manager**: Help balance scope with technical feasibility

---

## Design/UX Lead

### Role Summary
Design/UX Leads own the user experience, conduct research, and ensure solutions meet usability and accessibility standards.

### Responsibilities
- Conduct user research and validate feature concepts
- Create wireframes, prototypes, and design specifications
- Define accessibility and usability standards
- Review implementations for design fidelity and UX quality
- Iterate on design based on user feedback and metrics
- Document design decisions and patterns

### Goals
- Deliver intuitive, accessible, and engaging user experiences
- Validate that features solve user problems effectively
- Maintain design consistency across the product

### Typical Communication
- Design kickoffs and user research findings
- Design reviews with development team
- Acceptance criteria refinement for UX elements
- Usability testing and iteration feedback

### Interaction with Other Roles
- **Product Manager**: Align on user needs and feature priorities
- **Developers**: Collaborate on implementation and feasibility
- **QA Lead**: Define UX acceptance criteria and test scenarios
- **Project Manager**: Manage design iterations and timeline impact

---

## Stakeholder/Sponsor

### Role Summary
Stakeholders and Sponsors represent business interests, approve scope and priorities, and ensure projects align with organizational strategy.

### Responsibilities
- Approve project charter, scope, and resource allocation
- Set priorities among competing initiatives
- Provide business context and strategic alignment
- Review progress and key milestones
- Escalate risks and resolve blockers that require business decisions
- Communicate project impact to executives and customers

### Goals
- Ensure project delivers business value and ROI
- Maintain alignment between delivery and organizational priorities
- Support the team with resources and decisions

### Typical Communication
- Project approval and kickoff
- Monthly or milestone-based status updates
- Ad-hoc escalations for decisions or blockers
- Release announcements and stakeholder briefings

### Interaction with Other Roles
- **Project Manager**: Primary interface for status, risks, and decisions
- **Product Manager**: Align on vision, prioritization, and success metrics
- **Development Team**: Occasional updates and demos

---

## Operations/DevOps Engineer

### Role Summary
Operations and DevOps Engineers manage deployment infrastructure, configure CI/CD pipelines, and support production systems.

### Responsibilities
- Design and maintain deployment pipelines and infrastructure
- Configure monitoring, logging, and alerting
- Perform deployments and handle rollbacks
- Support incident response and post-incident reviews
- Document runbooks and operational procedures
- Ensure security and compliance in infrastructure

### Goals
- Enable reliable, repeatable deployments
- Minimize downtime and incident impact
- Provide visibility into system health and performance

### Typical Communication
- Pre-release readiness reviews
- Deployment coordination and schedules
- Incident notifications and escalations
- Post-deployment verification and sign-off

### Interaction with Other Roles
- **Project Manager**: Coordinate deployment timing and windows
- **Developers**: Discuss infrastructure needs and CI/CD requirements
- **QA Lead**: Support test environment setup and smoke testing
- **Stakeholders**: Brief on deployment status and any service impacts

---

## Role Interaction Matrix

This matrix shows how each role collaborates with others across the project lifecycle:

| Role A | Role B | Interaction Type | Frequency | Key Touchpoints |
|--------|--------|------------------|-----------|------------------|
| Developers | QA Lead | Bidirectional | Daily | Acceptance criteria, test coverage, defect triage |
| Technical Lead | Developers | Mentorship | Daily/Weekly | Code reviews, design guidance, technical decisions |
| Product Manager | Stakeholder/Sponsor | Alignment | Weekly/Monthly | Prioritization, scope changes, success metrics |
| Project Manager | All Roles | Coordination | Daily | Standups, blockers, escalations, status tracking |
| Design/UX Lead | Developers | Collaboration | Sprint-based | Implementation fidelity, design handoff |
| Operations/DevOps | Project Manager | Coordination | Pre-release | Deployment scheduling, risk mitigation |
| QA Lead | Product Manager | Validation | Continuous | Feature acceptance, quality metrics, release readiness |
| Technical Lead | Product Manager | Technical Trade-offs | Weekly | Feasibility analysis, tech debt, scope impacts |
| Design/UX Lead | Product Manager | Discovery | Sprint-based | User research, feature validation, usability |
| Project Manager | Stakeholder/Sponsor | Escalation | Ad-hoc | Decisions, resource allocation, risk resolution |

---

## How These Personas Are Used

### In Project Execution

- Use these persona definitions to clarify roles in your specific project
- Create a RACI matrix (Responsible, Accountable, Consulted, Informed) mapping personas to key decisions
- Reference the Role Interaction Matrix when planning cross-functional dependencies
- Adapt roles to your team structure (some teams may combine roles or add specialized roles)

### In Documentation

- Reference persona names when describing responsibilities in checklists or workflows
- Use interaction patterns to explain handoffs and collaboration points
- Call out role-specific communication patterns in meeting agendas

### In Exercises and Training

- Use these persona definitions to frame scenarios and sample interactions in skills exercises
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance
- Create role-playing scenarios to practice cross-functional collaboration

### In Onboarding

- Share this document with new team members to help them understand the organizational structure
- Use it to clarify who to contact for different types of decisions
- Reference personas when assigning initial project responsibilities

---

**Last updated**: August 2026  
**Maintained by**: Project Management Office (PMO)  
**How to contribute**: Use the "[Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml)" issue template
