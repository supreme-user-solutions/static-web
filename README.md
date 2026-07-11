# static-web

Public landing page for **AI Knowledge Chat**, hosted free on GitHub Pages at the root domain.

**This repository is public. Everything committed, including history, is world-readable.**

## Scope

| In this repo | Never in this repo |
|---|---|
| `index.html` static landing | Secrets, tokens, keys, personal/customer data |
| `CNAME` for GitHub Pages | Knowledge-base documents |
| README/AGENTS/CLAUDE | Login, webhook, database, paywall, or Chatbase embed code |
| Ticket-required small assets | Frameworks, build tools, trackers, forms |

## Architecture

```
yourdomain.com
  GitHub Pages landing
       │ Get access
       ▼
app.yourdomain.com
  Framer UI
  Supabase Auth + entitlements
  Creem subscription
  Chatbase paid chat
```

GitHub Pages remains static. Secure login, Creem webhook verification, Supabase entitlement enforcement, and chat stay in the app stack.

## Landing constraints

- One `index.html`, inline CSS, system fonts, no external dependencies.
- No JavaScript unless a Linear ticket explicitly requires it.
- Mobile friendly and fast.
- CTA points to `https://app.<domain>`.
- Include AI disclaimer and app-hosted ToS/Privacy links.

## Deployment and work

Push to `main` redeploys Pages. Domain/DNS changes are governed only by TRA-28/TRA-29.

All work comes from Linear team TRA, project **AI Knowledge Chat — Launch**. Read [AGENTS.md](./AGENTS.md) first.
