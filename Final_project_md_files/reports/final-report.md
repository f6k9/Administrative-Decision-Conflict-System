# ITISAQ — Final Report

> Current working draft through Section D.2.6.

## Section A. Project Definition & Planning

### A.1 Specific Title and Aims

ITISAQ: Local LLM Support for Administrative Decision Review

1. To simplify the decision-making process by designing a local workflow that detects potential conflicts in draft administrative decisions.

2. To define how ITISAQ uses the organization’s rules to check whether the issuing position can make the proposed decision and who it can apply to.

3. To streamline the decision issuance process by reducing the time and effort required to review draft administrative decisions.

4. To document the proposed system through detailed requirements, system design diagrams, and a traceability matrix that shows how the design addresses the requirements.

### A.2 Problem Definition

Problem statement. Before issuing an administrative decision, staff must check whether the issuing position has the required authority and whether the draft conflicts with existing decisions or instructions. The information needed for these checks may be spread across several documents. Manual review can therefore take time and effort, and reviewers may overlook a restriction or a potential conflict.

Computer science challenge. Detecting conflicts requires more than matching words. Two decisions can use similar wording but apply to different departments or time periods. Decisions worded differently can also impose incompatible requirements. ITISAQ must retrieve relevant material in Arabic and English, compare the meaning and applicability of the documents, and check the issuing position’s authority separately using explicit organizational rules.

Scope. The project covers the design of a local system for reviewing draft administrative decisions within a configured organization. This includes authorization and scope checks, retrieval of relevant decisions and instructions, and identification of potential conflicts with supporting evidence. Formal approval and issuance are outside the system’s scope and follow the organization’s procedures.

Target users. ITISAQ is designed for people involved in the administrative decision-making process, including staff who prepare draft decisions, reviewers who assess them before issuance, and administrators who maintain the organization’s rules and reference documents. Authors and reviewers need to understand the findings and inspect the supporting evidence without programming knowledge. Administrators need to be familiar with the organization’s structure and authority rules.

### A.3 Proposed Solution

ITISAQ is a proposed local system that helps staff review draft administrative decisions before issuance. The user enters or uploads the draft and provides the issuing position, the scope of application, and the effective timing.

The system first uses the organization’s approved rules to check whether the issuing position has authority to take the action within the stated scope. If those checks pass, ITISAQ retrieves relevant existing decisions and instructions in Arabic and English. A local language model compares the draft with the retrieved material, considering factors such as scope, effective dates, and exceptions, to identify potential conflicts.

ITISAQ presents its findings with explanations and supporting passages so staff can verify the results and revise the draft where needed. It also flags missing information or evidence that limits the review. The organization’s authorized personnel remain responsible for approval and issuance.

### A.4 Final Project Schedule

The schedule covers the first semester of ITISAQ, from defining the project to reviewing the design and completing the final report. It uses the week ranges from Part I and reflects progress as of Week 13. The final report draft started in Week 13, with Weeks 15–16 available for final review and revisions.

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

Figure A.1 — FIRST SEMSTER GANNT CHART

![Figure A.1. First-semester Gantt chart](figures/final-report-figure-a1.png)

Figure A.1 shows that report writing and design review overlap in Weeks 13–14, so the team can draft sections while reviewing the diagrams.

Key milestones

1. End of Week 6 — Initial project scope and requirements documented.

2. End of Week 12 — Initial system design and diagrams prepared.

3. End of Week 14 (target) — Diagram revisions and evaluation plan ready for final review.

4. End of Week 16 (target) — Final report ready for submission,

Schedule flexibility. Weeks 15–16 provide a two-week window for feedback and unexpected revisions. Starting the report in Week 13 leaves time to update the affected diagrams, descriptions, and traceability entries before submission.

## Section B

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

## Section D: Requirements & Final Design

### D.1 Detailed Requirements

#### D.1.1 Functional Requirements (FR)

The following table defines the functional requirements of the ITISAQ system. These requirements specify the functionality that the system shall provide to its three user roles: Decision Author, Administrative Reviewer, and Configuration Administrator.

| ID | Requirement | Priority |
| --- | --- | --- |
| FR01 | The system shall allow users to sign in. | High |
| FR03 | The system shall restrict access to active, authorized organizational accounts. | High |
| FR04 | The system shall allow the Configuration Administrator to authorize users and assign or update roles, permissions, and positions, while preventing users from changing their own permissions. | High |
| FR05 | The system shall allow the Configuration Administrator to view, edit, search, and filter user records. | Medium |
| FR06 | The system shall allow the Configuration Administrator to deactivate and reactivate accounts while retaining their records. | High |
| FR07 | The system shall allow Decision Authors to enter draft text. | High |
| FR08 | The system shall allow Decision Authors to upload drafts and shall validate the uploaded files. | High |
| FR09 | The system shall extract text from digital and scanned documents. | High |
| FR10 | The system shall notify Decision Authors when validation, upload, or text extraction fails. | High |
| FR11 | The system shall let Decision Authors preview and edit extracted text and confirm it before analysis. | High |
| FR12 | The system shall check drafts for compliance with applicable rules and for conflicts with existing decisions. | High |
| FR13 | The system shall detect inconsistencies and contradictions within a draft. | High |
| FR14 | The system shall require all mandatory draft fields before analysis and report any violations of the applicable template. | High |
| FR15 | The system shall verify the issuer's authority and scope before draft analysis. | High |
| FR16 | The system shall show an analysis summary and the detected issues. | High |
| FR17 | The system shall explain each issue and highlight the relevant text when applicable. | High |
| FR18 | The system shall show supporting references for detected issues when available. | High |
| FR19 | The system shall allow Decision Authors to revise and reanalyze drafts. | High |
| FR20 | The system shall allow Decision Authors to save drafts, resume editing, and discard unsaved changes. | High |
| FR21 | The system shall allow Decision Authors to confirm submission for review after analysis and shall attach the latest results. | High |
| FR22 | The system shall allow Decision Authors to submit drafts with unresolved issues and include notes for the reviewer. | High |
| FR23 | The system shall lock submitted drafts during review and allow Decision Authors to withdraw them before review is complete. | High |
| FR24 | The system shall provide a review queue and allow only one Administrative Reviewer to claim each decision at a time. | High |
| FR25 | The system shall allow Administrative Reviewers to view submitted drafts and their analysis results. | High |
| FR26 | The system shall allow Administrative Reviewers to add general comments or comment on a specific issue or section. | High |
| FR27 | The system shall record reviewer marks of Incorrect or Not Applicable separately from the original analysis. | High |
| FR28 | The system shall allow Administrative Reviewers to approve, reject, or return drafts for revision and require a reason for rejection or return. | High |
| FR29 | The system shall allow the Configuration Administrator to manage reference documents. | High |
| FR30 | The system shall allow the Configuration Administrator to manage decision templates, authority rules, and validation rules. | High |
| FR31 | The system shall display decision statuses and enforce permitted status changes based on user permissions. | High |
| FR34 | The system shall notify the relevant users when a decision status changes. | High |
| FR35 | The system shall record system activity in an audit log. | High |

#### D.1.2 Non-Functional Requirements (NFR)

The following table defines the non-functional requirements of ITISAQ, covering performance, security, privacy, usability, reliability, maintainability, and analysis accuracy.

| ID | Requirement | Type |
|---|---|---|
| NFR01 | The system shall maintain acceptable response times during interface navigation, routine operations, document processing, text extraction, and AI-based decision analysis. | Performance |
| NFR02 | The system shall enforce role-based access control across all protected functions and data. | Security |
| NFR03 | The system shall perform document processing and AI analysis locally without transmitting organizational documents to external AI services. | Privacy |
| NFR04 | The system shall provide a user-friendly, consistent, and responsive interface that adapts to different screen sizes and can be used without advanced technical knowledge. | Usability |
| NFR05 | The system shall provide clear error messages and user guidance. | Usability |
| NFR06 | The system shall allow users to retry failed document processing or draft analysis. | Reliability |
| NFR07 | The project shall document the source code and major system components. | Maintainability |
| NFR08 | The system shall achieve acceptable accuracy in detecting potential conflicts. | Accuracy |

#### D.1.3 Data Requirements

The ITISAQ system uses decision drafts, organizational data, and reference documents to check authorization, detect potential conflicts, and support administrative review.

##### Inputs

- User accounts, roles, and access permissions.
- Decision drafts with the issuing authority, scope, and effective dates.
- Organizational structure, authority rules, and configuration settings.
- Regulations, internal policies, and previous decisions.

##### Outputs

- Authorization and scope check results.
- Analysis findings and supporting reference passages, including any information gaps.
- Review outcomes and current decision status.

##### Storage Needs

The system stores user records, decisions, reference documents, organizational configuration, the latest analysis results, review records, and audit logs locally. It also maintains a local search index for reference retrieval.

##### Data Volume

Storage needs depend on the number and size of draft and reference documents. The required capacity will be estimated during testing.

##### Data Formats

| Data Format | Purpose |
|---|---|
| Plain Text | Direct entry of decision drafts and text extracted from documents. |
| PDF (.pdf) | Decision drafts, reference documents, and organizational documents. |
| Word (.docx) | Decision drafts, reference documents, and organizational documents. |
| Images (PNG, JPG, JPEG) | Organizational document images for text extraction. |
| JSON (.json) | Organizational structures, authority rules, and system configuration. |

#### D.1.4 Hardware/Software Requirements

##### Deployment Environment

ITISAQ is developed and tested on a personal computer, with planned deployment on an on-premises server that authorized users access through a web browser.

##### Hardware Requirements

| Component | Estimated Minimum | Estimated Recommended |
|---|---|---|
| CPU | 6-core processor | 8-core processor or higher |
| RAM | 16 GB | 32 GB or higher |
| GPU | NVIDIA GPU with 8 GB VRAM | NVIDIA GPU with 16 GB VRAM or higher |
| Storage | 256 GB SSD | 1 TB SSD |

These are preliminary estimates. The team will validate the specifications by testing the local model and representative documents.

##### Software Requirements

| Component | Software | Purpose |
|---|---|---|
| Programming Language | Python | Develop and integrate system components. |
| LLM Runtime | Ollama | Run the language model locally. |
| Local LLM | Gemma | Analyze decision drafts. |
| Web Browser | Web browser | Access the application. |
| OCR | Tool to be selected | Extract text from scanned documents. |

#### D.1.5 Security Requirements

The ITISAQ system shall protect organizational data, administrative decisions, and user information through authentication, authorization, encryption, data backup, and privacy mechanisms.

| ID | Category | Requirement |
|---|---|---|
| SR01 | Authentication | The system shall allow only authorized organizational users to sign in. |
| SR02 | Authorization | The system shall restrict access to functions and data based on user roles. |
| SR03 | Encryption | The system shall encrypt sensitive data at rest and in transit. |
| SR04 | Data Backup | The system shall support data backup and restoration. |
| SR05 | Privacy | The system shall process organizational documents and perform AI analysis locally. |
| SR06 | Audit Logs | The system shall log key user and administrative actions. |

#### D.1.6 Other Requirements

| ID | Type | Requirement |
|---|---|---|
| OR01 | Regulatory | The system shall support compliance with applicable organizational regulations, policies, and administrative procedures. |
| OR02 | Legal | Only authorized personnel shall approve and issue final decisions. |

### D.2 Final System Design

#### D.2.1 Use Case Diagram

![Figure D.1: Use Case Diagram](figures/final-d2-use-case.svg)

Figure D.1: Use Case Diagram

The Use Case Diagram of ITISAQ defines the functional boundary of the system and identifies three actors: the Decision Author, the Administrative Reviewer, and the Configuration Administrator. All three actors share Sign In, while the author and reviewer also share View Dashboard and Decisions and View Notifications. Within Draft Authoring, the author can Create, Edit, or Save Draft, Analyze Draft and View Issues, Submit Draft for Review, and Withdraw Submission, with Upload Draft Document and Add Notes for Reviewer modeled as <<extend>> relationships. Within Administrative Review, the reviewer can View Review Queue and Claim Decision, Review Submitted Decision, and Approve, Reject, or Return for Revision, while Add Comments and Mark Issue as Incorrect or Not Applicable extend the review. Within Configuration Management, the administrator manages users and roles, reference documents, and templates and rules, and can view the audit logs.

#### D.2.2 Class Diagram

![Figure D.2: Class Diagram](figures/final-d2-class-diagram.svg)

Figure D.2: Class Diagram

The Class Diagram of ITISAQ shows the main classes of the system and the relationships between them. User represents every system account and holds the user's roles and position, and it is linked to the decisions it authors, the reviews it performs, and the notifications it receives. Decision is the central class and owns its UploadedFile and its AnalysisResult records through composition. Each AnalysisResult contains a set of Issue objects, and each Issue is supported by Evidence that cites a ReferenceDocument. Review stores the reviewer's outcome and owns the Comment and IssueMark records, so the original analysis is never changed. Decision depends on AuthorityRule and ValidationRule, which ensures that authority and structure are checked through explicit rules rather than by the language model. Enumerations such as DecisionStatus, IssueCategory, and ReviewOutcome define the allowed values used across the classes.

#### D.2.3 Sequence Diagrams

![Figure D.3: Sequence Diagram – Scenario 1: Analyze and Submit Draft](figures/final-d2-sequence-analyze-submit.svg)

Figure D.3: Sequence Diagram – Scenario 1: Analyze and Submit Draft

The sequence diagram shows how a Decision Author prepares and submits a draft. The author enters the draft text or uploads a document, and ITISAQ extracts the text and shows it for confirmation, or displays an error if extraction fails. When the author requests analysis, the system first checks that the text, issuing position, scope, and dates are provided, and asks the author to complete any missing fields before continuing. It then checks the template and the issuer's authority. If the authority check fails, an Authority Violation issue is recorded and the draft is not sent to the language model. Otherwise, the system retrieves relevant passages and the Local Language Model returns the issues, explanations, and uncertainty. The result is saved and shown to the author, who may revise the draft or submit it for review.

![Figure D.4: Sequence Diagram – Scenario 2: Claim and Review a Submitted Decision](figures/final-d2-sequence-claim-review.svg)

Figure D.4: Sequence Diagram – Scenario 2: Claim and Review a Submitted Decision

The sequence diagram shows how an Administrative Reviewer handles a submitted decision. The reviewer opens the review queue, which lists the decisions pending review within the reviewer's scope, and claims one of them. If access is denied or the decision has already been claimed, the claim is rejected. Otherwise, the status is set to Under Review and the reviewer can see the draft, its analysis, the supporting evidence, and the author's notes. The reviewer may add comments or mark issues as incorrect or not applicable without changing the original result. The reviewer then approves, rejects, or returns the decision, and a justification is required for rejection or return. The system saves the review, updates the status, notifies the author, and records the action in the audit log.

#### D.2.4 ER Diagram

![Figure D.5: Entity–Relationship Diagram](figures/final-d2-erd.svg)

Figure D.5: Entity–Relationship Diagram

The ERD of ITISAQ shows the main data entities required to support draft preparation, analysis, and administrative review. USER stores each account, including the user's position, and is linked to ROLE through USER_ROLE, which resolves the many-to-many relationship between users and roles. DECISION stores each draft and its details and has a one-to-one relationship with UPLOADED_FILE and one-to-many relationships with ANALYSIS_RESULT and REVIEW. Each ANALYSIS_RESULT contains many ISSUE records, and each ISSUE is supported by EVIDENCE that refers to a REFERENCE_DOCUMENT. REVIEW stores the reviewer's outcome and contains COMMENT and ISSUE_MARK records, keeping reviewer feedback separate from the original analysis. NOTIFICATION and AUDIT_LOG record messages to users and important system actions to support accountability and traceability.

#### D.2.5 Data Flow Diagram (DFD)

![Figure D.6: Data Flow Diagram – Level 0 (Context Diagram)](figures/final-d2-dfd-level-0.svg)

Figure D.6: Data Flow Diagram – Level 0 (Context Diagram)

The Level 0 Data Flow Diagram, or context diagram, shows ITISAQ as a single process and the data it exchanges with its three external entities. The Decision Author sends drafts and submissions and receives analysis results, saved drafts, and status updates. The Administrative Reviewer receives submitted decisions with their analysis and sends back review decisions and comments. The Configuration Administrator provides users, reference documents, and rules and receives confirmation that the settings were saved.

![Figure D.7: Data Flow Diagram – Level 1](figures/final-d2-dfd-level-1.svg)

Figure D.7: Data Flow Diagram – Level 1

The Level 1 Data Flow Diagram breaks ITISAQ into four main processes and four data stores. Manage Drafts (1.0) receives drafts from the author, stores them in D1 Decisions, and passes the draft to Analyze Draft (2.0). The analysis process reads documents and rules from D4, saves its output in D2 Analysis Results, and returns the results to the author. Review Decision (3.0) reads submitted decisions and their analysis, exchanges data with the reviewer, saves reviews in D3, and updates the decision status in D1 so the author can see the outcome. Manage Settings (4.0) allows the administrator to maintain the users, documents, and rules stored in D4.

#### D.2.6 Flow Charts

![Figure D.8: Flow Chart 1 – Draft Analysis Algorithm](figures/final-d2-flowchart-draft-analysis.svg)

Figure D.8: Flow Chart 1 – Draft Analysis Algorithm

The flowchart shows the steps ITISAQ follows when analyzing a draft. The issuing position is filled in from the author's account by default and can be changed. If the text, issuing position, scope, or dates are missing, the author is asked to complete them before the analysis continues. The draft is then checked against the template, and any violations are recorded as issues. Next, the issuer's authority and scope are checked against the authority rules. If the issuer is not authorized, an Authority Violation issue is recorded and the language model is skipped. Otherwise, relevant passages are retrieved and analyzed by the local language model. If the evidence is not enough to reach a conclusion, the result is marked inconclusive with a reason. Finally, the result is saved and the summary is shown to the author.

![Figure D.9: Flow Chart 2 – Submission and Review Process](figures/final-d2-flowchart-submission-review.svg)

Figure D.9: Flow Chart 2 – Submission and Review Process

The flowchart shows the business process from submission to the final review decision. After the author submits an analyzed draft, the system attaches the latest analysis, sets the status to Pending Review, locks the draft, and notifies the reviewers. A reviewer then claims the decision if it is still available and reviews the draft, its analysis, and its evidence. The reviewer either approves the decision or rejects or returns it, and a justification must be provided for rejection or return. The system then updates the status, notifies the author, and records the action in the audit log. If the draft was returned for revision, the author revises it, analyzes it again, and resubmits it.
