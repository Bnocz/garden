---
title: "Writing conflict errors people can act on"
stage: seedling
tags:
  - seedling
planted: 2026-12-07
tended: 2026-12-07
publish: false
---

> [!summary] tldr
> rejecting a bad request is half the job, the error has to tell people what to do next

on my booking api i went with strong consistency so double bookings got rejected. that part worked. the conflict message just said "try again". it wasnt that serious of a project so i didnt put much into it, but it still became a problem because people didnt know what happened or what to do about it

if i did it again id make the conflict response actually useful:
- say what it conflicted with
- suggest what to try instead
- keep it readable for a person, not just the frontend

## related
- [[Strong vs eventual consistency (the double-booking problem)]]
- [[How I design a REST API]]
