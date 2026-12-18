---
title: basic-memory-consolidation
summary: >-
  A weekly pipeline that turns coding-agent transcripts into reviewed notes.
  The model can read but never write; a person approves every note.
highlight: "4 independent read-only layers · 86 tests · 21 MB to 560 KB per run"
role: Author
year: "2026"
status: live
stack: [Python, Claude Code]
order: 6
repo: https://github.com/nexiouscaliver/basic-memory-consolidation
---

An assistant with memory fails in two ways. It stops learning, and you keep
trusting a store that went quiet. Or it learns wrong, and the store fills with
duplicates and claims that were true for ten minutes. I wanted neither, so I
split the work where it naturally splits: extraction is expensive but safe,
writing is cheap but dangerous. The first runs on a schedule; the second is a
single command I run myself.

The hard part was making extraction actually read-only. My first real run
showed that allowing a list of tools does not deny the rest, and the agent
edited two notes. Read-only is now enforced four ways, and the last one does
not trust the other three: a guard snapshots the vault before the run,
compares after, restores anything that changed, and fails the run.

Transcripts are treated as untrusted input, since they are full of
instructions that were meant for a different moment. Each run distills about
21 MB of transcript down to 560 KB before a model sees it, and skips the model
entirely in weeks with nothing new. A set of read-only checkers re-reads old
notes against the machine, so a path or version that drifted gets flagged
instead of believed. 86 tests hold the boundary.
