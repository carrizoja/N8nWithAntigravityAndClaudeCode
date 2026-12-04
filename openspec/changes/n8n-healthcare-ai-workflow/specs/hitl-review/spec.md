## ADDED Requirements

### Requirement: Pause workflow for human review on critical findings
The system SHALL detect critical or anomalous lab results (based on configurable thresholds) and pause the workflow using n8n's Wait node, notifying a human reviewer via email or messaging channel. The workflow SHALL NOT send automated recommendations to the patient record until human approval is received.

#### Scenario: Critical result triggers HITL pause
- **WHEN** the LLM summary flags the result as `criticalFlag: true` or a value exceeds the configured danger threshold
- **THEN** the workflow SHALL pause at the Wait node and send a notification to the reviewer with a resume URL and a summary of the AI-generated recommendation

#### Scenario: Human approves recommendation
- **WHEN** the reviewer accesses the resume webhook URL and submits `approved: true`
- **THEN** the workflow SHALL resume from the Wait node and proceed to finalize and record the recommendation

#### Scenario: Human rejects and overrides recommendation
- **WHEN** the reviewer submits `approved: false` with an optional `overrideNote`
- **THEN** the workflow SHALL discard the AI recommendation, log the override with the reviewer's note, and route to a manual follow-up notification

### Requirement: HITL timeout fallback
The workflow SHALL define a maximum wait duration of 24 hours for human review. If no response is received within this period, the workflow SHALL automatically escalate via a secondary notification and log the timeout event.

#### Scenario: Timeout with no response
- **WHEN** 24 hours elapse without a reviewer response
- **THEN** the workflow SHALL send an escalation notification, log `hitlTimeout: true`, and route to the fallback path defined in fallback-resilience

### Requirement: Non-critical results bypass HITL
For results below the critical threshold, the workflow SHALL automatically proceed without human intervention, logging the decision to bypass HITL with the threshold values used.

#### Scenario: Normal result bypasses HITL
- **WHEN** the LLM summary has `criticalFlag: false` and no threshold is exceeded
- **THEN** the workflow SHALL skip the Wait node and proceed directly to the output step
