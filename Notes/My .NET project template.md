---
title: "My .NET project template"
stage: seedling
tags:
  - seedling
planted: 2026-12-07
tended: 2026-12-07
publish: false
---

> [!summary] tldr
> organize by feature, not by layer. minimal apis, no generic repository wrappers

## how i set up a new project
- **vertical slice architecture over n-tier.** organize by feature rather than by layer. everything for one feature lives together instead of being spread across controllers/services/repositories folders
- **minimal apis** instead of controllers
- **no generic repository wrappers**

## related
- [[When microservices aren't worth it]]
- [[How I design a REST API]]
