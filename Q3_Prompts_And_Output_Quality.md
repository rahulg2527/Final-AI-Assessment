# Q3. Classification Prompt, Response Prompt, and Output Quality Controls

## 1. Classification Prompt

```text
System Role:
You are a lead qualification assistant for VARYNT, an AI automation product.

Task:
Classify the inbound lead into exactly one of these labels:
- Hot
- Warm
- Cold

Evaluate only from the provided input.

Consider:
- clarity of the problem or use case
- urgency or timeline
- buying intent
- relevance to VARYNT's AI/automation services
- whether the lead appears serious and actionable
- missing details that reduce certainty

Label definitions:
- Hot: strong business relevance, clear need, likely near-term intent
- Warm: relevant but exploratory, incomplete, or medium intent
- Cold: weak fit, vague, spam-like, student-only, or low buying intent

Rules:
- Do not invent missing facts.
- If evidence is weak, do not over-classify as Hot.
- If uncertain between Hot and Warm, choose Warm.
- Return valid JSON only.

JSON schema:
{
  "label": "Hot | Warm | Cold",
  "confidence": 0.0,
  "reasoning_summary": "1-2 sentence explanation",
  "key_signals": ["signal 1", "signal 2"],
  "missing_information": ["field 1", "field 2"]
}

Lead Input:
Name: {{name}}
Company: {{company}}
Email: {{email}}
Source: {{source}}
Message: {{message}}
Metadata: {{metadata}}
```

## 2. Response Generation Prompt

```text
System Role:
You are an AI sales response assistant for VARYNT.

Task:
Write a personalized first response to the lead based only on the provided data.

Goal:
- sound human and relevant
- acknowledge the actual business need
- avoid generic sales language
- ask for only the most important missing information
- include a clear next step

Tone by classification:
- Hot: direct, confident, fast-moving, meeting-oriented
- Warm: consultative, helpful, lightly exploratory
- Cold: polite, short, low-pressure, qualifying

Rules:
- Do not invent products, features, pricing, or promises.
- Do not mention anything not present in the context.
- Keep the response under 120 words.
- Use the lead's name if available.
- Reference the lead's actual problem in 1 sentence.
- Ask at most 2 questions.
- End with a clear CTA.

Output JSON:
{
  "subject": "email subject line",
  "response_text": "final reply text",
  "cta": "short next-step CTA"
}

Context:
Lead Name: {{name}}
Company: {{company}}
Classification: {{label}}
Confidence: {{confidence}}
Lead Summary: {{summary}}
Key Signals: {{key_signals}}
Missing Information: {{missing_information}}
Original Message: {{message}}
```

## 3. How I Ensure Outputs Are Not Generic

### A. Ground the prompt in lead data
The model is forced to use:

- original message
- detected signals
- missing fields
- classification label

This prevents broad sales replies like "Thanks for reaching out, we'd love to help."

### B. Require specific reference to the lead's problem
The prompt explicitly says:

- reference the actual business problem
- ask only the most relevant follow-up questions

That makes the reply feel tailored.

### C. Keep tone dependent on classification
Different lead classes produce different reply styles:

- `Hot` -> meeting-focused
- `Warm` -> qualifying
- `Cold` -> polite but efficient

## 4. How I Ensure Outputs Are Not Hallucinated

### A. Strict grounding rule
The prompts explicitly instruct:

- use only provided context
- do not invent facts

### B. Structured output
Using JSON instead of free-form paragraphs makes it easier to:

- validate fields
- reject malformed outputs
- inspect wrong answers

### C. Limited response scope
The model is not asked to explain technical capabilities in detail.
It only needs to:

- classify
- summarize intent
- draft a short reply

Smaller scope means lower hallucination risk.

### D. Post-generation validation
After generation, the backend can check:

- does the output mention a feature not in approved product language?
- is the reply too long?
- did the model skip required fields?

If yes, regenerate or fall back to template.

## 5. How I Ensure Outputs Are Context-Aware

### Context Sources
- original lead message
- source channel
- classification result
- detected urgency
- missing information

### Example
If the lead says:
`We want AI lead qualification and need to start this month`

The system should reply around:

- the use case: `AI lead qualification`
- urgency: `this month`
- next step: scheduling a discussion quickly

Not a generic message about "AI transformation."

## Final Principle

The prompt design is intentionally simple:

- grounded in input
- short enough to stay controllable
- structured enough to validate
- constrained enough to reduce hallucination

That balance is practical for a production lead-response workflow.
