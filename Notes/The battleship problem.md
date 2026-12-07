---
title: "The battleship problem"
stage: seedling
tags:
  - seedling
planted: 2026-12-07
tended: 2026-12-07
publish: false
---

> [!summary] tldr
> read the code first, then brute force, then optimize. my hunch about a tiny `=` vs `>=` bug ended up being the whole problem

went through the battleship problem recently, its a pretty common one. i did it with ai allowed, so a lot of it was about how i used the ai, not just the code

## how i approached it
1. **got my bearings first.** asked the ai for a one line comment on each core function saying what it does, so i could understand the code fast
2. **noticed something off.** saw a `=` where it should have been `>=`. had a feeling it would be an issue but decided to keep reading first instead of jumping on it
3. **brute force first.** talked through the approach, then had the ai write a brute force solution
4. **ran the tests.** the `>=` was the issue after all. it was treating horizontal and vertical ships the same
5. **then optimized.** asked the ai for its top algorithms to optimize it, talked through which one we should narrow it to, implemented it, and it passed the rest of the tests

## takeaways
- getting the ai to summarize each function is a fast way into code you didnt write
- my gut on the `>=` was right. small comparison bugs are exactly the stuff thats easy to miss, see [[AI code reviews]]
- brute force first, optimize after. having something that works made it way easier to pick an optimization

## related
- [[AI code reviews]]
- [[How I use Claude Code day to day]]
