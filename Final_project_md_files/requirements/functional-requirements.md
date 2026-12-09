# Section D: Requirements & Final Design

## D.1 Detailed Requirements

### D.1.1 Functional Requirements (FR)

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
