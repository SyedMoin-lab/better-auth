---
"better-auth": patch
---

The OpenAPI schema now marks required query parameters as required. Parameters such as `id` of `/admin/get-user` or `token` of `/magic-link/verify` were listed as optional, so generated clients allowed calls that the server rejects.
