---
title: AgenticOS
summary: >-
  A self-hosted multi-agent research platform on Agno: eight specialized
  agents, teams that cross-check each other, and RAG over your own documents.
highlight: "8 agents · parallel research teams · workflows with quality gates"
role: Author
year: "2025"
status: live
stack: [Python, Agno, FastAPI]
order: 7
repo: https://github.com/nexiouscaliver/AgenticOS
---

AgenticOS is where I worked out how I like multi-agent systems to be built,
before doing it at work. It runs on the Agno framework behind a FastAPI
backend, with PostgreSQL as the vector store, and comes up with one Docker
Compose command.

There are eight agents, each with its own model settings, tools, memory, and
knowledge: web research, research analysis, writing, fact-checking, SEO, RAG,
and knowledge-base curation among them. The interesting part is the teams.
Research runs in parallel across agents and the results are cross-verified
before anything is written up, and the longer workflows branch, run steps in
parallel, and stop at quality gates instead of pushing a weak draft through.

Knowledge bases take uploaded documents or URLs and use hybrid vector search,
and the model layer is pluggable, with Gemini's native reasoning switched on
by default.
