# Hi there, I'm Dmytro Kravchenko! 👋
**Junior QA Engineer | Passionate about Software Quality 💻**

Welcome to my QA Portfolio! I am a detail-oriented Junior Quality Assurance Engineer with a solid foundation in manual testing of web and mobile applications. Backed by a strong technical background in systems administration and networking, I bring a meticulous approach to defect troubleshooting, environment configuration, and cross-platform software quality assurance.

## 🚀 About Me
* 🎓 **Education:** Graduated from IT Step Academy with an International Diploma in Manual Software Testing & Systems Administration.
* ⚡ **Technical Excellence:** Achieved a 97% score on the international final exam (Cisco IT Essentials).
* 🕹️ **GameDev Experience:** Participated in testing real-world mobile game projects developed by PixelCraft Studio during a QA internship:
  * *Shadows of Silence* (2D, live on Google Play Store).
  * *Last Signal 2* (3D indie game, archival internship snapshot).

## 🛠️ Tech Stack & Skills
* 🧠 **Testing Types & Approaches:** Manual Testing, Black-Box/Grey-Box Testing, Smoke, Regression, Sanity, Retesting, Integration Testing, API Testing, Database Testing, Interrupt Testing, UI/UX Verification.
* 📱 **Target Platforms:** Web (Desktop Browsers), Mobile (Android).
* 📑 **Test Documentation:** Requirements Analysis, Test Plans, Decomposition, Test Cases, Checklists, Bug Reports, Test Design Techniques.
* 🔄 **SDLC/STLC:** Agile Frameworks (Scrum, Kanban), Waterfall, Bug Life Cycle.
* 🛠️ **Tools & Technologies:** Jira, TestRail, Git/GitHub, Unix Terminal, VS Code, SQL, Chrome DevTools, Android Studio (Logcat), ADB, HTML/CSS, Google Docs/Sheets.
* 🌐 **Web Fundamentals:** Client-Server Architecture, API, Relational Databases.
* 💻 **Operating Systems:** Windows 10/11, Linux, Android.

## 📁 Portfolio Projects & Artifacts

### 💻 Project 1: Web Application Testing (QA Learning Web Platform)
This project contains comprehensive functional, UI/UX, and static HTML/CSS/JS audit validation for **QA Learning Web Platform** — a multi-page educational web platform.

> 🌐 **Localization Note:** The target web application's user interface and content are fully localized in Ukrainian. To align with global industry standards, all associated QA deliverables, test specifications, and defect logs are maintained strictly in English.

#### 📄 Platform Architecture & Pages Overview
The educational platform consists of 8 interconnected HTML/CSS/JS pages:
* 🏠 **Home Page (`home.html`):** Primary landing page featuring navigation cards (including the only link to `testcases.html` at `L682`), upcoming events, a random "Tip of the Day" widget, student reviews, and social links.
* 📑 **About Us Page (`aboutus.html`):** Institutional page detailing the platform's mission grid, key stats, core values, and a 7-member team directory.
* 🔍 **Courses Catalog (`courses.html`):** Online course catalog detailing the QA program curriculum, Group vs. Personal formats, pricing badges, and enrollment links.
* 🐛 **Bug Reports Guide (`bugs.html`):** Educational guide covering bug types, bug report anatomy, a sample defect table, best practices, and a feedback poll.
* 👤 **User Registration (`register.html`):** Client-side registration form with field validation (Name, Surname, Email, Password), password visibility toggle, and simulated submission loader/success state.
* 📊 **Test Cases Hub (`testcases.html`):** Guide to test cases and checklists featuring good vs. bad examples, a comparison grid, an interactive JS test-case generator, and a mini-task with a revealable answer.
* 🎓 **Theory Module (`theory.html`):** Foundational QA theory page covering core concepts, importance of testing, main testing types, and beginner tips.
* 📖 **Interesting Read (`interesting.html`):** A grid of 9 fun facts and QA analogies (history, critical bugs, Pareto principle, HTTP status codes, and mobile fragmentation).

#### 🧪 Scope & Modules Tested (88 Test Cases: 80 Executed / 2 Skipped N/A / 6 Blocked — Rev. 5)
This cycle covers 88 manual test scenarios (`T274`–`T361`) across **7 functional modules and sub-modules on all 5 in-scope HTML pages**:
* 📄 **Corporate Overview (`aboutus.html`):** Header, `<nav>`, mission grid, stats, core values, theme toggle (`T274`–`T285`, 12 tests; `T282` Blocked pending IT Step branch confirmation).
* 📖 **Core Theory (`theory.html`):** Foundational QA theory, `<nav>`, load speed, footer (`T286`–`T288`, 3 tests; `T288` Blocked pending IT Step branch confirmation).
* 🔍 **Courses Catalog (`courses.html`):** Curriculum, formats, pricing, enrollment links, `<nav>`, responsiveness, footer, theme toggle (`T289`–`T305, T360`, 18 tests; `T304` N/A).
* 🛠️ **Bug Reports Guide (`bugs.html`):** Bug types, anatomy, sample table, poll, `<nav>` incl. `index.html` 404 check (`T306`–`T322, T359`, 18 tests; `T320` Blocked pending IT Step branch confirmation).
* 👥 **Team Directory (`aboutus.html` sub-module):** 7 team cards, contacts, portraits, responsive grid (`T323`–`T341`, 19 tests; `T333` N/A; `T331`/`T334`/`T341` Blocked pending live decode; `T335`–`T339` narrowed to static CSS/markup of 6 verified cards).
* 💎 **UI & Theme Consistency (`theory.html` sub-module):** UI styling, Light/Dark switcher, typography, footer (`T342`–`T352`, 11 tests).
* 🔐 **User Registration (`register.html`):** Client-side validation, password toggle, loader/success, `<nav>`, theme toggle (`T353`–`T358, T361`, 7 tests).

> 💡 **Additional Technical Practice:** Backend-oriented practice (SQL queries `SELECT`, `INSERT`, `JOIN`, `WHERE` and API validation concepts) is tracked separately from the static HTML build metrics below.

#### 📊 Execution Metrics & Quality Gate (Audit Reconciled: Dec 21, 2026 — **Rev. 5**)
* **Test Cases Reviewed:** `88` (`59` Passed, `21` Failed, `2` Skipped N/A: `T304, T333`, `6` Blocked: `T282, T288, T320` branch conflict; `T331, T334, T341` live retest)
* **Test Suite Pass Rate (Executed):** `59 / 80` (**`73.8%`**; `67.0%` of all `88` total) — *history: baseline Sep 22 `82/85` (`96.5%`) / `22/25` (`88.0%`); `v3/v4` `76/83` (`91.6%`) / `21/25` (`84.0%`); Step 1 `77/83` (`92.8%`) / `21/25` (`84.0%`); `v6/v5` Dec 20 `75/83` (`90.4%`) / `20/26` (`76.9%`); `v7/v6` Dec 21 `74/83` (`89.2%`) / `19/26` (`73.1%`); `v8/v7` Rev. 2 `63/84` (`75.0%`, `2` Blk) / `15/29` (`51.7%`); `v8/v7` Rev. 3 `61/82` (`74.4%`, `4` Blk) / `15/29` (`51.7%`); `v8/v7` Rev. 4 `61/82` (`74.4%`, `4` Blk) / `15/30` (`50.0%`, `1` Blk `CHK-30`); **`v8/v7` Rev. 5 `59/80` (`73.8%`, `6` Blk) / `14/30` (`46.7%`, `2` Blk: `CHK-07, CHK-30`; `50.0%` of `28` exec.)***
* **Unique Open Defects (`17`):** **2 Critical** (`BUG-02, BUG-02b`), **4 High** (`BUG-06, BUG-08, BUG-15, BUG-16`), **6 Medium** (`BUG-01, BUG-04, BUG-05, BUG-10, BUG-11, BUG-12`), **5 Low** (`BUG-03, BUG-07, BUG-09, BUG-13, BUG-14`) across **`21` failed TCs**
* **Smoke Checklist Pass Rate:** `14 / 30` Passed (**`46.7%`** incl. 2 Blk; **`50.0%`** of 28 exec.) — `14` Failed (`CHK-03, 06, 10, 12, 15, 17, 20, 22, 23, 24, 26, 27, 28, 29`), `2` Blocked (`CHK-07, CHK-30` synced with `T282 / T288 / T320`)
* **Critical / High Smoke Checks (P0/P1):** `7 / 16` Passed (**`43.8%`**) *(`0` Critical-priority / `16` High-priority after Rev. 3 alignment of `CHK-10, CHK-27 → High`)*
* 🛑 **Release Quality Gate Verdict:** ⛔ **REJECTED (NO-GO — Release Blocked)** — Review check met; all **6** blocking exit criteria failed *(canonical order matches `Test_Summary_Report.md`, `Web_Application_Test_Plan.docx`, and `Web_Application_Test_Cases.xlsx`)*:
  * *(Review Check)* **Total Test Cases Reviewed:** `100.0%` (`88 / 88`; `6` Blocked) — ✅ **Met**
  1. **Test Suite Pass Rate (Applicable Executed):** `73.8%` (`59 / 80`; `6` Blocked) — ❌ **Failed** *(threshold: `≥ 98.0%` and `Blocked = 0`)*
  2. **Open Critical Defects:** `2` (`BUG-02, BUG-02b`) — ❌ **Failed** *(threshold: `0`)*
  3. **Open High Defects:** `4` (`BUG-06, BUG-08, BUG-15, BUG-16`) — ❌ **Failed** *(threshold: `0`)*
  4. **Open Medium / Low Defects:** `11` (`6` Med + `5` Low) — ❌ **Failed** *(threshold: `≤ 1` Low / `0` Med — tightened from `≤ 2` in Rev. 3 because `2` Low leaves `84/86 = 97.7% < 98.0%`, while `1` Low leaves `85/86 = 98.8%`)*
  5. **Critical / High Smoke Checks (P0/P1):** `43.8%` (`7 / 16` passed) — ❌ **Failed** *(threshold: `100.0%`)*
  6. **Overall Smoke Checklist Pass Rate:** `46.7%` (`14 / 30` incl. 2 Blk [`CHK-07, CHK-30`]; `50.0%` of 28 exec.) — ❌ **Failed** *(threshold: `≥ 96.0%` and `Blocked = 0`)*

> **Traceability Notes:**
> * **Canonical `<nav>` spec:** **6 core pages** (`home, courses, theory, bugs, register, aboutus`) **+ 2 supplemental pages** (`testcases, interesting`) = **8 pages total**. All 8 HTML pages currently render only 5 links and omit `bugs.html`, `register.html`, and `testcases.html` (`BUG-06` now covers all 5 in-scope pages via `T278, T287, T317, T360, T361` / `CHK-03, 06, 26, 28, 29`).
> * **`BUG-05` CSS cause:** Overflow at `768px` is caused by `0` `@media` queries and rigid horizontal margins (`.badges margin-left: 180px` at `L260–L269`, `.middle margin-right: 240px` at `L281–L284`). `.container max-width: 1200px` does NOT cause overflow.
> * **Blocked checks (`6` TCs / `2` CHKs):** `T331`, `T334`, and cross-browser grid test `T341` are **Blocked (Pending Live Retest)** until `img/marina-kornienko.jpg` (`91,534 B`, `CRC32 0x11af855e`) is decoded in a live browser (`T335`–`T339` and `CHK-21` are explicitly scoped to static CSS/markup of the 6 verified cards). `T282`, `T288`, `T320`, `CHK-07`, and `CHK-30` are **Blocked (Pending Stakeholder Confirmation)** for consistent handling of disputed `kovel@itstep.org` across `aboutus.html L425`, `theory.html L418`, and `bugs.html L641` (`courses.html L713` remains under Failed `T303`/`BUG-09` & `T352`/`BUG-14`, not Passed).

* **Deferred Scope:** Remaining pages (`home.html`, `testcases.html`, `interesting.html`) are scheduled for Cycle 2 regression and E2E testing.
     
#### 📂 Project 1 Deliverables & Artifacts (Documentation & Test Suite Files)

*   **Deliverables:**
    * 💻 **Application Source Files:** [Dmytro-Kravchenko-QA61 / Tested Pages & Modules](Tested_Pages_&_Modules)
    * 📋 **Test Strategy & Planning:** [Read Full Test Plan](Web_Application_Test_Plan) 📑 *Testing strategy, scope, and risks for the full-stack web application core functionality (7 modules, `TP-QALEARN-2026-V2.2`).*
    * ✅ **High-Level Verification Checklist:** [Download 25-Point Checklist (Excel)](QA_Learning_Platform_Checklist) 📑 *High-level functional checklist covering 25 core test scenarios (7 modules).*
    * 📑 **Manual Test Scenarios:** [Download & View 85 Manual Test Cases (Excel)](Web_Application_Test_Cases) 📑 *Step-by-step manual test scenarios (`T274`–`T358`).*
    * 📊 **Metrics & Analysis:** [Read Full Test Summary Report](Test_Summary_Report.md) 📑 *Test metrics (96.5% pass rate), Quality Gate evaluation (Release Blocked), and Defect Log (BUG-01, BUG-02, BUG-03).*

#### ⚠️ Deferred Scope & Security Notes
- Potential **DOM XSS** risk in `testcases.html` (`L892`, `innerHTML` sink) — logged for Cycle 2 security review.
- Remaining contact discrepancy & **IT Step branch conflict** (`home.html`: Telegram `L796` `+380938660844` vs footer `L807` `(093) 797-94-86`; Facebook `L795`/Instagram `L797` → `itstep.novovolynsk` [Novovolynsk] vs site `L798`/email `L808` → `kovel.itstep.org` / `kovel@itstep.org` [Kovel] vs `interesting.html L186` → `Marian` / `Львів @itstep.org` [Lviv]), plus `bugs.html` malformed `<style> {` (`L7`), and `register.html` WCAG AA contrast candidate (**`BUG-17`, Medium — Cycle 2 A11y backlog, *not* counted in the 17 Cycle 1 defects**). Additional static HTML findings queued for Cycle 2: `register.html` 4 `<input>` fields lack `<label>` (`L317, L322, L327, L332`) & no `768px`/header test (`0` `@media`), `bugs.html` missing space after `</strong>` (`L611, L613`) & trailing period (`L608`), `aboutus.html` Card 2 `img/mariya-kinakh.jpg` vs `alt`/`<h4>` `"Мар'яна Кінах"` (`L325–L326`), `courses.html` tag imbalance (`<div>` `30/31`, `<a>` `8/10`) & `L623` download wording on `.html` link (`aboutus.html` contacts are already masked placeholders).

### 🎮 Project 2: Mobile Game Testing (GameDev Artifacts)

Target: Verify build stability, UI controls, interruptions, and performance limits for mobile titles.

*   **Severity Scale Note:** While Project 1 (Web) uses `Critical / High / Medium / Low`, the mobile projects use Jira-style defect severity (`Blocker / Critical / Major / Minor`).
*   **Test Environments:** Physical devices and/or Android Studio emulators are listed per bug report (`Android 12–14` for *Shadows of Silence*; `Android 13–14` for *Last Signal 2*; no emulators appear in these exported logs).
* 🎮 **Portfolio Folder:** **[PixelCraft Studio Mobile Games Testing Internship Portfolio](PixelCraft-Studio-Games-Testing):** This folder contains my real test artifacts delivered during commercial game verification (Black-box & Grey-box approaches).
*   **Bug Reports Filed & Severity Breakdown:**
    *   🐛 **17 Defect Reports** — *Shadows of Silence* (2D Action Title, Live on Google Play Store):
        * **Blocker:** 0 | **Critical/High:** 4 (`23.5%`) | **Major/High:** 7 | **Major/Medium:** 1 (`47.1%` total Major) | **Minor/Low:** 5 (`29.4%`)
        * * **By Priority:** **High:** 11 (`64.7%`) | **Medium:** 2 (`11.8%`) | **Low:** 4 (`23.5%`)
    * *\*`SOS-08` / `SOS-13` / `SOS-14` Triage Notes:* **`SOS-08`** (`Critical/High`) is distinguished from `Major/High` controls (`SOS-01` Town, `SOS-06` outer level crystals, `SOS-12` Chest slots #1–#2) because losing active combat skill buttons breaks the core real-time combat loop. Modal/popup dismissibility for **`SOS-13`** (`Continue` resume popup) & **`SOS-14`** (avatar tap) requires live retest to confirm **Major** vs **Critical** escalation (cluster with `SOS-03`, `SOS-15` in Column `N`). **`SOS-15`** Step 1 now specifies Pause Menu entry (with archival-snapshot retest note distinguishing it from `SOS-02` and `SOS-10`).
    * 🛑 **Snapshot Verdict:** **NO-GO / RE-VERIFY ON LIVE BUILD** *(synced with `Shadows_of_Silence_Bug_Reports.xlsx`, `Summary & Analytics!A7`).*
        * *Key Focus:* In-game store UI & modal flows, combat HUD controls, quest panel interaction, and navigation/launch stability.
    *   🐛 **5 Defect Reports** — *Last Signal 2* (3D Indie Title, Active Testing Phase):
        * **Blocker/Highest:** 1 (`20.0%` — `LS2-02`) | **Critical/High:** 2 (`40.0%` — `LS2-01`, `LS2-05`) | **Major/High:** 2 (`40.0%` — `LS2-03`, `LS2-04`*) | **Minor:** 0 (`0.0%`)
    * **By Priority:** **Highest:** 1 (`20.0%`) | **High:** 4 (`80.0%`) | **Medium:** 0 (`0.0%`) | **Low:** 0 (`0.0%`)
    * *\*Triage Note:* `LS2-04` (2 Top Bar icons — Mail + Profile — unresponsive) was upgraded from `Minor/Low` (initial) → `Major/Medium` (`v4`) → **`Major/High` (`v5`)** to match `LS2-03` (`Major/High` for 1 unresponsive Settings icon in the same Top Bar).
    * 🛑 **Release Verdict:** **BLOCKED / NO-GO** — Deployment halted due to `1` Blocker (`LS2-02`), `1` Critical UI navigation trap (`LS2-01`), and `1` Critical UI freeze (`LS2-05`).
* **Artifacts & Metadata Note:** Both workbooks contain 14-column `Bug Reports` logs + `Summary & Analytics` dashboards (`116` live formulas total — `58` each) with row-100 `autoFilter`/CF covering all 6 statuses (`Open`, `In Progress`, `Reopened`, `Deferred`, `Fixed`, `Closed`), full-status stacked charts (`D:F` series: Open / In Prog.-Def.-Reop. / Closed-Fixed), hardened `G16` reconciliation (`A5=0 → "WARN: Empty Log"`, `B15=A5`, `B23=A5`, `D+E+F=A5`, `COUNTA(D,E,J)=A5`, orphan `B:N=0`, extra `O:Z=0`, duplicate & `TRIM` Bug ID check), single deduplicated dropdown validations (`showErrorMessage=1`) on `D2:D100`, `E2:E100` & `J2:J100`, well-formed `core.xml`, and 100% XML caching. Build versions, Evidence/Logs, and exact `N/M` reproducibility ratios (`SOS-13` logs `Intermittent (5–10 runs; exact N/M ratio not logged)`) are explicitly flagged as not captured in these archival snapshots.

---

## 📬 How to reach me

*   **Telegram:** [@dmytrokravchenko27](https://t.me/dmytrokravchenko27)
*   **Email:** [windowlightbox@gmail.com](mailto:windowlightbox@gmail.com)
*   **Location:** Kharkiv, Ukraine (Open to remote work)
