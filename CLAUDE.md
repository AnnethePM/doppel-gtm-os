# Doppel GTM Context OS

## Company

Doppel (https://www.doppel.com) sells an AI social engineering defense platform that combines Digital Risk Protection (brand and executive impersonation takedowns), Human Risk Management (simulation and training) and Email Security. Source: https://www.doppel.com/ (checked 2026-11-12), summarized in `context/docs/research/company.md`.

## Key files

Every file in the repo, except `.claude/skills/` and `tools/`, which are listed by folder under Skills and Tools. Folders with only a `.gitkeep` are empty.

**Root**
- `CLAUDE.md`: this file
- `README.md`: short repo overview
- `.gitignore`: keeps `.env`, data exports, the Clay session cookie and local settings out of Git
- `.mcp.json`: project MCP servers (Notion, `https://mcp.notion.com/mcp`); holds no credentials

**Research** (`context/docs/research/`, raw and sourced, checked 2026-11-12)
- `company.md`: products, pricing, partners, funding, team, leadership
- `customers.md`: named customers, case studies, quotes
- `competitors.md`: competitors and how each positions itself
- `market.md`: regulation and urgency
- `signals.md`: buying signals
- `voice.md`: how Doppel describes itself
- `visual.md`: logo, colors and fonts observed in the site code (checked 2026-11-13; no public brand guide)

**ICP** (`context/icp/`)
- `icp.md`: five-layer ICP, plus who is not a fit
- `personas.md`: champion, economic buyer, influencer
- `signal-matrix.md`: segments x personas, signals, workflow tracker

**Positioning** (`context/positioning/`)
- `value-proposition.md`: job to be done, pain, gain and proof per persona
- `positioning.md`: category, target, alternative, unique value, proof, positioning statement
- `competitors.md`: competitor table, where Doppel wins and loses, how to respond

**Messaging** (`context/messaging/`)
- `messaging.md`: core message, four pillars with proof, persona angles, words to use and avoid

**Brand kit** (`context/brand-kit/`)
- `brand.md`: tone of voice, key phrases and visual identity observed on the site

**System design and proof** (`context/docs/`)
- `gtm-system.md`: outbound GTM system (12 steps, decisions, four-pillar check); Step 10 holds the HubSpot CRM design (lifecycle, deal stages, fields, owners, handoffs)
- `case-studies.md`: every customer story found (customer, size, industry, problem, result, quote, source)

**Diagrams** (`diagrams/`)
- `doppel-gtm-system.json`: flow chart spec of `gtm-system.md` (miro-gtm-flowchart); `.svg` and `.png` are its build. Board: https://miro.com/app/board/uXjVEOVTIaw=/

**Campaigns** (`output/campaigns/`)
- `campaign-strategy.md`: 20 outbound campaign ideas, ranked by signal strength and data ease (2026-11-13)
- `recent-scam-warning-crypto/workflow-spec.md`: Workflow 1 spec (PAUSED 2026-11-22; was STRUCTURE-APPROVED 2026-11-18, copy pending); `clay-build/` holds its Clay build guide and flow diagram
- `new-ciso-first-90-days/workflow-spec.md`: Workflow 2 spec, new security leader in the last 12 months (COPY-APPROVED 2026-11-29: 3 emails, 2 LinkedIn DMs); `clay-build/` holds its Clay build guide, flow diagram and `README.md` (table links, funnel, credits)

**Playbooks** (`knowledge-base/playbooks/`, from the GTM Starter Kit)
- `signal-matrix-framework.md`, `workflow-anatomy.md`: targeting and workflow method
- `copy-frameworks.md`, `copy-iron-laws.md`, `copy-bans.yaml`, `linkedin-dm-frameworks.md`: copy rules
- `templates/facts-template.md`: template for `context/messaging/facts.md`
- `clay/actions-data-credits.md`, `clay/expert.md`, `clay/formulas.md`, `clay/iron-laws.md`, `clay/prompts.md`: Clay build rules

**Weekly files**
- `weekly-priorities/2026-W46.md`: this week's goals and status
- `work-log/2026-W46.md`: last week's timestamped log
- `work-log/2026-W47.md`: this week's timestamped log (no `weekly-priorities/2026-W47.md` yet)

**Empty, to fill:** `knowledge-base/learnings/`, `meetings/`

## How this folder works

- `.claude/skills/`: reusable Claude skills for repeat GTM tasks. Read when a task matches a skill.
- `context/icp/`: ideal customer profiles and buyer personas. Read before any targeting, prospecting, or copy.
- `context/positioning/`: market category, competitors, differentiators. Read before writing anything that compares or positions Doppel.
- `context/messaging/`: approved value props, messaging pillars, proof points. Read before writing any copy.
- `context/brand-kit/`: voice, tone, visual guidelines, logos. Read before producing anything customer facing.
- `context/docs/research/`: raw research notes and sources on the company and market. Read when you need to verify or cite a fact.
- `knowledge-base/playbooks/`: step-by-step processes that work. Read before running a repeatable motion.
- `knowledge-base/learnings/`: what worked, what failed, and why. Read before planning new campaigns.
- `meetings/`: meeting notes and transcripts, one file per meeting. Read when a task references a past conversation.
- `output/campaigns/`: finished and draft campaign assets. Read to reuse or update past work; write new deliverables here.
- `tools/`: scripts and integrations used by this repo. Read when a task needs automation or external data.
- `weekly-priorities/`: one file per ISO week (e.g. `2026-W46.md`) with that week's goals. Read at the start of every session.
- `work-log/`: one file per ISO week, matching weekly-priorities, with timestamped entries. Write to it after every change.

## Rules

1. Cite a source (URL or file path) for every company fact.
2. Never invent numbers. If a number has no source, leave a placeholder and flag it.
3. No em dashes in any copy.
4. Ask before sending or publishing anything.
5. Log every change in this week's work log (`work-log/YYYY-Www.md`) with a timestamp.

## Skills

From the GTM Starter Kit (bolaji-ships/gtm-starter-kit). Type `/` in a new session to see them.
- Research to copy, in order: `campaign-strategy`, `signal-matrix`, `build-workflow-spec`, `campaign-copy`. Plus `miro-gtm-flowchart` to draw the system.
- Clay build guide (instructions only, never touches Clay): `clay-build-plan` turns an approved workflow spec into a step-by-step Clay build guide (Markdown) plus a swimlane flow diagram (PNG; its `scripts/render_flow.py` needs Chrome and selenium).
- Clay builds (use `tools/rex`): `build-clay`, `prompt-builder`, `campaign-contract`, `design-clay-table-json`, `import-clay-table`, `save-clay-schema`, `calculate-costs`, `workspace-cost-audit`, `export-tables`, `campaign-qa`.
- Research and deliverability: `crawl4ai`, `agent-browser`, `inbox-placement-test`.

## Tools

- Clay: enrichment, signals and list building. Claude works in it through `tools/rex/` (unofficial SDK, your browser session; start with `GETTING_STARTED.md`).
- n8n: workflow automation.
- crawl4ai (`tools/crawl4ai/`) and agent-browser (`tools/agent-browser/`): web crawling and browser automation. Installed separately.
- Miro: GTM flow charts via `miro-gtm-flowchart`. Needs the Miro MCP.
- Notion: read-only copy of the Context OS, "Doppel Mock GTM OS": https://app.notion.com/p/417bc1132dba813eb5c5ffeb80bd0717 . Mirrors `context/` and `output/`, one page per file, except the raw research and `context/messaging/facts.md`. GitHub stays the source of truth: edit files here, then republish the changed pages. Needs the Notion MCP (`.mcp.json`).
- EmailBison and MailReach: inbox placement tests via `inbox-placement-test`.
- HubSpot: CRM (confirmed 2026-12-04). Lifecycle, deal stages, fields, owners and handoffs are in `context/docs/gtm-system.md` Step 10.
- To decide later: email sequencer, LinkedIn outreach tool.
