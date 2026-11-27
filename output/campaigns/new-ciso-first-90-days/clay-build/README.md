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
