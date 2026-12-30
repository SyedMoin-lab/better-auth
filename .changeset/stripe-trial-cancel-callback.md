---
"@better-auth/stripe": patch
---

`onSubscriptionCancel` now also runs when a subscription is canceled during its trial. Stripe keeps such a subscription in the `trialing` status until the trial ends, and the callback was only called for `active` subscriptions.
