# Workflow 2 Clay build: New Security Leader

Built from `../workflow-spec.md` (one cell since 2026-11-27) following `new-ciso-first-90-days-clay-build-guide.md`. Flow diagram: `new-ciso-first-90-days-clay-flow.png` (spec in `new-ciso-first-90-days-clay-flow.json`).

## Clay links

Workspace "Anne's Workspace", workbook **Doppel-new security leader(180 days)**.

| Table | Link |
|---|---|
| Security Leaders (main, one row per person) | https://app.clay.com/workspaces/1475022/workbooks/wb_0towt4iY2RXznwCQmgy/tables/t_0towwt33poW7bzzqJ6D |
| Companies (one row per company) | https://app.clay.com/workspaces/1475022/workbooks/wb_0towt4iY2RXznwCQmgy/tables/t_0tox2h0DvYKHzZmQ9mn |
| excluded-companies | https://app.clay.com/workspaces/1475022/workbooks/wb_0towt4iY2RXznwCQmgy/tables/t_0towvjah88Ur3s9Z9gt |
| Contacted | https://app.clay.com/workspaces/1475022/workbooks/wb_0towt4iY2RXznwCQmgy/tables/t_0towvk7qyvEfDftkThv |

Views in `Security Leaders`: `Ready to send`, `Needs review`, `Held`, `Dropped`.

## Funnel (2026-11-27)

| Step | Count |
|---|---|
| Imported from Find People (two searches) | 498 + 45 (536 rows after dedupe on LinkedIn Profile) |
| Right title (`Title okay?`) | 54 |
| Pass person gates (12 months or less, not excluded, not contacted) | 25 |
| Companies sent to `Companies` | 25 |
| Pass company gates (HQ US/CA/AU, 501+) | 18 |
| Pass segment (A to D) | 8 (C 5, D 3; not_fit 10, unclear 0) |
| Ready to Contact | 8 |
| Verified work email on the company's domain | 8 of 8 |
| Send Ready | 8 |

Below the assignment's bar of 20 rows. Kept at 8 by the user's decision (2026-11-27); the Segment AI was proven on 2 to 3 rows before the full run.

## Credits spent (recorded on the cells)

| Step | Rows | Clay credits |
|---|---|---|
| Enrich Company | 25 | 12.5 |
| Segment (Use AI) | 18 | 3.6 |
| Find Work Email, Hunter | 8 | 3.2 |
| Find Work Email, Datagma | 1 | 0.4 |
| Email validation, Findymail | 8 | 0.8 |
| Enrich Person, Snov (dropped step) | 2 | 0.6 |
| **Total** | | **21.1** |

Searches, lookups, Send table data and formulas recorded no cost. No lead data (names, emails, CSV exports) is kept in this repo.

## Stretch steps (2026-11-27)

| Step | Status |
|---|---|
| 11. Email 1 lines as formulas | Done: `e1_line1`, `e1_line5` (line 4 is `peer_proof`; lines 2 and 3 stay in the sequencer template). Checked on one segment C and one segment D row |
| 12. Claygent fallback | Built: `Segment (web fallback)` in `Companies`, runs only when Segment is unclear or the description is empty (0 rows today, not run) |
| 13. Satellite table | Blocked until 2026-12-01: Clay's monthly search-result limit. Scope view `Segment pass (satellite scope)` is ready |
| 14. Sequencer step | Skipped for now (user decision): no sender accounts, sequencer not chosen yet |

## Audience segment and enrich-and-route workflow (2026-11-29 to 2026-11-30)

Assignment: one Audience segment connected to a workflow that enriches and routes records. Built through the Clay CLI from the Context OS (`context/icp/icp.md`, `context/icp/signal-matrix.md`) and the Workflow 2 Clay build above. **Status: draft, tested on 6 companies, not published.**

### Links

| What | Link or id |
|---|---|
| Workflow **WF2 · ICP enrich and route (companies)** | https://app.clay.com/workspaces/1475022/terracotta/tc-workflows/wf_0tp9qu1NabNbiAAWMwG |
| Source segment **WF2 · New security leader companies to route** (the trigger) | `audseg_0tp9qts7NoYGUUk4UfU` (Audiences > Companies > Segments) |
| Destination segment **WF2 · Ready** | `audseg_0tpbafnJ6P9hAtcSHq7` |
| Destination segment **WF2 · Needs research** | `audseg_0tpbafrCYy9FfpfTnzE` |

### 1. Criteria

**Companies from the Workflow 2 build (a security leader new in the role in the last 12 months, HQ in the US, Canada or Australia, 501+ staff, not a Doppel customer or competitor) that have a domain and have not been routed yet.**

- **Companies, not people:** the fit questions (segment, brand exposure, HQ) are about the company, and Workflow 2 already keeps one new security leader per company. Keeping people out of Audiences also keeps personal data out of the test.
- **Segment filter:** `GTM Workflow` = `wf2-new-security-leader` AND `Domain` is not empty AND `ICP Route` is empty.
- **Exclusions and why:**
  - Doppel customers and the 7 competitors: never pitch them. Removed upstream by `is_excluded` in `Security Leaders` (the `excluded-companies` table), so only companies that passed it are loaded.
  - Companies with no domain: Enrich company needs a domain to find the company.
  - Companies already routed: once `ICP Route` is written, the company leaves the segment, so nothing is enriched or paid for twice.

### 2. Enrichment

**Clay's Enrich company** (catalog 0.5 data credits), input: the company's Domain from the segment record. It returns HQ country, employee count and size range, industry, website and description. It affects qualification directly: the HQ country is a gate, and the description is what the two Classify steps read (segment A to D from `signal-matrix.md`; brand exposure, the "main qualifier" in `icp.md`). Size is written as a tag only (1000+, 201-1000, under 200), because `icp.md` says size is "a tag, never a filter".

**Record identifier preserved:** every write-back looks the company up by its Audiences record id from the trigger (`lookupFields|id` = `$.fields.id`), so results land on the same record and no duplicate is created.

### 3. Routing rule

A code step (no AI) sets `ICP Route`, then a rules Conditional sends each company to one write-back branch. Checked in this order:

1. **Not a fit** (clear disqualifiers first): HQ known and outside the US, Canada and Australia; or segment `not_fit` with at least 70% confidence; or brand exposure `not_visible` with at least 70% confidence.
2. **Needs research**: segment or brand exposure under 70% confidence, or HQ country unknown. The reason names the unsure step and its top two scores, for example "Segment unclear: C 60%, D 34% (minimum 70%)".
3. **Ready**: `tier1_ready` for segments A, B and C (Tier 1 proof in `icp.md`), `tier2_ready` for segment D (Tier 2).

**Visible destinations:** each branch writes `ICP Route`, `ICP Route Reason`, `ICP Segment`, `Brand Exposure`, `Size Band`, employee count, industry and country onto the record. The segments **WF2 · Ready** and **WF2 · Needs research** filter on `ICP Route`, so routed companies show up there in Clay. Next action: Ready companies go on to the security leader and the approved copy; Needs research companies are checked by a person, who records the decision with the workflow's second entry point, **Load or update company in Audiences** (manual trigger; also used to load companies, because Clay only runs Write to Audiences inside a workflow).

Steps: Segment trigger > Enrich company > Classify ICP segment > Classify brand exposure > Apply ICP gates and pick route (code) > Route by ICP fit (conditional) > Write back · Ready / Not a fit / Needs research.

### 4. Cost and test evidence

| | Estimate | Actual (from the runs) |
|---|---|---|
| Per company | 0.5 data credits (Enrich company catalog price) + AI unknown | **0.5 data credits + 1 action credit** |
| Test 1 (1 company, 2026-11-29) | | 0.5 data + 1 action |
| Test 2 (5 companies, 2026-11-30) | 2.5 data + 5 action (from test 1) | **2.5 data + 5 action** |
| Loading companies and hand decisions | | 0 |

Sample check before the paid test: the source segment held exactly the 5 loaded companies, each with a domain, the `wf2-new-security-leader` tag and no route. Real company names stay in Clay; here they are test companies 1 to 6.

| Test company | Enrich company | Segment | Brand exposure | Route from the run | Result |
|---|---|---|---|---|---|
| 1 | US, 1,874 staff, financial services | C at 60% (D 34%) | exposed 70% | Review (old name for Needs research) | **Hand decision: Ready, tier1_ready** |
| 2 | US, 5,229, software | C 98% | exposed 99% | **tier1_ready** | As expected |
| 3 | US, 1,114, software | D 100% | not_visible 67% | **needs_research** | Borderline B2B brand, left for a person |
| 4 | US, 7,937, biotech | not_fit 99% | not_visible 52% | needs_research | **Wrong: should be Not a fit.** Taken out by hand (route set to not_fit), then the rule was fixed (clear disqualifiers first) and retested on 8 cases |
| 5 | US, 717, AI | D 97% | exposed 79% | **tier2_ready** | The Workflow 2 table had marked it not_fit; against the ICP it qualifies |
| 6 | CA, no count (size range 201-1000), software | D 98% | not_visible 100% | **not_fit** | Size was only a tag; it failed on brand exposure |

Every record was read back from Audiences after its run: the written fields match the run output. Segment counts after the test: source queue 0, **WF2 · Ready 3**, **WF2 · Needs research 1**.

Evidence: run ids `wfr_c50cd03186f9bc83f6697d091710c188` (test 1) and `wfr_c99820d73bba13d7114040b8894df95b`, `wfr_a4d40801761dc4f3eced687a865031ba`, `wfr_9884eb8e14937b29e262137d90fcad45`, `wfr_74f74c2b1cc0c89b1ae9712689950ed5`, `wfr_220befcad44295ccab9af9f7a76213a3` (test 2), in the workflow's Runs tab.

### Open

- Publish the workflow (asks first): until then it only runs as a test.
- Load the other Workflow 2 companies (19 left in `Companies`) through the load path; about 0.5 data + 1 action credit each to route.
- Confidence minimum stays 70% (test company 1 showed business banking apps sit between C and D).
