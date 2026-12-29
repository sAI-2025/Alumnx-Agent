# Alumnx AI Labs – Agentic AI System Architecture



## 1. Project overview

The system has three required scopes:

1. **Knowledge-based conversational agent** – answers questions using the Alumnx AI Labs knowledge base.
2. **Resume analysis and job recommendations** – parses uploaded resumes and retrieves relevant jobs through Alumnx Jobs MCP.
3. **Analytics and feedback** – tracks question categories, sentiment, feedback, tokens, costs, and conversation-level metrics.

The central design is a controlled workflow:

**Conversation context → Guardrail → Intent/tool routing → Retrieval or job search → Validation → Response → Analytics.**

## 2. High-level architecture

```mermaid
flowchart TD
    U[User] --> UI[Chat Interface]
    UI --> CM[Conversation Manager]
    CM --> MEM[Load Recent Context]
    MEM --> GR[Guardrail Node]
    GR -->|Out of domain| FB[Predefined Fallback]
    GR -->|In domain| ROUTE[Decision / Routing Node]
    ROUTE --> ST[Semantic Tool]
    ROUTE --> BT[BMS25 Tool]
    ROUTE --> JT[Job Retrieval Tool]
    ST --> VAL[Retrieval Validation]
    BT --> VAL
    JT --> RESP[Response Builder]
    VAL -->|Relevant| RESP
    VAL -->|Not relevant| KBFB[Knowledge-base Fallback]
    RESP --> OUT[Final Answer]
    FB --> OUT
    KBFB --> OUT
    OUT --> SAVE[Save Conversation and State]
    SAVE --> OBS[Token, Cost, Sentiment and Feedback]
    OBS --> DASH[Analytics Dashboard]
```

### Main components

| Component | Responsibility |
|---|---|
| Chat interface | Accept messages and resume uploads; display responses and prior chats. |
| Conversation manager | Load and save conversation history; assign conversation and query IDs. |
| Guardrail node | Decide whether a query is within the Alumnx domain, using recent conversation context. |
| Decision node | Map the classified intent to the correct specialized tool. |
| Specialized tools | Retrieve course information, fee information, or job recommendations. |
| Validation | Check whether retrieved context actually supports the requested answer. |
| Observability | Record traces, latency, token usage, cost, feedback, and sentiment. |

---

## 3. Scope 1 – Knowledge-based conversational agent

### 3.1 Guardrail node

**Purpose:** Keep the assistant focused on Alumnx AI Labs while allowing contextual follow-up questions.

**Inputs:** Current user message and relevant recent conversation history.

**Behavior:**

- Classify whether the request is related to Alumnx AI Labs.
- Consider conversation context; a follow-up such as “What about the fees?” may depend on the previous message.
- For unrelated requests, return a short predefined out-of-domain response.
- For relevant requests, pass the query and classification to the decision node.

### 3.2 Decision node and tool routing

The decision node identifies the user's intent and selects a specialized tool. Prefer structured output, such as an intent label and required parameters, rather than allowing free-form tool selection.

```mermaid
flowchart TD
    Q[Query + Conversation Context] --> D[Decision Node]
    D --> I{Intent}
    I -->|Course, curriculum, program details| S[Semantic Tool]
    I -->|BMS25 / standard program fee| B[BMS25 Tool]
    I -->|Resume-based job search| J[Job Retrieval Tool]
    I -->|Other supported KB question| S
```

### 3.3 Semantic Tool

**Purpose:** Retrieve semantically relevant information about courses, programs, curriculum, cohorts, and organizational information.

**Implementation described:** LLM-assisted query understanding, embeddings, and Qdrant vector retrieval.

```mermaid
flowchart TD
    A[User Question] --> B[Semantic Tool]
    B --> C[Prepare Search Query]
    C --> D[Create Query Embedding]
    D --> E[Qdrant Similarity Search]
    E --> F[Top Relevant Chunks + Metadata]
    F --> G[Return Context to Agent]
```

### 3.4 BMS25 Tool

**Purpose:** Retrieve specific or keyword-oriented information such as the per-participant fee for the AI FDE Accelerator (Standard), when that information is stored in the BMS25 source.

**Implementation described:** LLM-assisted query understanding and Elasticsearch retrieval.

```mermaid
flowchart TD
    A[Fee / BMS25 Question] --> B[BMS25 Tool]
    B --> C[Identify Key Terms and Filters]
    C --> D[Elasticsearch Search]
    D --> E[Matching Records / Text]
    E --> F[Return Evidence to Agent]
```

### 3.5 Resume and job retrieval tool

**Purpose:** Find job opportunities relevant to an uploaded resume.

**Implementation described:** PDF/DOCX parsing, regex-based extraction for structured fields, LLM-assisted analysis where useful, and Alumnx Jobs MCP.

```mermaid
flowchart TD
    A[User Requests Job Recommendations] --> B{Resume Available?}
    B -->|No| C[Ask User to Upload PDF or DOCX]
    B -->|Yes| D[Parse Resume]
    D --> E[Extract Skills, Experience, Education]
    E --> F[Call Alumnx Jobs MCP]
    F --> G[Receive Matching Jobs]
    G --> H[Filter, Deduplicate and Rank]
    H --> I[Explain Match for Each Job]
    I --> J[Show Job Title and Original Portal Link]
```


### 3.6 Retrieval relevance validation and grounded response

Retrieved documents may be irrelevant or insufficient. Validate the evidence before generating an answer.

```mermaid
flowchart TD
    A[Retrieved Chunks] --> B[Relevance / Evidence Check]
    B --> C{Enough Relevant Evidence?}
    C -->|Yes| D[Generate Answer from Evidence]
    C -->|No| E[Say Information Was Not Found]
    D --> F[Final Response]
    E --> F
```

**Grounding rule:** Use the knowledge base as the primary source. If the answer is absent or unsupported, say that it could not be found in the available knowledge base. Do not fill gaps with guesses.

### 3.7 Tool-call budget and fallback

Tool calls can add latency and API cost. Apply a configurable maximum tool-call budget for each user request.

```mermaid
flowchart TD
    A[Request] --> B[Read Per-request Tool Count]
    B --> C{Budget Available?}
    C -->|Yes| D[Execute Selected Tool]
    D --> E[Increment Count]
    E --> F[Continue Workflow]
    C -->|No| G[Return Controlled Fallback]
```

Keep the counter **per request**, not as a permanent conversation-wide limit. Otherwise, long conversations may become unusable. Record the reason when the budget is reached.

---

## 4. Conversation memory and persistence

Use two distinct concepts:

- **Short-term context:** A sliding window of recent messages sent to the LLM to control prompt size.
- **Persistent history:** Store the complete conversation so a user can return to earlier sessions.

```mermaid
flowchart TD
    A[New Message] --> B[Identify User and Conversation]
    B --> C[Load Recent Messages]
    C --> D[Build Sliding-window Context]
    D --> E[Run Agent]
    E --> F[Save User Message and Assistant Response]
    F --> G[Update Conversation State]
    G --> H[(Persistent Database)]
```

Suggested conversation state fields:

| Field | Purpose |
|---|---|
| user_id | Identifies the authenticated user. |
| conversation_id | Groups messages into a conversation. |
| message_id | Identifies an individual message. |
| role and content | Stores user and assistant messages. |
| current_intent | Stores the latest classified intent. |
| selected_tool | Records which tool was executed. |
| sentiment and sentiment_source | Stores sentiment and whether it came from a human or AI. |
| token_usage and estimated_cost | Stores usage for the relevant LLM stages. |
| created_at | Supports history ordering and analytics. |

Do not delete old messages when applying a sliding window. The window controls what is sent to the model; persistent storage retains the history.

---

## 5. Token usage and cost tracking

Use usage metadata returned by the Gemini SDK/API for each model call, where available. Aggregate usage at both query and conversation levels.

Track:

- Input tokens and output tokens.
- Model and stage name.
- Number of calls and tool executions.
- Latency.
- Estimated cost.

Suggested stages include guardrail/classification, decision or query understanding, retrieval evaluation, response generation, and sentiment evaluation.

### Cost calculation

For each model and pricing tier:

```text
input_cost  = (input_tokens  / 1,000,000) * input_price_per_million
output_cost = (output_tokens / 1,000,000) * output_price_per_million
total_cost  = input_cost + output_cost
```

Use the current price for the exact model and region/account billing arrangement. Mark usage as estimated when exact token metadata is unavailable. Avoid treating retrieval/tool calls as LLM token usage unless they actually invoke a model.

---

## 6. Evaluation and observability

### 6.1 RAG evaluation with a golden dataset

Create a company-approved golden dataset containing representative questions, expected answer facts, and relevant source sections/chunks.

Test whether the system retrieves the right evidence and answers from it.

| Metric | What it measures |
|---|---|
| Retrieval precision | How much of the retrieved context is relevant. |
| Retrieval recall | Whether expected relevant evidence was retrieved. |
| Faithfulness | Whether the generated answer is supported by retrieved evidence. |
| Answer relevance | Whether the answer addresses the user's question. |

Include unanswerable questions to verify that the agent correctly says the information is not available.

### 6.2 Langfuse tracing

Use Langfuse to inspect and monitor LLM and agent execution:

- Trace each user request and its stages.
- Record model calls, prompts/responses as permitted, latency, and token usage.
- Record tool execution and errors.
- Attach evaluation scores where available.

### 6.3 Gemini Flash

Use a lightweight model for tasks where it is adequate, such as query classification, retrieval relevance checks, and sentiment inference. Choose the model based on evaluation results, not only on its lower cost.

---

## 7. Scope 3 – Analytics dashboard and user feedback

### 7.1 Data collected

For each conversation and query, record:

- Question text or a privacy-safe representation.
- Question category / intent.
- Selected tool and tool outcome.
- Response time and errors.
- Input/output tokens and estimated cost.
- Human feedback, if submitted.
- AI-evaluated sentiment, if human feedback is absent or as a separately labelled signal.

### 7.2 Human feedback and AI-evaluated sentiment

The two sources must remain separate in storage and in the dashboard.

| Feedback source | Meaning |
|---|---|
| Human Provided | The user explicitly selects Happy, Neutral, or Not Happy. |
| AI Evaluated | A model infers likely sentiment from conversation context when explicit feedback is unavailable. |

Do not present an AI prediction as if the user explicitly submitted it. Store a source field and, where useful, confidence and evaluation timestamp.

### 7.3 Analytics flow

```mermaid
flowchart TD
    A[Conversation / Query Completed] --> B[Persist Conversation Events]
    B --> C{Human Feedback Submitted?}
    C -->|Yes| D[Store Human Feedback]
    C -->|No| E[Run AI Sentiment Evaluation]
    D --> F[Analytics Store]
    E --> F
    F --> G[Dashboard]
    G --> H[Question Categories]
    G --> I[Human vs AI Sentiment]
    G --> J[User Satisfaction]
    G --> K[Tokens and Estimated Costs]
    G --> L[Conversation and Tool Analytics]
```

### 7.4 Dashboard sections

| Dashboard section | Suggested measures |
|---|---|
| Question analytics | Counts by intent/category; common questions. |
| Sentiment | Happy, Neutral, Not Happy; split by source. |
| User satisfaction | Human feedback distribution and response rate. |
| Token analytics | Input, output, and total tokens by query, conversation, stage, and model. |
| Cost analytics | Estimated cost by query, conversation, stage, and model. |
| Conversation analytics | Conversations, messages, duration, repeat usage, and unresolved queries. |
| Agent performance | Latency, tool success/failure, fallback rate, and evaluation scores. |

---

## 8. Tech stack


| Layer | Technology / approach |
|---|---|
| LLM | Gemini models, including Flash for lightweight tasks |
| LLM integration | Gemini SDK |
| Agent orchestration | LangGraph (if used in the current implementation) |
| RAG pipeline | Custom retrieval-augmented generation pipeline |
| Vector database | Qdrant |
| Keyword retrieval | Elasticsearch |
| Document chunking | Recursive chunking |
| Resume parsing | PDF/DOCX parser and regex-based structured extraction |
| Job search | Alumnx Jobs MCP |
| Tracing | Langfuse |
| Evaluation | Golden dataset and retrieval/answer evaluators |
| Memory | Sliding-window context plus persistent conversation storage |
| Analytics | Persistent event/analytics store and dashboard |

---

## 9. End-to-end workflow summary

```mermaid
flowchart TD
    START([Start]) --> U[Receive User Query or Resume]
    U --> HIST[Load Conversation Context]
    HIST --> GUARD[Guardrail: Domain Check]
    GUARD -->|Out of domain| FALLBACK[Predefined Domain Response]
    GUARD -->|In domain| DECIDE[Decision Node]
    DECIDE --> INTENT{Select Intent / Tool}
    INTENT -->|Course / curriculum| SEM[Semantic Tool: Qdrant]
    INTENT -->|Fee / BMS25| BMS[BMS25 Tool: Elasticsearch]
    INTENT -->|Resume / jobs| JOB[Job Retrieval: Parser + MCP]
    SEM --> CHECK[Validate Retrieved Evidence]
    BMS --> CHECK
    CHECK -->|Relevant| ANSWER[Generate Grounded Answer]
    CHECK -->|Not found| KBMISS[Knowledge-base Not-found Response]
    JOB --> RANK[Filter and Rank Job Results]
    RANK --> ANSWER
    FALLBACK --> FINAL[Return Response]
    ANSWER --> FINAL
    KBMISS --> FINAL
    FINAL --> SAVE[Persist Messages and Conversation State]
    SAVE --> TRACK[Record Tokens, Cost, Tools and Latency]
    TRACK --> FEEDBACK[Collect Human Feedback / AI Sentiment]
    FEEDBACK --> DASH[Update Analytics]
    DASH --> END([End])
```



---
