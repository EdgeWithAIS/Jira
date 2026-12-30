# One Jira Workflow for 25 Process Variations

**Replaces about 25 approved workflow variations with one maintained workflow, so shared changes are made once and projects keep their workflow when they move between departments.**

A single reporting workflow was meant to be the standard for all departments, but about 25 variations were approved in the requirements meeting. Departments shared a structure but differed in statuses and mandatory fields. Reorganizations also move projects between departments, and each project must follow its new department's process.

The case study compares three options: 25 workflows, 10 workflows, and one workflow. It chose one.

> This is a portfolio case study by Edge With AIS. Counts are estimates.

## What it does

| Need | What the solution does |
| --- | --- |
| **Support every variation** | Covers about 25 approved variations in one workflow. |
| **Make shared changes once** | A change is made once instead of once per workflow. |
| **Handle reorganizations** | Projects move between departments without changing workflow. |
| **Hand over to the team** | Training lets the internal team run it day to day. |

## Why it can be trusted

- **Options were compared.** The 25, 10 and one-workflow options were weighed by how many times each shared change would have to be made.
- **Needs were agreed first.** Each department's needs were agreed before the design was compared.
- **Built for support.** The design was handed over with training, so the team can maintain it without its designer.

## Engineering overview

The work spans process analysis, workflow design and Jira administration.

### Stack

The page names Jira, Jira Service Management, Confluence and Jira Align, along with workflows, permission schemes and integrations. It does not say which of these this project used. Treat them as the consultant's general skill set, not confirmed project tools.

### Engineering challenges solved

- **Shared structure, different details.** Departments differed in statuses and mandatory fields, so one workflow had to accommodate those differences.
- **Projects that move.** Reorganizations would normally force a workflow change, which the design avoids.
- **Maintainability.** A design only one person understands may not last, so the team was trained to support it.

## Results

Counts are estimates, as stated on the page.

- One workflow supports about 25 approved variations.
- It covers 550 to 600 projects.
- One workflow is maintained.
- Shared changes are made once instead of once per workflow.
- Projects move between departments without changing workflow.
- The internal team runs it day to day.

## Limitations

- The page covers the problem and the result, not the design, so implementation details are missing.
- The counts are estimates.
- No drawbacks of the single-workflow approach are discussed.

## Lessons

- Count how often future changes will repeat before choosing a structure.
- Plan for reorganizations.
- Train support staff, since a design only one person understands may not last.

---

The source code and client details are private. For a demo or a walkthrough, please get in touch.
