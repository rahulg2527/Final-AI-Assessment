# Q6. Design Trade-Offs

## Goal
The system was designed to be practical for a real product team working under time and delivery constraints.
So I intentionally made a few trade-offs.

## 1. Simplicity Over Maximum Intelligence

### Choice
I used:

- rule-based preprocessing
- one classification prompt
- one response generation prompt

Instead of:

- multi-agent orchestration
- deep lead enrichment
- complex decision trees

### Trade-Off
This may be less sophisticated, but it is:

- faster to build
- cheaper to run
- easier to debug
- safer for production

## 2. Hybrid Rules + LLM Instead of LLM-Only

### Choice
I combined deterministic rules with model reasoning.

### Trade-Off
- slightly more implementation work up front
- but far better reliability and fallback behavior

### Why I chose this
An LLM-only system is easier to prototype, but harder to trust in production.

## 3. Async Processing Instead of Fully Real-Time AI

### Choice
I used queue-based asynchronous processing.

### Trade-Off
- response may not be generated instantly in every case
- but the user-facing system stays fast and resilient

### Why I chose this
Reliability is more important than forcing every AI step into a synchronous request.

## 4. Conservative Classification Bias

### Choice
Ambiguous leads should usually become `Warm`, not `Hot`.

### Trade-Off
- some good leads may be under-prioritized
- but it reduces false positives and noisy sales escalation

### Why I chose this
For a business workflow, overconfident wrong automation is more harmful than cautious automation.

## 5. Structured JSON Outputs Instead of Free Text

### Choice
The LLM is required to return structured outputs.

### Trade-Off
- prompts become slightly more rigid
- responses may be less stylistically rich

### Why I chose this
Structured outputs are easier to validate, store, monitor, and recover from.

## 6. Basic Personalization Instead of Deep Personalization

### Choice
I personalized responses using only available lead context:

- name
- company
- message
- classification
- missing information

### Trade-Off
- replies are less rich than if we used external enrichment
- but they stay grounded and less hallucinated

### Why I chose this
For an initial production version, grounded personalization is better than risky over-personalization.

## 7. Fallback Templates Instead of Endless Regeneration

### Choice
When the model fails, use a safe response template after limited retries.

### Trade-Off
- fallback messages may feel less tailored
- but the system remains dependable

### Why I chose this
Business continuity matters more than perfect AI output on every request.

## 8. PostgreSQL + CRM Sync Instead of Many Data Stores

### Choice
Keep structured operational data in one primary DB and sync key fields to CRM.

### Trade-Off
- less specialized than a larger event-driven data architecture
- but simpler to maintain for an early-stage system

### Why I chose this
The use case does not require heavy infrastructure at the start.

## Final Reflection

The main trade-off throughout this design is:

`practical reliability over flashy complexity`

I optimized for a system that a small engineering team can:

- build quickly
- monitor easily
- trust in production
- improve over time with feedback

That is the most realistic approach for this assessment scenario.
