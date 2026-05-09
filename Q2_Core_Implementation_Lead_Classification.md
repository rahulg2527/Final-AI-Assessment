# Q2. Core Implementation Chosen: Lead Classification Module

## Why I Chose This Part
Lead classification is the highest-leverage component in this system because it directly affects:

- response tone
- sales prioritization
- CRM routing
- overall automation quality

So I implemented a practical `lead classification module` using:

- input validation
- lightweight rule scoring
- LLM-based semantic classification
- fallback behavior

## Design Overview

### Input
A normalized lead object:

```json
{
  "name": "Aarav Sharma",
  "email": "aarav@startupx.com",
  "company": "StartupX",
  "message": "We need an AI system to qualify inbound leads and automate first responses. We want to start this month.",
  "source": "website_form"
}
```

### Output

```json
{
  "label": "Hot",
  "confidence": 0.89,
  "priority_score": 82,
  "key_signals": [
    "clear business use case",
    "near-term timeline",
    "automation intent"
  ],
  "missing_information": [
    "budget"
  ],
  "fallback_used": false
}
```

## Classification Prompt

```text
You are a lead qualification assistant for VARYNT.

Your job is to classify an inbound lead into exactly one category:
Hot, Warm, or Cold.

Evaluate the lead using these factors:
- clarity of business need
- urgency or timeline
- buying intent
- decision-making authority if visible
- relevance to AI/automation services
- completeness of information

Definitions:
- Hot: clear use case, strong intent, likely near-term opportunity
- Warm: relevant but incomplete, exploratory, or medium intent
- Cold: vague, low-fit, spam-like, student-only, or low buying intent

Rules:
- Do not hallucinate facts not present in the lead data.
- Be conservative when information is missing.
- If the lead is ambiguous, prefer Warm over Hot.
- Return valid JSON only.

Return this schema:
{
  "label": "Hot | Warm | Cold",
  "confidence": 0.0,
  "reasoning_summary": "short explanation",
  "key_signals": ["signal 1", "signal 2"],
  "missing_information": ["missing field 1"]
}
```

## Sample Python Implementation

```python
from dataclasses import dataclass
from typing import Any, Dict, List
import json
import re


@dataclass
class LeadInput:
    name: str
    email: str
    company: str
    message: str
    source: str


class LeadClassifier:
    def __init__(self, llm_client):
        self.llm_client = llm_client

    def classify(self, lead: LeadInput) -> Dict[str, Any]:
        cleaned = self._normalize(lead)

        validation = self._validate(cleaned)
        if not validation["is_valid"]:
            return {
                "label": "Cold",
                "confidence": 0.95,
                "priority_score": 10,
                "key_signals": ["invalid_or_low_quality_input"],
                "missing_information": validation["missing"],
                "fallback_used": True,
                "reasoning_summary": "Lead input is too poor for reliable qualification."
            }

        rule_score, rule_signals = self._rule_score(cleaned.message)

        try:
            llm_result = self._llm_classify(cleaned)
            final = self._merge_results(rule_score, rule_signals, llm_result)
            return final
        except Exception:
            return self._fallback_from_rules(rule_score, rule_signals)

    def _normalize(self, lead: LeadInput) -> LeadInput:
        return LeadInput(
            name=(lead.name or "").strip(),
            email=(lead.email or "").strip().lower(),
            company=(lead.company or "").strip(),
            message=re.sub(r"\s+", " ", (lead.message or "")).strip(),
            source=(lead.source or "unknown").strip()
        )

    def _validate(self, lead: LeadInput) -> Dict[str, Any]:
        missing = []
        if not lead.message or len(lead.message) < 10:
            missing.append("message")
        if not lead.email:
            missing.append("email")

        low_quality = lead.message.lower() in {"hi", "hello", "test", "ok"}
        is_valid = len(missing) == 0 and not low_quality
        return {"is_valid": is_valid, "missing": missing}

    def _rule_score(self, message: str) -> tuple[int, List[str]]:
        text = message.lower()
        score = 0
        signals = []

        hot_keywords = ["asap", "this month", "immediately", "pricing", "proposal", "demo"]
        use_case_keywords = ["ai", "automation", "lead qualification", "sales", "workflow"]
        weak_keywords = ["student", "project", "research", "just exploring"]

        for word in hot_keywords:
            if word in text:
                score += 15
                signals.append(f"urgency_or_intent:{word}")

        for word in use_case_keywords:
            if word in text:
                score += 10
                signals.append(f"use_case:{word}")

        for word in weak_keywords:
            if word in text:
                score -= 20
                signals.append(f"weak_signal:{word}")

        score = max(0, min(score, 100))
        return score, signals

    def _llm_classify(self, lead: LeadInput) -> Dict[str, Any]:
        prompt = f"""
You are a lead qualification assistant for VARYNT.

Classify the following lead as Hot, Warm, or Cold.
Return valid JSON only.

Lead data:
name: {lead.name}
email: {lead.email}
company: {lead.company}
source: {lead.source}
message: {lead.message}

Return:
{{
  "label": "Hot | Warm | Cold",
  "confidence": 0.0,
  "reasoning_summary": "short explanation",
  "key_signals": ["signal 1"],
  "missing_information": ["field 1"]
}}
""".strip()

        response_text = self.llm_client.generate(prompt)
        return json.loads(response_text)

    def _merge_results(
        self,
        rule_score: int,
        rule_signals: List[str],
        llm_result: Dict[str, Any]
    ) -> Dict[str, Any]:
        label = llm_result["label"]
        confidence = float(llm_result["confidence"])

        if confidence < 0.55 and label == "Hot":
            label = "Warm"

        if rule_score >= 60 and label == "Warm" and confidence >= 0.75:
            label = "Hot"

        if rule_score <= 15 and label == "Hot":
            label = "Warm"

        priority_score = min(100, int((rule_score * 0.4) + (confidence * 60)))

        return {
            "label": label,
            "confidence": round(confidence, 2),
            "priority_score": priority_score,
            "key_signals": list(set(rule_signals + llm_result.get("key_signals", []))),
            "missing_information": llm_result.get("missing_information", []),
            "fallback_used": False,
            "reasoning_summary": llm_result.get("reasoning_summary", "")
        }

    def _fallback_from_rules(self, rule_score: int, rule_signals: List[str]) -> Dict[str, Any]:
        if rule_score >= 55:
            label = "Hot"
        elif rule_score >= 25:
            label = "Warm"
        else:
            label = "Cold"

        return {
            "label": label,
            "confidence": 0.60,
            "priority_score": rule_score,
            "key_signals": rule_signals or ["rule_based_fallback"],
            "missing_information": [],
            "fallback_used": True,
            "reasoning_summary": "LLM unavailable, used rule-based fallback."
        }
```

## Example API Usage

```python
lead = LeadInput(
    name="Aarav Sharma",
    email="aarav@startupx.com",
    company="StartupX",
    message="We need AI lead qualification for inbound sales and want to start this month. Can you share pricing?",
    source="website_form"
)

classifier = LeadClassifier(llm_client=my_llm_client)
result = classifier.classify(lead)
print(result)
```

## Why This Implementation Is Production-Friendly

- validates bad inputs before spending tokens
- combines rules with LLM reasoning
- supports structured JSON output
- provides fallback if model/API fails
- easy to plug into a queue worker or API service

## If I Had More Time

I would extend this with:

- spam detection model
- prompt versioning
- confidence-based human review routing
- CRM owner assignment
- offline evaluation set for accuracy tracking
