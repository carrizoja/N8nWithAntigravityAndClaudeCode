## 1. Prerequisites & Credentials

- [x] 1.1 Verify n8n instance is running at `http://localhost:5678/` and API key is valid
- [x] 1.2 Configure OpenAI API key credential in n8n (for LLM and embeddings)
- [x] 1.3 Configure Google OAuth2 credential in n8n (for Google Sheets — `ZycNzfi2hHLMZ6Pt`)
- [ ] 1.3b Configure Google OAuth2 credential in n8n (for Google Docs — `googleDocsOAuth2Api` — NOT YET CREATED)
- [x] 1.4 Configure LlamaCloud API key credential in n8n (HTTP header auth — placeholder `REPLACE_WITH_LLAMACLOUD_API_KEY` in workflow)
- [x] 1.5 Set up vector store (n8n in-memory vector store, memoryKey: `medical_knowledge_base`)
- [ ] 1.6 Create a Google Sheet "ObservabilityLog" with columns: executionId, patientId, testType, result, timestamp, finalStatus, hitlTriggered, hitlDecision, llmOutput, ragUsed, interpretation, summary, startTime — then replace `REPLACE_WITH_OBSERVABILITY_SHEET_ID` in workflows 2, 3, 4

## 2. Knowledge Base Population Subworkflow

- [x] 2.1 Create a manual-trigger subworkflow for document ingestion (ID: `lFEjkJFXSE1AJ2zD`)
- [x] 2.2 Add HTTP Request node to accept document URL or file reference as input (Code node with 3 embedded medical docs)
- [x] 2.3 Add LlamaCloud HTTP Request node to parse and extract text from the document
- [x] 2.4 Add LangChain Document Splitter node (chunk size 500 tokens, overlap 50)
- [x] 2.5 Add LangChain Embeddings node (OpenAI text-embedding-3-small)
- [x] 2.6 Add Vector Store Insert node to index embeddings in the configured vector store
- [x] 2.7 Validate and deploy the ingestion subworkflow (VALID, deployed)
- [ ] 2.8 Run the ingestion subworkflow manually to load the 3 sample medical documents

## 3. Main Healthcare Pipeline Workflow

- [x] 3.1 Create the main workflow with a Webhook trigger node (POST method, path: `/lab-result`) (ID: `0EQrPNkAyXmJavpV`)
- [x] 3.2 Add an IF node to validate required fields (`patientId`, `testType`, `result`, `timestamp`); route invalid payloads to Respond to Webhook node with HTTP 400
- [x] 3.3 Add Respond to Webhook node (HTTP 200, body: `{"status":"received","executionId":"..."}`) immediately after validation
- [x] 3.4 Add Set node to capture stage log entry (webhook-received stage)
- [x] 3.5 Add HTTP Request node to call LlamaCloud for PDF/image parsing if `documentUrl` is present; continueOnFail for fallback
- [x] 3.6 Add Set node to normalize multimodal output into `combinedContext` field
- [x] 3.7 Add Set node to capture stage log (multimodal-processor stage)
- [x] 3.8 Add LangChain Vector Store Retrieve node (Medical Knowledge Base Tool + Medical KB Tool wrapper)
- [x] 3.9 Add IF node to check if vector store returned results; set `ragUsed` flag accordingly
- [x] 3.10 Add Set node to capture stage log (rag-retrieval stage)
- [x] 3.11 Add LangChain Agent node (OpenAI model) with system prompt for clinical summary generation
- [x] 3.12 Configure LLM agent with explicit parameters: model `gpt-4o-mini`, temperature `0.3`, maxTokens `1000`
- [x] 3.13 Add fallback-resilience via `continueOnFail` on LlamaCloud node and Code node error defaults
- [x] 3.14 Add Set node to capture stage log (llm-call stage)
- [x] 3.15 Add IF node to check `criticalFlag` from LLM output: route `true` to HITL Wait path, `false` to direct output path
- [x] 3.16 Add Gmail notification node to alert human reviewer with LLM summary and resume webhook URL
- [x] 3.17 Add Wait node configured to resume on webhook call, with 24-hour timeout
- [x] 3.18 Add IF node after Wait resume: check `approved` field; route `true` to output, `false` to override/log path
- [x] 3.19 Add Set node for override path to log `overrideNote` and reviewer action
- [x] 3.20 Add Set node to capture stage log (hitl-decision stage)
- [x] 3.21 Add Google Sheets Append Row node to write the complete stage log entry to the observability sheet
- [x] 3.22 Add Set node to calculate total pipeline duration and SLA breach flag
- [x] 3.23 Validate the main workflow — VALID (0 errors, 28 warnings)
- [x] 3.24 Deploy the main workflow to n8n

## 4. Self-Improving Evaluation Subworkflow

- [x] 4.1 Create a Schedule Trigger subworkflow (every 6 hours) (ID: `FPGpzDqaYe4QPH3t`)
- [x] 4.2 Add Google Sheets Read node to retrieve the last 10 execution log rows
- [x] 4.3 Add Code node to extract `llmOutput` and `executionId` for each row
- [x] 4.4 Add LangChain LLM node with evaluator prompt: score each LLM output 0–10
- [x] 4.5 Add Code node to calculate the rolling average quality score
- [x] 4.6 Add IF node: if average < 7.0, route to adjustment branch; else route to log-only branch
- [x] 4.7 Add Gmail notification for quality degradation alert (adjustment branch)
- [ ] 4.8 Add Google Sheets Update Row node to write `llmScore` back to each execution row
- [x] 4.9 Add Set node to log adjustment audit trail with before/after temperature values
- [x] 4.10 Validate and deploy the evaluation subworkflow (VALID, deployed)

## 5. Google Docs Report Generator Subworkflow

- [x] 5.1 Create a manual-trigger subworkflow for document generation (ID: `PBnDyx05KFb2sczU`)
- [x] 5.2 Add Google Docs Create node to create a new document titled "Proyecto Final Integrador — Healthcare AI Automation Pipeline"
- [x] 5.3–5.9 Add Google Docs Update nodes for all 7 sections (Introducción, Arquitectura, Componentes, Capturas, Justificación, Despliegue, Conclusiones)
- [x] 5.10 Add Set node to capture the Google Docs URL from the Create node output
- [x] 5.11 Add Google Sheets Append Row node to log the `googleDocsUrl` to the observability sheet
- [x] 5.12 Validate and deploy the docs generator subworkflow (VALID, deployed)
- [ ] 5.13 Trigger the docs generator and confirm the Google Doc is publicly accessible via share link (requires Google Docs credential — see 1.3b)

## 6. End-to-End Testing & Validation

- [ ] 6.1 Run `n8n_test_workflow` on the main pipeline with a mock lab result payload (normal case)
- [ ] 6.2 Run `n8n_test_workflow` with a critical result payload to test HITL pause and notification
- [ ] 6.3 Manually simulate HITL approval and rejection via the resume webhook URL
- [ ] 6.4 Verify observability logs appear correctly in the Google Sheet
- [ ] 6.5 Trigger the evaluation subworkflow and confirm quality scores are recorded
- [ ] 6.6 Confirm the self-improving adjustment triggers when a test score below 7.0 is injected
- [ ] 6.7 Test LlamaCloud fallback by temporarily using an invalid API key and verifying graceful degradation
- [ ] 6.8 Review all `n8n_executions` logs for errors and fix any remaining issues

## 7. Academic Deliverable Finalization

- [ ] 7.1 Export all n8n workflows as JSON files and upload to a publicly accessible location (Google Drive or GitHub)
- [ ] 7.2 Take screenshots of the n8n workflow canvas, execution logs, and Google Sheet observability dashboard
- [ ] 7.3 Add all screenshot links and artifact URLs to Section 4 of the Google Docs report
- [ ] 7.4 Add at least 3 architecture diagrams to the Google Docs (can be Mermaid text diagrams or images)
- [ ] 7.5 Set the Google Docs document sharing to "Anyone with the link can view"
- [ ] 7.6 Verify the final document has at least 10 pages of content covering all 7 required sections
- [ ] 7.7 Copy the Google Docs URL for submission as the academic deliverable
