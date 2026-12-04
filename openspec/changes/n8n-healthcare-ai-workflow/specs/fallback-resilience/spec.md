## ADDED Requirements

### Requirement: Retry policy for external API calls
The system SHALL implement automatic retry logic for all external API calls (LLM, vector DB, LlamaCloud, Google Docs). Retries SHALL follow an exponential backoff policy: first retry after 2 seconds, second after 8 seconds, third after 30 seconds. After 3 failed retries, the system SHALL route to the error handling branch.

#### Scenario: Transient API failure recovers on retry
- **WHEN** an external API call fails with a 5xx error or timeout
- **THEN** the system SHALL wait the configured backoff interval and retry the call up to 3 times before escalating

#### Scenario: All retries exhausted
- **WHEN** all 3 retries fail
- **THEN** the system SHALL log the final error with all retry attempt details and route execution to the error handler node

### Requirement: Graceful degradation when services are unavailable
The system SHALL define fallback behaviors for each critical external dependency:
- **LLM unavailable**: Return a structured placeholder response indicating AI analysis is temporarily unavailable
- **Vector DB unavailable**: Proceed without RAG context, marking `ragUsed: false` in the output
- **LlamaCloud unavailable**: Skip multimodal parsing, use text-only input
- **Google Docs unavailable**: Cache the document content locally (n8n variable) and retry creation later

#### Scenario: LLM service down — graceful degradation
- **WHEN** the LLM API is unreachable after retries
- **THEN** the workflow SHALL produce an output with `aiSummary: null`, `degraded: true`, and SHALL trigger HITL review for all cases regardless of criticality threshold

#### Scenario: Vector DB down — RAG skipped
- **WHEN** the vector store returns a connection error
- **THEN** the system SHALL proceed with the LLM call using only the raw webhook payload as context, with `ragUsed: false` logged

### Requirement: Circuit breaker for repeated failures
The system SHALL track consecutive failures per external service. After 5 consecutive failures to a given service within a 1-hour window, the system SHALL stop calling that service and activate its fallback mode for the remainder of the hour, logging `circuitOpen: true`.

#### Scenario: Circuit breaker activates
- **WHEN** 5 consecutive calls to the LLM API fail within 60 minutes
- **THEN** the system SHALL set a flag preventing further LLM calls for 60 minutes, log the circuit open event, and send an operator alert
