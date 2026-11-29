# Workflow Spec: New Security Leader, First 180 Days

**Status:** COPY-APPROVED 2026-11-29 · STRUCTURE-APPROVED 2026-11-22, routing changed and re-approved 2026-11-27 · E1 approved 2026-11-27 · E2, E3, DM1, DM2 approved 2026-11-29

Source idea: idea 9, "New CISO, first 90 days" (Tier 2, New Hire), in `output/campaigns/campaign-strategy.md`. The window was widened to 180 days, then to 12 months, by the user on 2026-11-22. This is now the main workflow; `output/campaigns/recent-scam-warning-crypto/workflow-spec.md` is paused (too few rows for the Clay test).

Structure only. No copy is written here; `/campaign-copy` turns the approved angles into copy.

**Folder name:** the folder keeps the slug `new-ciso-first-90-days` from idea 9, although the window is now 12 months and the titles go beyond CISO. It was already pushed and linked from the build plan, so it was not renamed (user decision 2026-11-22).

**Clay readiness review (2026-11-22):** fixes from the build guide's "Things the spec needs to fix" applied with the user's agreement: start date as months, industry as exclude plus segment AI, optional `Still Employed?` gate, Advance volume line, REA named in copy, Contacted matched on LinkedIn URL only. Titles left as they are.

**Routing change (2026-11-27, user decision):** the outside hire vs internal promotion router is removed. It needed the person's previous employer, and Clay's Enrich Person (Snov "enrich person by social v2") returned no ended roles for either test row (test rows 1 and 2): only open roles, the current one plus side roles. With no previous company every row would have been `unknown` and held. The workflow now has **one cell and one angle for every new security leader**: strengthen their defenses against AI-driven impersonation, phishing and scams, tested against what they use today (section 5). Removed: signal 2 (`hire_type`), signal 4 (`previous_company`), the optional `Still Employed?` gate, the held state, `{{previous_company}}` and `{{route_cell}}`. Enrich Person is no longer needed.

---

## 1. Mother Intent (Trigger) [ENGINE]

**A company in segments A to D has a CISO or Head of Security who started in the role in the last 12 months.**

- Catalog match: "New leadership (past 90/180 days)" in `knowledge-base/playbooks/workflow-anatomy.md`. Built with Clay Find People, filtering on title and start date.
- The trigger is about the role (someone new to the job), not about the company's industry. Industry is set in section 2.
- **Untested signal.** `context/icp/icp.md` lists "a new CISO" under "Kept out of the table (untested)", and `campaign-strategy.md` marks it INFERRED. This workflow tests it; it does not claim the signal is proven. See "How to test the signal" at the end.

Approved by the user 2026-11-22 (180 days). **Widened to 12 months by the user 2026-11-22 during the Clay build** (assignment Step 9 allows widening one filter): with 6 months, only 8 companies passed every gate, Clay's people search limit was reached, and 30 right-title leaders had started more than 6 months ago.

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
- Current role at this company, start date within the last 12 months, counted from the day the search runs. In Clay this is **12 months or less in the current role**, because Clay stores start dates as `YYYY-MM`.
- Titles are kept as written (user decision 2026-11-22): "Deputy CISO", "Associate CISO" and "Head of Security Operations" also match the regex in section 4 and count.
- **Added 2026-11-22 (user decision, during the Clay build):** Chief Security Officer (spelled out, or "CSO" only when the title also says security, because CSO also means Chief Strategy or Sales Officer). The regex also accepts the spelled-out and senior forms of the approved titles: "Vice President", "SVP", "EVP" for VP, and "Head of Cybersecurity" / "Head of Cyber Security" for Head of Security. In the first import only 18 of 498 titles matched; the rest were mostly non-security executives (for example "Executive Vice President", "Senior Vice President Technology") that Clay's title search let through.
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
| 1 | Trigger: new security leaders | Clay Find People: title, company HQ (US, CA, AU), company size 501+, industry, time in current role up to 12 months | Free to search. The start-date filter is **[verify]**. If Find People has none, Clay Enrich Person reads the current role's start date from work history (paid, on title matches only) |
| 2 | Start date, LinkedIn URL | Find People result | Free. Enrich Person (previous role) was dropped 2026-11-27 with the routing change: Snov returned no ended roles on 2 of 2 test rows |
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
| ~~Still employed (optional)~~ | Removed 2026-11-27: it read the Enrich Person work history, which is no longer run | none |

### Signals

| # | Signal | Role | How it's read | Output |
|---|---|---|---|---|
| 1 | New security leader | **trigger** | Title matches `/\b(ciso\|chief information security officer\|chief security officer)\b\|head of (information \|cyber ?)?security\|head of cyber defen[cs]e\|\b(vp\|svp\|evp\|vice president\|senior vice president\|executive vice president)\b,?( of)? (information \|cyber ?)?security\|\bcso\b.*security\|security.*\bcso\b/i` (widened 2026-11-22, see section 2) **and** does not match `/interim\|acting\|fractional\|virtual\|vciso\|advis\|consult/i` **and** the current role's start date is within the last 12 months. A start date with month and year only counts as the 1st of that month | `new_security_leader` true/false, `leader_title`, `start_date` |
| 3 | Segment | **context-clause** | Use AI on company name and description. Output JSON: `segment` (`A`, `B`, `C`, `D`, `not_fit`, `unclear`) and `evidence` (an exact quote under 25 words). `not_fit` and `unclear` fail `Segment Pass?` | `segment`. Picks the peer proof line only; never picks the angle |

Signals 2 (`hire_type`, router) and 4 (`previous_company`) were removed 2026-11-27: no source gave the previous employer. Numbers are kept so the Clay build notes still match.

No router and no count routes, so no count clusters. Days in role is not used: every leader within 12 months is treated the same.

Approved by the user 2026-11-22 (router option 1: outside hire vs internal promotion). **Router removed by the user 2026-11-27**; the segment router and the scam warning router stay dropped.

---

## 5. Routing matrix with angles [ENGINE]

No router. **1 cell, no held state** (changed 2026-11-27; the old cells A outside hire and B internal promotion needed `hire_type`, which no source could fill).

| Cell | Deterministic read | What it tells us (inferred situation) | The angle it earns |
|---|---|---|---|
| **New security leader** | `new_security_leader` = true **and** every gate passes | In their first year they set the security plan and review the tools and processes they inherited: brand protection, email security, staff training, manual reports to platforms. Meanwhile attackers use AI to produce fake sites, accounts, ads and deepfakes faster than manual processes keep up (Doppel's framing: "Modern threats operate at machine speed. Traditional defenses don't.", `context/docs/research/voice.md`) | **Find out whether your current defenses keep up with AI-driven impersonation, phishing and scams, and use the answer in your first-year plan.** Doppel finds attacks as connected campaigns and takes them down at the source, and trains staff with deepfake simulations (`context/messaging/messaging.md`, pillars 1, 2 and 4). The ask: a short side-by-side test against what they use today (the two-week POC, `context/positioning/positioning.md`). Proof: the segment peer (`{{peer_proof}}`, from `facts.md`) |

**Copy rules for this cell:**
- Never state or imply that `{{company_name}}` is being impersonated: nothing in the data checks that. Offer to look instead.
- Never name or guess their current vendor or tools. Say "what you use today".
- Never promise to prevent every attack. Doppel's own framing is stopping and taking down campaigns.
- The AI-era line comes only from `context/messaging/facts.md`, "AI-era framing lines" (added 2026-11-27): "machine speed", "Outpace AI-driven attacks", or the About page line. At most one per message.
- The side-by-side test ask is backed by the REA Group two-week POC line (`facts.md`). The a16z quote is not used: Andreessen Horowitz is an investor, and `facts.md` bars it as customer proof.

**Branch coverage:** the one cell has `{{first_name}}`, `{{company_name}}`, `{{leader_title}}`, `{{peer_name}}`, `{{peer_proof}}`. Segment D has a blank `{{peer_proof}}` and the angle still holds without it. The angle infers what the person is doing (setting a plan, reviewing inherited tools), not how they feel.

**Niche-native test:** "check whether the defenses you inherited keep up, before your first-year plan is set" only works for a security leader who is new to the role; an established leader set that plan years ago.

Approved by the user 2026-11-22 (two cells). **Replaced by one cell, approved by the user 2026-11-27.**

---

## 6. Variables contract [ENGINE]

| Variable | Source field | Exists in branches |
|---|---|---|
| `{{first_name}}` | Find People: first name, cleaned (capitalised, no emoji or suffix) | All |
| `{{company_name}}` | Enrich Company: company name, cleaned (no "Inc", "Ltd", "LLC", "Pty") | All |
| `{{leader_title}}` | Find People: current title, as written | All |
| `{{peer_name}}` | Formula from `segment`: A = "Advance", B = "Coinbase", C = "REA Group", D = "Notion" | All |
| `{{peer_proof}}` | Formula from `segment`, verbatim from `context/messaging/facts.md`: A = the Advance volume line, "Takedowns went from about 10 a year to over 150 in the first year and 250 in the second" (not the speed line: `facts.md` bans speed races; copy always introduces "Advance, a family-owned holding company"); B = the Coinbase first-person line; C = the REA Group two-week POC line (its approved phrasing says "the company", so copy names REA Group around it); D = blank | All (D: blank) |

`{{previous_company}}` and `{{route_cell}}` were removed 2026-11-27 with the router.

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
2. **Signal converts (after sending):** send the same copy to new leaders (12 months or less) and to established leaders (over 2 years) at similar companies, about 100 sends each. Compare reply and meeting rates. Log the result in `knowledge-base/learnings/`; only then can `icp.md` move "new CISO" out of "untested".

---

## Copy

Campaign: New Security Leader, First Year. Signal play, research voice. One cell (section 5). Channel: email and LinkedIn, 3 emails and 2 DMs (empty connection request). Timing: day 0 E1, day 1 connection request, DM 1 on accept, day 3 E2, day 10 E3, day 12 DM 2. Sender: `{{sender_name}}` (dry run).

### Email 1 (approved 2026-11-27)

**Subject** (same for the whole thread): `{tools you inherited|first-year security plan|inherited security stack}`

```
{{first_name}},

{Now that you're running|With you now running} security at {{company_name}}, {my guess is|I'd imagine} you're {deciding|working out} which of the tools you inherited {stay|make the cut}.

Impersonation and phishing {now move|run} at machine speed, so the {real|bigger} question is probably whether those tools keep up.

At Doppel, we find fake accounts, sites and apps using your name and get them taken down at the source.

{{peer_proof}}

{Who handles|Who owns} impersonation takedowns at {{company_name}} today, your team or a vendor?

{{sender_name}}
```

**`{{peer_proof}}`** (dynamic by `segment`, no spintax; A to D is exhaustive for rows that pass `Segment Pass?`, so no fallback):
- + SEGMENT A: For Advance, a family-owned holding company, takedowns went from about 10 a year to over 150 in the first year and 250 in the second.
- + SEGMENT B: With us, Coinbase's Trust & Safety team has taken down over 800 social media accounts and 1000+ fraudulent domains.
- + SEGMENT C: In a two-week test with REA Group, we found more fake apps than the company had found in the previous year.
- + SEGMENT D: Notion's security team works with us too. (Name only: `facts.md` has no approved result for Notion.)

Notes: the "machine speed" line is a close paraphrase of the `facts.md` AI-era line, without "Traditional defenses don't" (next to "the tools you inherited" it would read as a jab at their tools). The side-by-side test offer is held for E2 so E1 asks one thing. "POC" is written "two-week test".

**Sample (a made-up segment C lead: Sam at Northwind Pay; real lead data stays out of the repo):**

> **Subject:** tools you inherited
>
> Sam,
>
> Now that you're running security at Northwind Pay, my guess is you're deciding which of the tools you inherited stay.
>
> Impersonation and phishing now move at machine speed, so the real question is probably whether those tools keep up.
>
> At Doppel, we find fake accounts, sites and apps using your name and get them taken down at the source.
>
> In a two-week test with REA Group, we found more fake apps than the company had found in the previous year.
>
> Who handles impersonation takedowns at Northwind Pay today, your team or a vendor?
>
> {{sender_name}}

### Email 2 (approved 2026-11-29)

Day 3, same thread (subject "Re:" plus the E1 subject). Adds the side-by-side test held back from E1. Static: no dynamic lines, no proof line (segment C already saw REA Group in E1).

```
{{first_name}},

{One way to answer that|A simple way to test that} question: {run us side by side with|put us next to} what you use today for two weeks.

We'd {search|check} social, domains and app stores for anything using {{company_name}}'s name, and you'd compare what each side {finds|turns up}.

{That gives you|You'd come away with} a clear answer for your plan, either way.

{Would a test like that be useful|Would that help}?

{{sender_name}}
```

Notes: two weeks matches the REA Group two-week POC (`context/messaging/facts.md`, `context/positioning/positioning.md`); the channels come from Doppel's coverage list (`context/docs/research/company.md`). "Either way" keeps the insult test: it does not assume their current tools lose.

### Email 3 (approved 2026-11-29)

Day 10, same thread. Adds the people side (pillar 4, `context/messaging/messaging.md`) and closes on the referral CTA (`facts.md`, CTA ladder).

```
{{first_name}},

{One more piece|The other half of this} for {this year's plan|your plan this year}: your own people.

{As well as|Besides} taking down fake accounts and sites, Doppel {protects people|defends staff} from AI-powered impersonation, with deepfake simulations and training so {staff|your team} {learn to spot|practice spotting} a fake executive before an attacker tries it for real.

{Does staff security training sit with your team|Is staff security training on your side}, or should I {ask|talk to} someone else?

{{sender_name}}
```

Notes: the AI-era line is the About page phrasing in `facts.md` (the only one in E3). No simulation numbers: the "9 min" and "100%" figures in `messaging.md` are not in `facts.md`.

### LinkedIn (approved 2026-11-29)

**Connection request** (day 1): empty, no note.

**DM 1** (on accept):

```
{{first_name}}, is {reviewing|a review of} your impersonation and phishing defenses part of your first-year plan, or {already done|already behind you}?
```

**DM 2** (day 12):

```
Asking because we run two-week side-by-side tests against what teams use today. {Happy|Glad} to set one up for {{company_name}} if {useful|it helps}.
```

Notes: DM 1 is an either/or question about plans, answerable by a stranger. DM 2 has no proof point so segment C does not see REA Group a second time.

### Assembled sample: full sequence (made-up segment C lead, Sam at Northwind Pay; first spintax option)

> **Email 1, day 0. Subject:** tools you inherited
>
> Sam,
>
> Now that you're running security at Northwind Pay, my guess is you're deciding which of the tools you inherited stay.
>
> Impersonation and phishing now move at machine speed, so the real question is probably whether those tools keep up.
>
> At Doppel, we find fake accounts, sites and apps using your name and get them taken down at the source.
>
> In a two-week test with REA Group, we found more fake apps than the company had found in the previous year.
>
> Who handles impersonation takedowns at Northwind Pay today, your team or a vendor?
>
> {{sender_name}}

> **LinkedIn, day 1:** empty connection request. **DM 1 on accept:** Sam, is reviewing your impersonation and phishing defenses part of your first-year plan, or already done?

> **Email 2, day 3. Subject:** Re: tools you inherited
>
> Sam,
>
> One way to answer that question: run us side by side with what you use today for two weeks.
>
> We'd search social, domains and app stores for anything using Northwind Pay's name, and you'd compare what each side finds.
>
> That gives you a clear answer for your plan, either way.
>
> Would a test like that be useful?
>
> {{sender_name}}

> **Email 3, day 10. Subject:** Re: tools you inherited
>
> Sam,
>
> One more piece for this year's plan: your own people.
>
> As well as taking down fake accounts and sites, Doppel protects people from AI-powered impersonation, with deepfake simulations and training so staff learn to spot a fake executive before an attacker tries it for real.
>
> Does staff security training sit with your team, or should I ask someone else?
>
> {{sender_name}}

> **DM 2, day 12:** Asking because we run two-week side-by-side tests against what teams use today. Happy to set one up for Northwind Pay if useful.

Before launch: a final manual read against `knowledge-base/playbooks/copy-iron-laws.md`. Nothing is sent (dry run, section 7).
