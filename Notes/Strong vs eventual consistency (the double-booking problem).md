---
title: "Strong vs eventual consistency (the double-booking problem)"
stage: seedling
tags:
  - seedling
planted: 2026-12-07
tended: 2026-12-07
publish: false
---

> [!summary] tldr
> if two people booking the same slot is a real problem, pay for strong consistency

i built a social calendar booking api at work on my own (nobody assigned it, coworkers just ended up using it). the big decision was going with strong consistency so the same slot couldnt get double booked

eventual consistency is great until two people grab the same thing at the same time and both get told yes. for bookings thats the whole job of the app so it wasnt worth the risk

## how i did it
versions. each booking has a version, and an update only goes through if the version hasnt changed since you read it. if someone else got there first the version doesnt match and your write gets rejected instead of silently overwriting theirs

the tradeoff showed up somewhere else tho, see [[Writing conflict errors people can act on]]

## related
- [[My system design framework]]
- [[Software Development]]
