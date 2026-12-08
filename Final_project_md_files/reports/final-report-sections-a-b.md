# ITISAQ — Final Report

## Section A. Project Definition & Planning

### A.1 Specific Title and Aims

**ITISAQ: Local LLM Support for Administrative Decision Review**

1. To simplify the decision-making process by designing a local workflow that detects potential conflicts in draft administrative decisions.

2. To define how ITISAQ uses the organization’s rules to check whether the issuing position can make the proposed decision and who it can apply to.

3. To streamline the decision issuance process by reducing the time and effort required to review draft administrative decisions.

4. To document the proposed system through detailed requirements, system design diagrams, and a traceability matrix that shows how the design addresses the requirements.

### A.2 Problem Definition

**Problem statement.** Before issuing an administrative decision, staff must check whether the issuing position has the required authority and whether the draft conflicts with existing decisions or instructions. The information needed for these checks may be spread across several documents. Manual review can therefore take time and effort, and reviewers may overlook a restriction or a potential conflict.

**Computer science challenge.** Detecting conflicts requires more than matching words. Two decisions can use similar wording but apply to different departments or time periods. Decisions worded differently can also impose incompatible requirements. ITISAQ must retrieve relevant material in Arabic and English, compare the meaning and applicability of the documents, and check the issuing position’s authority separately using explicit organizational rules.

**Scope.** The project covers the design of a local system for reviewing draft administrative decisions within a configured organization. This includes authorization and scope checks, retrieval of relevant decisions and instructions, and identification of potential conflicts with supporting evidence. Formal approval and issuance are outside the system’s scope and follow the organization’s procedures.

**Target users.** ITISAQ is designed for people involved in the administrative decision-making process, including staff who prepare draft decisions, reviewers who assess them before issuance, and administrators who maintain the organization’s rules and reference documents. Authors and reviewers need to understand the findings and inspect the supporting evidence without programming knowledge. Administrators need to be familiar with the organization’s structure and authority rules.

### A.3 Proposed Solution

ITISAQ is a proposed local system that helps staff review draft administrative decisions before issuance. The user enters or uploads the draft and provides the issuing position, the scope of application, and the effective timing.

The system first uses the organization’s approved rules to check whether the issuing position has authority to take the action within the stated scope. If those checks pass, ITISAQ retrieves relevant existing decisions and instructions in Arabic and English. A local language model compares the draft with the retrieved material, considering factors such as scope, effective dates, and exceptions, to identify potential conflicts.

ITISAQ presents its findings with explanations and supporting passages so staff can verify the results and revise the draft where needed. It also flags missing information or evidence that limits the review. The organization’s authorized personnel remain responsible for approval and issuance.

### A.4 Final Project Schedule

The schedule covers the first semester of ITISAQ, from defining the project to reviewing the design and completing the final report. It uses the week ranges from Part I and reflects progress as of Week 13. The final report draft started in Week 13, with Weeks 15–16 available for final review and revisions.

**Table A.1 — Final project schedule**

| Phase | Activities | Start Week | End Week | Status |
| --- | --- | --- | --- | --- |
| Project definition | Define the problem, aims, scope, and target users. | 1 | 2 | Completed |
| Literature review | Review and select six papers relevant to ITISAQ. | 3 | 5 | Completed |
| Requirements specification | Draft the functional, non-functional, and data requirements. | 4 | 6 | Initial specification completed |
| Data and rule analysis | Define the organizational information, authorization rules, and decision details needed for review. | 7 | 9 | Initial analysis completed |
| System design | Prepare the initial diagrams and review them against the current scope and requirements. | 10 | 14 | Initial diagrams completed; revisions in progress |
| Evaluation planning | Define the cases and measures for evaluating authorization, retrieval, and conflict detection. | 13 | 14 | Planned |
| Final report preparation | Draft the report, explain the diagrams, and link requirements to the design in the traceability matrix. | 13 | 16 | In progress |
| Final review and contingency | Address feedback, resolve inconsistencies, and complete the final submission checks. | 15 | 16 | Planned |

**Figure A.1 — First-semester Gantt chart**

![Figure A.1. First-semester Gantt chart](figures/final-report-figure-a1.png)

Figure A.1 shows that report writing and design review overlap in Weeks 13–14, so the team can draft sections while reviewing the diagrams.

#### Key milestones

1. End of Week 6 — Initial project scope and requirements documented.

2. End of Week 12 — Initial system design and diagrams prepared.

3. End of Week 14 (target) — Diagram revisions and evaluation plan ready for final review.

4. End of Week 16 (target) — Final report ready for submission,

**Schedule flexibility.** Weeks 15–16 provide a two-week window for feedback and unexpected revisions. Starting the report in Week 13 leaves time to update the affected diagrams, descriptions, and traceability entries before submission.

## Section B. Literature Review

### B.1 Literature Search & Synthesis

The team used Google Scholar to identify research relevant to ITISAQ. Search terms included “conflict detection,” “contracts,” “requirement contradiction detection,” “retrieval-augmented generation,” “evidence relevance,” and “organizational chart extraction.” Five papers published between 2021 and 2024 were selected for this review.

#### Theme 1 — Detecting Conflicts in Documents

Schumann and Marx Gómez (2024) reviewed 46 studies on conflict detection in regulations and policies. They found that researchers used several approaches, including rules, formal logic, and machine learning. Many studies relied on a limited number of annotated conflicts, some of which were created for testing. Gärtner and Göhlich (2024) tested a method that combines formal logic with a language model to compare engineering requirements. On one test set, their method detected 75% of the contradictions, compared with 32% for the language model alone.

Koreeda and Manning (2021) introduced ContractNLI, a dataset of 607 annotated contracts. The task was to determine whether a contract supports, contradicts, or does not address a given statement. The researchers found that long documents and exceptions made this task more difficult. For ITISAQ, these studies highlight the importance of considering a decision’s meaning, scope, and exceptions. For example, two decisions that set different deadlines for the same report may be compatible if they apply to different departments.

#### Theme 2 — Retrieving and Using Supporting Evidence

Asai et al. (2024) introduced Self-RAG, which trains a language model to retrieve passages when needed and assess whether they are relevant and support the generated answer. In ContractNLI, the system is already given the contract and must identify passages that justify its conclusion (Koreeda & Manning, 2021). The two studies address different steps in using evidence: finding relevant material and determining whether a specific passage supports a finding.

In ITISAQ, a retrieved decision may concern the same activity as the draft while providing insufficient evidence of a conflict. This distinction helps define two questions for evaluating the system. Did it retrieve a decision that applies to the draft? Does the cited passage support the finding shown to the reviewer?

#### Theme 3 — The Research Gap in Administrative Decision Review

Sayama and Yamanoi (2024) used image processing to extract reporting relationships from organizational charts. Their method reconstructed organizational networks from 4,606 of 10,008 charts. A chart can show which department reports to another, while determining who has authority to issue a particular decision requires the organization’s approved rules. Across the five selected studies, researchers examined parts of the problem, including conflict detection, evidence retrieval, and organizational structure. None of the five evaluated authorization and scope checks, retrieval, and conflict detection together for pre-issuance review of administrative decisions in Arabic and English.

ITISAQ addresses this gap in its proposed design by combining these steps in one workflow. It first checks the issuing position’s authority and the draft’s scope against the organization’s approved rules. It then retrieves applicable decisions and uses a local language model to identify potential conflicts. The system presents its findings and supporting passages for human review.

### B.2 PROMPT Evaluation

The five papers selected in Section B.1 were evaluated using the PROMPT criteria: Presentation, Relevance, Objectivity, Method, Provenance, and Timeliness. The ratings reflect how well each paper supports its intended use in ITISAQ. For example, a study can provide strong evidence for its own task while having limited applicability to administrative decisions.

**Table B.1 — PROMPT evaluation**

| Paper | Presentation | Relevance | Objectivity | Method | Provenance | Timeliness | Overall assessment |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Schumann & Marx Gómez (2024) | High | High | High | High | High | High | Suitable for defining the conflict detection problem and identifying gaps in prior research. |
| Koreeda & Manning (2021), ContractNLI | High | High | High | High | High | Medium | Suitable for distinguishing a contradiction from a case where the document does not address the issue and for identifying supporting passages. |
| Gärtner & Göhlich (2024), ALICE | High | Medium | High | High | High | High | Suitable as a reference for structured contradiction checks. Its results apply to engineering requirements written in controlled language. |
| Asai et al. (2024), Self-RAG | High | High | High | High | High | High | Suitable for informing how ITISAQ evaluates retrieval relevance and whether evidence supports a finding. |
| Sayama & Yamanoi (2024) | High | Medium | High | Medium | High | High | Suitable for assessing the feasibility of extracting reporting relationships from organizational charts. |

Schumann and Marx Gómez (2024) is the closest match to ITISAQ’s problem because it reviews conflict detection in regulatory documents. ContractNLI and Self-RAG contribute complementary ideas. ContractNLI shows how to identify a passage that supports a classification, while Self-RAG examines whether retrieved material is relevant and supports a generated response. ContractNLI received a Medium timeliness rating because its 2021 model results are less useful as a benchmark for current models. Its approach remains useful for ITISAQ because it distinguishes between a contradiction and when the document does not address the issue.

ALICE received a Medium relevance rating because its evaluation focused on controlled engineering requirements. Sayama and Yamanoi’s study received a Medium method rating for ITISAQ’s intended use because it reports how many charts yielded a reconstructed network, which does not establish the accuracy of each extracted relationship. These limits support evaluating ITISAQ on its own administrative decision cases and assessing authorization checks, retrieval, and conflict analysis separately.
