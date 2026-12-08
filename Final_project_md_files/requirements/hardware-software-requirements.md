### D.1.4 Hardware/Software Requirements

#### Deployment Environment

ITISAQ shall be developed and tested on a personal computer and designed for deployment on an on-premises server within the organization. Authorized users shall access the system through a web browser, while document processing, data storage, and AI analysis shall remain within the organization's local environment.

#### Hardware Requirements

The following table presents the estimated minimum and recommended hardware specifications for running ITISAQ.

| Component | Estimated Minimum | Estimated Recommended |
|---|---|---|
| CPU | 6-core processor | 8-core processor or higher |
| RAM | 16 GB | 32 GB or higher |
| GPU | NVIDIA GPU with 8 GB VRAM | NVIDIA GPU with 16 GB VRAM or higher |
| Storage | 256 GB SSD | 1 TB NVMe SSD |

These specifications are preliminary estimates and may vary depending on the selected language model, document sizes, data volume, and number of concurrent users. Actual requirements shall be validated during system implementation and performance testing.

#### Software Requirements

| Component | Software | Description |
|---|---|---|
| Programming Language | Python | System development and component integration. |
| LLM Runtime | Ollama | Local execution of language models. |
| Local LLM | Gemma (`gemma4:12b`) | Currently selected model, subject to change based on future evaluation results. |
| OCR | Not yet selected | A suitable OCR tool will be selected during implementation. |
| Version Control | Git and GitHub | Source code management and team collaboration. |

Specific software versions and additional tools will be determined during implementation according to compatibility and system requirements.
