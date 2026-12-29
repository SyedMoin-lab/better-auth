---
"better-auth": patch
---

Signing in with a phone number and an OTP is now recorded as the last login method. Only phone number sign-in with a password was, so the cookie and `lastLoginMethod` kept the method used before, or stayed empty.
