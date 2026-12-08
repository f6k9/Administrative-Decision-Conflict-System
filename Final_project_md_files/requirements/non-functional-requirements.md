### D.1.2 Non-Functional Requirements (NFR)

The following table defines the non-functional requirements of ITISAQ, covering performance, scalability, security, privacy, usability, accessibility, reliability, maintainability, testability, and analysis accuracy.

| ID | Requirement | Type |
|---|---|---|
| NFR01 | The system shall maintain acceptable response times during interface navigation, routine operations, document processing, text extraction, and AI-based decision analysis. | Performance |
| NFR02 | The system shall maintain acceptable performance when supporting concurrent users and increasing numbers of users, administrative decisions, and reference documents. | Scalability |
| NFR03 | The system shall encrypt sensitive data at rest and during transmission. | Security |
| NFR04 | The system shall enforce role-based access control across all protected functions and data and ensure data isolation between organizations when deployed in a multi-organization environment. | Security |
| NFR05 | The system shall perform document processing and AI analysis locally without transmitting organizational documents to external AI services. | Privacy |
| NFR06 | The system shall automatically terminate inactive user sessions after a configured period and protect authentication against repeated failed login attempts. | Security |
| NFR07 | The system shall provide a user-friendly, consistent, and responsive interface that adapts to different screen sizes and can be used without advanced technical knowledge. | Usability |
| NFR08 | The system shall support Arabic and English interfaces, including right-to-left (RTL) and left-to-right (LTR) text directions. | Usability |
| NFR09 | The system shall provide clear error messages, user guidance, and progress indicators during document processing and AI analysis. | Usability |
| NFR10 | The system shall support accessibility through keyboard navigation, readable text, and appropriate color contrast. | Accessibility |
| NFR11 | The system shall support regular data backups and recovery in case of data loss or system failure. | Reliability |
| NFR12 | The system shall protect stored data against corruption and unintended loss and allow users to retry failed document processing or decision analysis operations. | Reliability |
| NFR13 | The system shall use a modular architecture that supports component modification, future extensions, and local language model replacement without redesigning the entire system. | Maintainability |
| NFR14 | The system's source code and major components shall be documented, and organizational settings and validation rules shall be configurable without modifying the source code. | Maintainability |
| NFR15 | The system shall support independent testing of its major components. | Testability |
| NFR16 | The system shall achieve acceptable accuracy in detecting potential conflicts, retrieving applicable reference documents and passages, and providing supporting evidence relevant to the detected issues. | Accuracy |
| NFR17 | The system shall explicitly indicate uncertainty when available information or evidence is insufficient to reach a reliable conclusion. | Accuracy |
