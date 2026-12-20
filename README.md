# Hi there, I'm Dmytro Kravchenko! 👋
**Junior QA Engineer | Passionate about Software Quality 💻**

Welcome to my QA Portfolio! I am a detail-oriented Junior Quality Assurance Engineer with a solid foundation in manual testing of web and mobile applications. Backed by a strong technical background in systems administration and networking, I bring a meticulous approach to defect troubleshooting, environment configuration, and cross-platform software quality assurance.

## 🚀 About Me
*   🎓 **Education:** Graduated from IT STEP Academy with an International Diploma in Manual Software Testing & Systems Administration.
*   ⚡ **Technical Excellence:** Achieved a 97% score on the international final exam (Cisco IT Essentials).
*   🕹️ **GameDev Experience:** Participated in testing real-world mobile game projects developed by PixelCraft Studio during a QA internship:
    *   *Shadows of Silence* (2D, live on Google Play Store).
    *   *Last Signal 2* (3D indie game, currently in active testing).

## 🛠️ Tech Stack & Skills
*   🧠 **Testing Types & Approaches:** Manual Testing, Black-Box/Grey-Box Testing, Smoke, Regression, Sanity, Retesting, Integration Testing, API Testing, Database Testing, Interrupt Testing, UI/UX Verification.
*   📱 **Target Platforms:** Web (Desktop Browsers), Mobile (Android).
*   📑 **Test Documentation:** Requirements Analysis, Test Plans, Decomposition, Test Cases, Checklists, Bug Reports, Test Design Techniques.
*   🔄 **SDLC/STLC:** Agile Frameworks (Scrum, Kanban), Waterfall, Bug Life Cycle.
*   🛠️ **Tools & Technologies:** Jira, TestRail, Git/GitHub, Unix Terminal, VS Code, SQL, Chrome DevTools, Android Studio (Logcat), ADB, HTML/CSS, Google Docs/Sheets.
*   🌐 **Web Fundamentals:** Client-Server Architecture, API, Relational Databases.
*   💻 **Operating Systems:** Windows 10/11, Linux, Android.

## 📁 Portfolio Projects & Artifacts

### 💻 Project 1: Web Application Testing (QA Learning Web Platform)
This project contains comprehensive functional, UI/UX, and HTML/CSS validation for **QA Learning Web Platform** — a multi-page educational web platform. The application provides structured QA learning content, an interactive test-case constructor, course program cards, client-side form validation, and light/dark theme switching.

> 🌐 **Localization Note:** The target web application's user interface and content are fully localized in Ukrainian. However, to demonstrate alignment with global industry standards, all associated QA deliverables, test specifications, and defect logs are maintained strictly in English.

#### 📄 Platform Architecture & Pages Overview
The educational platform consists of 8 interconnected HTML/CSS/JS pages:
*   🏠 **Home Page (`home.html`):** Primary landing page featuring navigation cards, upcoming events, a random "Tip of the Day" widget, student reviews, and social links.
*   📑 **About Us Page (`aboutus.html`):** Institutional page detailing the platform's mission grid, key stats, core values, and a 7-member team directory.
*   🔍 **Courses Catalog (`courses.html`):** Online course catalog detailing the QA program curriculum, Group vs. Personal formats, pricing badges, and enrollment links.
*   🐛 **Bug Reports Guide (`bugs.html`):** Educational guide covering bug types, bug report anatomy, a sample defect table, best practices, and a feedback poll.
*   👤 **User Registration (`register.html`):** Client-side registration form with field validation (Name, Surname, Email, Password), password visibility toggle, and simulated submission loader/success state.
*   📊 **Test Cases Hub (`testcases.html`):** Guide to test cases and checklists featuring good vs. bad examples, a comparison grid, an interactive JS test-case generator, and a mini-task with a revealable answer.
*   🎓 **Theory Module (`theory.html`):** Foundational QA theory page covering core concepts, importance of testing, main testing types, and beginner tips.
*   📖 **Interesting Read (`interesting.html`):** A grid of 9 fun facts and QA analogies (history, critical bugs, Pareto principle, HTTP status codes, and mobile fragmentation).

#### 🧪 Scope & Modules Tested (85 Test Cases)
This testing cycle was focused on 85 manual test scenarios (IDs T274 – T358) covering **7 functional areas and sub-modules across 5 in-scope HTML pages** in the static web build:
*   📄 **Corporate Overview (`aboutus.html`):** Header elements, navigation, mission grid, platform stats row, core values list, and theme toggle (12 Tests: T274 – T285).
*   📖 **Core Theory (`theory.html`):** Foundational QA theory content sections, navigation links, page load speed, and static footer copyright notice (3 Tests: T286 – T288).
*   🔍 **Courses Catalog (`courses.html`):** Course curriculum list, Group vs. Personal course cards, pricing badges, enrollment links, and theme toggle (17 Tests: T289 – T305).
*   🛠️ **Bug Reports Guide (`bugs.html`):** Bug types overview, bug report fields guide, sample bug report table, study tips, HTML/CSS structure, and feedback radio form (17 Tests: T306 – T322).
*   👥 **Team Directory (`aboutus.html` sub-module):** Team member profile cards (7 cards), contact links (`mailto`/phone), images, and responsive grid alignment (19 Tests: T323 – T341).
*   💎 **UI & Theme Consistency (`theory.html` sub-module):** UI styling, Light/Dark theme switcher behavior, card rendering, and responsive header layout (11 Tests: T342 – T352).
*   🔐 **User Registration (`register.html`):** Client-side form field validation (Name, Surname, Email, Password), input boundary constraints, password visibility toggle, submit loader/success states, and theme toggle (6 Tests: T353 – T358).

> 💡 **Additional Technical Practice (Separate from Static HTML Build):** In parallel with UI/functional testing of the static pages above, I practiced backend-oriented checks including SQL queries (`SELECT`, `INSERT`, `JOIN`, `WHERE`) for data integrity and API request/response validation concepts (status codes, payloads, and boundary inputs).

#### 📊 Execution Metrics & Quality Gate
*   **Total Test Cases Executed:** 85 (IDs T274 – T358 across 7 modules)
*   **Test Suite Pass Rate:** 82 Passed / 3 Failed (`96.5%`) — **Defects Found:** 3 Open (1 Critical, 1 Medium, 1 Low) — **Failed Test Cases:** `T295` (`BUG-02`), `T330` (`BUG-03`), `T345` (`BUG-01`)
*   **Smoke Checklist Pass Rate:** 22/25 Passed (`88.0%`) — **Failed Checks:** `CHK-10` (`BUG-02`), `CHK-20` (`BUG-03`), `CHK-22` (`BUG-01`)
*   🛑 **Release Quality Gate Verdict:** ⛔ **REJECTED** (Release Blocked — criteria not met):
    1.  **Blocker / Critical Defects:** 1 Open Critical defect (`BUG-02`, failed `T295` / `CHK-10`) — ❌ **Failed** *(threshold: `0`)*  
        *Broken internal navigation and enrollment links on `courses.html` (`деталі.html`, `заявка.html`) pointing to missing HTML files (404). Cross-page observation: a broken `index.html` link was also identified on `bugs.html` (out of scope for `T314–T317`, scheduled for Cycle 2 tracking as `BUG-02b` / `T359`).*
    2.  **Overall Test Suite Pass Rate:** `96.5%` achieved — ❌ **Failed** *(threshold: `≥ 98.0%`)*.
    3.  **Critical / High Smoke Checks (P0/P1):** `91.7%` (11 / 12 passed) — ❌ **Failed** *(threshold: `100.0%`)*.
    4.  **Overall Smoke Checklist Pass Rate:** `88.0%` (22 / 25 passed) — ❌ **Failed** *(threshold: `≥ 96.0%`)*.

> **Note on `BUG-02` & `bugs.html`:** The failed test case **`T295`** (`courses.html`) tracks the broken `деталі.html` / `заявка.html` links in Cycle 1. Although a broken `index.html` link also exists in the header of `bugs.html`, it was outside the scope of `T314–T317` (hence `bugs.html` shows `17/17 Passed` in Cycle 1) and is scheduled for Cycle 2 tracking as **`BUG-02b` / `T359`**.

*   **Deferred Scope:** Remaining pages (`home.html`, `testcases.html`, `interesting.html`) are scheduled for subsequent regression and end-to-end testing cycles.
     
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
*   **Test Environments:** Physical devices and/or Android Studio emulators are listed per bug report.
* 🎮 **Portfolio Folder:** **[PixelCraft Studio Mobile Games Testing Internship Portfolio](PixelCraft-Studio-Games-Testing):** This folder contains my real test artifacts delivered during commercial game verification (Black-box & Grey-box approaches).
*   **Bug Reports Filed & Severity Breakdown:**
    *   🐛 **17 Defect Reports** — *Shadows of Silence* (2D Action Title, Live on Google Play Store):
        *   **Critical/High:** `4` (`23.5%`) | **Major/High:** `7` + **Major/Medium:** `1` (`47.1%`) | **Minor/Low:** `5` (`29.4%`)
        *   *Key Focus:* Store purchase integrity, combat HUD responsiveness, and quest panel event handling.
    *   🐛 **5 Defect Reports** — *Last Signal 2* (3D Indie Title, Active Testing Phase):
        *   **Blocker/Highest:** `1` (`20.0%`) | **Critical/High:** `2` (`40.0%`) | **Major/High:** `1` (`20.0%`) | **Minor/Low:** `1` (`20.0%`)
        *   🛑 **Release Verdict:** **BLOCKED / NO-GO** — Deployment halted due to 1 Blocker (level loading crash) and 2 Critical UI navigation traps.
*   **Core Artifacts:** Functional checklists, mobile-specific boundary test cases, interruption testing matrix, and device logs.
---

## 📬 How to reach me

*   **Telegram:** [@dmytrokravchenko27](https://t.me/dmytrokravchenko27)
*   **Email:** [windowlightbox@gmail.com](mailto:windowlightbox@gmail.com)
*   **Location:** Kharkiv, Ukraine (Open to remote work)
