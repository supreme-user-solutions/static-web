# CLAUDE.md

Read [AGENTS.md](./AGENTS.md) in full.

Claude-specific reminders:

- This public repo is only the static GitHub Pages landing.
- Product functionality lives in the separate Trancend app (static chat frontend + serverless answer API + Supabase Auth/entitlements + Creem subscriptions).
- Stripe and Memberstack are retired by TRA-32.
- Never commit secrets, customer data, knowledge-base content, login/paywall/payment/webhook code, or internal notes.
- Work only from Linear E6 tickets; commits use `TRA-<n>: <change>`.
- Verify HTTPS, mobile/desktop layout, and CTA after landing changes.
- Finish with sanitized evidence in In Review, never Done.
