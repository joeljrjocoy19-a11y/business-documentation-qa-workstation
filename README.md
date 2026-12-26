# Business Documentation QA Workstation

An AI-assisted Revision, Quality Control (QC), and Quality Assurance (QA) system for business documentation projects. Designed to be used with **ChatGPT and Claude**.

## Purpose
Review a project through its complete production sequence:
1. Project Proposal
2. Table of Contents (TOC)
3. Manuscript
4. Page-by-Page Design Guide
5. Page Images and References
6. Final Cross-Stage QA

The system checks every new stage against the previously approved stages. It identifies defects and proposes corrections; it does **not** silently rewrite approved work.

## Quick start
1. Open `MASTER_QA_INSTRUCTIONS.md` and provide it to ChatGPT or Claude.
2. Start a separate conversation for each client/project.
3. Submit one stage at a time using `templates/STAGE_SUBMISSION_TEMPLATE.md`.
4. Ask the AI to review that stage using the matching checklist and prompt.
5. Resolve Critical and Major issues, then explicitly approve the stage.
6. Continue to the next stage. At the end, submit the final deliverable files for cross-stage QA.

## Review stages
| Stage | Primary comparison |
|---|---|
| Proposal | Client brief / intake information |
| TOC | Approved proposal |
| Manuscript | Approved proposal + TOC + source materials |
| Design guide | Approved manuscript + TOC |
| Page images | Manuscript + design guide + supplied references |
| Final QA | All approved stages + actual final files |

## Severity and verdict
- **Critical:** Materially incorrect, unsafe, misleading, unusable, or a core requirement is missing. Must fix.
- **Major:** Significant quality, scope, consistency, or presentation defect. Must fix before delivery.
- **Minor:** Small issue or polish opportunity.
- **PASS:** No unresolved Critical or Major issues within the inspected scope.
- **PASS WITH MINOR ISSUES:** No Critical or Major issues; minor issues are documented.
- **FAIL:** One or more unresolved Critical or Major issues, or required evidence is unavailable for a reliable decision.
- **NOT ASSESSED:** A stage or file was not supplied or could not be inspected.

A PASS is limited to the material actually supplied and inspected. Never claim to have opened, rendered, checked, or recalculated a file unless that operation was actually performed.

## Important operating rules
- Client-provided facts are the source of truth. Never invent names, dates, statistics, legal requirements, citations, or financial figures.
- Mark missing information as **NEEDS CLIENT CONFIRMATION**; mark assumptions explicitly.
- Preserve approved content and scope. Recommend changes first and wait for user approval before rewriting.
- Keep client projects, personal information, credentials, and confidential files out of this public repository.
- Store project files separately in access-controlled storage. This repository contains reusable methods and templates only.
- AI review supports human QA; it does not guarantee factual, legal, financial, regulatory, or professional compliance.

## Repository map
- `MASTER_QA_INSTRUCTIONS.md` — shared system prompt for ChatGPT and Claude.
- `WORKFLOW_GUIDE.md` — stage gates and operating procedure.
- `checklists/` — review criteria for each production stage.
- `prompts/` — copy-ready stage prompts.
- `templates/` — submission, issue log, and final report templates.
- `AI_INSTRUCTIONS/` — concise assistant-specific setup notes.

## Recommended project naming
Use a non-sensitive project code, e.g. `PRJ-2026-001`. Do not put client names or private contact details in public issue trackers or repository files.
