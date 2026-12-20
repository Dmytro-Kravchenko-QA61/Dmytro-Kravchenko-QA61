# 📊 Test Summary Report (QA Learning Web Platform)

**Document ID:** `TSR-QALEARN-2026-V1.2` (supersedes V1.1)

**Linked Test Plan:** `TP-QALEARN-2026-V2.2` [Read Full Test Plan](Web_Application_Test_Plan)

**Project:** QA Learning Web Platform (Static Multi-Page Web Build)

**Author:** Dmytro Kravchenko (Junior QA Engineer)

**Execution Period & Report Date:** August – September 2026 | Report Date: September 22, 2026

**Audit Sync Revision:** December 19, 2026 (full 8-page HTML/CSS/JS code audit integrated)

**Testing Scope:** 5 HTML Pages / 7 Functional Modules & Sub-Modules (`85` Manual Test Cases: `T274`–`T358`; `25`-Point Smoke Checklist: `CHK-01`–`CHK-25`)

**Source Repository:** [Dmytro-Kravchenko-QA61 (Tested Pages & Modules)](https://github.com/Dmytro-Kravchenko-QA61/Dmytro-Kravchenko-QA61/blob/main/Tested_Pages_&_Modules)

> 🌐 **Localization Note:** The target web application's user interface and content are localized in Ukrainian. In accordance with international QA standards, this report, test metrics, and defect logs are maintained strictly in English.

## 1. 🚀 Executive Summary

This report summarizes the results of Cycle 1 manual functional, UI/UX, and static HTML/CSS/JS code audit performed on the **QA Learning Web Platform** build. A total of **85 test cases** and a **25-point smoke checklist** were executed across 5 in-scope HTML pages (7 core modules and sub-modules). All 8 HTML pages in the repository were also inspected statically to verify exact `href`/`src` paths and log Cycle 2 backlog observations.

* 🧪 **Test Case Execution Rate:** `100.0%` (`85 / 85` executed)
* 📈 **Overall Test Suite Pass Rate:** `96.5%` (`82` Passed / `3` Failed)
* 🚨 **Critical / High Smoke Checks (P0/P1):** `91.7%` (`11 / 12` Passed)
* ✅ **Overall Smoke Checklist Pass Rate:** `88.0%` (`22 / 25` Passed)
* 🐛 **Open Defects Identified:** `3` (**1 Critical**, **0 High**, **1 Medium**, **1 Low**)
* 🛑 **Release Quality Gate Verdict:** ⛔ **REJECTED (Release Blocked / NO-GO)**

The build **does not meet** the exit criteria due to an open Critical navigation defect (`BUG-02`), a Critical/High smoke check pass rate below `100.0%`, an overall smoke checklist pass rate below `96.0%`, and an overall test suite pass rate below the `98.0%` threshold.

## 2. 📊 Test Execution Metrics & Quality Gate

| Metric / Criterion | Target Threshold | Actual Result (Cycle 1) | Status |
| :--- | :--- | :--- | :--- |
| **Test Case Execution Rate** | `100.0%` (`85 / 85`) | `100.0%` (`85 / 85`) | ✅ Met |
| **Test Suite Pass Rate** | `≥ 98.0%` | **96.5%** (`82 / 85`) | ❌ **Failed** |
| **Critical / High Smoke Checks (P0/P1)** | `100.0%` (`12 / 12`) | **91.7%** (`11 / 12`) | ❌ **Failed** |
| **Overall Smoke Checklist Pass Rate** | `≥ 96.0%` (max 1 Low deferred) | **88.0%** (`22 / 25`) | ❌ **Failed** |
| **Open Critical Defects** | `0` | **1** (`BUG-02`) | ❌ **Failed** |
| **Open High Defects** | `0` | `0` | ✅ Met |
| **Open Medium / Low Defects** | `≤ 2` (non-blocking) | **2** (`BUG-01`, `BUG-03`) | ✅ Met |

### 🧪 Scope Coverage Breakdown (5 HTML Pages / 7 Modules)

| # | Module / Sub-Module | File | Test Case IDs | Total | Passed | Failed | Pass Rate |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 📄 Corporate Overview | `aboutus.html` | `T274`–`T285` | 12 | 12 | 0 | `100.0%` |
| 2 | 📖 Core Theory | `theory.html` | `T286`–`T288` | 3 | 3 | 0 | `100.0%` |
| 3 | 🔍 Courses Catalog | `courses.html` | `T289`–`T305` | 17 | 16 | 1 | `94.1%` |
| 4 | 🛠️ Bug Reports Guide | `bugs.html` | `T306`–`T322` | 17 | 17 | 0 | `100.0%` |
| 5 | 👥 Team Directory (sub-module) | `aboutus.html` | `T323`–`T341` | 19 | 18 | 1 | `94.7%` |
| 6 | 💎 UI & Theme Consistency (sub-module) | `theory.html` | `T342`–`T352` | 11 | 10 | 1 | `90.9%` |
| 7 | 🔐 User Registration | `register.html` | `T353`–`T358` | 6 | 6 | 0 | `100.0%` |
| | **TOTAL IN-SCOPE** | **5 HTML pages** | **`T274`–`T358`** | **85** | **82** | **3** | **`96.5%`** |

* 🗓️ **Deferred Scope:** Remaining pages (`home.html`, `testcases.html`, `interesting.html`) are scheduled for subsequent regression and end-to-end testing cycles (Cycle 2).
* 💡 **Additional Technical Practice:** Backend-oriented practice (SQL queries `SELECT`, `INSERT`, `JOIN`, `WHERE` and API validation concepts) is maintained separately from the static HTML build metrics above.

## 3. 🐛 Defect Summary Table

| Defect ID | Severity | Priority | Status | Module / File | Related Test / Check | Summary |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **BUG-01** | Medium | Medium | Open | `theory.html` | `T345` / `CHK-22` | Light/Dark theme switcher is non-functional due to missing `<script>` block |
| **BUG-02** | **Critical** | **High** | Open | `courses.html` | `T295` / `CHK-10` | Broken links: `деталі.html`, `заявка.html` on `courses.html` pointing to missing files (404) |
| **BUG-03** | Low | Low | Open | `aboutus.html` | `T330` / `CHK-20` | Team member Card 6 uses external placeholder URL; Card 7 portrait file missing from `img/` |

> **Traceability Note (`BUG-02` & `bugs.html`):** Failed test case **`T295`** directly covers `courses.html`. A similar broken `index.html` link present on `bugs.html` (`L479`) was not included in the Cycle 1 test cases (`T314–T317`), which is why `bugs.html` reflects `17/17 (100.0%)` in the Scope Coverage Breakdown table. It is logged separately for Cycle 2 verification under **`BUG-02b` / `T359`**.

## 4. 📑 Detailed Defect Log

### 🐞 Defect ID: `BUG-01`

* **Summary:** Light/Dark theme toggle switch on `theory.html` does not change the page theme.
* **Severity / Priority:** Medium / Medium
* **Status:** Open
* **Related Test Case / Checklist Item:** `T345` / `CHK-22`
* **Environment:** Desktop Chrome / Edge / Firefox (HTML/CSS/JS local build)
* **Steps to Reproduce:** Navigate to `theory.html` → locate `#themeToggle` in the header (L337) → click to enable Light Theme.
* **Expected Result:** Page switches to Light Theme (`body.light-theme` applied) and saves preference in `localStorage`.
* **Actual Result:** The slider moves visually, but the theme does not change because `theory.html` contains **0 `<script>` blocks** (missing event listener).

### 🐞 Defect ID: `BUG-02`

* **Summary:** Broken internal navigation and enrollment links on `courses.html` lead to `404 File Not Found` errors.
* **Severity / Priority:** **Critical** / **High**
* **Status:** Open
* **Related Test Case / Checklist Item:** `T295` / `CHK-10`
* **Environment:** Desktop Chrome / Edge / Firefox (HTML/CSS/JS local build)
* **Steps to Reproduce:**
  1. Open `courses.html` and click **"Завантажити детальну программу" (sic)** (`L623`: `href="деталі.html"`).
  2. Open `courses.html` and click **"Залишити заявку"** (`L659`, `L694`: `href="заявка.html"`).
* **Expected Result:** Enrollment and program detail links navigate to valid local HTML pages.
* **Actual Result:** Both target files (`деталі.html`, `заявка.html`) are missing from the repository (`404`).
* *Cross-page observation (Cycle 2 backlog):* On `bugs.html`, the **"Головна"** link (`L479`: `href="index.html"`) also returns `404` because the landing page is `home.html`. This is tracked separately for Cycle 2 as **`BUG-02b` / `T359`**.

### 🐞 Defect ID: `BUG-03`

* **Summary:** Team member portrait assets incomplete on `aboutus.html`.
* **Severity / Priority:** Low / Low
* **Status:** Open
* **Related Test Case / Checklist Item:** `T330` / `CHK-20`
* **Environment:** Desktop Chrome / Edge / Firefox (HTML/CSS/JS local build)
* **Steps to Reproduce:** Open `aboutus.html` → scroll to **"Наша команда"** → inspect all 7 `<img src="...">` attributes against the `img/` folder.
* **Expected Result:** All 7 team portraits load from local assets in `img/`.
* **Actual Result:** Card 6 (*Ігор Мельник*, `L365`) uses an external placeholder (`https://via.placeholder.com/150`) with test contacts (`igor@qa.platform`). Additionally, Card 7 (*Корнієнко Марина Іванівна*, `L375`) references `img/marina-kornienko.jpg`, which is **missing from `img/`** (only `5` `.jpg` files present for `7` cards).

## 5. 🛠️ Static Code Audit & Cycle 2 Backlog Observations

Confirmed via full static review of all **8 HTML files** in `Tested_Pages_&_Modules`:

* **Unused Asset (All 8 Pages):** `Логотип для платформи QA Learning.png` (`~1.23 MB`, Cyrillic filename with spaces) is **not referenced in any of the 8 HTML files**. Recommend removing or renaming to `qa-learning-logo.png` and compressing before linking.
* **`aboutus.html`:** All 7 phones are plain `<span>` tags (no `tel:` links, relevant for `T333` / `CHK-19`); no logo/link in `<h1>` (`T280`); `#themeToggle` lacks `:focus-visible` ring (`T284`) and `aria-label`; `nav a.active` missing on current page; trailing space in Card 5 `alt`; real personal Gmail/phone values present (consider masking before public release).
* **`courses.html`:** Leftover debug border `outline: 2px solid red;` on `footer` (`L359`); no `@media` queries and `.middle`/`.badges` width reaches `1140px` (causes horizontal scroll at `768px`); duplicate `</div></header>` (`L584–L585`), orphan `</a>` (`L663`, `L699`), 8 invalid `</br>` tags; duplicate `.theme-switch` CSS; `3` `<h1>` tags; typos (*"программу"*, *"зайнять"*, *"999₴міс"*); no `<img>` elements on page (`T304` — marked **Passed** as inline images are not strictly required by Cycle 1 spec, logged as a visual enhancement note).
* **`bugs.html`:** Missing `*` selector before `{ box-sizing: border-box; }` (`L7`); `<title>` typo (`Bag | QA Platform`); **dark-theme table header unreadable** (`#E8F1F5` text on `#f2f2f2` background = `1.02:1` contrast); premature `</div>` (`L605`) breaks `.container`; poll `<form>` reloads page without handler; dead JS (`generateTestCase`, `clearForm`, `toggleAnswer`); typos (*"информація"*, *"виконанні"*, *"дефекта"*); no `register.html` link in `<nav>` (`T317`); no `overflow-x: auto` wrapper for `<table>`.
* **`theory.html`:** Copy-pasted from `register.html` — wrong `<title>Реєстрація</title>` (`L6`), nested `<header><header>` (`L320–L321`), narrow `max-width: 500px;` container (`L74`), dead form CSS, missing `body.light-theme .hero` and `@media`, and solid `#0a1f44` footer (`📧kovel@itstep.org` without space).
* **`register.html`:** Nested `<header><header>` (`L274–L275`); `<form>` lacks `novalidate` and JS email check only verifies `.includes("@")`; password check lacks `.trim()`; `.success` contrast in dark theme is `1.95:1` (`#E8F1F5` on `#00c853`); `.error` contrast is `3.44:1` (dark) / `3.21:1` (light); password toggle uses `<span>` instead of `<button type="button">`; no `@media`.
* **`testcases.html` *(deferred — Cycle 2)*:** **DOM XSS risk** — `generateTestCase()` (`L892`) writes user inputs via `innerHTML` without escaping; `clearForm()` (`L908`) resets `<select>` to `selectedIndex = 1` (`Negative`) instead of `0` (`Positive`); mini-task answer includes *"Підтвердити пароль"*, which does not exist on `register.html`.
* **`home.html` *(deferred — Cycle 2)*:** `section.tip`, `section.reviews`, and `section.subscribe` sit outside `.container` (after `L742`); invalid HTML5 `<a><button>` nesting (`L698`, `L715`, `L733`); 4 external `flaticon.com` icons missing `alt`; Telegram URL uses `+380938660844` vs footer `(093) 797-94-86`; event dates lack year; no `@media`.
* **`interesting.html` *(deferred — Cycle 2)*:** Separate CSS template (`Inter`, `#0b1120`), no Light/Dark theme toggle, footer inside `.container` contains student name and **invalid email string**: `© 2026 QA Platform | Студент IT Step Academy: Marian | Львів @itstep.org`; Card 2 (`L131`) contains leftover personalized phrase *"після Stage 2 на твоєму Audi"*.

## 6. 🛑 Exit Criteria & Final Recommendation

**Verdict:** ⛔ **REJECTED (NO-GO — Release Blocked)**

It is recommended to **block release** until:

1. **`BUG-02` (Critical)** is fixed by adding/linking the missing `courses.html` target pages (`деталі.html`, `заявка.html`), and **`BUG-02b` (Cycle 2 backlog)** updates `bugs.html` navigation to `home.html`.
2. **`BUG-01` (Medium)** is resolved by adding the `#themeToggle` JavaScript handler to `theory.html`.
3. A **Retesting & Smoke Regression** cycle confirms all Quality Gate exit criteria are met.

> ✅ *Quality Gate Note:* Fixing `BUG-02` (Critical) and `BUG-01` (Medium) while deferring `BUG-03` (Low) yields `84/85` (`98.8% ≥ 98.0%`), `12/12` Crit/High smoke checks (`100.0%`), `24/25` overall smoke checks (`96.0%`), `0` Critical/High, and `1` Low (`≤ 2`).

### 🏁 END OF TEST SUMMARY REPORT 🏁
