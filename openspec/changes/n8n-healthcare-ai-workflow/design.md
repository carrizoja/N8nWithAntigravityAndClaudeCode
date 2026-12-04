## Context

This design covers a greenfield n8n workflow for a healthcare/biotech automation use case — specifically, an AI-powered lab result analysis pipeline. The workflow must be implemented entirely within the local n8n instance (`http://localhost:5678/`) using available n8n nodes, LangChain integrations, and external APIs (OpenAI, vector DB, LlamaCloud, Google Docs).

The system has no existing codebase to migrate from. All credentials must be configured manually in n8n before deployment. The academic deliverable (Google Docs report) must be accessible via public URL.

**Stakeholders**: Student delivering the final project, academic evaluator reviewing the URL.

## Goals / Non-Goals

**Goals:**
- Deploy a functional n8n workflow that demonstrates all 7 required patterns: REST/webhooks, fallbacks, observability, RAG, multimodality, HITL, and self-improving loops
- Auto-generate a structured Google Docs report as the final deliverable
- Validate and autofix the workflow before deployment
- Produce reproducible, documented artifacts that can be evaluated via URL

**Non-Goals:**
- Production HIPAA compliance (this is an academic demonstration)
- Real patient data (synthetic/mock data only)
- Multi-tenant deployment or cloud hosting of n8n itself
- Building a custom vector database from scratch (use managed service or n8n built-in)

## Decisions

### D1: Workflow Trigger — Webhook over Schedule
**Decision**: Use `n8n-nodes-base.webhook` as the entry point, not a cron schedule.
**Rationale**: The requirements explicitly call for webhooks and real-time event handling. A webhook simulates lab result notification arrival, which is the realistic healthcare trigger. Schedule triggers are secondary for the self-improving loop only.
**Alternative considered**: Manual trigger for demo simplicity — rejected because it doesn't demonstrate the webhook capability.

### D2: RAG Implementation — LangChain Vector Store + OpenAI
**Decision**: Use `@n8n/n8n-nodes-langchain.agent` with a vector store tool node backed by Supabase pgvector or in-memory vector store for RAG.
**Rationale**: n8n's LangChain integration is the most native path. OpenAI embeddings + vector retrieval is a well-validated RAG stack. Using Supabase avoids standing up a separate Pinecone account.
**Alternative considered**: Custom HTTP nodes calling Pinecone directly — rejected because LangChain nodes provide better error handling and are easier to validate.

### D3: Multimodal Processing — LlamaCloud HTTP Integration
**Decision**: Use `n8n-nodes-base.httpRequest` to call LlamaCloud's parsing API for PDF/image extraction, then pass results to the LangChain agent.
**Rationale**: LlamaCloud is explicitly named in the requirements. There is no native n8n LlamaCloud node, so HTTP integration is the correct approach.
**Alternative considered**: Using n8n's built-in PDF extract (if available) — kept as fallback but LlamaCloud provides richer multimodal results.

### D4: HITL — Wait Node + Email/Form Approval
**Decision**: Use `n8n-nodes-base.wait` (resume on webhook) combined with a notification step (email or Telegram) to pause execution pending human approval.
**Rationale**: n8n's Wait node is the native HITL mechanism. The resume webhook gives humans a URL to approve/reject. This avoids external orchestration tools.
**Alternative considered**: Form Trigger for direct in-browser approval — included as enhancement after core wait node.

### D5: Observability — Structured Logging via Set + HTTP to Logging Endpoint
**Decision**: After each major node, insert a `n8n-nodes-base.set` node to capture execution metadata (timestamp, latency, node name, status), then send to a local logging endpoint or append to a Google Sheet.
**Rationale**: n8n doesn't have native distributed tracing. Structured Set nodes + Google Sheets logging is reproducible and auditable, satisfying the observability requirement without external infrastructure.
**Alternative considered**: External Grafana/Prometheus — too complex for a local academic demo.

### D6: Self-Improving Loop — Scheduled Evaluation Subworkflow
**Decision**: A secondary `n8n-nodes-base.scheduleTrigger` workflow reads recent execution logs, scores outputs with an LLM evaluator prompt, and uses `n8n_update_partial_workflow` to adjust prompt parameters if quality drops below threshold.
**Rationale**: This cleanly separates the main pipeline from the evaluation loop, matching the "auto-improving" pattern. The LLM-as-judge evaluation is industry standard.
**Alternative considered**: Inline self-evaluation after each run — creates circular dependency risk.

### D7: Google Docs Output — Google Docs Node
**Decision**: Use `n8n-nodes-base.googleDocs` to create and populate the final report document. Structure is prepopulated from a template with dynamic content inserted via n8n expressions.
**Rationale**: Google Docs is explicitly required by the assignment. n8n has a native Google Docs node. The resulting URL satisfies the "accessible via URL" requirement.

## Risks / Trade-offs

- **LlamaCloud API key unavailable** → Mitigation: Fall back to n8n's built-in text extraction or a mock HTTP response node for demo purposes.
- **Vector DB setup complexity** → Mitigation: Use n8n's in-memory vector store node first; upgrade to Supabase if persistence is needed.
- **HITL wait timeout** → Mitigation: Set a maximum wait of 24h with automatic fallback to "auto-approve" path via IF node checking timeout flag.
- **Google Docs API quota** → Mitigation: Create document once; update sections incrementally rather than recreating on each run.
- **Workflow size/complexity** → Mitigation: Split into 2–3 subworkflows (main pipeline, evaluation loop, docs generator) connected via `n8n-nodes-base.executeWorkflow`.

## Migration Plan

1. Configure credentials in n8n (OpenAI, Google OAuth, LlamaCloud, vector DB)
2. Deploy main pipeline workflow via `n8n_create_workflow`
3. Deploy evaluation loop subworkflow
4. Deploy docs generator subworkflow
5. Validate all workflows with `n8n_validate_workflow` + `n8n_autofix_workflow`
6. Test with `n8n_test_workflow` using mock lab result payload
7. Trigger docs generation to produce the Google Docs URL
8. Share URL as academic deliverable

**Rollback**: Deactivate workflows in n8n UI; no database migrations to reverse.

## Open Questions

- Which vector DB is available/configured in the local environment? (Supabase vs. in-memory)
- Is a real LlamaCloud API key available, or should we mock the parsing step?
- Should the HITL approval use email (Gmail node) or a form trigger URL?
