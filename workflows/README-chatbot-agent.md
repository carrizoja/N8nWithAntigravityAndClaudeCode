# Simple Chatbot Agent

**n8n Workflow ID:** `w5cEp5YOgEZmo8rH`
**Status:** Inactive (must be activated before use)
**Nodes:** 5
**LLM:** GPT-4o-mini (OpenAI)

---

## Overview

A conversational AI chatbot accessible via n8n's built-in web chat interface. The agent maintains memory across the conversation and can search Wikipedia in real time to answer factual questions about people, places, history, science, and events.

### What it does
- Accepts user messages through a hosted chat UI (no external frontend required)
- Remembers the last 10 messages per session (window memory)
- Autonomously decides when to call the Wikipedia tool based on the question
- Returns synthesized answers combining its own knowledge and Wikipedia results

---

## Architecture

```
[Chat Trigger]  ─── main ──→  [AI Agent]
                                   ↑ ai_languageModel
                              [OpenAI Chat Model — gpt-4o-mini]
                                   ↑ ai_memory
                              [Simple Memory — Window Buffer]
                                   ↑ ai_tool
                              [Wikipedia Tool]
```

All sub-nodes (OpenAI, Memory, Wikipedia) connect to the AI Agent via LangChain ports, not the main data flow. This is expected behavior — the "not reachable from trigger" warnings in the validator are normal.

---

## Node Configurations

### 1. Chat Trigger
| Property | Value |
|----------|-------|
| **Type** | `@n8n/n8n-nodes-langchain.chatTrigger` |
| **Version** | 1.4 |
| **Mode** | `hostedChat` |
| **Public** | `true` |
| **Title** | AI Assistant |
| **Initial message** | "Hi! I'm your AI assistant. Ask me anything — I can search Wikipedia for information." |

**Notes:**
- `public: true` means the chat is accessible without n8n login
- The chat UI is available at `http://localhost:5678/webhook/{path}/chat` when the workflow is active
- Change `public: false` if you want to restrict access to authenticated n8n users

---

### 2. AI Agent
| Property | Value |
|----------|-------|
| **Type** | `@n8n/n8n-nodes-langchain.agent` |
| **Version** | 3.1 |
| **Prompt Type** | `auto` (reads from Chat Trigger automatically) |
| **System Message** | "You are a helpful AI assistant. You can search Wikipedia to answer questions about facts, history, science, and more. Always be concise and accurate." |

**Notes:**
- `promptType: "auto"` means the agent automatically reads the user's message from the connected Chat Trigger — no manual prompt mapping needed
- The system message defines the agent's persona and capabilities
- The agent decides autonomously whether to use Wikipedia based on the question

---

### 3. OpenAI Chat Model
| Property | Value |
|----------|-------|
| **Type** | `@n8n/n8n-nodes-langchain.lmChatOpenAi` |
| **Version** | 1.3 |
| **Model** | `gpt-4o-mini` |
| **Responses API** | `false` (uses Chat Completions API) |
| **Connection** | `ai_languageModel` port on AI Agent |

**Notes:**
- `gpt-4o-mini` is recommended for this use case: fast, cheap, and capable enough for Q&A + tool use
- To use a more powerful model, change the value to `gpt-4o` or `gpt-4-turbo`
- `responsesApiEnabled: false` ensures compatibility across all n8n versions

---

### 4. Simple Memory (Window Buffer)
| Property | Value |
|----------|-------|
| **Type** | `@n8n/n8n-nodes-langchain.memoryBufferWindow` |
| **Version** | 1.3 |
| **Context Window Length** | `10` messages |
| **Session ID Type** | `fromInput` (uses session ID from Chat Trigger) |
| **Connection** | `ai_memory` port on AI Agent |

**Notes:**
- Memory is stored in n8n's execution context — it's cleared when n8n restarts
- `contextWindowLength: 10` keeps the last 10 messages (5 turns). Increase for longer conversations
- `fromInput` means each browser session gets its own conversation history
- For persistent memory across restarts, replace with a Redis Memory or Postgres Memory node

---

### 5. Wikipedia Tool
| Property | Value |
|----------|-------|
| **Type** | `@n8n/n8n-nodes-langchain.toolWikipedia` |
| **Version** | 1 |
| **Tool Description** | "Search Wikipedia for information about people, places, history, science, events, and general knowledge. Use this when the user asks factual questions." |
| **Connection** | `ai_tool` port on AI Agent |

**Notes:**
- No credentials required
- The `toolDescription` is critical — it tells the agent WHEN to use this tool. A poor description = the tool gets ignored or misused
- Wikipedia returns article summaries, not full articles

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| n8n instance | Self-hosted or cloud, running at `http://localhost:5678` |
| OpenAI API key | Required for GPT-4o-mini |

---

## Setup Instructions

1. **Open the workflow** in n8n UI at `http://localhost:5678`
2. **Assign credentials:**
   - Click the `OpenAI Chat Model` node
   - Under "Credential for OpenAI API", select or create your OpenAI API credential
3. **Activate the workflow** — toggle the switch in the top-right to **Active**
4. **Open the chat** — click the `Chat Trigger` node → click **"Open chat"** or copy the chat URL

---

## Usage

1. Type any question in the chat box
2. The agent responds using its training knowledge
3. For factual questions (e.g., "What is quantum computing?", "Who is Marie Curie?"), the agent will automatically search Wikipedia
4. Follow-up questions maintain context from previous messages in the session

### Example Conversations

**Factual Q&A with Wikipedia:**
```
User: What is the Large Hadron Collider?
Agent: [searches Wikipedia] The Large Hadron Collider (LHC) is the world's largest and most powerful particle accelerator...

User: Where exactly is it located?
Agent: [uses memory of previous message] The LHC is located at CERN, near Geneva, Switzerland...
```

**General conversation:**
```
User: Can you help me write a haiku about programming?
Agent: [uses own knowledge, no Wikipedia needed]
  Code flows like water,
  Bugs hide in logic's deep folds,
  Compile, run, and hope.
```

---

## Customization

### Change the AI model
In the `OpenAI Chat Model` node, update the `model` field:
- `gpt-4o-mini` — Fast and cheap (default)
- `gpt-4o` — More capable, higher cost
- `gpt-4-turbo` — Good balance of speed and capability

### Add more tools
Connect additional tool nodes to the `ai_tool` port of the AI Agent:
- **Calculator** — `n8n-nodes-base.calculatorTool`
- **Web search** — HTTP Request to a search API
- **Custom APIs** — Use `n8n-nodes-base.httpRequestTool`

### Increase memory window
In the `Simple Memory` node, increase `contextWindowLength` from `10` to `20` or `30` for longer conversations.

### Restrict chat access
In the `Chat Trigger` node, set `public: false` to require n8n user authentication.

### Add a system prompt
Update `systemMessage` in the `AI Agent` node to give the bot a specific persona:
```
You are Alex, a customer support agent for Acme Corp.
You help customers with product questions, returns, and troubleshooting.
Always be polite and escalate to a human if you cannot resolve the issue.
```

---

## Cost Estimate

| Usage | Approximate Cost |
|-------|-----------------|
| 100 messages/day (gpt-4o-mini) | ~$0.01–0.05/day |
| 100 messages/day (gpt-4o) | ~$0.10–0.50/day |

Wikipedia tool calls are free.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Chat UI shows error | Check that the workflow is **Active** |
| Agent ignores Wikipedia | Review the `toolDescription` — make it more explicit |
| Memory not persisting | Expected — window memory is session-based. Use Redis Memory for persistence |
| OpenAI rate limit errors | Upgrade OpenAI tier or reduce `contextWindowLength` |
| "Not reachable from trigger" warnings | Normal for LangChain sub-nodes — safely ignore |

---

## Known Limitations

- **Memory is non-persistent** — clears on n8n restart. Use a database-backed memory node for production
- **Wikipedia only** — the agent cannot browse arbitrary URLs or search Google
- **Single language** — responds in the language of the question, but Wikipedia search is primarily English
- **No file uploads** — the chat UI does not support file attachments in this configuration
