# OctoAcme Project Management Docs

This README centralizes the OctoAcme project management process documents. It provides a short summary of our processes and direct links to each document in the `docs/` folder so contributors and new teammates can quickly find guidance on initiation, planning, execution, release, risk management, retrospectives, and roles.

## Short Summary of OctoAcme Project Management Processes

- **Iterative delivery**: Break work into small, testable increments with clear acceptance criteria and definition of done.
- **Clear ownership**: Each project has a named Project Manager (PM) and Product Lead (PdM).
- **Regular cadence**: Daily standups, weekly delivery syncs, and sprint demos/reviews.
- **Backlog-driven planning**: Prioritized backlog, estimates, and release milestones.
- **Quality & testing**: Unit/integration tests, CI checks, automated and manual QA, security scans.
- **Risk management**: Maintain a risk register, escalate blockers (team → PM → Product Lead → Sponsor), and communicate updates to stakeholders.
- **Continuous improvement**: Retrospectives, tracked action items moved into the backlog.

## Documentation Index

All process documents are stored in the `docs/` folder:

| Document | Purpose |
|----------|----------|
| [Project Management Overview](octoacme-project-management-overview.md) | High-level introduction to OctoAcme's approach, roles, and key artifacts |
| [Project Initiation Guide](octoacme-project-initiation.md) | Steps to validate and authorize work, align stakeholders, and create a lightweight plan |
| [Project Planning](octoacme-project-planning.md) | Turn approved initiatives into actionable plans and prioritized backlogs |
| [Execution & Tracking](octoacme-execution-and-tracking.md) | Day-to-day execution guidance and progress tracking toward milestones |
| [Release & Deployment Guide](octoacme-release-and-deployment.md) | Standardized release procedures to reduce risk and improve observability |
| [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) | Capture learnings and convert them into actionable improvements |
| [Risk Management & Communication](octoacme-risks-and-communication.md) | Identify, manage, and communicate risks and dependencies |
| [Roles & Personas](octoacme-roles-and-personas.md) | Definitions of key roles, responsibilities, goals, and interaction patterns |

## Key Concepts

### Lifecycle Phases

1. **Initiation**: Problem statement, stakeholders, high-level timeline
2. **Planning**: Scope, resources, milestones, dependencies
3. **Execution**: Build, test, review, iterate
4. **Release**: Deploy, verify, announce
5. **Close & Retrospective**: Capture learnings and next steps

### Core Roles

OctoAcme projects involve cross-functional teams with clearly defined roles. See [Roles & Personas](octoacme-roles-and-personas.md) for complete definitions:

- **Project Manager (PM)**: Coordinates delivery, schedules, risk, communications
- **Product Manager (PdM)**: Defines outcomes, prioritizes backlog, measures success
- **Developers**: Implement features, collaborate on design and testability
- **QA/Testing Lead**: Defines quality standards, develops test strategies, validates acceptance
- **Technical Lead/Architect**: Provides technical guidance, conducts design reviews, identifies risks
- **Design/UX Lead**: Owns user experience, conducts research, ensures usability
- **Stakeholder/Sponsor**: Approves scope, priorities, ensures strategic alignment
- **Operations/DevOps Engineer**: Manages deployment infrastructure, supports production

### Key Artifacts

- Project Charter / One-pager
- Roadmap and Release Plan
- Sprint/Iteration Backlog
- Acceptance Criteria & Definition of Done
- Risk Register
- Retrospective notes and action items

## Communication Cadence

- **Daily**: Team standups (15 min)
- **Weekly**: PM + PdM sync, delivery team syncs, risk/dependency review
- **Monthly/Milestone**: Stakeholder updates
- **Ad-hoc**: Escalations as needed

## How to Use These Docs

### For Team Members

- Start with [Project Management Overview](octoacme-project-management-overview.md) to understand the overall approach
- Refer to [Roles & Personas](octoacme-roles-and-personas.md) to understand your responsibilities and how you interact with other roles
- Use phase-specific docs (Initiation, Planning, Execution, Release) during your project
- Consult [Risk Management & Communication](octoacme-risks-and-communication.md) when facing blockers or dependencies

### For Project Managers

- Keep the Project Charter updated in your project repo
- Reference [Project Planning](octoacme-project-planning.md) for backlog structure and estimation
- Use [Execution & Tracking](octoacme-execution-and-tracking.md) for day-to-day cadence
- Maintain [Risk Management & Communication](octoacme-risks-and-communication.md) templates for tracking and escalations
- Run [Retrospectives](octoacme-retrospective-and-continuous-improvement.md) at phase gates

### For Continuous Improvement

- Suggest updates via the "[Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml)" issue template
- Add process-specific docs to `.copilot/` if you want Copilot Spaces to use them as context
- Capture action items from retrospectives and convert them into backlog items

## Contributing to Process Docs

To propose updates or new content:

1. Open an issue using the "[Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml)" template
2. Describe the gap or improvement needed
3. Provide suggested content
4. Link related PRs or issues
5. Get stakeholder feedback if the change affects multiple teams

---

**Last updated**: August 2026  
**Maintained by**: Project Management Office (PMO)  
**Questions?** Open an issue or contact the PMO team
