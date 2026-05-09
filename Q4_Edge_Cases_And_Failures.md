# Q4. Handling Edge Cases and Failures

## Goal
This system should not assume every lead is clean, every model output is correct, or every API call succeeds.
So the design includes clear failure handling for each common risk.

## 1. Low / Garbage Input

### Examples
- `hi`
- `test`
- random characters
- missing email or message
- copied spam links

### Handling Strategy
1. Run input validation before AI
2. Detect minimum content quality
3. Flag spam-like or empty submissions
4. Avoid unnecessary LLM calls

### System Behavior
- classify as `Cold` or `Needs Review`
- store the record for audit
- send a safe fallback response only if required
- optionally block obvious spam completely

### Why this matters
It saves cost and prevents bad automation decisions.

## 2. Ambiguous Leads

### Examples
- interested but unclear use case
- says "want to know more" without business context
- not enough information about urgency or fit

### Handling Strategy
- default ambiguous leads to `Warm`, not `Hot`
- capture missing information fields
- generate a response asking 1-2 focused clarifying questions

### Example Clarifying Questions
- What workflow are you trying to automate?
- Are you looking to implement this in the near term?

### Why this matters
It prevents over-prioritizing uncertain leads while still keeping the conversation alive.

## 3. Model Failure

### Failure Types
- model returns invalid JSON
- model returns empty response
- hallucinated output
- provider-side internal error

### Handling Strategy
1. Retry once or twice with exponential backoff
2. If still failing, switch to rule-based classification
3. Use a template-based response instead of AI-generated text
4. Log the failure with prompt version and trace ID

### Fallback Example
- classification from rules
- generic but safe reply:
  - thanks for contacting us
  - we received your request
  - our team will review and follow up

## 4. Timeout / API Failure

### Problem
LLM APIs can be slow or temporarily unavailable.

### Handling Strategy
- never block the user-facing form on the full AI workflow
- store lead first
- process classification/response in async worker
- use job retries
- alert if timeout rate crosses threshold

### User Experience
Frontend can still show:
`Thanks, we received your inquiry. Our team will reach out shortly.`

This keeps the system responsive even when AI is delayed.

## 5. Incorrect Classification

### Reality
No AI classifier will be perfect, especially with short or incomplete leads.

### Handling Strategy

#### A. Confidence Thresholds
- low-confidence outputs are flagged for review
- high-impact `Hot` decisions should require stronger confidence

#### B. Human-in-the-Loop
- sales team can override classification
- overrides are stored for future evaluation

#### C. Feedback Loop
- compare model prediction vs actual sales outcome
- retrain or refine prompts/rules based on mistakes

#### D. Safe Bias
- when uncertain, classify as `Warm`
- this is safer than incorrectly labeling a weak lead as `Hot`

## 6. Additional Edge Cases

### Duplicate Leads
- detect by email/phone/company
- merge history instead of creating fragmented records

### Very Long Input
- truncate safely for prompt size
- preserve original raw text in DB
- summarize before generation if needed

### Multi-Language Leads
- detect language
- either support multilingual prompts or route to English translation step

### PII / Sensitive Content
- mask sensitive fields in logs
- restrict raw data visibility

## 7. Failure Philosophy

The system should fail gracefully, not silently.

That means:

- always save the lead first
- always have a fallback path
- always log what failed
- always preserve the option for human review

## Final Principle

A production AI system should not depend on perfect model behavior.
It should be designed so that when something goes wrong:

- the lead is not lost
- the business workflow still continues
- the mistake is visible and recoverable
