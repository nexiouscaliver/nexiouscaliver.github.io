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
    Led security hardening of AI-generated code. An internal review traced five
    remote-code-execution paths, and a context-aware escaper at every sink
    closed all of them, verified against 541 attack payloads and fuzzing before
    release.
  - >-
    Made LLM tool arguments untrusted by design: server-pinned identity, human
    approval for writes, and per-run budgets. Along the way a 63-second regex
    check in the prompt-injection filters dropped to nine milliseconds. The
    whole change passed 41,043 tests with zero regressions.
  - >-
    Built production AWS infrastructure for a new product as code with
    OpenTofu, ECS Fargate, RDS, and WAF. Twelve k6 load runs sized it, and the
    results moved it to Graviton at a 44 percent lower vCPU price.
  - >-
    Cut CI p90 queue wait from 4.75 to 7 hours down to under 20 minutes across
    7,840 jobs a week, by bringing up a Debian runner server split into four
    systemd lanes, moving to merged-results pipelines, and building a small Go
    console that explains why each job is waiting.
  - >-
    Designed disaster recovery as code with Multi-AZ, a cross-region replica,
    and split-brain fencing. The replica passed a 168-of-168-hour soak with
    zero breaches.
  - >-
    Moved the production web application firewall to block mode after
    classifying 462,901 requests, with a one-step rollback ready, and cut
    CloudWatch metric series about 94 percent and alarm cost about 72x.
order: 1
---
