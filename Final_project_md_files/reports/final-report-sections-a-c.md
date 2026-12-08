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

## Section C: Methodology

### C.1 Introduction to Methodology

This section describes the systematic approach the team followed to define, research, and design ITISAQ. It covers the research and information-gathering methods, the design methodology and its phases, and the modeling tools used. It also describes the skills the project required and developed, the ethical considerations, and how feedback was incorporated into the design.

### C.2 Research and Information Gathering Methods

#### C.2.1 Overview

The team combined four information-gathering methods. Table C.1 summarizes the purpose of each method and the stage at which it was used.

**Table C.1: Research and information-gathering methods**

| Method | Purpose | When used |
| --- | --- | --- |
| Literature review | Identify established methods, known difficulties, and evaluation practices for conflict detection, evidence-based language analysis, retrieval, and organizational-chart extraction. | Initial search. |
| Analysis of existing systems and approaches | Examine how existing research systems handle related problems, including the regulatory-conflict detection approaches surveyed by Schumann and Marx Gómez (2024), document-level inference over contracts in ContractNLI (Koreeda & Manning, 2021), formal logic combined with LLMs in ALICE (Gärtner & Göhlich, 2024), self-reflective retrieval in Self-RAG (Asai et al., 2024), and heuristic organizational-chart extraction (Sayama & Yamanoi, 2024). The analysis identified what ITISAQ could adopt and what these systems do not cover. | During the literature review. |
| Local model testing | Measure how candidate local language models perform on Arabic and English inference and on administrative scenarios run on the team's own computer. | Before selecting the working model. |
| Supervisor feedback | Review the project's scope, requirements, and design at each report stage, and revise the proposal in response to comments. For example, an instructor asked why the system would be needed if no conflicts exist, which widened the project focus from conflict detection to decision preparation and review. | Throughout the semester, at each report stage. |

#### C.2.2 Comparison of Two Approaches

The two approaches that contributed most to the project were the literature search and local model testing. Table C.2 compares them.

**Table C.2: Comparison of the literature search and local model testing**

| Criterion | Literature search | Local model testing |
| --- | --- | --- |
| Strengths | Provides peer-reviewed methods, known difficulties, and evaluation ideas and being able to learn from others and improve upon the findings. | Measures how models perform on the team's own tasks and hardware under controlled, repeatable conditions. |
| Weaknesses | Few sources address Arabic administrative text, and most cover other domains such as contracts or engineering requirements, so results may not transfer to ITISAQ. | Results apply only to the tested models and cases. The administrative scenarios are synthetic and still need independent human review. Testing does not explain how to design the complete system. |
| Effectiveness | High. It shaped the workflow, the system boundaries, and the evaluation plan. | Moderate. It provided direct evidence for selecting the working model but did not inform the wider design. |

The literature search was the most effective approach for ITISAQ for three reasons. First, it shaped the design: research on conflict analysis and formal reasoning supported separating LLM-based analysis from explicit permission and scope checks. Second, it guided the evaluation plan by showing the need to evaluate retrieval separately, test Arabic independently, and present supporting evidence. Third, it came first; without it, the team would not have known which tasks the local tests needed to measure. Local model testing remained necessary because the literature cannot show how a model performs on ITISAQ's own tasks, so the two approaches complemented each other.

#### C.2.3 Literature Search Strategy

**Databases and sources.** The team used Google Scholar to identify research relevant to ITISAQ.

**Keywords.** Search terms included:

- "conflict detection"
- "contracts"
- "requirement contradiction detection"
- "retrieval-augmented generation"
- "evidence relevance"
- "organizational chart extraction"

**Inclusion criteria.**

- Scientific papers published between 2021 and 2026.
- Directly address at least one ITISAQ objective.
- Provide inspectable methods or data.
- Have identifiable authors and publication or version details.

**Exclusion criteria.**

- Generic promotional pages and unverifiable claims.
- Sources without a useful connection to the proposed workflow.
- Older work used to claim current model performance.

Five scientific papers published between 2021 and 2024 were selected to cover complementary needs and were assessed using the PROMPT criteria. The original search date and result counts were not recorded, and no exhaustive result-count procedure was applied, so the review is targeted rather than exhaustive.

### C.3 Design Methodology

#### C.3.1 Chosen Methodology

The team followed a **hybrid methodology**. Project definition, the literature review, requirements specification, data and rule analysis, and system design were carried out as sequential phases in the first semester, with each phase producing a reviewed deliverable that served as input to the next. This sequential structure suits a design-stage project because the requirements and design must be stable and documented before implementation begins, and because each report stage provided a natural review point.

Within this structure, the team worked iteratively where the work called for it. The literature review and requirements specification overlapped so that research findings could inform the specification. Diagrams were revised several times in response to team decisions and feedback. The implementation plan for the second semester also follows an incremental approach.

#### C.3.2 Phases

Table C.3 lists the design phases, following the schedule in Section A.4.

**Table C.3: Design phases**

| Phase | Activities | Deliverables | Duration |
| --- | --- | --- | --- |
| Project definition | Confirm the problem, aims, scope, target users, and expected deliverables with the supervisor. | Agreed project definition and scope. | Weeks 1–2 |
| Literature review | Review research on regulatory conflicts, evidence-based language analysis, retrieval, and explicit reasoning; evaluate key sources using PROMPT. | Literature review and reference list. | Weeks 3–5 |
| Requirements specification | Define user roles, decision categories, inputs, outputs, and functional and non-functional requirements. | Requirements specification and Report Part I. | Weeks 4–6 |
| Data and rule analysis | Define organizational positions, reporting relationships, permission rules, decision coverage, dates, and status; prepare sample scenarios covering conflicts, permission failures, and valid decisions. | Organizational configuration specification and sample cases. | Weeks 7–9 |
| System design | Design the workflow, data structures, retrieval process, and result format; produce the use case, activity, sequence, entity–relationship, class, and data flow diagrams. | Initial system design and Report Part II. | Weeks 10–14 |
| Evaluation planning and documentation | Define the evaluation measures and reference-case preparation, incorporate feedback, and consolidate the documentation. | Evaluation plan and final report. | Weeks 13–16 |

#### C.3.3 Modeling Tools

Table C.4 lists the tools used to produce the design and supporting material, together with their limitations.

**Table C.4: Modeling and supporting tools**

| Tool | Purpose | Limitations |
| --- | --- | --- |
| draw.io | Arrange and edit the final figures, including swimlanes, connectors, and labels. | Layout and alignment must be adjusted manually. |
| Microsoft Word | Assemble and format the reports and figures. | Diagrams inserted as screenshots made small labels hard to read, particularly in the sequence, entity–relationship, and class diagrams. |
| Python and Ollama | Run candidate local models on the fixed sample and the administrative scenarios, and record accuracy, precision, recall, and response time. | Results apply only to the tested models, prompts, and cases. |
| Git and GitHub | Share and synchronize the project documentation and evaluation files between the two team members. | Both members must pull before editing and push after finishing to avoid working on outdated copies. |

### C.4 Skills Required and Developed

#### C.4.1 Main Skills

Table C.5 summarizes the main skills the project required.

**Table C.5: Main skills required**

| Skill category | Specific skills | Why required |
| --- | --- | --- |
| Technical | Python programming and component integration | To implement the application logic and connect authorization checks, document processing, retrieval, and local LLM analysis in one workflow. |
| Technical | User interface development | To let users submit drafts, inspect findings and evidence, record reviewer assessments, and revise and resubmit drafts. |
| Technical | Organizational rule and data modeling (JSON, entity–relationship and class modeling) | To represent units, positions, permissions, and scopes as explicit rules and to structure decision records, sources, coverage, dates, and status. |
| Technical | Document processing and retrieval-augmented generation (RAG) | To prepare Arabic and English decision texts, retrieve relevant passages, and keep their source references for evidence inspection. |
| Technical | Local LLM fine-tuning, integration, and evaluation | To adapt and integrate a local model and evaluate its potential-conflict analysis and evidence-supported explanations. |
| Technical | UML and system modeling | To communicate the design through use case, activity, sequence, entity–relationship, class, and data flow diagrams. |
| Research | Literature search and source evaluation | To find relevant research, verify sources through their publication records, and assess them using the PROMPT criteria. |
| Analytical | Requirements analysis | To turn the problem definition and feedback into testable functional, non-functional, data, and security requirements. |
| Analytical | Testing and evaluation design | To verify components and their integration, assess retrieval and conflict-analysis quality, and identify where errors originate. |
| Soft | Technical writing | To present the project clearly in the progress reports and final report. |
| Soft | Teamwork and coordination | To divide the work, agree on shared names and decisions, and keep both members' documentation consistent. |

#### C.4.2 Three Prioritized Skills

**1. Organizational rule and data modeling**

*Why it is a priority.* ITISAQ must check the issuing position's permission and organizational scope using explicit, reviewed rules. Incorrectly modeled rules would produce unreliable authorization results even if the text analysis were accurate. The system also needs clear structures for decision sources, coverage, effective dates, and status. This skill preserves the separation between organizational authority and LLM-based analysis.

*How we tackled it.* The team designed the organizational configuration and review records in the entity–relationship and class diagrams; for example, the team agreed that a review produces individual findings, each supported by evidence links to source passages, and defined the possible analysis outcomes, including the case where analysis is not run. In the second semester, the team will build a small fictional organizational configuration in JSON, implement the authorization checks in Python, and test cases with predefined expected results.

**2. Document processing and RAG**

*Why it is a priority.* Conflict analysis depends on retrieving the decisions and instructions that apply to the draft. If relevant evidence is not retrieved, the analysis is incomplete regardless of the model's capability.

*How we tackled it.* The team studied retrieval research, including Self-RAG (Asai et al., 2024), and evaluated it using the PROMPT criteria. After the draft passes the permission and scope checks, ITISAQ retrieves relevant passages and sends them with the draft to the local language model. If the passages do not provide enough evidence to reach a conclusion, the model returns an inconclusive result and explains why. The data flow diagram shows where reference decisions are stored. In the second semester, the team will prepare a local collection of sample decisions and build the retrieval workflow.

**3. Local LLM fine-tuning, integration, and evaluation**

*Why it is a priority.* ITISAQ relies on a local LLM to analyze potential conflicts between a draft and the retrieved instructions. The team must be able to integrate the model, evaluate it fairly, and determine whether fine-tuning improves correctness and evidence-supported explanations.

*How we tackled it.* The team wrote a Python evaluation program that runs local models through Ollama on a fixed sample of 150 aligned Arabic–English XNLI pairs (300 cases, 50 per class in each language) and records accuracy, precision, recall, and response time. The team then tested candidate models on 300 bilingual administrative scenarios and prepared a separate development set of 45 bilingual scenarios, keeping development and evaluation cases apart. Gemma (`gemma4:12b`) achieved better accuracy than Qwen in these tests and was selected as the working model. Fine-tuning feasibility on the team's computer has not yet been tested; the team will run it after measuring the original model's performance and compare the original and fine-tuned models on the same held-out cases.

### C.5 Ethical Considerations

- No human subjects took part in the project; no surveys or interviews were conducted.
- No confidential or proprietary organizational information was used. Testing used the public XNLI dataset and synthetic administrative scenarios written for the project.
- All AI processing in the planned system runs locally, so organizational documents are not sent to external services.
- All sources are properly cited using APA style.

### C.6 Summary of Methodology

The team gathered information mainly through a targeted literature search, supported by analysis of existing research systems, local model testing, and supervisor feedback. It followed a hybrid methodology: sequential definition, research, requirements, and design phases in the first semester, with iterative revision of the design and an incremental implementation plan. The work developed skills in organizational rule modeling, retrieval, and local LLM evaluation, and feedback led to changes including a wider decision-preparation focus and a planned fine-tuning feasibility check. The design will be validated through separate testing of permission checks, retrieval, and conflict analysis on held-out Arabic and English cases.
