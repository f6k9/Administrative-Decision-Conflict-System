# ITISAQ — Project Status

Last updated: 2026-12-09

## Completed

- Approved D.1.6 in the final report and standalone file with OR01 (Regulatory) and OR02 (Legal).

- Approved and synchronized the six simplified D.1.5 security requirements in the final report and standalone security requirements file.

- Approved and synchronized the simplified D.1.4 hardware and software requirements in the final report and standalone file. Hardware estimates are pending testing, and the OCR tool remains to be selected.

- Simplified D.1.3 in the final report and standalone data requirements, covering inputs, outputs, local storage, estimated data volume, and supported formats.

- Approved eight non-functional requirements in D.1.2 and numbered them NFR01 through NFR08 in the final report and standalone requirements file. SR03 covers encryption and SR04 covers backup and recovery. Removed the cross-organization isolation clause from the role-based access and privacy requirements.

- Approved the simplified D.1.1 list of 32 functional requirements in the final report and standalone requirements file. Removed FR02, FR32, and FR33 and aligned SR01 with the revised authentication scope.

- Completed final report Section D.1–D.2.6: added the approved requirements tables and the redrawn D.2 diagrams (use case, class, two sequence diagrams, ER, DFD Level 0 and Level 1, two flowcharts) with one explanation paragraph each to `reports/final-report.md`. Figures and editable draw.io sources are in `reports/figures/final-d2-*`. Updated FR04, FR07, FR14, and FR15 to match the confirmed design decisions.

- Corrected Final Report C.4.2 in Word and Markdown and aligned FR-09 with the approved direct model analysis workflow.

- Established the final report through Section C as the current project baseline. Combined the team Word draft (A–B) with the team Markdown draft (C) and aligned the requirements and agent instructions. Section D and later sections are pending.

- Prepared the simplified Level 1 DFD with manual configuration edits, shorter flow labels, and the draft comparison label removed. Verified the three external entities, six processes, five stores, and twenty-two flows.

- Updated and checked the draft review sequence for direct model analysis after authorization and retrieval. The earlier activity diagram still shows the separate evidence sufficiency check.

- Prepared and checked simplified sequence diagrams for draft review (three participants) and reviewer assessment (two participants).

- Prepared two sequence diagrams for the final report: Submit Draft for Review and View Review and Record Assessment. Matched review outcomes to the activity diagram.

- Updated the Draft Decision Review activity diagram with shorter labels and a shared Review Inconclusive outcome. Checked the editable diagram and PNG.

- Confirmed the four Decision Author use cases. Updated the editable final-report diagram draft and FR-26 to keep access to previous revisions and their review results. The Administrative Reviewer and Configuration Administrator use cases were also reviewed. Retained reviewer assessments and clarified manual configuration editing as a separate use case.

- Documented the team-approved open-text draft-submission form in `03-requirements.md` and recorded the decision in `08-decisions.md`: essential review information, timing handling, and conditional supporting documents. Removed the separate intended-action field after the team clarified that the draft text supplies the action. This is documentation completion only.

- Updated AGENTS.md to restrict work to explicit team requests, prevent unsolicited additions and scope expansion, and distinguish discussion from implementation authorization. Recorded the confirmed rule in 08-decisions.md.

- Updated the agent instructions to ask the team for missing information and wait for answers before generating dependent work. Recorded the confirmed workflow rule in `08-decisions.md`.

- Completed the Report II Markdown draft through Question 6 using the formatted report. Added the remaining Question 5 diagrams and explanations, local deployment and modeling tools, and the near-term work plan. Verified seven figure links and the FR-01 through FR-26 numbering and supported formats.

- Pulled GitHub main through commit `7a4fddd` and synchronized the desktop Report II Markdown draft and diagram assets. Combined the new design decisions with local tracking history, including the later Level 1 Data Flow Diagram decision.

- Added the Entity Relationship Diagram and Class Diagram, with their explanations, to Report II Question 5 in `reports/report-2.md`. Stored the diagram images and editable Mermaid sources in `reports/figures/`. Recorded the related design decisions in `08-decisions.md`. This is documentation completion only.

- Updated the Question 3 skills table in a separate Word copy of Report II. The table now lists 13 technical and soft skills with reasons tailored to ITISAQ. Checked the layout in Word and verified that the extra page changes only the page numbers after Question 3.

- Formatted the supplied Report II Questions 1–4 as a standalone LaTeX document and compiled a 10-page PDF in the project workspace at `output/report-ii-latex/`. Verified Questions 1–2 body text and table cells against the supplied PDF, preserved Questions 3–4 source lines and order, checked all rendered text fragments, and visually reviewed the page layouts. Academic Markdown report files were not edited; this is formatting work only.

- Pulled remote `main` through commit `7e9dee0` ("Add Report II Questions 1 and 2 and update project docs") into the publishing checkout and synchronized the desktop Markdown folder. Preserved local Mermaid decisions and progress notes; no local commit or push was made.

- Published the reviewed Report II Questions 3 and 4, maintained requirements, and associated decision/status updates to `f6k9/Administrative-Decision-Conflict-System`, branch `main`. Verified GitHub remote commit `b5895812deabf1032508dc7b333ae017a8eecfea` with message `Update Report II skills and detailed requirements`. This publication receipt was recorded afterward in the desktop status file only and is not included in that commit.

- Added the approved Report II Questions 1 and 2 to `reports/report-2.md`, recorded the related decisions in `08-decisions.md`, and updated the access-model wording in `01-project-overview.md` and `02-problem-and-scope.md`. This is documentation completion only.

- Saved the reviewed Report II Questions 3 and 4 in `reports/report-2.md` and synchronized `03-requirements.md` with the confirmed roles/accounts, uploads, reviewer assessments, saved revisions/history, data/security requirements, software/hardware baseline, and provisional model/fine-tuning plan. Preserved existing IDs, Report I source references, business rules, constraints, and evaluation obligations. Verified complete/unique requirement IDs, report wording against the reviewed source, Markdown structure, and relative links. This is documentation completion only.

- Updated the local `AGENTS.md` commit-message rule to use concise change descriptions rather than date/time and filename lists. Recorded the superseding decision in `08-decisions.md`.

- Updated `AGENTS.md` for the approved direct-to-main Pull/Push workflow, preserving local and teammate changes, reviewing conflicts, and asking for commit messages when unspecified. Recorded the decision in `08-decisions.md` and verified the documentation diff. Published to `main` and verified remote commit `bcc4a4aa892ca0df0458ce6970677d686c89f88d`. The earlier guidance-branch changes are now included in `main` as well.

- Published the latest GitHub guidance and tracking updates to `f6k9/Administrative-Decision-Conflict-System`, branch `docs/sync-project-guidance-20261104`. Verified remote commit `4f2abb54c9f1e3ec72f0c573b37680e2878dea99`. The shared `main` branch was not modified.

- Verified repository read access and prepared a task branch based on the existing `main` history, preserving the existing repository layout and other project files.

- Added the designated GitHub repository and explicit-request publishing workflow to `AGENTS.md`, and recorded the repository decision in `08-decisions.md`. No files were pushed.

- Populated `02-problem-and-scope.md` from Report I, covering the problem, target users, included work, boundaries, dependencies, and unresolved scope details. Checked consistency with the requirements and verified documentation links; no new project scope or implementation progress was asserted.

- Applied the approved startup order in `AGENTS.md`: read available core documents once per chat, including requirements, then read only task-relevant additional material. Recorded the superseding startup decision in `08-decisions.md`.

- Updated `AGENTS.md` to discover current documentation, handle missing/empty files, avoid repeated full-folder reading, and preserve approval for new topic files.
- Recorded the document-discovery policy in `08-decisions.md`.
- Created `03-requirements.md` from Project Report I: 22 functional requirements, 6 non-functional requirements/quality goals, 5 business rules, 3 constraints, and 7 evaluation/delivery requirements, each with report section references.
- Marked the extraction as an initial specification for review and separated unresolved details from report-stated requirements. Verified unique IDs, documentation links, and saved contents; this does not verify software implementation.

- Added the approved documentation organization rule to `AGENTS.md`: check existing documents first, propose a dedicated file inside `docs/` when justified, and obtain user approval before creating or splitting it.
- Recorded this documentation decision in `08-decisions.md`.

## Current work and next steps

- Align the affected D.2 diagrams and descriptions with the revised functional requirements scope.

- Write D.2.7 Network/Hardware Design, D.3 Design Justification, the Abstract, and Sections E–G of the final report.
- Confirm with the team which DFD and ER diagram versions are final; the Word report uses the teammate's DFD figures.

- Drafted the ITISAQ Use Case Diagram and confirmed it opens in draw.io from the user's screenshot. Revised the shared viewing use case to explicitly cover review history, results, and evidence. Inspected the revised preview and verified the editable file retains three UML actors, ten use cases, and thirteen associations.

- Prepared a revised Use Case Diagram with “Submit Draft for Review” and “Record Review Assessment.” Inspected the PNG preview and verified the editable diagram retains three actors, ten use cases, and thirteen associations.

- Updated the Section 5.1 description in a separate Word copy of the latest Report II to match the revised use case labels. Checked page 14 in Word and verified that all other pages render identically.

- Corrected Report II C06 on pages 3, 8, and 9. Added references to the Report I literature review and preliminary model comparison, aligned functional requirement IDs with the maintained requirements, and corrected reference-decision input formats. Verified that only those three PDF pages changed visually.

- Prepared a separate Report II C06 copy with edits restricted to page 9. Corrected the existing-decision input formats and matched the requirement IDs on that page to the maintained requirements. The page 8 numbering was retained, leaving a gap at FR-19. Verified that the other 22 pages render identically to the supplied PDF.

- Added a clickable Table of Contents after the cover of the page 9-only Report II C06 copy. Verified 26 links, sequential page numbers, and that the existing page bodies render identically.

- Revised the editable ITISAQ activity diagrams. Draft Decision Review distinguishes insufficient evidence before analysis from an inconclusive result after analysis. Organizational Configuration Update shows local extraction, validation, and authorized confirmation before activation. Inspected both previews and verified the two pages and their branches in the file.

- Drafted the editable ITISAQ Sequence Diagram for draft review and reviewer assessment. Inspected the preview and verified ten lifelines, twenty-eight messages, and the agreed message names in the file. The diagram is ready for review alongside the Activity and Class diagrams.

- Converted the supplied Report II Questions 1–4 PDF to editable Word and formatted Question 5 in a separate copy of the team’s report. Verified all six numbered figure headings, captions, and descriptions, plus the hardware and modeling tools sections. Confirmed the eleven pages covering Questions 1–4 are visually unchanged. The ERD and Class Diagram still use the team’s original images.

- Inspected the Level 1 Data Flow Diagram preview and verified the file contains three external entities, six processes, five local data stores, and twenty-two labeled data flows.

- Inserted the supplied Level 1 Data Flow Diagram image and description into the Word report. Verified the image and text against the supplied material and checked the updated layout in Word.

- Report II Questions 5 and 6 and the linked figures are ready for publication.
- The Sequence and Class diagrams agree on the analysis inputs and the returned outcome and findings. The Class Diagram names the return type `AnalysisResult` and the sufficiency method `isSufficient(passages)`. Section C and the current sequence diagram send retrieved evidence directly to the model. Reconcile earlier design diagrams that show a separate sufficiency gate when working on Section D.
- Resolve final data schemas, exact reviewer scopes/routing, account provisioning and authentication implementation, retention/deletion policies, interface/storage/retrieval/training-tool choices, and quantitative acceptance criteria during the relevant design/evaluation work.
- Evaluate the provisional Gemma (`gemma4:12b`) model and fine-tuning feasibility on the initial local computer (Windows 11 Pro, AMD Ryzen 5 5600, 16 GB RAM, user-reported RTX 4070 SUPER). Record measured performance before defining minimum hardware or response-time guarantees. Training results have not been verified.
- The desktop documentation folder remains outside Git; the publishing checkout is under the project workspace at `output/itisaq-repository`, with documentation inside `Final_project_md_files/`. Preserve both copies when synchronizing. The earlier task-branch publication remains historical, not the current branch policy.
- Populate other topic documents when work reaches their stage and the user requests it. Follow the existing approval rule before introducing new topic documents.

## Blockers

- No blocker was identified for this documentation update.

This status records documentation progress only. It does not assert completion of the software prototype or reconstruct earlier project progress.
