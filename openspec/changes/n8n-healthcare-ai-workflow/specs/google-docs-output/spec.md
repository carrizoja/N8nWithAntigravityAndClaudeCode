## ADDED Requirements

### Requirement: Generate a structured technical report in Google Docs
The system SHALL create (or update) a Google Docs document containing the complete technical documentation of the n8n workflow. The document SHALL be created using the `n8n-nodes-base.googleDocs` node with Google OAuth credentials. The document SHALL be publicly accessible via shareable link.

#### Scenario: Document created successfully
- **WHEN** the docs-generator subworkflow is triggered
- **THEN** a Google Docs document SHALL be created with the title "Proyecto Final Integrador — Healthcare AI Automation Pipeline" and the body populated with all required sections

#### Scenario: Document already exists — update instead of duplicate
- **WHEN** a document ID is stored from a previous run
- **THEN** the system SHALL update the existing document rather than creating a new one, overwriting section content while preserving the document URL

### Requirement: Document content sections
The Google Docs document SHALL contain ALL of the following sections, each as a clearly labeled heading:
1. **Introducción y contexto del caso de uso** — Healthcare automation context and motivation
2. **Arquitectura del flujo con diagramas** — Architecture description with embedded diagram descriptions (text-based Mermaid or image links)
3. **Descripción de componentes clave** — Detailed description of APIs, RAG, multimodality, HITL, observability
4. **Capturas y enlaces a artefactos** — Links to n8n workflow JSON exports, Google Sheets log, and execution screenshots
5. **Justificación de decisiones de diseño** — Security, privacy, and metrics justification
6. **Plan de despliegue y monitoreo** — Step-by-step deployment plan and production monitoring policies
7. **Conclusiones y aprendizajes** — Summary of lessons learned

#### Scenario: All 7 sections present
- **WHEN** the document generation completes
- **THEN** the document SHALL contain all 7 section headings with non-empty content under each

#### Scenario: Minimum length requirement
- **WHEN** the document is finalized
- **THEN** the document SHALL contain at least 10 pages of content (approximately 5,000+ words) and reference at least 3 diagrams and 2 reproducible artifact links

### Requirement: Document URL captured and stored
After document creation, the system SHALL store the Google Docs URL in an n8n workflow variable and log it to the observability store for easy retrieval.

#### Scenario: URL stored after creation
- **WHEN** the Google Docs node successfully creates the document
- **THEN** the document URL SHALL be saved as `googleDocsUrl` in the execution output and written to the Google Sheet log
