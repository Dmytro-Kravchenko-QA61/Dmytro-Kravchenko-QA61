# Hi there, I'm Dmytro Kravchenko! 👋
**Junior QA Engineer | Passionate about Software Quality 💻**

Welcome to my QA Portfolio! I am a detail-oriented Junior Quality Assurance Engineer with a solid foundation in manual testing of web and mobile applications. Backed by a strong technical background in systems administration and networking, I bring a meticulous approach to defect troubleshooting, environment configuration, and cross-platform software quality assurance.

## 🚀 About Me
* 🎓 **Education:** Graduated from IT STEP Academy with an International Diploma in Manual Software Testing & Systems Administration.
* ⚡ **Technical Excellence:** Achieved a 97% score on the international final exam (Cisco IT Essentials).
* 🕹️ **GameDev Experience:** Participated in testing real-world mobile game projects developed by PixelCraft Studio during a QA internship:
  * *Shadows of Silence* (2D, live on Google Play Store).
  * *Last Signal 2* (3D indie game, currently in active testing).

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
* 🏠 **Home Page (`home.html`):** Primary landing page featuring navigation cards, upcoming events, a random "Tip of the Day" widget, student reviews, and social links.
* 📑 **About Us Page (`aboutus.html`):** Institutional page detailing the platform's mission grid, key stats, core values, and a 7-member team directory.
* 🔍 **Courses Catalog (`courses.html`):** Online course catalog detailing the QA program curriculum, Group vs. Personal formats, pricing badges, and enrollment links.
* 🐛 **Bug Reports Guide (`bugs.html`):** Educational guide covering bug types, bug report anatomy, a sample defect table, best practices, and a feedback poll.
* 👤 **User Registration (`register.html`):** Client-side registration form with field validation (Name, Surname, Email, Password), password visibility toggle, and simulated submission loader/success state.
* 📊 **Test Cases Hub (`testcases.html`):** Guide to test cases and checklists featuring good vs. bad examples, a comparison grid, an interactive JS test-case generator, and a mini-task with a revealable answer.
* 🎓 **Theory Module (`theory.html`):** Foundational QA theory page covering core concepts, importance of testing, main testing types, and beginner tips.
* 📖 **Interesting Read (`interesting.html`):** A grid of 9 fun facts and QA analogies (history, critical bugs, Pareto principle, HTTP status codes, and mobile fragmentation).

#### 🧪 Scope & Modules Tested (85 Test Cases: 83 Applicable / 2 Skipped N/A)
This cycle covers 85 manual test scenarios (`T274`–`T358`) across **7 functional modules and sub-modules on 5 in-scope HTML pages**:
* 📄 **Corporate Overview (`aboutus.html`):** Header elements, navigation, mission grid, stats row, core values, and theme toggle (`T274`–`T285`, 12 tests).
* 📖 **Core Theory (`theory.html`):** Foundational QA theory sections, navigation, load speed, and footer notice (`T286`–`T288`, 3 tests).
* 🔍 **Courses Catalog (`courses.html`):** Curriculum list, Group vs. Personal cards, pricing badges, enrollment links, responsiveness, and theme toggle (`T289`–`T305`, 17 tests; `T304` Skipped N/A).
* 🛠️ **Bug Reports Guide (`bugs.html`):** Bug types overview, anatomy fields, sample table, study tips, navigation, and feedback poll (`T306`–`T322`, 17 tests).
* 👥 **Team Directory (`aboutus.html` sub-module):** 7 team member cards, contact links, portraits, and responsive grid (`T323`–`T341`, 19 tests; `T333` Skipped N/A).
* 💎 **UI & Theme Consistency (`theory.html` sub-module):** UI styling, Light/Dark theme switcher behavior, typography, and layout (`T342`–`T352`, 11 tests).
* 🔐 **User Registration (`register.html`):** Client-side validation, boundary constraints, password toggle, loader/success states, and theme toggle (`T353`–`T358`, 6 tests).

> 💡 **Additional Technical Practice (Separate from Static HTML Build):** In parallel with UI/functional testing above, I practiced backend-oriented checks including SQL queries (`SELECT`, `INSERT`, `JOIN`, `WHERE`) and API request/response validation concepts.

#### 📊 Execution Metrics & Quality Gate (Audit Reconciled: Dec 20, 2026)
* **Test Cases Reviewed:** `85` (`83` applicable/executed, `2` Skipped N/A: `T304`, `T333`)
* **Test Suite Pass Rate (Applicable):** `76 / 83` (**`91.6%`**; `89.4%` of all `85` total) — initial Cycle 1 baseline before static audit reconciliation was `82/85` (`96.5%`)
* **Failed Test Cases (`7`):** `T280` (`BUG-04`), `T295` (`BUG-02`), `T298` (`BUG-05`), `T317` (`BUG-06`), `T330` & `T331` (`BUG-03`), `T345` (`BUG-01`)
* **Unique Open Defects (`6`):** **1 Critical**, **1 High**, **3 Medium**, **1 Low**
* **Smoke Checklist Pass Rate:** `21 / 25` Passed (**`84.0%`**) — **Failed Checks:** `CHK-10` (`BUG-02`), `CHK-12` (`BUG-05`), `CHK-20` (`BUG-03`), `CHK-22` (`BUG-01`)
* 🛑 **Release Quality Gate Verdict:** ⛔ **REJECTED (NO-GO — Release Blocked)**:
  1. **Open Critical / High Defects:** `1` Critical (`BUG-02`) and `1` High (`BUG-06`) — ❌ **Failed** *(threshold: `0` each)*.
  2. **Open Medium / Low Defects:** `4` (`BUG-01`, `BUG-04`, `BUG-05`, `BUG-03`) — ❌ **Failed** *(threshold: `≤ 2`)*.
  3. **Test Suite Pass Rate (Applicable):** `91.6%` (`76 / 83`) — ❌ **Failed** *(threshold: `≥ 98.0%`)*.
  4. **Critical / High Smoke Checks (P0/P1):** `91.7%` (`11 / 12` passed) — ❌ **Failed** *(threshold: `100.0%`)*.
  5. **Overall Smoke Checklist Pass Rate:** `84.0%` (`21 / 25` passed) — ❌ **Failed** *(threshold: `≥ 96.0%`)*.

> **Traceability Note (`BUG-02` & `BUG-02b`):** **`BUG-02`** strictly covers `courses.html` (`деталі.html` L623, `заявка.html` L659/L694) via `T295` / `CHK-10`. The separate broken `'Головна'` link on `bugs.html` (`L479`: `href="index.html"` instead of `home.html`) is tracked for Cycle 2 as **`BUG-02b` / `T359`**.

* **Deferred Scope:** Remaining pages (`home.html`, `testcases.html`, `interesting.html`) are scheduled for Cycle 2 regression and E2E testing.
     
#### 📂 Project 1 Deliverables & Artifacts (Documentation & Test Suite Files)

*   **Deliverables:**
    * 💻 **Application Source Files:** [Dmytro-Kravchenko-QA61 / Tested Pages & Modules](Tested_Pages_&_Modules)
    * 📋 **Test Strategy & Planning:** [Read Full Test Plan](Web_Application_Test_Plan) 📑 *Testing strategy, scope, and risks for the full-stack web application core functionality (7 modules, `TP-QALEARN-2026-V2.2`).*
    * ✅ **High-Level Verification Checklist:** [Download 25-Point Checklist (Excel)](QA_Learning_Platform_Checklist) 📑 *High-level functional checklist covering 25 core test scenarios (7 modules).*
    * 📑 **Manual Test Scenarios:** [Download & View 85 Manual Test Cases (Excel)](Web_Application_Test_Cases) 📑 *Step-by-step manual test scenarios (`T274`–`T358`).*
    * 📊 **Metrics & Analysis:** [Read Full Test Summary Report](Test_Summary_Report.md) 📑 *Test metrics (96.5% pass rate), Quality Gate evaluation (Release Blocked), and Defect Log (BUG-01, BUG-02, BUG-03).*

### 🎮 Project 2: Mobile Game Testing (GameDev Artifacts)

Target: Verify build stability, UI controls, interruptions, and performance limits for mobile titles.

*   **Severity Scale Note:** While Project 1 (Web) uses `Critical / High / Medium / Low`, the mobile projects use Jira-style defect severity (`Blocker / Critical / Major / Minor`).
*   **Test Environments:** Physical devices and/or Android Studio emulators are listed per bug report (`Android 12–14` for *Shadows of Silence*; `Android 13–14` for *Last Signal 2*; no emulators appear in these exported logs).
* 🎮 **Portfolio Folder:** **[PixelCraft Studio Mobile Games Testing Internship Portfolio](PixelCraft-Studio-Games-Testing):** This folder contains my real test artifacts delivered during commercial game verification (Black-box & Grey-box approaches).
*   **Bug Reports Filed & Severity Breakdown:**
    *   🐛 **17 Defect Reports** — *Shadows of Silence* (2D Action Title, Live on Google Play Store):
        * **Blocker:** 0 | **Critical/High:** 4 (`23.5%`) | **Major/High:** 7 | **Major/Medium:** 1 (`47.1%` total Major) | **Minor/Low:** 5 (`29.4%`)
        *   *Key Focus:* Store purchase integrity, combat HUD responsiveness, and quest panel event handling.
    *   🐛 **5 Defect Reports** — *Last Signal 2* (3D Indie Title, Active Testing Phase):
       * **Blocker/Highest:** 1 (`20.0%` — `LS2-02`) | **Critical/High:** 2 (`40.0%` — `LS2-01`, `LS2-05`) | **Major/High:** 1 (`20.0%`) | **Minor/Low:** 1 (`20.0%`)
        * 🛑 **Release Verdict:** **BLOCKED / NO-GO** — Deployment halted due to `1` Blocker (level loading failure / scene transition blocked: `LS2-02`), `1` Critical UI navigation trap (`LS2-01`), and `1` Critical UI freeze (`LS2-05`).
* **Artifacts & Bundle Scope:** Bundled Excel exports contain `Bug Reports` and `Summary & Analytics` dashboards (with live formulas and cached values). Build versions, reproducibility (recorded for `SOS-13`: `Intermittent (5–10 runs)`), Logcat/video captures, boundary test cases, and interruption matrices are maintained externally and not bundled inside these `.xlsx` exports.
---

## 📬 How to reach me

*   **Telegram:** [@dmytrokravchenko27](https://t.me/dmytrokravchenko27)
*   **Email:** [windowlightbox@gmail.com](mailto:windowlightbox@gmail.com)
*   **Location:** Kharkiv, Ukraine (Open to remote work)
