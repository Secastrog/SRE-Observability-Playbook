# Site Reliability Engineering (SRE) & Observability Playbook

This repository outlines the operational standards for keeping critical enterprise systems highly available. It demonstrates "Day 2" operational maturity.

## 📊 Key Concepts

### SLIs and SLOs
- **SLI (Service Level Indicator):** A quantitative measure of a service's behavior (e.g., HTTP 5xx error rate).
- **SLO (Service Level Objective):** Our target value for an SLI (e.g., 99.9% of requests must succeed).
- **Error Budget:** If we have a 99.9% SLO, we have an error budget of 0.1%. If this budget is exhausted in a month, feature development stops, and engineering focuses 100% on stability.

## 📂 Structure
- `/observability`: Standards for logs, metrics, and distributed tracing (OpenTelemetry).
- `/runbooks`: Incident response guides for common production failures.
