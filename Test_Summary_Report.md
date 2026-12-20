# 📊 Test Summary Report (QA Learning Web Platform)

**Document ID:** `TSR-QALEARN-2026-V1.3` (supersedes V1.2)

**Linked Test Plan:** `TP-QALEARN-2026-V2.2` [Read Full Test Plan](Web_Application_Test_Plan)

**Project:** QA Learning Web Platform (Static Multi-Page Web Build)

**Author:** Dmytro Kravchenko (Junior QA Engineer)

**Execution Period & Report Date:** August – September 2026 | Report Date: September 22, 2026

**Audit Sync Revision:** December 20, 2026 (static HTML/CSS/JS audit reconciled against test case and checklist statuses; initial Cycle 1 baseline preserved: `82/85 = 96.5%` / `22/25 = 88.0%`)

**Testing Scope:** 5 HTML Pages / 7 Functional Modules & Sub-Modules (`85` Manual Test Cases: `T274`–`T358`; `25`-Point Smoke Checklist: `CHK-01`–`CHK-25`)

**Source Repository:** [Dmytro-Kravchenko-QA61 (Tested Pages & Modules)](https://github.com/Dmytro-Kravchenko-QA61/Dmytro-Kravchenko-QA61/blob/main/Tested_Pages_&_Modules) *(archived static HTML/CSS/JS build)*

> 🌐 **Localization Note:** The target web application's user interface and content are localized in Ukrainian. In accordance with international QA standards, this report, test metrics, and defect logs are maintained strictly in English.

## 1. 🚀 Executive Summary

This report summarizes the results of Cycle 1 manual functional, UI/UX, and static HTML/CSS/JS code audit performed on the **QA Learning Web Platform** build, reconciled on December 20, 2026 so that every test case and checklist status accurately matches the confirmed source code. Of **85 manual test cases**, **83** are applicable and executed and **2** are marked **Skipped (N/A)** (`T304` — no `<img>` elements on `courses.html`; `T333` — no `tel:` links on `aboutus.html`). All 8 HTML pages in the repository were inspected statically to verify exact `href`/`src` paths and log Cycle 2 backlog observations.

* 🧪 **Test Case Review Rate:** `100.0%` (`85 / 85` reviewed; `83 / 85` = `97.6%` applicable/executed, `2` Skipped N/A)
* 📈 **Overall Test Suite Pass Rate (Applicable):** `91.6%` (`76` Passed / `7` Failed out of `83` applicable; `89.4%` of all `85` total)
* 🚨 **Critical / High Smoke Checks (P0/P1):** `91.7%` (`11 / 12` Passed)
* ✅ **Overall Smoke Checklist Pass Rate:** `84.0%` (`21 / 25` Passed; `4` Failed)
* 🐛 **Unique Open Defects Identified:** `6` (**1 Critical**, **1 High**, **3 Medium**, **1 Low**) mapped across `7` failed test cases (`BUG-03` maps to both `T330` and `T331`)
* 🛑 **Release Quality Gate Verdict:** ⛔ **REJECTED (Release Blocked / NO-GO)**

The build **does not meet** the exit criteria due to open Critical (`BUG-02`) and High (`BUG-06`) defects, `4` open Medium/Low defects (`> 2` allowed), a test suite pass rate below `98.0%`, Critical/High smoke checks below `100.0%`, and an overall smoke checklist pass rate below `96.0%`.

## 2. 📊 Test Execution Metrics & Quality Gate

| Metric / Criterion | Target Threshold | Actual Result (Reconciled) | Status |
| :--- | :--- | :--- | :--- |
| **Test Cases Reviewed** | `100.0%` (`85 / 85`) | `100.0%` (`83` executed + `2` N/A) | ✅ Met |
| **Test Suite Pass Rate (Applicable)** | `≥ 98.0%` | **91.6%** (`76 / 83`; `89.4%` of `85`) | ❌ **Failed** |
| **Critical / High Smoke Checks (P0/P1)** | `100.0%` (`12 / 12`) | **91.7%** (`11 / 12`) | ❌ **Failed** |
| **Overall Smoke Checklist Pass Rate** | `≥ 96.0%` (max 1 Low deferred) | **84.0%** (`21 / 25`) | ❌ **Failed** |
| **Open Critical Defects** | `0` | **1** (`BUG-02`) | ❌ **Failed** |
| **Open High Defects** | `0` | **1** (`BUG-06`) | ❌ **Failed** |
| **Open Medium / Low Defects** | `≤ 2` (non-blocking) | **4** (`BUG-01`, `BUG-04`, `BUG-05`, `BUG-03`) | ❌ **Failed** |

*Revision Note (Dec 20, 2026):* Reconciled from the initial Cycle 1 baseline (`82/85 = 96.5%`, `22/25 = 88.0%`) by aligning `T280` (`BUG-04`), `T298`/`CHK-12` (`BUG-05`), `T304` (Skipped/N/A), `T317` (`BUG-06`), `T331` (`BUG-03`, severity aligned `Medium → Low`), and `T333` (Skipped/N/A) with the confirmed static HTML audit.

### 🧪 Scope Coverage Breakdown (5 HTML Pages / 7 Modules)

| # | Module / Sub-Module | File | Test Case IDs | Total | Passed | Failed | Skipped (N/A) | Pass Rate (Appl.) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 📄 Corporate Overview | `aboutus.html` | `T274`–`T285` | 12 | 11 | 1 | 0 | `91.7%` |
| 2 | 📖 Core Theory | `theory.html` | `T286`–`T288` | 3 | 3 | 0 | 0 | `100.0%` |
| 3 | 🔍 Courses Catalog | `courses.html` | `T289`–`T305` | 17 | 14 | 2 | 1 | `87.5%` |
| 4 | 🛠️ Bug Reports Guide | `bugs.html` | `T306`–`T322` | 17 | 16 | 1 | 0 | `94.1%` |
| 5 | 👥 Team Directory (sub-module) | `aboutus.html` | `T323`–`T341` | 19 | 16 | 2 | 1 | `88.9%` |
| 6 | 💎 UI & Theme Consistency (sub-module) | `theory.html` | `T342`–`T352` | 11 | 10 | 1 | 0 | `90.9%` |
| 7 | 🔐 User Registration | `register.html` | `T353`–`T358` | 6 | 6 | 0 | 0 | `100.0%` |
| | **TOTAL IN-SCOPE** | **5 HTML pages** | **`T274`–`T358`** | **85** | **76** | **7** | **2** | **`91.6%`** |

*Note:* If the `2` Skipped (N/A) cases are included in the denominator, total pass rates are `82.4%` (`14/17`) for Courses Catalog, `84.2%` (`16/19`) for Team Directory, and `89.4%` (`76/85`) overall.

* 🗓️ **Deferred Scope:** Remaining pages (`home.html`, `testcases.html`, `interesting.html`) are scheduled for subsequent regression and end-to-end testing cycles (Cycle 2).
* 💡 **Additional Technical Practice:** Backend-oriented practice (SQL queries `SELECT`, `INSERT`, `JOIN`, `WHERE` and API validation concepts) is maintained separately from the static HTML build metrics above.

## 3. 🐛 Defect Summary Table (6 Unique Open Defects / 7 Failed TCs)

| Defect ID | Severity | Priority | Status | Module / File | Related Test / Check | Summary |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **BUG-01** | Medium | Medium | Open | `theory.html` | `T345` / `CHK-22` | Light/Dark theme switcher is non-functional due to missing `<script>` block |
| **BUG-02** | **Critical** | **High** | Open | `courses.html` | `T295` / `CHK-10` | Broken links: `деталі.html` (`L623`), `заявка.html` (`L659`, `L694`) returning `404` |
| **BUG-03** | Low | Low | Open | `aboutus.html` | `T330`, `T331` / `CHK-20` | Card 6 uses external placeholder URL; Card 7 portrait file missing from `img/` |
| **BUG-04** | Medium | Medium | Open | `aboutus.html` | `T280` | Missing logo image and `home.html` link inside `<h1>` (`L240`) |
| **BUG-05** | Medium | Medium | Open | `courses.html` | `T298` / `CHK-12` | Horizontal overflow at `768px` (no `@media`; `.middle`/`.badges` width `1140px`) |
| **BUG-06** | **High** | **High** | Open | `bugs.html` | `T317` | Missing `register.html` navigation link in `<nav>` bar |

> **Traceability Note (`BUG-02` & `BUG-02b`):** **`BUG-02`** strictly tracks `courses.html` (`деталі.html`, `заявка.html`) under `T295` / `CHK-10`. The separate broken **"Головна"** link on `bugs.html` (`L479`: `href="index.html"` instead of `home.html`) was outside Cycle 1 `T314–T317` scope and is logged for Cycle 2 under **`BUG-02b` / `T359`**.

## 4. 📑 Detailed Defect Log

### 🐞 Defect ID: `BUG-01`
* **Summary:** Light/Dark theme toggle switch on `theory.html` does not change the page theme.
* **Severity / Priority:** Medium / Medium | **Status:** Open | **Linked:** `T345` / `CHK-22`
* **Environment:** Desktop Chrome / Edge / Firefox (HTML/CSS/JS local build)
* **Steps to Reproduce:** Navigate to `theory.html` → locate `#themeToggle` in the header (`L337`) → click to enable Light Theme.
* **Expected Result:** Page switches to Light Theme (`body.light-theme` applied) and saves preference in `localStorage`.
* **Actual Result:** The slider moves visually, but the theme does not change because `theory.html` contains **0 `<script>` blocks** (missing event listener).

### 🐞 Defect ID: `BUG-02`
* **Summary:** Broken internal navigation and enrollment links on `courses.html` lead to `404 File Not Found` errors.
* **Severity / Priority:** **Critical** / **High** | **Status:** Open | **Linked:** `T295` / `CHK-10`
* **Environment:** Desktop Chrome / Edge / Firefox (HTML/CSS/JS local build)
* **Steps to Reproduce:**
  1. Open `courses.html` and click **"Завантажити детальну программу" (sic)** (`L623`: `href="деталі.html"`).
  2. Open `courses.html` and click **"Залишити заявку"** (`L659`, `L694`: `href="заявка.html"`).
* **Expected Result:** Enrollment and program detail links navigate to valid local HTML pages.
* **Actual Result:** Both target files (`деталі.html`, `заявка.html`) are missing from the repository (`404`).

### 🐞 Defect ID: `BUG-03`
* **Summary:** Team member portrait assets incomplete on `aboutus.html`.
* **Severity / Priority:** Low / Low | **Status:** Open | **Linked:** `T330`, `T331` / `CHK-20`
* **Environment:** Desktop Chrome / Edge / Firefox (HTML/CSS/JS local build)
* **Steps to Reproduce:** Open `aboutus.html` → scroll to **"Наша команда"** → inspect all 7 `<img src="...">` attributes against the `img/` folder.
* **Expected Result:** All 7 team portraits load from local assets in `img/`.
* **Actual Result:** Card 6 (*Ігор Мельник*, `L365`) uses an external placeholder (`https://via.placeholder.com/150`) with test email `igor@qa.platform`. Card 7 (*Корнієнко Марина Іванівна*, `L375`) references `img/marina-kornienko.jpg`, which is **missing from `img/`** (only `5` `.jpg` files present for `7` cards). *(`T331` severity aligned from Medium to Low to match `BUG-03`.)*

### 🐞 Defect ID: `BUG-04`
* **Summary:** Missing header logo image and `home.html` link in `<h1>` on `aboutus.html`.
* **Severity / Priority:** Medium / Medium | **Status:** Open | **Linked:** `T280`
* **Steps to Reproduce:** Open `aboutus.html` → inspect header `<h1>` (`L240`) and click it expecting navigation to `home.html`.
* **Expected Result:** Header displays the platform logo and links back to `home.html`.
* **Actual Result:** `<h1>QA Learning Platform</h1>` contains plain text with no `<img>` logo and no `<a>` link; `Логотип для платформи QA Learning.png` (~1.23 MB) is unused across all 8 HTML files.

### 🐞 Defect ID: `BUG-05`
* **Summary:** Horizontal overflow on `courses.html` at `768px` tablet viewport.
* **Severity / Priority:** Medium / Medium | **Status:** Open | **Linked:** `T298` / `CHK-12`
* **Steps to Reproduce:** Open `courses.html` → resize viewport to `768px` in DevTools Responsive Design Mode.
* **Expected Result:** Cards and badges stack cleanly without horizontal scrolling.
* **Actual Result:** No `@media` queries are defined, and `.middle`/`.badges` width reaches `1140px`, causing horizontal overflow.

### 🐞 Defect ID: `BUG-06`
* **Summary:** Missing `register.html` navigation link in `<nav>` on `bugs.html`.
* **Severity / Priority:** **High** / **High** | **Status:** Open | **Linked:** `T317`
* **Steps to Reproduce:** Open `bugs.html` → inspect top `<nav>` bar → attempt to navigate to `register.html`.
* **Expected Result:** Navigation bar includes a working link to `register.html`.
* **Actual Result:** No `register.html` link exists in `<nav>` on `bugs.html`.

## 5. 🛠️ Static Code Audit & Cycle 2 Backlog Observations

Confirmed via full static review of all **8 HTML files** in `Tested_Pages_&_Modules.rar`:

* **Unused Asset (All 8 Pages):** `Логотип для платформи QA Learning.png` (`~1.23 MB`, Cyrillic filename with spaces) is **not referenced in any of the 8 HTML files**. Recommend removing or renaming to `qa-learning-logo.png` and compressing before linking.
* **`aboutus.html`:** All 7 phones are plain `<span>` tags (no `tel:` links — `T333` Skipped N/A; `CHK-19` updated); `#themeToggle` lacks `:focus-visible` ring (`T284`) and `aria-label`; `nav a.active` missing on current page; trailing space in Card 5 `alt`; real personal Gmail/phone values present (consider masking before public release).
* **`courses.html`:** Leftover debug border `outline: 2px solid red;` on `footer` (`L359`); duplicate `</div></header>` (`L584–L585`), orphan `</a>` (`L663`, `L699`), 8 invalid `</br>` tags; duplicate `.theme-switch` CSS; `3` `<h1>` tags; typos (*"программу"*, *"зайнять"*, *"999₴міс"*); `0` `<img>` elements on page (`T304` Skipped N/A).
* **`bugs.html`:** Cycle 2 ticket **`BUG-02b` / `T359`** (`L479`: `href="index.html"` instead of `home.html`); missing `*` selector before `{ box-sizing: border-box; }` (`L7`); `<title>` typo (`Bag | QA Platform`); **dark-theme table header unreadable** (`#E8F1F5` on `#f2f2f2` = `1.02:1` contrast); premature `</div>` (`L605`) breaks `.container`; poll `<form>` reloads page without handler; dead JS (`generateTestCase`, `clearForm`, `toggleAnswer`); typos (*"информація"*, *"виконанні"*, *"дефекта"*); no `overflow-x: auto` wrapper for `<table>`.
* **`theory.html`:** Copy-pasted from `register.html` — wrong `<title>Реєстрація</title>` (`L6`), nested `<header><header>` (`L320–L321`), narrow `max-width: 500px;` container (`L74`), dead form CSS, missing `body.light-theme .hero` and `@media`, and solid `#0a1f44` footer (`📧kovel@itstep.org` without space).
* **`register.html`:** Nested `<header><header>` (`L274–L275`); `<form>` lacks `novalidate` and JS email check only verifies `.includes("@")` (`L389`); password check lacks `.trim()` (`L394`); `.success` contrast in dark theme is `1.95:1` (`#E8F1F5` on `#00c853`); `.error` contrast is `3.44:1` (dark) / `3.21:1` (light); password toggle uses `<span>` instead of `<button type="button">`; no `@media`.
* **`testcases.html` *(deferred — Cycle 2)*:** **DOM XSS risk** — `generateTestCase()` (`L892`) writes user inputs via `innerHTML` without escaping; `clearForm()` (`L908`) resets `<select>` to `selectedIndex = 1` (`Negative`) instead of `0` (`Positive`); mini-task answer includes *"Підтвердити пароль"*, which does not exist on `register.html`.
* **`home.html` *(deferred — Cycle 2)*:** `section.tip`, `section.reviews`, and `section.subscribe` sit outside `.container` (after `L742`); invalid HTML5 `<a><button>` nesting (`L698`, `L715`, `L733`); 4 external `flaticon.com` icons missing `alt`; Telegram URL uses `+380938660844` vs footer `(093) 797-94-86`; event dates lack year; no `@media`.
* **`interesting.html` *(deferred — Cycle 2)*:** Separate CSS template (`Inter`, `#0b1120`), no Light/Dark theme toggle, footer contains student name and **invalid email string**: `© 2026 QA Platform | Студент IT Step Academy: Marian | Львів @itstep.org`; Card 2 (`L131`) contains leftover personalized phrase *"після Stage 2 на твоєму Audi"*.

## 6. 🛑 Exit Criteria & Final Recommendation

**Verdict:** ⛔ **REJECTED (NO-GO — Release Blocked)**

It is recommended to **block release** until:

1. **`BUG-02` (Critical)** is fixed (`courses.html`: `деталі.html`, `заявка.html`), and **`BUG-06` (High)** adds the `register.html` link to `bugs.html` `<nav>` (plus Cycle 2 **`BUG-02b` / `T359`** fixes `bugs.html` `index.html → home.html`).
2. **`BUG-01`, `BUG-04`, and `BUG-05` (Medium)** are resolved (`theory.html` `#themeToggle` JS, `aboutus.html` logo/home link, `courses.html` `@media` responsiveness).
3. **`BUG-03` (Low)** is resolved (Card 6 placeholder replaced, Card 7 `marina-kornienko.jpg` added to `img/`). *Mathematical Gate Note:* deferring `BUG-03` leaves **2** failed TCs (`T330` + `T331`), yielding `81/83` (**`97.6% < 98.0%`**) — therefore `BUG-03` must also be fixed (or `T330`/`T331` re-scoped) to pass the `≥ 98.0%` suite threshold (`83/83 = 100.0%`, `25/25 = 100.0%` smoke checks, `0` open defects).
4. A **Retesting & Smoke Regression** cycle confirms exact browser patch versions and verifies all Quality Gate exit criteria.

### 🏁 END OF TEST SUMMARY REPORT 🏁
