# 📊 Test Summary Report (QA Learning Web Platform)

**Document ID:** `TSR-QALEARN-2026-V1.6`, **Rev. 5** (supersedes Rev. 4, Rev. 3, Rev. 2, V1.5, V1.4)

**Linked Test Plan:** `TP-QALEARN-2026-V2.5`, **Rev. 5** [Read Full Test Plan](Web_Application_Test_Plan)

**Project:** QA Learning Web Platform (Static Multi-Page Web Build)

**Author:** Dmytro Kravchenko (Junior QA Engineer)

**Execution Period & Report Date:** August – September 2026 | Report Date: September 22, 2026

**Audit Sync Revision:** December 21, 2026 (`v8` / Checklist `v7` final reconciliation, **Rev. 5** — supersedes Rev. 4; see Section 2 Reconciliation History for exact step-by-step deltas across Baseline Sep 22 → `v3/v4` → Step 1 → Step 2 [`75/83 = 90.4%`, `20/26 = 76.9%`] → Step 3 [`74/83 = 89.2%`, `19/26 = 73.1%`] → Step 4 Rev. 2 [`63/84 = 75.0%`, `2 Blocked`, `15/29 = 51.7%`] → Step 5 Rev. 3 [`61/82 = 74.4%`, `4 Blocked`, `15/29 = 51.7%`] → Step 6 Rev. 4 [`61/82 = 74.4%`, `4 Blocked`, `15/30 = 50.0%`, `1 Blocked`] → **Step 7 Rev. 5** [`59/80 = 73.8%` exec., `6 Blocked`, `14/30 = 46.7%` smoke incl. `2 Blocked`, `50.0%` of `28` exec., `17` atomic defects])

**Testing Scope:** 5 HTML Pages / 7 Functional Modules & Sub-Modules (`88` Manual Test Cases: `T274`–`T361` → `59` Passed, `21` Failed, `2` Skipped N/A, `6` Blocked [`T282, T288, T320` stakeholder branch confirmation; `T331, T334, T341` live browser decode]; `30`-Point Smoke Checklist: `CHK-01`–`CHK-30`, incl. `CHK-07` & `CHK-30` Blocked synced with `T282 / T288 / T320`)

**Source Repository:** [Dmytro-Kravchenko-QA61 (Tested Pages & Modules)](https://github.com/Dmytro-Kravchenko-QA61/Dmytro-Kravchenko-QA61/blob/main/Tested_Pages_&_Modules) *(static HTML/CSS/JS build folder in the repository)*

> 🌐 **Localization Note:** The target web application's user interface and content are localized in Ukrainian. In accordance with international QA standards, this report, test metrics, and defect logs are maintained strictly in English.

## 1. 🚀 Executive Summary

This report summarizes Cycle 1 manual functional, UI/UX, and static HTML/CSS/JS audit results for the **QA Learning Web Platform**. All figures were reconciled on December 21, 2026 against the 8 HTML source files, the RAR5 archive inventory, and **353 live Excel formulas** across 4 portfolio workbooks — all XML-cached with zero errors: `149` in Test Cases, `88` in Checklist, `58` in *Last Signal 2*, and `58` in *Shadows of Silence*.

Audit controls across the suite were hardened in **Rev. 5**:
* **Test Cases (`Web_Application_Test_Cases.xlsx`):** Expanded Integrity Guards `C61:C66` to validate MTC Module/Severity/Priority, `'Checklist Sync'` mirror rows, cross-checks against Defect Register `A40:F56`, leading/trailing whitespace (`TRIM`), and extra columns past `H`. Guards feed `E21`/`H5` with `NO-GO (DATA ERR)` conditional formatting; `chart1.xml` now uses absolute `$` series references; summary commentary cells run on live formulas.
* **Checklist (`QA_Learning_Platform_Checklist.xlsx`):** Added Integrity Guards (rows `27–32`) feeding `G5` (`FAIL (DATA ERR)` separated from test `FAIL`); extended `autoFilter` and conditional formatting to row `100` (including `Skipped` and `Untested`).
* **Mobile Bug Logs (`Shadows_of_Silence_Bug_Reports.xlsx`, `Last_Signal_2_Bug_Reports.xlsx`):** Extended `autoFilter`/CF to row `100` across all 6 statuses, expanded stacked charts to plot all status buckets (`D:F`), hardened `G16` (`A5=0` empty check, orphan `B:N`, extra `O:Z`, duplicate & `TRIM` Bug ID), and clarified `SOS-15` Step 1.

During the `V1.6` reconciliation cycle, previously masked defects and coverage gaps were restored directly instead of being deferred to inflate pass rates. `BUG-02b` (`bugs.html L479: href="index.html"` → `404`) entered Cycle 1 under `T359` / `CHK-27`, and missing `<nav>` checks were added for `courses.html` (`T360` / `CHK-28`) and `register.html` (`T361` / `CHK-29`). Nine verified HTML/CSS/JS, contrast, and validation defects (`BUG-08`–`BUG-16`) were restored to **Failed**. For consistent blocker logic, `T331`, `T334`, and `T341` were set to **Blocked (Pending Live Retest)** until `img/marina-kornienko.jpg` is decoded in a live browser, while `T282`, `T288`, `T320`, `CHK-07`, and `CHK-30` were set to **Blocked (Pending Stakeholder Confirmation)** due to the unresolved `kovel@itstep.org` IT Step branch conflict. In earlier Rev. 3 alignment, `CHK-10` and `CHK-27` priorities moved `Critical → High` (`0` Critical-priority / `16` High-priority; P0/P1 remains `7/16 = 43.8%`), and the Med/Low Quality Gate threshold tightened from `≤ 2` to **`≤ 1` Low (`0` Med)** to match `Pass Rate ≥ 98.0%`.

* 🧪 **Test Case Review Rate:** `100.0%` (`88 / 88` reviewed: `80` executed [`59` Passed, `21` Failed], `2` Skipped N/A [`T304`, `T333`], `6` Blocked [`T282`, `T288`, `T320`, `T331`, `T334`, `T341`])
* 📈 **Test Suite Pass Rate (Applicable Executed):** `73.8%` (`59 / 80`; `67.0%` of all `88` total)
* 🐛 **Unique Open Defects Identified:** `17` (**2 Critical**, **4 High**, **6 Medium**, **5 Low**) mapped across `21` failed test cases (`BUG-06` maps to `5` TCs across all `5` in-scope pages)
* 🚨 **Critical / High Smoke Checks (P0/P1):** `43.8%` (`7 / 16` Passed — `9` P0/P1 checks failed)
* ✅ **Overall Smoke Checklist Pass Rate:** `46.7%` (`14 / 30` incl. 2 Blk [`CHK-07, CHK-30`]; `50.0%` of 28 exec.; `14` Failed)
* 🛑 **Release Quality Gate Verdict:** ⛔ **REJECTED (NO-GO — Release Blocked)**

The build **fails all 6 blocking Quality Gate criteria** due to `2` open Critical defects (`BUG-02`, `BUG-02b`), `4` open High defects (`BUG-06`, `BUG-08`, `BUG-15`, `BUG-16`), `11` open Medium/Low defects (`≤ 1` Low / `0` Med allowed), `6` Blocked tests (`T282, T288, T320` branch conflict; `T331, T334, T341` live image decode), a test suite pass rate of `73.8%` (`< 98.0%`), P0/P1 smoke checks at `43.8%` (`< 100.0%`), and an overall smoke checklist rate of `46.7%` (`14/30` incl. 2 Blk [`CHK-07, CHK-30`]; `50.0%` of 28 exec.; `< 96.0%`).

## 2. 📊 Test Execution Metrics & Quality Gate

| # | Metric / Criterion | Target Threshold | Actual Result (Reconciled V1.6 Rev. 5) | Initial Baseline (Sep 22) | Status |
| :---: | :--- | :--- | :--- | :--- | :--- |
| — | **Total Test Cases Reviewed** *(Review Check)* | `100.0%` (`88 / 88`) | `100.0%` (`80` exec. + `2` N/A + `6` Blk) | `100.0%` (`85 / 85`)† | ✅ Met |
| 1 | **Test Suite Pass Rate (Applicable Executed)** | `≥ 98.0%` *(and `Blocked = 0`)* | **73.8%** (`59 / 80`; `6` Blk; `67.0%` of `88`) | `96.5%` (`82 / 85`) | ❌ **Failed** |
| 2 | **Open Critical Defects** | `0` | **2** (`BUG-02`, `BUG-02b`) | `1` (`BUG-02`) | ❌ **Failed** |
| 3 | **Open High Defects** | `0` | **4** (`BUG-06`, `BUG-08`, `BUG-15`, `BUG-16`) | `0` | ❌ **Failed** |
| 4 | **Open Medium / Low Defects** | `≤ 1` Low (`0` Med)\* *(tightened from `≤ 2`)* | **11** (`6` Med + `5` Low) | `2` (`BUG-01`, `BUG-03`) | ❌ **Failed** |
| 5 | **Critical / High Smoke Checks (P0/P1)** | `100.0%` (`16 / 16`) | **43.8%** (`7 / 16`; `0` Crit / `16` High pri.) | `91.7%` (`11 / 12`)\*\* | ❌ **Failed** |
| 6 | **Overall Smoke Checklist Pass Rate** | `≥ 96.0%` *(and `Blocked = 0`)* | **46.7%** (`14 / 30`; `2` Blk; `50.0%` of `28` exec.) | `88.0%` (`22 / 25`) | ❌ **Failed** |

*Canonical order above matches `README.md`, `Web_Application_Test_Plan.docx` (`TP-QALEARN-2026-V2.5`), and `Web_Application_Test_Cases.xlsx` (`Summary & Analytics!A21:G27`).*
*`†` Baseline `85` vs current `88` (`+3`):* Three Cycle 1 test cases (`T359` `bugs.html index.html` 404 / `BUG-02b`, `T360` `courses.html <nav>` / `BUG-06`, and `T361` `register.html <nav>` / `BUG-06`) were added in Step 4 (Rev. 2) to close missing Cycle 1 coverage (`85 + 3 = 88`).
*`\*\*` Baseline P0/P1 footnote:* `91.7%` (`11 / 12`) reflects the Initial Baseline (Sep 22, 2026) P0/P1 smoke subset prior to `v5`–`v7` checklist expansions (currently `16` P0/P1 checks).

### Reconciliation History (Exact Arithmetic Deltas)
* **Baseline (Sep 22, 2026):** `82/85` (`96.5%`), `22/25` (`88.0%`), `11/12` P0/P1 (`91.7%`).
* **Pre-archive Audit (`TC v3/v4` / `Checklist v4`):** `76/83` (`91.6%`), `21/25` (`84.0%`), `11/12` P0/P1 (`91.7%`) — `T331` temporarily Failed.
* **Step 1 Bridge (archive-verified `marina-kornienko.jpg`):** `T331` reverted from Failed → **`77/83` (`92.8%`)**, `21/25` (`84.0%`).
* **Step 2 Reconciliation (Dec 20 — `TC v6` / `Checklist v5` / `TSR V1.4` / `TP V2.3`):** Earlier pre-Step-3 hygiene pass had reverted 9 TC rows (`T303, T309, T312, T318, T343, T347, T352, T354, T355`) and 3 Checklist rows (`CHK-15, CHK-17, CHK-23`) with `Defect ID = "-"` to Passed; Step 2 flipped `T278` & `CHK-03` (`BUG-06`), `T284` (`BUG-07`), and added `CHK-26` (`BUG-06`) → net **`75/83` (`90.4%`)**, **`20/26` (`76.9%`)**, **`10/13` P0/P1 (`76.9%`)**. *(Note: `20/26` was Checklist **`v5`**, NOT `v6`.)*
* **Step 3 Audit Sync (Dec 21 — `TC v7` / `Checklist v6` / `TSR V1.5` / `TP V2.4`):** Net delta was **exactly `-1`**: flipped `T287` & `CHK-06` (`theory.html <nav>`) to Failed (`BUG-06`) → **`74/83` (`89.2%`)**, **`19/26` (`73.1%`)**, **`9/13` P0/P1 (`69.2%`)**.
* **Step 4 Rev. 2 Audit Sync (Dec 21 — `TC v8` / `Checklist v7` / `TSR V1.6` / `TP V2.5`):** Eliminated pass-rate inflation, closed Cycle 1 `<nav>` gaps, and resolved `T331`/`T334` contradiction:
  * Added Cycle 1 tests `T359`/`CHK-27` (`BUG-02b`), `T360`/`CHK-28` (`BUG-06`), and `T361`/`CHK-29` (`BUG-06`) (`+3` Failed TCs, `+3` Failed CHKs; `85 + 3 = 88`).
  * Restored 9 defective TC rows (`T303, T309, T312, T318, T343, T347, T352, T354, T355` → `BUG-08`–`BUG-16`) to **Failed**, restored 3 previously reverted Checklist rows (`CHK-15, CHK-17, CHK-23`), and flagged `CHK-24` (`BUG-15, BUG-16`) to **Failed** (`-9` Passed / `+9` Failed TCs; `-4` Passed / `+4` Failed CHKs). Aligned `CHK-23` priority `Low → Medium` to match `BUG-12`/`T343` (`11 Med / 2 Low`; P0/P1 `7/16 = 43.8%` and overall `15/29 = 51.7%` unchanged).
  * Moved `T331` & `T334` from Passed → **Blocked (Pending Live Retest)** (`-2` Passed / `+2` Blocked).
  * Rev. 2 math check: `Passed: 74 - 9 - 2 = 63`, `Failed: 9 + 3 + 9 = 21`, `Executed: 63 + 21 = 84` (`63/84 = 75.0%`), `Total: 84 + 2 N/A + 2 Blk = 88`. Checklist: `Passed: 19 - 4 = 15`, `Failed: 7 + 3 + 4 = 14`, `Total: 29` (`15/29 = 51.7%`; P0/P1 `7/16 = 43.8%`).
* **Step 5 Rev. 3 Audit Sync (Dec 21):** Moved `T341` (`aboutus.html` cross-browser grid) and `T282` (`aboutus.html` footer email) `Passed → Blocked` (`61/82 = 74.4%`, `61/88 = 69.3%`, `4 Blocked`); aligned `CHK-10` & `CHK-27` `Priority: Critical → High` (`0` Crit / `16` High pri.); tightened Med/Low gate `≤ 2 → ≤ 1 Low (0 Med)`.
* **Step 6 Rev. 4 Audit Sync (Dec 21):** Added `CHK-30` (`Low / Blocked`, synced w/ `T282`) → `15/30 = 50.0%` incl. `1` Blk (`51.7%` of `29` exec.); deduplicated mobile DV ranges (`D2:D100, E2:E100, J2:J100`); added Checklist `Blocked` KPI/columns/chart series & Gate `G5`; hardened `E27`/`C61:C63`/`G16` guards & `NO-GO (DATA ERR)` CF (`316/316` cached formulas).
* **Step 7 Rev. 5 Audit Sync (Dec 21, current):** Closed all remaining logic, formula, scope, chart, and documentation gaps:
  * **Consistent `kovel@itstep.org` Blocked logic:** Moved `T288` (`theory.html L418`), `T320` (`bugs.html L641`), and `CHK-07` (`theory.html L418`) from `Passed → Blocked (Pending Stakeholder Confirmation)` to match `T282`/`CHK-30` (`courses.html L713` remains under Failed `T303`/`BUG-09` & `T352`/`BUG-14`, not Passed).
  * **Rev. 5 exact math check:** `Passed: 61 - 2 = 59`, `Failed: 21`, `Executed: 59 + 21 = 80` (`59/80 = 73.8%`, `59/88 = 67.0%`), `Total: 80 + 2 N/A + 6 Blk = 88`. Checklist: `Passed: 15 - 1 = 14`, `Failed: 14`, `Blocked: 2` (`CHK-07, CHK-30`), `Total: 30` (`14/30 = 46.7%` incl. 2 Blk; `14/28 = 50.0%` of exec.; P0/P1 `7/16 = 43.8%` unchanged).
  * **Scope & wording alignment:** Narrowed `T335`–`T339` Test Steps (`G65:G69`) & Expected Results (`H65:H69`) and `CHK-21` (`C24`) to static CSS/markup of the 6 verified cards; updated `CHK-03`/`CHK-06` to canonical 8-page `<nav>` text; clarified `T322` (`BUG-08`/`BUG-11`/`BUG-02b` & unlogged patch versions), `T346` (`BUG-12` scope), `T357` (explicitly rejecting "legible status alert" wording for `1.95:1`), and `SOS-15` Step 1 (Pause Menu path + archival caveat vs `SOS-02`/`SOS-10`).
  * **Excel hardening & formula coverage:** Expanded TC Integrity Guards to `C61:C66` (MTC Module/Sev/Pri, Defect Register cross-check, `'Checklist Sync'` integrity, `TRIM`, extra cols past `H`); added Checklist Integrity Guards (rows `27–32`) feeding `G5` `FAIL (DATA ERR)`; hardened mobile `G16` (`A5=0` empty check, orphan `B:N`, extra `O:Z`, dup & `TRIM` Bug ID); extended `autoFilter`/CF to row `100` (`+Skipped/Untested` on Checklist, all 6 statuses on mobile); expanded mobile charts to all status columns (`D:F`); fixed TC `chart1.xml` absolute `$` refs; converted static summary notes (`A7, A16, A17, A29, B21, F22, B26, F27, G21:G24, G57, H21:H27`) to live formulas → **`353 / 353`** cached XML formulas (`149` TC + `88` CK + `58` SOS + `58` LS2) with `0` errors.
  * **DOCX & Markdown hygiene:** Synced Test Plan Table 0 banner (`Rev. 5`), Table 1 `R4` (`v4` included), headers/footers/`core.xml`/`app.xml` (`Pages=8, Words=3033, Characters=17120, Paragraphs=277`), labeled `word/media/image1.png` accurately as a re-rendered static PNG chart (`59/21/2/6`), and fixed `README.md` (`v8/v7 Rev. 2` smoke rate, `SOS-08*`/`SOS-13*`/`SOS-14*`, Project 2 links) & `Test_Summary_Report.md` (§1 prose, §2 footnotes/`+3`).

*\*Deferral math (after `T282`/`T288`/`T320`/`T331`/`T334`/`T341` clear to give `86` executable TCs out of `88`; explains why the legacy `≤ 2` rule was tightened to **`≤ 1 Low, 0 Med`**):* Fixing `16` defects and deferring **at most 1 Low defect** yields **`85 / 86 = 98.8%`** (`≥ 98.0%` ✅):
* Deferring only **`BUG-03`** (Card 6 placeholder) → `85/86 = 98.8%` suite & **`29/30 = 96.7%`** smoke (`≥ 96.0%` ✅).
* Deferring only **`BUG-07`**, **`BUG-09`**, **`BUG-13`**, or **`BUG-14`** (Low defects without smoke-check failures) → `85/86 = 98.8%` suite & **`30/30 = 100.0%`** smoke (✅).
* Deferring **any 2** Low defects leaves `84/86 = 97.7%` (`< 98.0%` ❌ — fails the Test Suite Pass Rate gate).

### 🧪 Scope Coverage Breakdown (5 HTML Pages / 7 Modules)

| # | Module / Sub-Module | File | Test Case IDs | Total | Passed | Failed | N/A | Blk | Pass Rate (Exec.) |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 📄 Corporate Overview | `aboutus.html` | `T274`–`T285` | 12 | 8 | 3 | 0 | 1 | `72.7%` |
| 2 | 📖 Core Theory | `theory.html` | `T286`–`T288` | 3 | 1 | 1 | 0 | 1 | `50.0%` |
| 3 | 🔍 Courses Catalog | `courses.html` | `T289`–`T305, T360` | 18 | 13 | 4 | 1 | 0 | `76.5%` |
| 4 | 🛠️ Bug Reports Guide | `bugs.html` | `T306`–`T322, T359` | 18 | 12 | 5 | 0 | 1 | `70.6%` |
| 5 | 👥 Team Directory (sub) | `aboutus.html` | `T323`–`T341` | 19 | 14 | 1 | 1 | 3 | `93.3%` |
| 6 | 💎 UI & Theme (sub) | `theory.html` | `T342`–`T352` | 11 | 7 | 4 | 0 | 0 | `63.6%` |
| 7 | 🔐 User Registration | `register.html` | `T353`–`T358, T361` | 7 | 4 | 3 | 0 | 0 | `57.1%` |
| | **TOTAL IN-SCOPE** | **5 HTML pages** | **`T274`–`T361`** | **88** | **59** | **21** | **2** | **6** | **`73.8%`** |

*Note:* If the `2` Skipped (N/A) and `6` Blocked cases (`T282, T288, T320, T331, T334, T341`; `59 + 21 + 2 + 6 = 88`) are included in the denominator, total pass rate is `67.0%` (`59/88`). Remaining 3 pages (`home.html`, `testcases.html`, `interesting.html`) are deferred to Cycle 2.

## 3. 🐛 Defect Summary Table (17 Unique Open Defects / 21 Failed TCs)

> **Canonical `<nav>` Specification:** **6 core pages** (`home.html`, `courses.html`, `theory.html`, `bugs.html`, `register.html`, `aboutus.html`) **+ 2 supplemental pages** (`testcases.html`, `interesting.html`) = **8 platform pages total**. Currently all 8 HTML pages render only 5 links (`home.html` [or broken `index.html` on `bugs.html`], `courses.html`, `theory.html`, `interesting.html`, `aboutus.html`), omitting `bugs.html`, `register.html`, **and `testcases.html`** from every `<nav>` bar (`testcases.html` is linked only from a body card on `home.html L682`).

| Defect ID | Severity | Priority | Status | File(s) | Linked TC / CHK | Summary |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **BUG-01** | Medium | Medium | Open | `theory.html` | `T345` / `CHK-22` | `#themeToggle` non-functional (`0` `<script>` blocks; `L337`) |
| **BUG-02** | **Critical** | **High** | Open | `courses.html` | `T295` / `CHK-10` | Broken links: `деталі.html` (`L623`), `заявка.html` (`L659, L694`) → `404` |
| **BUG-02b** | **Critical** | **High** | Open | `bugs.html` | `T359` / `CHK-27` | Broken `'Головна'` `<nav>` link: `href="index.html"` (`L479`) → `404` (should be `home.html`) |
| **BUG-03** | Low | Low | Open | `aboutus.html` | `T330` / `CHK-20` | Card 6 external placeholder URL (`L365`); `marina-kornienko.jpg` present (`T331`/`T334`/`T341` Blocked) |
| **BUG-04** | Medium | Medium | Open | `aboutus.html` | `T280` / — | Missing logo image and `home.html` link inside `<h1>` (`L240`) |
| **BUG-05** | Medium | Medium | Open | `courses.html` | `T298` / `CHK-12` | `768px` overflow: `0` `@media`; `.badges margin-left: 180px` (`L260–L269`), `.middle margin-right: 240px` (`L281–L284`) |
| **BUG-06** | **High** | **High** | Open | All 5 in-scope (`8/8` total) | `T278,T287,T317,T360,T361` / `CHK-03,06,26,28,29` | Incomplete `<nav>`: omits `bugs.html`, `register.html`, and `testcases.html` across all 8 HTML pages |
| **BUG-07** | Low | Low | Open | `aboutus.html` | `T284` / — | `#themeToggle` `opacity: 0; width: 0; height: 0;` (`L097`), no `:focus-visible` ring on `.slider` |
| **BUG-08** | **High** | **High** | Open | `bugs.html` | `T309` / `CHK-15` | Default Dark Theme table header unreadable: `#E8F1F5` on `#f2f2f2` (`1.02:1`, `L560`) |
| **BUG-09** | Low | Low | Open | `courses.html` | `T303` / — | Leftover debug CSS `outline: 2px solid red;` on `footer` (`L359`) |
| **BUG-10** | Medium | Medium | Open | `bugs.html` | `T312` / `CHK-17` | Feedback poll `<form>` (`L620`) lacks submit handler; reloads page & discards choice |
| **BUG-11** | Medium | Medium | Open | `bugs.html` | `T318` / — | Sample `<table>` (`L558`) lacks `overflow-x: auto` wrapper; premature `</div>` (`L605`); cross-nested `<section>`/`<div class="task-box">` (`L617–L619, L633–L635`) |
| **BUG-12** | Medium | Medium | Open | `theory.html` *(also obs.: `register.html L274–L275`)* | `T343` / `CHK-23` | Copy-pasted from `register.html`: `<title>Реєстрація</title>` (`L6`), `max-width: 500px` (`L74`), nested `<header><header>` (`L320–L321`; identical nesting in `register.html L274–L275`) |
| **BUG-13** | Low | Low | Open | `theory.html` *(obs.: `register.html`)* | `T347` / — | Font stack `'Segoe UI', sans-serif` vs `'Segoe UI', Tahoma, Geneva, Verdana, sans-serif` (`interesting.html` uses `'Inter'`) |
| **BUG-14** | Low | Low | Open | `theory.html` *(cross-page: `register`, `courses L713`, `home`\*)* | `T352` / — *(ref `T303`)* | Consolidated cross-page footer defect: solid `#0a1f44` (`theory`/`register`, `padding: 20px`) + `📧kovel@itstep.org` no space on **4 pages** |
| **BUG-15** | **High** | **High** | Open | `register.html` | `T354` / `CHK-24` | `<form>` lacks `novalidate` (`L314`); JS `!includes("@")` (`L389`) & HTML5 `type="email"` (`L327`) accept `"a@b"` |
| **BUG-16** | **High** | **High** | Open | `register.html` | `T355` / `CHK-24` | Password `length < 6` (`L394`) omits `.trim()`; accepts 6 spaces (`"      "`) as valid |

*\*`BUG-14` footnote:* `home.html` (`L808`, `📧kovel@itstep.org`) is an **out-of-scope Cycle 2 observation** noted for cross-page tracking only (no separate failed Cycle 1 TC).

## 4. 📑 Key Defect Notes (Technical Evidence)

* **`BUG-02` & `BUG-02b` (Critical):** Both `courses.html` (`деталі.html` L623, `заявка.html` L659/L694) and `bugs.html` (`href="index.html"` L479) return `404` on in-scope Cycle 1 pages.
* **`BUG-03` & Blocked `T331`/`T334`/`T341`:** `Tested_Pages_&_Modules/img/` contains `6` valid `.jpg` files (`alenaburtysh.jpg`, `dmytro-kravchenko.jpg`, `inna-shevchenko.jpg`, `marina-kornienko.jpg` [`91,534 B`, `CRC32 0x11af855e`], `mariya-kinakh.jpg`, `mykola-pugach.jpg`). Card 6 (*Ігор Мельник*, `L365`) uses external `https://via.placeholder.com/150` (`BUG-03`). Because RAR5 decoding inside a live browser was not performed during static audit, `T331`, `T334` (CSS `aboutus.html L145`: `width: 100px; height: 100px; border-radius: 50%; object-fit: cover;`), and cross-browser grid test `T341` are marked **Blocked (Pending Live Retest)** rather than prematurely Passed.
* **`BUG-04` (Logo PNG clarification):** `<h1>QA Learning Platform</h1>` (`aboutus.html L240`) has plain text only. A single unreferenced logo PNG — `Логотип для платформи QA Learning.png` (`1,288,695 B` / `~1.23 MiB` / `1.29 MB`, `CRC32 0x86510d33`) — sits in the archive root and is not linked by any of the 8 HTML pages.
* **`BUG-05` (Corrected CSS root cause):** `.container { max-width: 1200px; }` (`L192–L193`) allows shrinking below `1200px` and is **NOT** the cause of `768px` horizontal overflow. Overflow is caused by `0` `@media` queries combined with rigid horizontal margins: `.badges { max-width: 400px; margin-left: 180px; }` (**`L260–L269`**, closing `}` at `L269`, where `margin-left: 180px` at `L268` overrides `margin: 0 auto;` at `L266`) and `.middle { display: flex; margin-right: 240px; }` (`L281–L284`).
* **`BUG-06` (`<nav>` across all 8 HTML files):** Verified line ranges — `aboutus.html` (`L241–L247`), `theory.html` (`L323–L329`), `bugs.html` (`L478–L484`), `courses.html` (`L554–L560`), `register.html` (`L277–L283`), `home.html` (`L632–L638`), `testcases.html` (`L664–L670`), `interesting.html` (`L107–L113`). Every page omits `bugs.html`, `register.html`, and `testcases.html`.
* **`BUG-14` (`📧kovel@itstep.org` missing space — 4 pages confirmed) & Branch-Conflict Blockers:**
  * Missing space: `theory.html` (`L418`), `register.html` (`L348`), `courses.html` (`L713`), `home.html` (`L808`).
  * Properly spaced (`📧 kovel@itstep.org`): `aboutus.html` (`L425`), `bugs.html` (`L641`), `testcases.html` (`L861`).
  * Invalid email string: `interesting.html` (`L186`: `Львів @itstep.org`).
  * **Consistent Blocked status (Rev. 5):** All Passing-eligible tests inspecting disputed `kovel@itstep.org` — `T282`, `T288`, `T320`, `CHK-07`, and `CHK-30` — are now **Blocked (Pending Stakeholder Confirmation)**; `courses.html L713` sits inside Failed `T303`/`BUG-09` & `T352`/`BUG-14`.
* **`BUG-09` vs `BUG-14` Atomic Attribution & Narrowed Card Scope:** `T303` (`BUG-09`) evaluates footer CSS/debug hygiene solely (`outline: 2px solid red;` at `courses.html L359`); missing space after `📧` on `courses.html L713` (`<p>📧kovel@itstep.org</p>`) is consolidated under cross-page footer test **`T352` (`BUG-14`)**, preserving strict 1-atomic-defect-per-row traceability (`21` failed TCs → `17` unique defects). In **Rev. 5**, **`T335`–`T339`** (`G65:H69`) and **`CHK-21`** (`C24`) were narrowed directly to static CSS/markup of the **6 verified cards** (Cards 1–5 + Card 6 placeholder slot), leaving integrated 7-card rendering & 3-browser sign-off Blocked under `T331`/`T334`/`T341`. `T322` now explicitly notes cross-browser presence of `BUG-08`, `BUG-11`, and `BUG-02b` plus unlogged patch versions; `T346` clarifies why 1280×720 horizontal alignment passes despite `BUG-12` nesting/width defects tracked under `T343`/`CHK-23`.
* **`BUG-02` / `BUG-02b` / `BUG-12` Priority & Scope Alignment:** In Rev. 3, **`CHK-10` (`BUG-02`)** and **`CHK-27` (`BUG-02b`)** priorities were aligned `Critical → High` across `QA_Learning_Platform_Checklist.xlsx` (`D13, D30`) and `Checklist Sync` (`C13, C30`) to match `T295`/`T359` (`Severity = Critical, Priority = High`; `0` Critical / `16` High pri., P0/P1 `7/16 = 43.8%`). Earlier in Rev. 2, `CHK-23` was aligned `Low → Medium` to match `BUG-12`/`T343` (`11 Med / 3 Low` total after `CHK-30`).
* **WCAG AA Contrast Audit (`register.html` — `T357` vs `BUG-08` Policy):** Formal WCAG 2.1 AA certification is out-of-scope for Cycle 1 functional pass (**TP §2.2, §2.3 R-05 & §6**). `BUG-08` (`1.02:1` on `bugs.html`) is **High / Failed** because it renders the primary table header unreadable on initial load. `T357` stays **Passed** strictly under functional-only scope (loader & success state trigger). Its contrast values below **fail WCAG 2.1 AA (`4.5:1`) and are NOT described as legible status alerts** — they are queued in Cycle 2 A11y Backlog as candidate **`BUG-17` (`Medium`, not counted in Cycle 1 `17` functional defects)**:
  * `.success` Dark Theme (`#E8F1F5` on `#00c853`): **`1.95:1`** — ❌ **Fails AA**.
  * `.error` (`#ff4d6d`) on `#1F3A70` (dark card top): **`3.44:1`** — ❌ **Fails AA**.
  * `.error` (`#ff4d6d`) on `#ffffff` (light card): **`3.21:1`** — ❌ **Fails AA**.
  * `.error` (`#ff4d6d`) on `#dbe8ff` (light header/footer): **`2.60:1`** — ❌ **Fails AA**.
  * `.error` (`#ff4d6d`) on `#2A1F5A` (dark card bottom): **`4.53:1`** — ✅ **Passes WCAG AA** (`≥ 4.5:1`, marginal).

## 5. 🛠️ Static Code Audit & Cycle 2 Backlog Observations

* **Single Unused Root Asset:** `Логотип для платформи QA Learning.png` (`1,288,695 B` / `~1.23 MiB` / `1.29 MB`, `CRC32 0x86510d33`) sits once in the archive root and is not referenced by any HTML file. Remove it, or rename to `qa-learning-logo.png`, compress, and link it.
* **`aboutus.html`:** All 7 team phones (`+380000000001`–`+380000000007`) and emails (`example.qa1..6@example.com`, `igor@qa.platform`) are **already masked placeholders**. Remaining minor items: phones are plain `<span>` tags (no `tel:` — `T333` N/A); Card 2 portrait filename **`img/mariya-kinakh.jpg`** conflicts with `alt` and `<h4>` **`"Мар'яна Кінах"`** (`L325–L326`; confirm name/asset with author); Card 7 email `example.qa6@example.com` is offset vs `+380000000007`; `#themeToggle` lacks `aria-label`; `nav a.active` missing; trailing space in Card 5 `alt` (`L355`); footer `kovel@itstep.org` (`T282` / `CHK-30` Blocked pending IT Step branch confirmation).
* **`courses.html`:** Duplicate `</div></header>` (`L584–L585`), orphan `</a>` (`L663, L699`), **overall broken tag balance (`<div>`: `30` opening / `31` closing; `<a>`: `8` opening / `10` closing)**, 8 invalid `</br>` tags, duplicate `.theme-switch` CSS, `3` `<h1>` tags, **`L623` `<a href="деталі.html">Завантажити детальну программу</a>` uses download wording (*"Завантажити"*) yet points to `.html` with no `download` attribute (also `404` under `BUG-02`)**, typos (*"программу"*, *"зайнять"*, *"999₴міс"*), `0` `<img>` elements (`T304` N/A); footer `outline: 2px solid red;` (`L359` → `BUG-09`); `📧kovel@itstep.org` (`L713` → `BUG-14`).
* **`bugs.html`:** Malformed opening style rule at `L7`: literally `<style> {` (missing **both** a newline after `<style>` **and** the universal selector `*` before `{ box-sizing: border-box; }`); **cross-nested tags** in poll block — `<div class="task-box">` opens inside `<section class="section-card">` (`L617–L619`), but after `</form>` (`L633`) closing tags are reversed (`</section>` at `L634`, then `</div>` at `L635`; also noted under `BUG-11` alongside premature `</div>` at `L605`); `<title>` typo (`Bag | QA Platform`); missing space after `</strong>` on **`L611`** (`</strong>Пишіть`) and **`L613`** (`</strong>Завжди`); trailing extra period in heading on **`L608`** (`<h3>💡 Рекомендації до вивчення.</h3>`); dead JS (`generateTestCase`, `clearForm`, `toggleAnswer`); typos (*"информація"*, *"виконанні"*, *"дефекта"*); footer `kovel@itstep.org` (`L641` → `T320` Blocked pending IT Step branch confirmation). (Cycle 1 items: `BUG-02b`, `BUG-06`, `BUG-08`, `BUG-10`, `BUG-11`.)
* **`theory.html`:** Dead form CSS, missing `body.light-theme .hero` and `@media`; footer `kovel@itstep.org` (`L418` → `T288` / `CHK-07` Blocked pending branch confirmation; main items tracked as `BUG-01`, `BUG-06`, `BUG-12`, `BUG-13`, `BUG-14`).
* **`register.html`:** Nested `<header><header>` (`L274–L275`, identical copy-paste defect to `theory.html L320–L321`, cross-referenced under `BUG-12`), **all 4 `<input>` elements (`L317` `#name`, `L322` `#surname`, `L327` `#email`, `L332` `#password`) lack `<label>` elements (rely solely on `placeholder`)**, **no dedicated Cycle 1 test case exists for `register.html` `<header>` nesting or `768px` responsiveness (`0` `@media` queries) — queued for Cycle 2**, solid `#0a1f44` footer (`L345–L349`, mirrors `theory.html` under `BUG-14`), password toggle uses `<span>` instead of `<button type="button">`, contrast failures listed above (`1.95:1`, `3.44:1`, `3.21:1`, `2.60:1`; `4.53:1` passes AA — Cycle 2 candidate `BUG-17`).
* **`testcases.html` *(deferred — Cycle 2)*:** **DOM XSS risk** — `generateTestCase()` (`L892`) writes user input via `innerHTML` without escaping; `clearForm()` (`L908`) sets `selectedIndex = 1` (`Negative`) instead of `0` (`Positive`); mini-task answer references *"Підтвердити пароль"* (absent on `register.html`).
* **`home.html` *(deferred — Cycle 2)*:** `section.tip`, `section.reviews`, and `section.subscribe` sit outside `.container` (after `L742`); invalid `<a><button>` nesting (`L698, L715, L733`); 4 external `flaticon.com` icons lack `alt`; **phone mismatch** (Telegram `L796`: `+380938660844` vs footer `L807`: `(093) 797-94-86`); **IT Step branch conflict** — Facebook (`L795`) & Instagram (`L797`) link to `itstep.novovolynsk` (**Novovolynsk**), while website (`L798`) & email (`L808`) use `kovel.itstep.org` / `kovel@itstep.org` (**Kovel**), and `interesting.html L186` lists `Львів @itstep.org` (**Lviv**); `📧kovel@itstep.org` (`L808`, *out-of-scope Cycle 2 observation referenced in `BUG-14`*); event dates lack year; no `@media`.
* **`interesting.html` *(deferred — Cycle 2)*:** Separate template (`Inter`, `#0b1120`); no Light/Dark theme toggle; footer (`L186`) retains student name & invalid email (`© 2026 QA Platform | Студент IT Step Academy: Marian | Львів @itstep.org`).

## 6. 🛑 Exit Criteria & Final Recommendation

**Verdict:** ⛔ **REJECTED (NO-GO — Release Blocked)**

Block release until:
1. **`BUG-02` & `BUG-02b` (Critical)** are fixed (`courses.html` `деталі.html`/`заявка.html` and `bugs.html` `index.html → home.html`).
2. **`BUG-06`, `BUG-08`, `BUG-15`, `BUG-16` (High)** are fixed (unified 8-page `<nav>` bar across all 8 HTML files, Dark Theme table header contrast `1.02:1 → ≥ 4.5:1`, `register.html` `novalidate` + RFC-safe email check + password `.trim()`).
3. **`BUG-01, BUG-04, BUG-05, BUG-10, BUG-11, BUG-12` (Medium)** and **`BUG-03, BUG-07, BUG-09, BUG-13, BUG-14` (Low)** are resolved *(max `1` Low defect deferrable post-retest: `BUG-03` → `85/86 = 98.8%` suite / `29/30 = 96.7%` smoke; `BUG-07/09/13/14` → `85/86 = 98.8%` suite / `30/30 = 100.0%` smoke; `0` Medium allowed open & deferring 2 Low defects gives `84/86 = 97.7% < 98.0%` — Quality Gate threshold updated from `≤ 2` to **`≤ 1 Low (0 Med)`** in Rev. 3)*.
4. **Live Browser Retest & Stakeholder Confirmation** execute `T331`/`T334`/`T341` (`img/marina-kornienko.jpg` + 3-browser grid), confirm canonical IT Step branch email for `T282 / T288 / T320 / CHK-07 / CHK-30` (+ `courses.html L713` once `BUG-09`/`BUG-14` clear), capture exact browser patch versions, and confirm `GO` across all `6` blocking conditions + review/integrity guards (`C21=100%`, `C66=0` in `Web_Application_Test_Cases.xlsx!H5`; `C32=0` in `QA_Learning_Platform_Checklist.xlsx!G5`).

> **Canonical Filenames Note:** All release archive files drop working version suffixes (no `_7` / `_8` / `_9`). If uploading from versioned local copies, rename them to canonical filenames before pushing to GitHub so internal Markdown/Excel links resolve properly.

### 🏁 END OF TEST SUMMARY REPORT 🏁
