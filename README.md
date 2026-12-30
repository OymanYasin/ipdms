# Intelligent Personal Document Management System (IPDMS)

Automated email classification, document processing, and information
extraction using local AI and Robotic Process Automation (RPA).

## Project Overview

IPDMS is a personal document management and automation system designed
to streamline the processing, organization, and retrieval of personal
documents.

The project combines robotic process automation, AI-assisted document
processing, REST API integrations, and structured data management
within a modular architecture.

## Project Status

**Current phase:** Project Initialization

The project is under active development and has not yet reached
its minimum viable product (MVP).

All features, architectural components, and technologies described
below are planned unless explicitly stated otherwise.

## Motivation and Objectives

Personal documents such as invoices, contracts, insurance policies,
and administrative correspondence are often distributed across
different systems and communication channels.

Manual processing requires time and effort and increases the risk
of overlooking relevant information and deadlines.

IPDMS aims to address these challenges by:

- Automating repetitive document processing workflows.
- Extracting structured information from unstructured documents.
- Centralizing document archiving and information retrieval.
- Supporting the identification of deadlines and financial obligations.
- Reducing unnecessary external processing of sensitive information.
- Providing maintainable, reliable, and traceable automation workflows.

## Project Scope

### In Scope

- Email and attachment processing.
- UI-based and API-based automation.
- OCR and AI-assisted document processing.
- Document classification and information extraction.
- Data validation and duplicate detection.
- Document archiving and structured data persistence.
- Dashboard-based information visualization.
- Business process and decision modeling.
- Testing, monitoring, and exception handling.

### Out of Scope

- Autonomous financial transactions.
- Automatic contract cancellation.
- Automatic deletion of original documents.
- Production integration with banking systems.
- Commercial multi-tenant deployment.

## Planned Features

| Feature | Description |
| --- | --- |
| Email Processing | Retrieve and classify relevant emails and attachments. |
| Document Processing | Extract text from digital and scanned documents. |
| AI Classification | Identify document categories using local AI models. |
| Information Extraction | Extract relevant dates, amounts, deadlines, and metadata. |
| Data Validation | Validate extracted information and detect duplicates. |
| Document Archiving | Archive documents through a document management API. |
| Data Persistence | Store structured information and processing states. |
| Dashboard | Visualize extracted information and relevant deadlines. |
| UI Automation | Automate interactions with a controlled demonstration portal. |
| Workflow Orchestration | Coordinate and monitor automation workflows. |
| Exception Handling | Handle failures and support controlled recovery. |

## Conceptual Architecture

The planned architecture separates automation, document processing,
data management, and presentation into distinct components.

```mermaid
flowchart TD
    A["Email / Gmail API"] --> C["Automation Layer"]
    B["Demo Portal / UI"] --> C
    C --> D["Document Processing Backend"]
    D --> E["OCR and Local AI"]
    E --> F["Validation and Business Rules"]
    F --> G["Document Archive"]
    F --> H["Structured Data Storage"]
    H --> I["Dashboard"]
```

Workflow orchestration, logging, monitoring, and exception handling
are cross-cutting concerns.

The architecture is conceptual and will evolve based on technical
validation and implementation requirements.

## Planned Technology Stack

| Category | Technology |
| --- | --- |
| RPA | UiPath Studio, REFramework |
| Orchestration | UiPath Orchestrator |
| Backend | Python, FastAPI |
| Local AI | Ollama |
| OCR | Tesseract |
| Document Management | Paperless-ngx |
| Database | PostgreSQL |
| Dashboard | Streamlit |
| Email Integration | Gmail API |
| Infrastructure | Docker, Docker Compose |
| Process Modeling | BPMN 2.0, DMN, Camunda Modeler |
| API Testing | Postman |
| Code Quality and Testing | Ruff, Pytest |
| Version Control | Git, GitHub |
| Continuous Integration | GitHub Actions |

Technology choices are subject to technical feasibility,
compatibility, licensing, and security requirements.

## Development Workflow

The project follows an issue-driven development approach based
on GitHub Flow.

- GitHub Issues for requirements and task management.
- Dedicated development branches for individual changes.
- Conventional Commits for consistent commit messages.
- Pull requests for change review and integration.
- Incremental implementation and automated testing.
- Version-controlled technical documentation.

Development follows established software engineering principles,
including KISS, YAGNI, DRY, and SOLID where applicable.

## Security and Privacy

IPDMS is designed to process potentially sensitive personal
information.

The planned security and privacy measures include:

- Local document and AI processing where feasible.
- Separation of source code and personal runtime data.
- Secure handling of credentials and access tokens.
- Least-privilege access permissions.
- Exclusion of sensitive information from version control.
- Synthetic documents for public demonstrations and testing.
- Validation and human review of critical extraction results.
- Avoidance of sensitive document content in external logs.

External services require separate privacy and security evaluation.

## Roadmap

| Milestone | Status |
| --- | --- |
| M1 - Project Initialization and RPA Foundations | In Progress |
| M2 - Email and Document Ingestion | Planned |
| M3 - Backend and AI-Assisted Document Processing | Planned |
| M4 - Document Archiving and MVP Integration | Planned |
| M5 - Workflow Orchestration and REFramework | Planned |
| M6 - Dashboard and Information Visualization | Planned |
| M7 - Testing, Evaluation, and Reliability | Planned |
| M8 - Deployment, Documentation, and Final Review | Planned |

The roadmap will be refined as the project progresses.

## License

No open-source license has been granted.

All rights are reserved, subject to applicable law and GitHub's
Terms of Service.

Third-party components remain subject to their respective licenses.