# 📊 Test Summary Report (QA Learning Web Platform)

**Project:** QA Learning Web Platform (Static Multi-Page Web Build)

**Author:** Dmytro Kravchenko (Junior QA Engineer)

**Report Date:** September 22, 2026

**Testing Scope:** 7 Functional Modules & Sub-Modules (85 Manual Test Cases: `T274` – `T358`)

**Source Repository:** [Dmytro-Kravchenko-QA61 (Tested Pages & Modules)](https://github.com/Dmytro-Kravchenko-QA61/Dmytro-Kravchenko-QA61/blob/main/Tested_Pages_&_Modules)

> 🌐 **Localization Note:** The target web application's user interface and content are localized in Ukrainian. In accordance with international QA standards, this report, test metrics, and defect logs are maintained strictly in English.

## 1. 🚀 Executive Summary

This report summarizes the results of manual functional, UI/UX, and HTML/CSS structural testing performed on the **QA Learning Web Platform** static web build. A total of **85 test cases** and a **25-point smoke checklist** were executed across 7 core modules and sub-modules.

* 🧪 **Overall Test Suite Pass Rate:** `96.5%` (82 Passed / 3 Failed)

* ✅ **Smoke Checklist Pass Rate:** `88.0%` (22 Passed / 3 Failed)

* 🐛 **Open Defects Identified:** `3` (**1 Critical**, **1 Medium**, **1 Low**)

* 🛑 **Release Quality Gate Verdict:** ⛔ **REJECTED (Release Blocked / NO-GO)**

The build **does not meet** the exit criteria due to an open Critical navigation defect (`BUG-02`), a Smoke Checklist pass rate below `100.0%`, and an overall test suite pass rate below the `98.0%` threshold.

## 2. 📊 Test Execution Metrics & Quality Gate

| Metric / Criterion | Target Threshold | Actual Result | Status | 
| :--- | :--- | :--- | :--- | 
| **Total Test Cases Executed** | 85 (`T274`–`T358`) | 85 | ✅ Met | 
| **Test Suite Pass Rate** | $\ge 98.0\%$ | **96.5%** (82/85) | ❌ Not Met | 
| **Smoke Checklist Pass Rate** | $100.0\%$ (25/25) | **88.0%** (22/25) | ❌ Not Met | 
| **Open Blocker / Critical Defects** | `0` | **1** (`BUG-02`) | ❌ Not Met | 
| **Open Medium / Low Defects** | $\le 2$ (non-blocking) | **2** (`BUG-01`, `BUG-03`) | ✅ Met | 

### 🧪 Scope Coverage Breakdown (7 Modules)

| # | Module / Sub-Module | File | Test Case IDs | Total | 
| :--- | :--- | :--- | :--- | :--- | 
| 1 | 📄 Corporate Overview | `aboutus.html` | `T274` – `T285` | 12 | 
| 2 | 📖 Core Theory | `theory.html` | `T286` – `T288` | 3 | 
| 3 | 🔍 Courses Catalog | `courses.html` | `T289` – `T305` | 17 | 
| 4 | 🛠️ Bug Reports Guide | `bugs.html` | `T306` – `T322` | 17 | 
| 5 | 👥 Team Directory (sub-module) | `aboutus.html` | `T323` – `T341` | 19 | 
| 6 | 💎 UI & Theme Consistency (sub-module) | `theory.html` | `T342` – `T352` | 11 | 
| 7 | 🔐 User Registration | `register.html` | `T353` – `T358` | 6 | 

* 🗓️ **Deferred Scope:** Remaining pages (`home.html`, `testcases.html`, `interesting.html`) are scheduled for subsequent regression and end-to-end testing cycles.

* 💡 **Additional Technical Practice (Separate from Static HTML Build):** Backend-oriented practice including SQL queries (`SELECT`, `INSERT`, `JOIN`, `WHERE`) and API validation concepts (status codes, payloads, boundary inputs) is maintained separately from the static HTML build metrics above.

## 3. 🐛 Defect Summary Table

| Defect ID | Severity | Priority | Status | Module / File | Related Test / Check | Summary | 
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | 
| **BUG-01** | Medium | Medium | Open | `theory.html` | `T345` / `CHK-22` | Light/Dark theme switcher is non-functional due to missing JS event listener script | 
| **BUG-02** | **Critical** | **High** | Open | `courses.html` / `bugs.html` | `T295` / `CHK-10` | Broken navigation & enrollment links pointing to missing HTML files (404) | 
| **BUG-03** | Low | Low | Open | `aboutus.html` | `T330` / `CHK-20` | Team member portrait card displays an external placeholder image instead of a local asset | 

## 4. 📑 Detailed Defect Log

### 🐞 Defect ID: `BUG-01`

* **Summary:** Light/Dark theme toggle switch on `theory.html` does not change the page theme.
* **Severity / Priority:** Medium / Medium
* **Status:** Open
* **Related Test Case(s) / Checklist Item:** `T345` / `CHK-22`
* **Environment:** Desktop Chrome / Edge / Firefox (HTML/CSS/JS local build)
* **Preconditions:** User has opened `theory.html`.
* **Steps to Reproduce:**
  1. Navigate to `theory.html`.
  2. Locate the Light/Dark theme toggle switch (`#themeToggle`) in the header.
  3. Click the toggle switch to enable Light Theme.
* **Expected Result:** The page switches to Light Theme (`body.light-theme` class is applied) and the preference is saved in `localStorage`.
* **Actual Result:** The slider moves visually, but the page theme does not change because the required `<script>` block for `#themeToggle` is missing from `theory.html`.

### 🐞 Defect ID: `BUG-02`

* **Summary:** Broken internal navigation and enrollment links lead to `404 File Not Found` errors.
* **Severity / Priority:** **Critical** / **High**
* **Status:** Open
* **Related Test Case(s) / Checklist Item:** `T295` / `CHK-10`
* **Environment:** Desktop Chrome / Edge / Firefox (HTML/CSS/JS local build)
* **Preconditions:** User is browsing the QA Learning Web Platform.
* **Steps to Reproduce:**
  1. Open `courses.html`.
  2. Click the **"Download Detailed Program"** button (points to a missing course details HTML file) or the **"Submit Application"** button (points to a missing enrollment form HTML file).
  3. Open `bugs.html` and click the **"Home"** link in the top navigation bar (`href="index.html"`).
* **Expected Result:**
  * Course detail and enrollment buttons navigate to valid existing pages.
  * The **"Home"** navigation link on `bugs.html` navigates to `home.html` (consistent with all other pages).
* **Actual Result:** All three links point to missing files in the repository, resulting in `404 / File not found` errors and blocking core user flows.

### 🐞 Defect ID: `BUG-03`

* **Summary:** Team member portrait card uses an external placeholder image instead of a local asset on `aboutus.html`.
* **Severity / Priority:** Low / Low
* **Status:** Open
* **Related Test Case(s) / Checklist Item:** `T330` / `CHK-20`
* **Environment:** Desktop Chrome / Edge / Firefox (HTML/CSS/JS local build)
* **Preconditions:** User has opened `aboutus.html` and scrolled to the **"Our Team"** section.
* **Steps to Reproduce:**
  1. Scroll down to the **"Our Team"** grid on `aboutus.html`.
  2. Inspect the rendered portrait image on the team member cards.
* **Expected Result:** All team member cards display local high-resolution portraits with consistent visual quality.
* **Actual Result:** One card relies on an external placeholder image (`via.placeholder.com/150`) instead of a local asset, causing inconsistent visual quality across the grid.

## 5. 🛠️ Additional Observations (HTML/CSS Code Hygiene)

> **Note:** The items below were **observed during static code review (outside the executed test cases `T274`–`T358`)** and are logged for future code hygiene refactoring. No executed test case validating HTML `<title>` tags was marked as `Passed`.

* **`bugs.html`:** Missing `*` selector before `{ box-sizing: border-box; }` in `<style>`, `<title>` typo (`Bag | QA Platform`), extra closing `</div>`, unclosed `.task-box`, and unused JS functions (`generateTestCase`, `clearForm`, `toggleAnswer`) copied from `testcases.html`.
* **`courses.html`:** Leftover debug border `outline: 2px solid red;` on `footer`, extra closing `</div></header>` and orphan `</a>` tags.
* **`register.html` & `theory.html`:** Nested `<header><header>` tags; `theory.html` retains the wrong `<title>` copied from `register.html`.
* **`interesting.html` (out-of-scope exploratory note — deferred page):** Missing Light/Dark theme toggle and inconsistent footer contact email (uses another email instead of `kovel@itstep.org`).

## 6. 🛑 Exit Criteria & Final Recommendation

**Verdict:** ⛔ **REJECTED (NO-GO)**

It is recommended to **block release** until:
1. `BUG-02` (Critical) is fixed by pointing `bugs.html` navigation to `home.html` and adding/linking the missing `courses.html` target pages.
2. `BUG-01` (Medium) is resolved by adding the theme toggle JavaScript to `theory.html`.
3. A **Retesting & Smoke Regression** cycle confirms a `100.0%` Smoke pass rate and $\ge 98.0\%$ overall test suite pass rate.

It is recommended to **block release** until:
1. `BUG-02` (Critical) is fixed by pointing `bugs.html` navigation to `home.html` and adding/linking the missing `courses.html` target pages.
2. `BUG-01` (Medium) is resolved by adding the theme toggle JavaScript to `theory.html`.
3. A **Retesting & Smoke Regression** cycle confirms a `100.0%` Smoke pass rate and $\ge 98.0\%$ overall test suite pass rate.

> *Note:* `BUG-03` (Low) is non-blocking and can be deferred to the backlog for a subsequent patch release.

---

### 🏁 END OF TEST SUMMARY REPORT 🏁
