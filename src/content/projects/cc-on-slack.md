---
title: CC-on-Slack
summary: >-
  Drive Claude Code sessions from a Slack DM. Each message wakes only the
  session it is addressed to, and the answer comes back in the thread.
highlight: "v0.5.2 · 10 releases in 2 days · zero dependencies"
role: Author
year: "2026"
status: live
stack: [TypeScript, Slack]
order: 5
repo: https://github.com/nexiouscaliver/CC-on-Slack
---

I run several coding-agent sessions at once, and most of the waiting happens
when I am away from the desk. CC-on-Slack turns a Slack direct message into a
prompt channel for those sessions. Name a session in the message, and only
that session wakes up, does the work, and replies in the thread.

It runs over Slack Socket Mode, so there is no public endpoint and no polling,
and it ships with no runtime dependencies. A single bot serves every session
on the machine and routes each message to the one it addresses, while an
access list decides who may send work at all.

The replies are built for a phone screen: a live checklist card that updates
as the session works, sticky status while it is busy, and files in both
directions. It went from first commit to v0.5.2 in two days, across ten
releases, with twenty test files covering routing, access, and the activity
card.
