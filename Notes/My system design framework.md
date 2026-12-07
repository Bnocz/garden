---
title: "My system design framework"
stage: seedling
tags:
  - seedling
planted: 2026-12-07
tended: 2026-12-07
publish: false
---

> [!summary] tldr
> same 5 steps every time, from hellointerview's delivery framework. having a track to run on matters more than knowing every tech

i use this for every system design prompt, interview or not. source: [hellointerview delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)

1. **requirements (~5 min)** - top few functional reqs (what can users do) plus a couple non-functional ones with actual numbers. only do capacity math if it changes the design
2. **core entities (~2 min)** - the main nouns. first draft, they change later
3. **api / system interface (~5 min)** - the contract between users and the system. rest unless theres a reason not to
4. **high level design (~10-15 min)** - boxes and arrows that actually satisfy the api and the functional reqs. keep it simple first
5. **deep dives (~10 min)** - go back and hit the non-functional reqs, edge cases, bottlenecks

theres also an optional data flow step between 3 and 4 for stuff thats basically a pipeline. i skip it most of the time

## things i struggle with
coming up with non-functional requirements. functional ones are easy, its just what users can do. the non-functional ones are where i blank

a checklist to try next time:
- scale: how many users, reads vs writes
- latency: what has to feel instant
- consistency vs availability: is stale data ok here or not
- durability: what can never be lost
- security and privacy

## related
- [[Strong vs eventual consistency (the double-booking problem)]] (classic deep dive topic, ticketmaster style)
- [[How I design a REST API]]
