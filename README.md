# H.R. 11270 — Farm, Food, and National Security Act of 2026 (Forensic Statutory Audit)

**[Open the Interactive Explorer](https://stunspot.github.io/hr11270-farm-bill-2026/)**

![H.R. 11270 Forensic Dissector Overview](overview-card.png)

A full-text beneficiary, transfer-mechanism, and baseline audit of **H.R. 11270** (*Farm, Food, and National Security Act of 2026*, 119th Congress, 2d Session, Introduced December 9, 2026 by Rep. Glenn "GT" Thompson, R-PA, and Rep. Angie Craig, D-MN) — built from the official U.S. Government Publishing Office (GPO) XML (`BILLS-119hr11270ih.xml`, **1,371 PDF pages**, **513 enacting sections**, **205,994 words**, **0 shell placeholders**).

> **Scope note:** This audit covers the released standalone Farm Bill (`H.R. 11270`), distinct from the bundled year-end Senate "megabill" criticized as over 5,000 pages that failed cloture 45–50 on December 9, 2026. On December 10, 2026, the House adopted closed rule **H. Res. 1693** by 404–17 (`H. Rept. 119-928`), waiving the 72-hour text availability rule and blocking all 14 submitted amendments. **This repository is an independent statutory reading, not a formal Congressional Budget Office (CBO) score.** Discretionary authorizations are kept strictly separate from mandatory direct spending (CCC/FCIC), and supporting policy rationales are presented alongside competing critiques without partisan labels or scores.

## Repository Contents

| File | Description |
| :--- | :--- |
| [`index.html`](https://stunspot.github.io/hr11270-farm-bill-2026/) | Offline-capable interactive editorial explorer — filter/search all 398 two-sided ledger entries, 100 narrow carve-outs, 513 sections, 14 cross-title coalition clusters, 236 watchlist items, 242 committee-summary divergences, myth-check, blocked amendments, and SVG fiscal charts. |
| [`HR11270_Executive_Report.md`](HR11270_Executive_Report.md) | Complete three-tier narrative briefing, reconciled mandatory direct-spending balance sheet, Title II FY 2027–2031 conservation timing curve vs. `P.L. 119-21`, Top 20 two-sided briefs, primary-text myth-check, Top 30 narrow carve-outs, Title I–XII briefs, and drafting defects. |
| [`HR11270_beneficiary_ledger_398.csv`](HR11270_beneficiary_ledger_398.csv) | Sortable CSV (UTF-8-BOM, 398 rows × 23 columns) covering every `headline`, `significant`, `rifle_shot_watch`, and material `routine` provision, with verbatim XML quote verification tags and reconciliation notes. |
| [`HR11270_all_sections_513.csv`](HR11270_all_sections_513.csv) | Complete index of all 513/513 enacting sections merged with word counts, amendatory classification, maximum stated dollar figures, and U.S. Code citations. |
| [`HR11270_Full_Ledger.md`](HR11270_Full_Ledger.md) | Complete Tier 2 Markdown tables for all 398 extracted provisions grouped by Title I–XII. |
| [`HR11270_Watchlist_and_Discrepancies.md`](HR11270_Watchlist_and_Discrepancies.md) | Tier 3 appendix listing all 100 narrow ("rifle-shot") highlights, all 236 unresolved baseline / delegation / waiver watchlist items, and all 242 XML-vs.-Senate-summary divergences. |
| [`HR11270_master_dataset.json`](HR11270_master_dataset.json) | Unified machine-readable JSON bundle with source SHA-256 prefixes, reconciliation log (`REC-01`–`REC-08`), verified fiscal tables, and all extracted arrays. |

## Verification Snapshot

- **Coverage:** 513 / 513 unique enacting sections matched 1:1 against Section 1's Table of Contents (0 missing, 0 duplicates, 0 header mismatches).
- **Quote verification:** 398 / 398 verbatim statutory levers matched directly against raw XML (391 exact normalized substring matches, 6 ellipsis-split spans, 1 multi-clause overlap, 0 unmatched).
- **External baselines reconciled (`REC-01`–`REC-08`):** Key cross-references checked directly against enacted statutes on GovInfo and Cornell LII — including `P.L. 119-21` Secs. 10601–10602 (`139 Stat. 107–108`), `P.L. 117-169` Sec. 21002(a) (`7 U.S.C. 6936 note`), `P.L. 113-121` Sec. 7002(2) (`128 Stat. 1366`, row 4 — Fargo–Moorhead Metro Flood Risk Management Project), `7 U.S.C. 8103(g), (h)(1), (j)`, and `7 U.S.C. 6523(d)(1)(C)`.
- **Explicit limitation:** 115 of the 398 ledger entries still carry `unresolved` external dollar or formula baselines (primarily date extensions or dynamic formulas requiring CBO microsimulation) and are tagged `unresolved` rather than estimated.

## Primary Sources (SHA-256 Prefixes)

- Official XML: `https://www.govinfo.gov/content/pkg/BILLS-119hr11270ih/xml/BILLS-119hr11270ih.xml` (`ff5860e8401d607c`)
- Official PDF (1,371 pp.): `https://www.govinfo.gov/content/pkg/BILLS-119hr11270ih/pdf/BILLS-119hr11270ih.pdf` (`ac410b3e9098a241`)
- Senate Agriculture Committee Section-by-Section (secondary context): `https://www.agriculture.senate.gov/imo/media/doc/new_section_farm_bill.pdf` (`9bbea688b3c43d6c`)
- House Committee on Rules (`H. Res. 1693` / `H. Rept. 119-928`): `https://rules.house.gov/bill/119/hr-11270` (`d378b007c384f1ec`)

## Prompt (Phial) Used to Direct the Analysis

```text
Dissect the target legislation from primary statutory ground truth—mapping every material transfer of funds, authority, risk, or legal shield to the exact classes that gain, the mechanics that move the value, and the parties that bear the cost. Establish the exact bill identifier, version date, and official source text first, surfacing any shell-bill placeholders or missing companion texts upfront; when code or file tools are present, parse the full XML, HTML, or PDF deterministically by Division, Title, Subtitle, and Section into a searchable manifest of dollar figures, formula changes, sunset shifts, waivers, preemptions, and eligibility thresholds before running structured section-by-section passes, and when working inside plain chat, walk the user conversationally through one title or chunk at a time while maintaining a compact running ledger across turns. Read statutory prose as a live patch against existing law: resolve amendatory "strike and insert" edits against their cited U.S. Code or prior-law baseline so routine reauthorizations stand cleanly apart from net-new outlays, flagging unresolved baselines explicitly and cross-checking CBO cost estimates wherever reachable. Look past headline appropriations to capture quieter transfer machinery—narrowly tailored ("rifle-shot") eligibility criteria that isolate specific industries, regions, or entities; mandatory versus discretionary spending conversions; payment-cap or adjusted-gross-income revisions; regulatory waivers, liability shields, and federal preemptions of state law; definition edits; tax or trade hooks; and temporary sunsets made permanent. Aggregate provisions across titles by beneficiary class and statutory lever so scattered carve-outs serving the same coalition appear together, anchoring each entry to an exact Division/Title/Section citation, verbatim mechanism, fiscal or legal magnitude, pay-for or cost-bearing offset, and a disciplined two-sided brief pairing sponsors' stated policy rationale with the sharpest fiscal, distributional, or structural critique from independent or opposing perspectives. Pace insight through a three-tier deliverable—a one-screen Structural Map & Triage Dashboard surfacing the largest deltas and narrowest carve-outs, a sortable Beneficiary & Mechanism Ledger (rendered as clean Markdown tables plus exportable CSV/JSON when file tools exist), and an Unresolved Baselines & Watchlist log tracking delegated rulemaking, pending technical corrections, and cross-referenced statutes—then invite focused drill-downs into any title, coalition, or clause while adapting depth and technical register naturally to the user's follow-up cues.
```
