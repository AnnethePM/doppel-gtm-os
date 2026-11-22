# Workflow Spec: New Security Leader, First 180 Days

**Status:** STRUCTURE-APPROVED 2026-11-22 · copy pending

Source idea: idea 9, "New CISO, first 90 days" (Tier 2, New Hire), in `output/campaigns/campaign-strategy.md`. The window was widened to 180 days by the user on 2026-11-22. This is now the main workflow; `output/campaigns/recent-scam-warning-crypto/workflow-spec.md` is paused (too few rows for the Clay test).

Structure only. No copy is written here; `/campaign-copy` turns the approved angles into copy.

**Folder name:** the folder keeps the slug `new-ciso-first-90-days` from idea 9, although the window is now 180 days and the titles go beyond CISO. It was already pushed and linked from the build plan, so it was not renamed (user decision 2026-11-22).

**Clay readiness review (2026-11-22):** fixes from the build guide's "Things the spec needs to fix" applied with the user's agreement: start date as months, industry as exclude plus segment AI, optional `Still Employed?` gate, Advance volume line, REA named in copy, Contacted matched on LinkedIn URL only. Titles left as they are.

---

## 1. Mother Intent (Trigger) [ENGINE]

**A company in segments A to D has a CISO or Head of Security who started in the role in the last 180 days.**

- Catalog match: "New leadership (past 90/180 days)" in `knowledge-base/playbooks/workflow-anatomy.md`. Built with Clay Find People, filtering on title and start date.
- The trigger is about the role (someone new to the job), not about the company's industry. Industry is set in section 2.
- **Untested signal.** `context/icp/icp.md` lists "a new CISO" under "Kept out of the table (untested)", and `campaign-strategy.md` marks it INFERRED. This workflow tests it; it does not claim the signal is proven. See "How to test the signal" at the end.

Approved by the user 2026-11-22 (180 days).

---

## 2. Inclusion / Exclusion [ICP]

### Include

**ICP box** (`context/icp/icp.md`, `context/icp/signal-matrix.md`):

| Filter | Value | Source |
|---|---|---|
| Geography | HQ in the United States, Canada or Australia | `signal-matrix.md` segments A to D; `icp.md` (North America first, Australia second) |
| Size | 501+ employees | Same floor as Workflow 1 (user decision 2026-11-18). `icp.md` makes size a tag, not a fit test; here it is a search floor only |
| Segment | One of: **A** investment and holding firms, **B** crypto and web3, **C** consumer platforms with an app, **D** tech and SaaS with a branded login. Clay's people search can only exclude industries, so the search excludes Staffing and Recruiting, Government Administration, Non-profit Organizations, Higher Education, and Hospitals and Health Care, and the segment AI (section 4) decides A to D | `signal-matrix.md` lines 26 to 29 |
| Brand exposure | At least one of: a consumer app, a public community, a token or NFTs, executives who face investors or the public | `icp.md` qualifiers (the main qualifier) |

**Trigger definition:**
- Titles (economic buyer, `context/icp/personas.md`): Chief Information Security Officer / CISO, Head of Security, Head of Information Security, VP of Security / VP Information Security, Head of Cyber Defence.
- Current role at this company, start date within the last 180 days, counted from the day the search runs. In Clay this is **6 months or less in the current role**, because Clay stores start dates as `YYYY-MM`.
- Titles are kept as written (user decision 2026-11-22): "Deputy CISO", "Associate CISO" and "Head of Security Operations" also match the regex in section 4 and count.
- Internal promotions count: someone promoted into the role is new to it.

**Recipient:** the new security leader. One person per company (the economic buyer in `personas.md`).

### Exclude

| Who | Why | How |
|---|---|---|
| Doppel customers | Never pitch a customer | `Excluded Companies` table, keyed on domain (reused from Workflow 1) |
| 7 competitors: BrandShield, ZeroFox, Bolster, Netcraft, Allure Security, Red Points, Memcyco | Never pitch a competitor | Same table |
| Interim, acting, fractional, virtual or advisory titles (for example "Interim CISO", "vCISO", "Security Advisor") | Temporary or outside leaders rarely own a new tool decision (INFERRED) | Title regex (section 4) |
| Titles without security: CTO, CIO, Head of IT | Keeps the trigger deterministic. `personas.md` says the CTO is sometimes the buyer, but routing on that would be a guess | Title regex |
| Champion titles: Director of Cybersecurity, Security Analyst, Security Engineer | Champion, not economic buyer; a different workflow | Title regex |
| Companies with no public brand, app or visible executives | "Not a fit" in `icp.md` | Segment AI (section 4) |
| People contacted in the last 90 days | No double touch | `Contacted` table, matched on LinkedIn URL only (a domain match would also block a new leader at a company where someone else was contacted) |

Approved by the user 2026-11-22.

---

## 3. Sources [ENGINE]

People-first: the trigger happens to a person, so the main table is **People** (one row per new security leader). Each person's company is checked once in a **Companies** table.

| # | What | Source | Notes |
|---|---|---|---|
| 1 | Trigger: new security leaders | Clay Find People: title, company HQ (US, CA, AU), company size 501+, industry, time in current role up to 180 days | Free to search. The start-date filter is **[verify]**. If Find People has none, Clay Enrich Person reads the current role's start date from work history (paid, on title matches only) |
| 2 | Start date, previous role, LinkedIn URL | Find People result; Clay Enrich Person for the previous role (work history) | Find People usually shows only the current role, so the previous role likely needs Enrich Person, about 1 Action per person **[verify]** |
| 3 | Company facts: HQ country, employee count, industry, description | Clay Enrich Company on the person's company domain | Once per company |
| 4 | Exclusions | `Excluded Companies` table (customers and 7 competitors, keyed on domain) | Reused from Workflow 1 |
| 5 | Already contacted | `Contacted` table (stands in for the CRM) | Lookup on LinkedIn URL |
| 6 | Segment and brand exposure | Clay Use AI on company name and description: fixed labels plus an evidence quote | Same pattern as Workflow 1's Segment B check, widened to 4 segments |
| 7 | Work email | Clay email waterfall (several finder providers in order), then strict validation | Then `Email Matches Company?` and `Send Ready?` gates |

Not used: job posts and funding (untested in `icp.md`, would not change the angle, cost Actions without filtering anyone), and the recent scam warning (removed by the user 2026-11-22).

Approved by the user 2026-11-22.

---

## 4. Signals table [ENGINE]

### Gates (remove rows, never pick a message)

| Gate | How it's read | Output |
|---|---|---|
| Not excluded | Lookup in `Excluded Companies` on `Clean Domain` | `is_excluded` true/false |
| HQ and size | Enrich Company: HQ country in {US, CA, AU} and employee count of 501 or more | `Company Gates?` true/false |
| In the ICP | Segment AI (signal 3) returns `A`, `B`, `C` or `D` | `Segment Pass?` true/false |
| Not contacted | Lookup in `Contacted` on LinkedIn URL, last 90 days | `Already Contacted?` true/false |
| Still employed (optional) | Use AI on the Enrich Person work history: does the person still hold this role at this company? Output `YES` / `NO` / `REVIEW`. `YES` or not run passes; `NO` and `REVIEW` hold the row | `Still Employed?` |

### Signals

| # | Signal | Role | How it's read | Output |
|---|---|---|---|---|
| 1 | New security leader | **trigger** | Title matches `/\b(ciso\|chief information security officer)\b\|head of (information )?security\|vp,? (of )?(information )?security\|head of cyber defen[cs]e/i` **and** does not match `/interim\|acting\|fractional\|virtual\|vciso\|advis\|consult/i` **and** the current role's start date is within the last 180 days. A start date with month and year only counts as the 1st of that month | `new_security_leader` true/false, `leader_title`, `start_date` |
| 2 | Hired from outside or promoted inside | **router** | Compare the previous role's company with the current company: same company LinkedIn URL, or same domain, or the same name after lowercasing and removing "inc", "ltd", "llc", "pty", "corp" and punctuation. Same = `internal`. Different = `external`. No previous role found = `unknown` | `hire_type` = `external` / `internal` / `unknown` |
| 3 | Segment | **context-clause** | Use AI on company name and description. Output JSON: `segment` (`A`, `B`, `C`, `D`, `not_fit`, `unclear`) and `evidence` (an exact quote under 25 words). `not_fit` and `unclear` fail `Segment Pass?` | `segment`. Picks the peer proof line only; never picks the angle |
| 4 | Previous company | **context-clause** | The company name of the role before the current one (Enrich Person work history) | `previous_company`. Used only in cell A |

No count routes, so no count clusters. Days in role is not used: every leader within 180 days is treated the same.

Approved by the user 2026-11-22 (router option 1: outside hire vs internal promotion; the segment router and the scam warning router were considered and dropped).

---

## 5. Routing matrix with angles [ENGINE]

One axis (`hire_type`), two values. **2 cells plus 1 held state.**

| Cell | Deterministic read | What it tells us (inferred situation) | The angle it earns |
|---|---|---|---|
| **A. Outside hire** | `new_security_leader` = true **and** `hire_type` = `external` | They have just joined a company whose brand they did not defend before. In the first months they are building a picture of the attack surface: which domains, accounts, apps and executives are exposed, and what the team already does about it. They work from inherited reports and tools they did not choose | **An outside map of where `{{company_name}}` is being impersonated right now, as a baseline for their plan.** Doppel gives a new leader that picture without months of work from their team. Proof: the segment peer (`{{peer_proof}}`, from `facts.md`). `{{previous_company}}` may appear once, only to acknowledge the move |
| **B. Internal promotion** | `new_security_leader` = true **and** `hire_type` = `internal` | They already know the company's impersonation history: they were there for the incidents and know which takedowns dragged on. Now the decision and the budget are theirs for the first time, so they are reviewing inherited vendors and processes and deciding what stays | **Now it's their call: test the current takedown process against Doppel before renewing what they inherited.** A short head-to-head POC (`context/positioning/positioning.md`), with the segment peer's result as the bar. No previous company in this cell |
| *Held* | `hire_type` = `unknown` | Cannot tell which situation applies | Built, not contacted (`Ready to Contact?` = false). Shown in the "Held" view for a manual check |

**Branch coverage:** cell A has `{{first_name}}`, `{{company_name}}`, `{{leader_title}}`, `{{previous_company}}`, `{{peer_name}}`, `{{peer_proof}}`. Cell B has the same without `{{previous_company}}`, and its angle does not depend on it. Neither angle infers how the person feels; inference stops at what they are doing.

**Niche-native test:** "a map of where you're impersonated, as your baseline" only works for a security leader new to a brand; "test the inherited takedown process before you renew it" only works for a leader who has just been handed that vendor decision.

Approved by the user 2026-11-22.

---

## 6. Variables contract [ENGINE]

| Variable | Source field | Exists in branches |
|---|---|---|
| `{{first_name}}` | Find People: first name, cleaned (capitalised, no emoji or suffix) | A, B |
| `{{company_name}}` | Enrich Company: company name, cleaned (no "Inc", "Ltd", "LLC", "Pty") | A, B |
| `{{leader_title}}` | Find People: current title, as written | A, B |
| `{{previous_company}}` | Enrich Person: company of the previous role, cleaned like `company_name` | A only |
| `{{peer_name}}` | Formula from `segment`: A = "Advance", B = "Coinbase", C = "REA Group", D = "Notion" | A, B |
| `{{peer_proof}}` | Formula from `segment`, verbatim from `context/messaging/facts.md`: A = the Advance volume line, "Takedowns went from about 10 a year to over 150 in the first year and 250 in the second" (not the speed line: `facts.md` bans speed races; copy always introduces "Advance, a family-owned holding company"); B = the Coinbase first-person line; C = the REA Group two-week POC line (its approved phrasing says "the company", so copy names REA Group around it); D = blank | A, B (D: blank) |
| `{{route_cell}}` | Formula: `A` if `hire_type` = `external`, `B` if `internal`, blank if `unknown` | A, B |

Rules:
- Segment D has no approved result in `facts.md` (Notion is logo-drop only, "never imply an outcome"). For D rows `{{peer_proof}}` is blank and copy must read correctly without it. **[open]** Find an approved result for segment D, or accept the name-only mention.
- Every number in `{{peer_proof}}` is copied exactly from `facts.md`: no rounding, no "up to".
- `{{start_date}}` is not a copy variable: copy never states how long the person has been in the role.

---

## 7. Cadence & channel [ENGINE]

- **Periodicity:** always-on. Find People re-runs weekly; each week adds leaders who crossed into the 180-day window and drops nobody already contacted.
- **Channel:** email and LinkedIn, the same shape as Workflow 1: 3 emails and 2 LinkedIn DMs.
- **Order:** email 1, then LinkedIn connection and DM 1, then emails 2 and 3, then DM 2. Exact days are set in `/campaign-copy`.
- **One person per company**, so no multi-thread at the same company.
- **Dry run:** nothing is sent. The sequencer and LinkedIn tool are not chosen yet (`CLAUDE.md`, "To decide later"). The Clay build ends in an export, not a send.

---

## Definition of done

- [x] Mother intent: one sentence, signal-led, matched to the catalog
- [x] Inclusion: ICP box, trigger definition and recipient, tagged [ICP]
- [x] Exclusion: who's out and why
- [x] Sources: trigger and every enrichment
- [x] Signals table: every read deterministic, every role declared
- [x] Count clusters: none route
- [x] Routing matrix with an angle per cell
- [x] Branch coverage: every angle survives on the data in its cell
- [x] Variables contract: every variable mapped to its source
- [x] Engine/ICP markers on every section
- [x] Cadence and channel declared

## How to test the signal

1. **Data exists (before building, free):** Clay Find People with the section 2 filters. Record the count with titles only, with a 90-day start date, and with 180 days. Open 3 people and check the title and start date on LinkedIn. If there is no start-date filter, use Enrich Person (section 3).
2. **Signal converts (after sending):** send the same copy to new leaders (under 180 days) and to established leaders (over 1 year) at similar companies, about 100 sends each. Compare reply and meeting rates. Log the result in `knowledge-base/learnings/`; only then can `icp.md` move "new CISO" out of "untested".
