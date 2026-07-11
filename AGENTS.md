# AGENTS.md — operating manual for AI agents in `static-web`

This repository is the **public** landing page for the AI Knowledge Chat product, served by GitHub Pages. It is intentionally tiny. Your job here is narrow; most project work happens elsewhere.

## 0. Two facts that override everything

1. **This repo is PUBLIC.** Every byte you commit — including git history — is world-readable forever. Never commit secrets, credentials, knowledge-base documents, customer data, or internal notes. If a secret is ever committed, treat it as leaked: comment on the relevant Linear ticket that it must be rotated immediately, and tell the operator history must be purged.
2. **This repo is static-only.** GitHub Pages cannot run servers, logins, or paywalls. Product functionality (auth, subscriptions, chat) lives on `app.<domain>` (Framer + Memberstack + Stripe). Never add it here.

## 1. Where work comes from

All tasks are Linear tickets: team **TRA**, project **"AI Knowledge Chat — Launch"**, epic **E6** (tickets TRA-26 → TRA-30 and any later E6 additions). The global rules live in Linear ticket **TRA-1 (START HERE)** and in the product repo's AGENTS.md — the work-selection rules there (pick unblocked `llm-task` Todo tickets, one at a time, finish in **In Review**, never Done) apply here identically.

Do not make changes to this repo without a Linear ticket that calls for them.

## 2. What you may change

- `index.html` — content and styling, within the constraints in README.md (single file, inline CSS, no frameworks, no trackers, no forms, mobile-friendly).
- `assets/` — a favicon or one or two optimized images, only if a ticket requires it.
- `CNAME` and repo Pages settings — **only** within tickets TRA-28/TRA-29, which contain the exact steps and revert instructions.

## 3. What you may not do

- No JavaScript unless a ticket explicitly requires it and states why.
- No analytics, tracking pixels, external fonts, CDNs, or third-party embeds. The Chatbase widget does NOT go on this site — it belongs on the gated `/chat` page of the app, and the embed is domain-restricted anyway.
- No build tooling (no npm, no bundlers, no generators). If you think you need one, you're overbuilding — stop and comment on the ticket.
- No branches other than `main` and `tra-<ticket>/<slug>`; no force-pushes to `main`.
- Never change DNS or the custom domain outside TRA-29's checklist. If the site is unreachable after your change and stays down > 1 hour, follow the ticket's revert instructions, then escalate.

## 4. Conventions

- Commits: `TRA-<n>: <what changed>` — every commit references its ticket.
- After any push to `main`, wait for the Pages deploy, then verify the live URL loads over HTTPS on desktop-width and phone-width, and that the "Get access" button points to the app subdomain. Screenshot both into the ticket comment.
- Evidence trail: every completed ticket gets a summary comment + screenshots in Linear, status → **In Review**.

## 5. Definition of "a good session" here

The landing page changed exactly as the ticket specified, deploys cleanly, loads fast on mobile, contains zero secrets and zero product logic, and the Linear ticket has the evidence and sits in In Review.
