---
title: "When microservices aren't worth it"
stage: seedling
tags:
  - seedling
planted: 2026-12-07
tended: 2026-12-07
publish: false
---

> [!summary] tldr
> if the team is small or the domain boundaries are still fuzzy, stay a monolith

i think microservices arent worth it when:
- **the team is too small.**
- **the domain boundaries are still fuzzy.** if you dont know where one part of the domain ends and the next begins, you dont know where to cut

splitting services before you understand the domain usually creates a **distributed monolith**. all the pain of distribution (network calls, deploys, debugging across services) but everything still has to change together

## signs youve built a distributed monolith
- **lockstep deploys.** one change means deploying a bunch of services together
- **shared database.** services reading and writing the same tables
- **chatty calls.** one request fans out into a chain of synchronous calls between services

## related
- [[My .NET project template]]
- [[Software Development]]
