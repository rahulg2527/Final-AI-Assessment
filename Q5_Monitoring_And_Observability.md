# Q5. Monitoring This System

## Goal
Monitoring should answer four simple questions:

1. Is the system working?
2. Is the model behaving well?
3. Are leads being processed on time?
4. Is the business getting useful outcomes?

## 1. System Health Metrics

Track basic operational metrics:

- API request count
- API error rate
- queue size
- worker success/failure rate
- average job processing time
- retry count
- timeout rate

### Why this matters
These metrics show whether the pipeline is stable under real traffic.

## 2. AI / Model Metrics

Track AI-specific quality signals:

- classification distribution: `Hot / Warm / Cold`
- confidence score distribution
- invalid JSON response rate
- fallback usage rate
- average prompt latency
- token usage and cost per lead

### Why this matters
This helps detect:

- prompt regressions
- model instability
- rising cost
- abnormal label skew

## 3. Business Metrics

The system is only useful if it improves lead handling.
So I would monitor:

- response generation success rate
- CRM sync success rate
- time to first response
- number of `Hot` leads created
- conversion rate by predicted label
- human override rate

### Important insight
If many `Cold` leads later convert well, the classifier needs improvement.

## 4. Logging

Every lead processing run should log:

- `lead_id`
- source channel
- processing stage
- classification result
- confidence
- fallback used or not
- error type if failed
- prompt version
- model name
- latency

### Logging Principle
Logs should be searchable and traceable by one unique ID across the whole pipeline.

## 5. Alerts

Set alerts for important failures such as:

- queue backlog too high
- LLM timeout rate above threshold
- CRM sync failures
- fallback rate spikes
- API 5xx spike
- unusually high `Cold` classification ratio

### Why this matters
This catches silent failures before the sales team notices lost or delayed leads.

## 6. Dashboards

I would create simple dashboards for:

### Engineering Dashboard
- API health
- queue health
- worker latency
- failure rates

### AI Quality Dashboard
- label distribution
- confidence distribution
- fallback percentage
- model latency and cost

### Business Dashboard
- incoming leads by source
- first response time
- hot leads by day
- conversion by lead class

## 7. Human Review Loop

Monitoring should not be only technical.
Track feedback from the sales team:

- corrected classifications
- poor response quality reports
- leads that needed manual rescue

This is critical because production AI quality is often discovered through user feedback, not just logs.

## 8. Recommended Monitoring Stack

- `Application metrics`: Prometheus
- `Dashboards`: Grafana
- `Logs`: ELK / Loki / Datadog
- `Alerts`: PagerDuty / Slack alerts
- `Product analytics`: CRM reports + internal analytics

## Final Principle

I would keep monitoring simple but layered:

- system health
- model behavior
- business outcome

That combination gives both technical reliability and real business visibility.
