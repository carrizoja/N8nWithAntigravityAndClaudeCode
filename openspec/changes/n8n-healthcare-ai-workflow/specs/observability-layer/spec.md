## ADDED Requirements

### Requirement: Structured execution logging at each pipeline stage
The system SHALL capture a structured log entry after each major processing stage (webhook received, document parsed, RAG retrieval, LLM call, HITL decision, output generated). Each log entry SHALL include: `executionId`, `stageName`, `timestamp`, `durationMs`, `status` (success/error), and relevant metadata.

#### Scenario: Successful stage logged
- **WHEN** a pipeline stage completes successfully
- **THEN** a log entry SHALL be appended to the observability store (Google Sheet or logging endpoint) within 500ms of stage completion

#### Scenario: Failed stage logged
- **WHEN** a pipeline stage throws an error
- **THEN** a log entry SHALL be recorded with `status: "error"`, the error message, and the stack trace if available

### Requirement: Latency and error rate metrics collection
The system SHALL calculate per-execution latency for the full pipeline and per-stage latency. It SHALL maintain a running count of errors per stage accessible via a summary node or Google Sheet dashboard.

#### Scenario: Pipeline completion metrics
- **WHEN** the workflow completes (success or error)
- **THEN** total execution duration SHALL be recorded and compared against the configured SLA threshold (e.g., 30 seconds)

#### Scenario: SLA breach detection
- **WHEN** total execution duration exceeds the configured SLA threshold
- **THEN** a warning log entry SHALL be created with `slaBreach: true` and the actual vs. expected duration

### Requirement: Execution history accessible for review
The observability data SHALL be stored in a format queryable by the self-improving loop. The Google Sheet SHALL have one row per execution with all key metrics, enabling trend analysis and quality scoring.

#### Scenario: Log query by the evaluation subworkflow
- **WHEN** the self-improving loop subworkflow reads the last 10 execution logs
- **THEN** it SHALL receive a structured list with `executionId`, `totalDurationMs`, `llmScore`, `hitlTriggered`, and `errorCount` for each row
