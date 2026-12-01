# Vynexa Technologies — Company Project

Parent company of the Bangladesh-focused product portfolio (BariHisab, Nimontron, Addaghor, Songsar).
Tagline: **Where Vision Becomes Technology.**

> Status: **Plan final** (2026-11-30). Name confirmed: Vynexa Technologies. Domain not chosen yet (`vynexa.com` is taken). Next: brand assets, then website.

## What this project covers
- Company plan (positioning, business model, roadmap)
- Brand identity (logo, colours, typography, voice)
- Company website
- Digital infrastructure (domain, email, GitHub, Notion, social, security)

## Folder layout
| Path | Contents |
|---|---|
| `.docs/DECISIONS.md` | Status, open decisions, what is final — start here |
| `.docs/Vynexa_Technologies_Brand_BRD.md` | Brand requirements |
| `.docs/Vynexa_Technologies_Company_Blueprint.md` | Business strategy and roadmap |
| `.docs/Vynexa_Technologies_Digital_Infrastructure_Plan.md` | Infrastructure setup plan |
| `files/` | Raw logo PNGs (originals, do not overwrite) |
| `brand/` | Final brand assets (created later) |
| `website/` | Website source (created after plan is final) |
| `CLAUDE.md` / `AGENTS.md` | Instructions for AI agents |
| `.claude/agents/` | Claude Code subagents |

## Phases
0. **Finalize plan** — done 2026-11-30.
1. **Brand assets** — vector logo, icon, favicon, colour/typography tokens. *(current)*
2. **Infrastructure** — domain, email, GitHub org, Notion, LinkedIn/Facebook (after name clearance).
3. **Website** — Astro, English + Bangla. Home, Products, Services, About, Insights, Contact, Legal.
4. **Launch review** — brand check, accuracy check, security check.

## Working with AI agents
Open this `company/` folder as the workspace in Claude Code (or any agent that reads `AGENTS.md`). The agent reads `CLAUDE.md` / `AGENTS.md` automatically.

Subagents available in Claude Code:
- `plan-finalizer` — resolve open decisions and conflicts
- `brand-guardian` — check output against the brand rules
- `website-builder` — build the site (after plan is final)
- `infra-planner` — domain/email/GitHub/social checklists

Example prompts:
- "plan-finalizer diye DECISIONS.md er open item gula ekta ekta kore resolve koro"
- "brand-guardian diye website/index.html review koro"

## Local preview
Website (once built): `cd website && npm run dev` → `http://localhost:4321/`. Static build: `npm run build` → `website/dist/`.
