## ADDED Requirements

### Requirement: Receive lab result events via HTTP webhook
The workflow SHALL expose an HTTP POST webhook endpoint that receives lab result notification payloads from external systems (hospital LIS, lab instruments, or test clients). The webhook SHALL parse the incoming JSON body and make all fields available to downstream nodes.

#### Scenario: Valid lab result payload received
- **WHEN** an HTTP POST request is sent to the workflow webhook URL with a JSON body containing `patientId`, `testType`, `result`, and `timestamp`
- **THEN** the workflow SHALL activate, extract those fields, and pass them to the processing pipeline

#### Scenario: Missing required fields
- **WHEN** an HTTP POST is received with an incomplete payload (missing `result` or `patientId`)
- **THEN** the workflow SHALL respond with HTTP 400 and an error message, and SHALL NOT proceed to downstream nodes

#### Scenario: Webhook authentication
- **WHEN** a request arrives without the expected `x-webhook-secret` header matching the configured secret
- **THEN** the workflow SHALL reject the request with HTTP 401 and log the unauthorized attempt

### Requirement: Immediate webhook acknowledgment
The workflow SHALL respond to the incoming webhook within 2 seconds with HTTP 200 and a JSON body `{"status": "received", "executionId": "<n8n-execution-id>"}` before continuing async processing.

#### Scenario: Acknowledgment before long processing
- **WHEN** the webhook is received and validated
- **THEN** the workflow SHALL immediately return HTTP 200 and proceed with async pipeline execution
