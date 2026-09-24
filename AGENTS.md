# AGENTS.md — static-web operating manual

This public repository contains only the GitHub Pages marketing landing for **AI Knowledge Chat**.

## 0. Absolutes

1. This repo is public forever. Never commit secrets, credentials, tokens, Supabase configuration not explicitly intended for public clients, Creem identifiers/secrets, knowledge-base documents, or customer/internal data.
2. This repo is static-only. Authentication, entitlement enforcement, Creem checkout/webhooks, and the chat itself live in the app at `app.<domain>` (static chat frontend + serverless answer API + Supabase + Creem).
3. Stripe and Memberstack are not part of the approved architecture (TRA-32).

## 1. Work source

All work comes from Linear team TRA, project **AI Knowledge Chat — Launch**, particularly E6. Read TRA-1.

Pick one unblocked `llm-task` Todo ticket, highest priority then lowest number. Move to In Progress. Finish with sanitized evidence in In Review, never Done.

Do not change this repo without a Linear ticket.

## 2. Allowed changes

- `index.html` within README constraints
- ticket-required small assets
- `CNAME` and Pages settings only in TRA-28/29
- onboarding docs when a ticket requires them

## 3. Prohibited

- Product login/paywall/payment/webhook/database code
- Chatbase embed
- Secrets or customer data
- JavaScript, frameworks, external fonts/CDNs, analytics, forms, or build tooling unless an explicit ticket requires it
- DNS changes outside TRA-29
- Force-pushing `main`

## 4. Conventions

- Commits: `TRA-<n>: <change>`.
- Branches: `main` or `tra-<ticket>/<slug>`.
- After a landing push, verify HTTPS, desktop/mobile layout, and CTA to the app subdomain; post sanitized screenshots.
- If DNS causes an outage, follow the ticket revert instructions and escalate.

## 5. Good session

The landing changed exactly as specified, remains static and secret-free, deploys cleanly, and the Linear ticket contains evidence in In Review.
