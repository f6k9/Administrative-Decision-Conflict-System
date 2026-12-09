# Section D: Requirements & Final Design

## D.1 Detailed Requirements

### D.1.1 Functional Requirements (FR)

The following table defines the functional requirements of the ITISAQ system. These requirements specify the functionality that the system shall provide to its three user roles: Decision Author, Administrative Reviewer, and Configuration Administrator.

| ID | Requirement | Priority |
| --- | --- | --- |
| FR01 | The system shall support authentication using organizational email and password, organizational username and password, or institutional Single Sign-On (SSO). | High |
| FR02 | The system shall allow the Configuration Administrator to enable or disable supported authentication methods according to organizational policies. | High |
| FR03 | The system shall restrict access to active organizational accounts explicitly authorized by the Configuration Administrator. | High |
| FR04 | The system shall allow the Configuration Administrator to authorize users and assign or modify their roles, permissions, and organizational position, while preventing users from modifying their own permissions. | High |
| FR05 | The system shall allow the Configuration Administrator to view, edit, search, and filter user records by name, email, username, role, and account status, as applicable. | Medium |
| FR06 | The system shall allow the Configuration Administrator to deactivate and reactivate user accounts without deleting their associated records. | High |
| FR07 | The system shall allow Decision Authors to enter administrative decision drafts manually or by copying and pasting text from external sources. The issuing position shall default to the author’s position and may be changed to another configured position. | High |
| FR08 | The system shall allow Decision Authors to upload decision drafts in PDF, DOCX, and image formats and validate their format, size, and readability. | High |
| FR09 | The system shall extract text from PDF and DOCX documents and use Optical Character Recognition (OCR) to extract text from scanned PDFs and images. | High |
| FR10 | The system shall notify Decision Authors when file validation, uploading, or text extraction fails. | High |
| FR11 | The system shall allow Decision Authors to preview and edit extracted text and shall require confirmation before initiating analysis. | High |
| FR12 | The system shall analyze decision drafts for compliance with applicable regulations and internal policies and detect potential conflicts with regulations or previous decisions available within the system. | High |
| FR13 | The system shall detect internal inconsistencies and contradictions within administrative decision drafts. | High |
| FR14 | The system shall not start analysis until the draft text, issuing position, scope, and effective dates are provided, and shall validate decision structures against approved organizational templates, recording any violations as issues. | High |
| FR15 | The system shall verify whether the issuing authority is authorized to issue the decision according to configured organizational authority rules. If not, it shall record an Authority Violation issue and shall not send the draft to the language model. | High |
| FR16 | The system shall display an analysis summary and a categorized list of detected issues, including the total number of issues and the number within each category. | High |
| FR17 | The system shall explain each detected issue and highlight its associated text where applicable. | High |
| FR18 | The system shall display the relevant regulations, policies, or reference documents supporting detected issues where applicable. | High |
| FR19 | The system shall allow Decision Authors to manually modify decision drafts and re-analyze the updated content. | High |
| FR20 | The system shall allow Decision Authors to save drafts, resume editing later, and discard unsaved changes. | High |
| FR21 | The system shall allow Decision Authors to submit decision drafts for administrative review after analyzing the current draft and confirming submission, with the corresponding latest analysis results automatically attached. | High |
| FR22 | The system shall allow Decision Authors to submit drafts with unresolved detected issues and include additional notes for Administrative Reviewers. | High |
| FR23 | The system shall prevent Decision Authors from modifying submitted drafts during review and allow them to withdraw their submissions before the review is completed. | High |
| FR24 | The system shall provide Administrative Reviewers with a review queue and allow them to claim available decisions while preventing simultaneous claims of the same decision. | High |
| FR25 | The system shall allow Administrative Reviewers to view submitted decision drafts, attached analysis results, detected issues, supporting evidence, and submission notes. | High |
| FR26 | The system shall allow Administrative Reviewers to add general comments and comments associated with specific issues or sections of a decision draft. | High |
| FR27 | The system shall allow Administrative Reviewers to mark detected issues as incorrect or not applicable without modifying the original analysis results. | High |
| FR28 | The system shall allow Administrative Reviewers to approve, reject, or return decision drafts for revision and require justification when rejecting a decision or requesting revisions. | High |
| FR29 | The system shall allow the Configuration Administrator to add, view, update, delete, deactivate, and categorize reference documents, including regulations, internal policies, and previous administrative decisions. | High |
| FR30 | The system shall allow the Configuration Administrator to manage approved decision templates, administrative authority rules, and validation rules used during decision analysis. | High |
| FR31 | The system shall track and display decision statuses, including Draft, Analyzed, Pending Review, Under Review, Revision Required, Approved, Rejected, Withdrawn, and Archived, and enforce valid status transitions according to user permissions. | High |
| FR32 | The system shall support archiving completed decisions and allow authorized users to access and search archived decisions. | Medium |
| FR33 | The system shall provide role-based dashboards that allow users to track authorized decisions, search and filter decisions by date and status, and view relevant statistics on decisions, statuses, and detected issues. | High |
| FR34 | The system shall notify relevant users of decision status changes through in-app notifications and organizational email. | High |
| FR35 | The system shall record authentication attempts, user management activities, decision activities, review actions, and configuration changes, including the responsible user when identifiable, action type, date, and time. It shall allow the Configuration Administrator to view, search, and filter audit logs while preventing all users from directly modifying or deleting them. | High |
