## ADDED Requirements

### Requirement: Automated LLM output quality evaluation
The system SHALL implement a secondary evaluation subworkflow triggered on a schedule (e.g., daily or every 6 hours). This subworkflow SHALL read the last N execution logs, retrieve the LLM outputs, and score them using an LLM-as-judge prompt for accuracy, completeness, and clinical relevance.

#### Scenario: Quality evaluation runs successfully
- **WHEN** the scheduled evaluation trigger fires
- **THEN** the subworkflow SHALL retrieve the last 10 execution records, call the evaluator LLM with each output, and record a numeric quality score (0–10) per execution

#### Scenario: Quality scores recorded
- **WHEN** evaluation scores are computed
- **THEN** they SHALL be written back to the observability Google Sheet under the `llmScore` column for each corresponding `executionId`

### Requirement: Automatic parameter adjustment on quality degradation
The system SHALL compare the average quality score of recent executions against a configured threshold (default: 7.0). If the average falls below the threshold, the system SHALL automatically update the main pipeline's LLM prompt parameters (e.g., temperature reduction, context window expansion) using `n8n_update_partial_workflow`.

#### Scenario: Quality below threshold triggers adjustment
- **WHEN** the rolling average score of the last 10 executions drops below 7.0
- **THEN** the evaluation subworkflow SHALL call `n8n_update_partial_workflow` to reduce the LLM temperature by 0.1 (minimum 0.0) and log the adjustment with before/after values

#### Scenario: Quality above threshold — no change
- **WHEN** the rolling average score is >= 7.0
- **THEN** no parameter changes SHALL be made, and the evaluation SHALL log `qualityOk: true`

### Requirement: Adjustment audit trail
Every automatic parameter adjustment SHALL be logged with the trigger reason (score below threshold), the parameter changed, the old value, the new value, and the timestamp.

#### Scenario: Adjustment logged
- **WHEN** a parameter is automatically adjusted
- **THEN** a log entry SHALL be written to the observability store and a notification SHALL be sent to the system operator
