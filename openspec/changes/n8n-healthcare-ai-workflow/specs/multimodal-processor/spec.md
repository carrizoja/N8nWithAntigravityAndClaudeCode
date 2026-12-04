## ADDED Requirements

### Requirement: Parse PDF and image lab reports via LlamaCloud
The system SHALL accept PDF or image attachments included in the webhook payload (as base64 or URL reference). It SHALL call the LlamaCloud parsing API to extract structured text and structured data from those files.

#### Scenario: PDF lab report parsed successfully
- **WHEN** the webhook payload includes a `documentUrl` pointing to a PDF lab report
- **THEN** the system SHALL call LlamaCloud's parse endpoint, extract the text content and any structured tables, and pass the result to the RAG and LLM nodes

#### Scenario: Image (scan or photo) parsed
- **WHEN** the webhook payload includes a `imageUrl` pointing to a JPG or PNG medical image
- **THEN** the system SHALL call LlamaCloud's OCR/vision endpoint and extract any readable text or annotations from the image

#### Scenario: LlamaCloud API unavailable
- **WHEN** the LlamaCloud API returns an error or is unreachable
- **THEN** the system SHALL fall back to n8n's built-in text extraction (if applicable) or proceed without the parsed document, logging the failure

### Requirement: Multimodal data normalization
The system SHALL normalize extracted content from all modalities (text from webhook body, text from PDF parsing, text from image OCR) into a single unified context string before passing it to the LLM.

#### Scenario: Multiple modalities combined
- **WHEN** both a text body and a parsed PDF are available
- **THEN** the system SHALL concatenate the normalized outputs into a single `combinedContext` field, clearly delineating the source of each section

#### Scenario: Only text input available
- **WHEN** no document attachments are present in the payload
- **THEN** the system SHALL use the webhook body text only as context, with no multimodal processing step executed
