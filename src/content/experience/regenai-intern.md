---
org: RegenAI
role: AI Developer Intern
location: Remote
start: 2025-01
end: 2026-07
summary: >-
  Shipped AI features end to end for public-sector clients and the company's
  own SaaS: retrieval, GPU serving, model routing, and the reliability work in
  between.
highlights:
  - >-
    Built a bilingual Arabic-English retrieval stack: pgvector hybrid search,
    semantic chunking, per-tenant vector tables, and cross-lingual
    re-querying for document QA.
  - >-
    Ran vLLM FP8 mixture-of-experts serving at 92k-token context and co-served
    four models on a single self-managed 8-GPU server.
  - >-
    Built the benchmark suite behind serving decisions: time to first token and
    inter-token latency percentiles with bootstrap intervals, plus
    10,000-request load tests.
  - >-
    Wrote a custom GLM provider for the agent framework and routed across 11
    model classes, including a classifier that decides per request when paid
    reasoning is worth running.
  - >-
    Ended a recurring WebSocket outage by moving authentication into RFC 6455
    subprotocol bearer tokens with a backend-first rollout, which also cleared
    the way for WAF block mode.
  - >-
    Built a GitHub App verification ladder so an AI-opened pull request reaches
    production only after it has built green: draft, verify, then promote or
    discard.
order: 2
---
