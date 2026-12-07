---
title: "Monitoring that actually cuts on-call noise"
stage: seedling
tags:
  - seedling
planted: 2026-12-07
tended: 2026-12-07
publish: false
---

> [!summary] tldr
> if an alert doesnt page anyone, people end up babysitting dashboards instead

i fixed alerting at work and it cut on-call overhead by an estimated 30%. not formally measured, but it was noticeably less painful

the problem was the alert didnt page. so engineers had to constantly keep checking on things themselves. i changed it so it paged properly, and people could stop watching and trust that theyd get pinged when something actually needed them

## related
- [[Software Development]]
