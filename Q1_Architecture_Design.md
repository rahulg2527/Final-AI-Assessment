# Q1. Architecture Design for AI Lead Qualification + Smart Response System

## Goal
Build a production-aware system for VARYNT that:

- accepts lead input from a form or chat
- classifies the lead as `Hot`, `Warm`, or `Cold`
- generates a personalized response
- stores all activity
- handles failures gracefully
- scales without becoming overly complex

## 1. High-Level Architecture

```text
[Web Form / Chat Widget / CRM Import]
                |
                v
        [API Gateway / Backend API]
                |
                v
      [Validation + Normalization Layer]
                |
        +-------+--------+
        |                |
        v                v
[Sync Rules Engine]   [Message Queue]
        |                |
        |                v
        |        [Async AI Processing Worker]
        |                |
        |        +-------+------------------+
        |        |                          |
        |        v                          v
        | [Lead Classification]     [Response Generation]
        |        |                          |
        +--------+------------+-------------+
                             |
                             v
                [Database + CRM + Audit Logs]
                             |
                             v
                 [Notification / Reply Service]
```

## 2. Input Layer

### Sources
- Website lead form
- Chat widget
- WhatsApp / social DM connector in later versions
- Manual CRM entry

### API Entry
A single backend endpoint receives lead data in a standard JSON format:

```json
{
  "source": "website_form",
  "name": "Aarav Sharma",
  "email": "aarav@startupx.com",
  "phone": "+91-9876543210",
  "company": "StartupX",
  "message": "We need an AI system to qualify inbound sales leads and automate first responses. Looking to start this month.",
  "metadata": {
    "page": "/contact",
    "campaign": "linkedin-q2",
    "timezone": "Asia/Kolkata"
  }
}
```

### Input Validation
Before any AI call:

- check required fields
- sanitize text
- remove obvious spam
- trim whitespace
- normalize casing
- enforce payload size limits

If input is too poor, the system should not waste LLM cost immediately.

## 3. Model / LLM Usage

### Model Responsibilities
Use AI only where it adds value:

1. `Lead classification`
   - understand intent, urgency, buying signals, budget hints, and clarity

2. `Response generation`
   - create a personalized, context-aware first response

### Recommended Strategy
- Use a lightweight deterministic rules layer first
- Then call the LLM for nuanced classification
- Use structured JSON output from the LLM
- Keep prompts short and role-specific

### Why this is practical
- cheaper than sending everything directly to one large prompt
- easier to debug
- easier to monitor
- safer for production

## 4. Classification Logic

The lead score should combine:

### A. Rule-Based Signals
- strong urgency words: `this week`, `ASAP`, `immediately`
- budget intent: `pricing`, `budget approved`, `proposal`
- authority signals: `founder`, `head of sales`, `decision maker`
- use-case clarity: specific business problem described
- timeline: `this month`, `next quarter`

### B. LLM Semantic Classification
The LLM reviews the lead message and outputs:

- `label`: `Hot | Warm | Cold`
- `confidence`: `0-1`
- `reasoning_summary`
- `key_signals`
- `missing_information`

### Example Decision Policy

- `Hot`
  - clear use case
  - near-term timeline
  - strong business intent
  - likely decision-maker or high buying intent

- `Warm`
  - relevant use case, but incomplete urgency/budget/timeline
  - interested, but not ready yet

- `Cold`
  - vague inquiry
  - student/research-only
  - spam/low intent
  - not a target fit

### Final Decision Layer
The final label should not depend on prompt text alone.
Use a simple orchestration rule:

- if spam score is high -> `Cold`
- else if rule score is very strong and LLM confidence is high -> `Hot`
- else if LLM confidence is low -> `Warm` + human review flag
- else accept model label

This reduces brittle LLM-only behavior.

## 5. Response Generation

Once classified, generate a personalized response using:

- lead name
- company
- source
- summarized need
- lead classification
- missing info

### Response Style by Lead Type
- `Hot`: fast, confident, meeting-oriented
- `Warm`: helpful, consultative, asks 1-2 targeted questions
- `Cold`: polite, low-effort follow-up or nurturing response

### Guardrails
- never invent services or pricing
- do not promise unavailable features
- keep replies short and business-like
- include clear CTA

## 6. Storage Layer

### Primary Database
Use PostgreSQL for structured storage.

### Suggested Tables
- `leads`
- `lead_events`
- `classification_results`
- `generated_responses`
- `delivery_status`
- `human_review_queue`

### Why store intermediate states
This supports:

- debugging
- analytics
- reprocessing failed jobs
- auditability
- model comparison later

### CRM Sync
Push important data to CRM such as HubSpot or Salesforce:

- contact details
- classification label
- latest response
- follow-up status
- owner assignment

## 7. Queue / Async Handling

AI calls should be asynchronous for resilience.

### Flow
1. API receives lead
2. Save raw lead immediately
3. Push job to queue
4. Worker performs classification
5. Worker generates response
6. Save outputs
7. Send reply or create task for sales team

### Suggested Queue Tools
- Redis + BullMQ
- RabbitMQ
- AWS SQS if cloud-native

### Why async matters
- prevents frontend timeouts
- allows retries
- isolates model latency
- improves throughput during traffic spikes

## 8. Fallbacks

### If LLM fails
- retry with backoff
- use rule-based fallback label
- generate a safe template reply
- mark record for reprocessing

### If response generation fails
- send fallback response template:
  - thank you
  - acknowledge inquiry
  - ask for missing details
  - mention human follow-up

### If CRM is down
- keep data in DB
- retry sync later from queue

### If queue is delayed
- API still returns success because lead is stored first

## 9. Scalable Production Design

### Scale Strategy
- stateless API instances
- separate workers for AI jobs
- queue-based decoupling
- DB indexes on lead status and created time
- idempotent job processing

### Production Concerns
- rate limits for LLM provider
- token and cost monitoring
- request tracing with job IDs
- PII protection
- prompt/version logging

## 10. Recommended Tech Stack

- `Frontend/Input`: web form, chat widget
- `Backend API`: FastAPI or Node.js
- `Queue`: Redis + BullMQ
- `Worker`: Python worker service
- `Database`: PostgreSQL
- `CRM`: HubSpot/Salesforce integration
- `LLM`: OpenAI or equivalent with structured outputs
- `Monitoring`: Prometheus/Grafana + centralized logs

## 11. Simple Production Flow Summary

1. Lead arrives from form/chat
2. API validates and stores raw input
3. Queue job is created
4. Worker classifies lead
5. Worker generates personalized response
6. Results are stored and synced to CRM
7. Response is sent or routed to human sales owner
8. Monitoring tracks latency, failures, and quality

## Final Design Principle

The system is intentionally simple:

- rules + LLM instead of complex multi-agent pipelines
- async jobs instead of blocking API calls
- structured outputs instead of free text
- fallback templates instead of fragile full automation

That makes it easier to ship, test, and scale in a real production environment.
