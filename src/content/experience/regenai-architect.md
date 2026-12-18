---
org: RegenAI
role: AI System Architect (Consultant)
location: Remote
start: 2026-08
end: null
summary: >-
  Platform architecture for a multi-tenant AI SaaS on AWS: security for
  AI-written code, infrastructure as code, disaster recovery, and the CI the
  team ships through.
highlights:
  - >-
    Hardened AI-generated code paths with context-aware output escaping at
    every sink, validated by payload matrices and fuzzing before production.
  - >-
    Treated LLM tool arguments as untrusted input: server-pinned identity,
    human approval for writes, per-run budgets, and prompt-injection defenses.
  - >-
    Built production AWS infrastructure for a new product as code with
    OpenTofu, ECS Fargate, RDS, and WAF, sized with k6 load tests and moved to
    Graviton on measured cost data.
  - >-
    Cut CI queue waits from hours to minutes by bringing up a Debian runner
    server split into systemd lanes, moving to merged-results pipelines, and
    building a small Go console that explains why each job is waiting.
  - >-
    Designed disaster recovery as code with Multi-AZ, a cross-region replica,
    backups, and split-brain fencing, validated with a week-long soak.
  - >-
    Moved the production web application firewall from count to block with a
    rollback ready, and cut observability metric volume by an order of
    magnitude without losing coverage.
order: 1
---
