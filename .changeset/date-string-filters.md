---
"@better-auth/core": patch
---

Filtering by a date field with a string value now works on every database adapter. Listing users or organization members with a filter such as `createdAt` greater than an ISO date returned an empty list or a 500 with the Drizzle and memory adapters.
