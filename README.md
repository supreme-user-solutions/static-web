# static-web

Public landing page for the **AI Knowledge Chat** product, hosted free on **GitHub Pages** at the root domain. That is this repo's entire job.

**⚠️ This repository is PUBLIC. Everything in it is visible to the whole internet, forever (including git history).**

## What lives here — and what never does

| ✅ In this repo | ❌ Never in this repo |
|---|---|
| `index.html` — the landing page (single file, inline CSS) | Secrets of any kind: passwords, API keys, tokens, `.env` |
| `CNAME` — the custom domain for GitHub Pages | The 37 knowledge-base documents (they ARE the paid product) |
| `AGENTS.md`, `CLAUDE.md`, this README | Any login/paywall/chat code — the paid app lives on Framer + Memberstack |
| Optional: `assets/` for an image or favicon | Analytics trackers, forms, JavaScript frameworks, build tools |

## Architecture (why this repo is so small)

```
yourdomain.com  (THIS REPO, GitHub Pages, free)
   └── index.html — marketing page + "Get access" button
                          │
                          ▼
app.yourdomain.com  (Framer + Memberstack + Stripe, paid)
   └── login, subscription, /chat with the Chatbase bot
```

GitHub Pages is static hosting: no server, no login, no paywall possible here — by design. Do not attempt to add product functionality to this repo.

## Constraints for `index.html`

- Single file, inline CSS, system fonts, zero external dependencies, no JavaScript unless a Linear ticket explicitly requires it.
- Mobile-friendly; target < 1s load.
- Must contain: headline, 3 benefit bullets, price, FAQ, "Get access" button → `https://app.<domain>`, disclaimer ("Answers are AI-generated from our knowledge base."), footer links to the ToS/Privacy pages on the app site.

## Deployment

Push to `main` → GitHub Pages redeploys automatically (Settings → Pages: branch `main`, folder `/ (root)`). Custom domain + DNS are governed by Linear tickets **TRA-28/TRA-29** — do not change domain settings outside those tickets.

## Work management

All work is tracked in Linear (team **TRA**, project **"AI Knowledge Chat — Launch"**, epic **E6**). Agents: read [`AGENTS.md`](./AGENTS.md) before touching anything.
