# CLAUDE.md

**Read [`AGENTS.md`](./AGENTS.md) in full — it is the operating manual for all AI agents in this repo. This file only adds Claude-specific notes.**

## Claude-specific notes

- This is the **public** static landing page repo. Two absolutes from AGENTS.md: nothing secret ever gets committed (public repo, permanent history), and no product functionality gets built here (GitHub Pages is static; login/paywall/chat live on the Framer app).
- Work only from Linear tickets (team **TRA**, project "AI Knowledge Chat — Launch", epic **E6**). If the Linear MCP connector isn't available, ask the operator to enable it — do not work from memory of what the tickets said.
- Editing `index.html`: keep it a single file with inline CSS, no frameworks, no external dependencies, no JS unless the ticket demands it. After pushing, verify the live GitHub Pages URL (HTTPS, mobile width, CTA link) and screenshot into the ticket.
- Commits: `TRA-<n>: <what changed>`. Finish tickets in **In Review** with evidence; never mark Done.
- DNS/custom-domain changes happen only inside tickets TRA-28/TRA-29, following their exact steps and revert instructions.
