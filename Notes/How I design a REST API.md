---
title: How I design a REST API
stage: seedling
tags:
  - seedling
planted: 2026-12-07
tended: 2026-12-07
publish: true
---

> [!summary] tldr
> resource-oriented, shallow, plural nouns. never nest more than 2 levels deep

## url rules
- keep urls **resource-oriented**. they name things, not actions
- **plural nouns**. `/bookings`, `/bookings/42`
- **shallow**. dont nest more than 2 levels deep. `/users/7/bookings` is fine, anything deeper and the resource probably deserves its own top level route

## mistakes i try to avoid
- **200 for everything.** returning 200 with an error tucked in the body. use the real status codes, 400 / 404 / 409 etc
- **inconsistent errors.** every endpoint returning errors in a different shape. pick one format (like ProblemDetails in .NET) and use it everywhere
- **verbs in urls.** `/getBooking` or `/createUser`. the http method already says what youre doing
- **no pagination.** list endpoints that return everything work fine until the data grows, then they fall over. paginate from day one
- **leaking database entities.** returning db models straight from the api ties your contract to your schema. use dtos so you can change one without breaking the other
- **breaking changes with no versioning.** renaming or removing a field breaks every client at once. add new fields instead, and version (`/v2/...`) when you really have to break things

## habits worth having
- **201 Created plus a `Location` header** when a POST makes something, so the client knows where it lives
- **filtering, sorting and paging in query params.** `/bookings?status=confirmed&sort=-date&page=2` instead of new endpoints for every view
- **idempotency keys on POSTs that create or charge something**, so a retry after a timeout doesnt make a duplicate
- **ISO 8601 timestamps in UTC.** `2026-12-07T23:00:00Z`. let the client handle time zones

## related
- [[Writing conflict errors people can act on]]
- [[My system design framework]] (step 3 is the api)
- [[Software Development]]
