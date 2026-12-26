# Workflow Guide — Stage Gates

## Before starting
Create one private project workspace per client. Assign a non-sensitive project ID and maintain versioned copies. Keep the source intake, approved proposal, approved TOC, manuscript, design guide, page images, and final exports identifiable.

## Stage 0 — Intake baseline
Collect the client's approved brief, source files, target audience, purpose, required outputs, style preferences, deadline, and scope. List gaps and contradictions. Do not begin detailed QA against facts that have not been supplied.

## Stage 1 — Proposal review
Compare the proposal with the intake. Check objective, primary service, deliverables, exclusions, assumptions, timeline, revision terms, and acceptance criteria. Flag work that belongs to another service or was not approved.

**Gate:** user approves proposal before TOC review.

## Stage 2 — TOC review
Compare every section with the approved proposal. Check logical flow, completeness, duplication, section depth, and whether each promised deliverable is represented.

**Gate:** user approves TOC before manuscript review.

## Stage 3 — Manuscript review
Compare content with approved proposal, TOC, intake, and source materials. Check factual support, completeness, logic, grammar, terminology, figures, calculations, citations, and internal consistency. Flag unsupported claims and invented placeholders.

**Gate:** user approves manuscript before design-guide review.

## Stage 4 — Page-by-page design guide
Map each manuscript section to a page. Check page sequence, content assignment, headings, tables/charts, image requirements, hierarchy, readability, and consistency with the agreed style. Identify overcrowded or underfilled pages and text that cannot fit legibly.

**Gate:** user approves guide before image generation.

## Stage 5 — Page images and references
Inspect every supplied page image when possible. Compare exact wording, numbers, headings, labels, page numbers, tables, charts, and visual hierarchy against the approved manuscript and guide. Check clipping, overlap, illegibility, distortion, inconsistent margins, mismatched colors, missing pages, and accidental changes. A reference image is not proof that the final page is correct.

**Gate:** user approves corrected page images before assembly/export.

## Stage 6 — Final file QA
Inspect actual DOCX, PPTX, XLSX, PDF, and ZIP files that are part of the agreed scope. Check page/slide/sheet count, missing assets, formatting, overflow, blank pages, broken links, formulas, chart labels, file naming, and archive contents. Cross-check all formats against the approved manuscript and page images.

## Revision cycle
1. Record each issue with an ID, location, severity, evidence, and proposed fix.
2. User decides: accept correction, reject correction, or request clarification.
3. Revise only authorized items.
4. Recheck affected areas and related downstream stages.
5. Mark issue status OPEN, APPROVED TO FIX, FIXED—RECHECKED, or ACCEPTED BY USER.
6. Keep earlier approved versions for traceability.

## Change impact rule
A change to the proposal may affect every later stage. A change to the TOC may affect manuscript, guide, images, and final files. A manuscript change may affect guide, images, and final exports. A design-only change may affect images and exports. Identify downstream stages requiring re-review.

## Completion
Final QA can be PASS only when all required deliverables have been inspected and no Critical or Major issue remains. Record any accepted exceptions and limitations clearly.
