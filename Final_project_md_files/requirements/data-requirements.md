### D.1.3 Data Requirements

The ITISAQ system uses decision drafts, organizational data, and reference documents to check authorization, detect potential conflicts, and support administrative review.

#### Inputs

- User accounts, roles, and access permissions.
- Decision drafts with the issuing authority, scope, and effective dates.
- Organizational structure, authority rules, and configuration settings.
- Regulations, internal policies, and previous decisions.

#### Outputs

- Authorization and scope check results.
- Analysis findings and supporting reference passages, including any information gaps.
- Review outcomes and current decision status.

#### Storage Needs

The system stores user records, decisions, reference documents, organizational configuration, the latest analysis results, review records, and audit logs locally. It also maintains a local search index for reference retrieval.

#### Data Volume

Storage needs depend on the number and size of draft and reference documents. The required capacity will be estimated during testing.

#### Data Formats

| Data Format | Purpose |
|---|---|
| Plain Text | Direct entry of decision drafts and text extracted from documents. |
| PDF (.pdf) | Decision drafts, reference documents, and organizational documents. |
| Word (.docx) | Decision drafts, reference documents, and organizational documents. |
| Images (PNG, JPG, JPEG) | Organizational document images for text extraction. |
| JSON (.json) | Organizational structures, authority rules, and system configuration. |
