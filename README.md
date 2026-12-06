# Hi, I'm Osama Hamad 👋

**Flutter Developer** — iOS & Android apps shipped to both stores · backend & automation when needed  
🎓 B.Sc. Software Engineering, Islamic University of Gaza (2024)

📄 **[Download my CV (PDF)](https://github.com/OsamaHamad123/OsamaHamad123/blob/main/Osama-Hamad-CV.pdf)**

I build production software end to end: Flutter apps shipped to the App Store and Google Play, Laravel and Next.js backends, and Python automation pipelines. Most of what I ship is Arabic/RTL-first, works offline, and is backed by thousands of automated tests and CI gates.

---

## What I bring

- 📱 **Mobile** — Flutter & Dart for Android and iOS · GetX, Bloc, Riverpod · Clean Architecture · offline-first sync · MyFatoorah, Apple Pay, Google Pay · Google Maps, Mapbox · Firebase
- 🌐 **Backend & web** — Laravel 10/11 (Livewire, Sanctum, RBAC, Redis queues) · Next.js 16 + TypeScript + PostgreSQL/Drizzle · REST APIs · MySQL
- 🤖 **AI & automation** — Python · Gemini text & vision · OpenCV image processing · Google Sheets/Drive pipelines
- 🔐 **Security** — certificate pinning, Firebase App Check, step-up MFA, Postgres Row Level Security, end-to-end encryption (Argon2id, XChaCha20-Poly1305, X25519)
- ✅ **Quality & delivery** — unit, widget, golden, integration and e2e tests · GitHub Actions & Codemagic pipelines · Fastlane releases · Firebase App Distribution
- 🌍 **Arabic & English** — RTL-first UX and full localization

---

## Featured work

### 🛍️ Boulevard Super App · Flutter · 2024 – present
A production super app for the UAE, live on the [App Store](https://apps.apple.com/app/id6755862955) and [Google Play](https://play.google.com/store/apps/details?id=net.royex.boulevard).
- About 13 verticals in one app (grocery, restaurants, retail, beauty, medical, hotel & flight booking, motors, real estate, insurance, laundry and more), with a shared cart, memberships and MyFatoorah payments.
- 1,500+ Dart files, about 4,900 tests and 70+ custom CI guard scripts (secret leaks, dependency direction, startup budget, untranslated strings). Releases go to both stores through Codemagic and Fastlane.
- The cart mutation queue survives the app being killed. Security includes certificate pinning and Firebase App Check. JSON is parsed off the main thread, and p95 startup and frame times are tracked against budgets.

`Flutter` `GetX` `Bloc` `Firebase` `MyFatoorah` `Google Maps` `UAE Pass` `Mixpanel` `Codemagic`

### 🏠 Z3 UAE Property · Flutter · 2026
An Arabic-first property marketplace for the UAE, live on the [App Store](https://apps.apple.com/app/id6839225402) and [Google Play](https://play.google.com/store/apps/details?id=ae.z3.aqar): map search, listings, off-plan reservations, short stays, a price index, agency subscriptions and an AI assistant.
- Clean Architecture, with the layering rules enforced as architecture tests in CI.
- About 1,800 tests, including golden, RTL and accessibility tests, behind a 70% coverage gate. The Widgetbook design system has 15 catalogs.
- MyFatoorah card entry with Apple Pay and Google Pay, Mapbox clustering and Firebase phone auth.

`Flutter` `Bloc` `go_router` `GetIt/Injectable` `freezed` `Dio` `Mapbox` `Widgetbook`

### 🌱 [Daab — Personal Life OS](https://github.com/OsamaHamad123/yawmi) · Flutter + Supabase · 2026
An Arabic RTL app I use every day: log prayers, habits, sleep and expenses in a few taps, and see only this week's steps of a 12-month plan.
- Offline-first: every write lands in an encrypted Hive cache first, then a persisted sync queue replays it to Supabase (Postgres + Row Level Security). Today opens from cache with no network.
- Feature-first Clean Architecture with Cubits, local notifications computed from prayer times, a home-screen widget in 3 sizes, and a demo mode with fictional data.
- 800+ unit, bloc and widget tests. CI runs analyze, tests in two time zones, a generated-code check and gitleaks.

`Flutter` `Bloc/Cubit` `Supabase` `Hive` `go_router` `get_it` `freezed` `fl_chart` `GitHub Actions`

<img src="https://raw.githubusercontent.com/OsamaHamad123/yawmi/main/docs/screenshots/today.png" alt="Daab: Today screen (demo data)" width="240"> <img src="https://raw.githubusercontent.com/OsamaHamad123/yawmi/main/docs/screenshots/week.png" alt="Daab: Week screen (demo data)" width="240"> <img src="https://raw.githubusercontent.com/OsamaHamad123/yawmi/main/docs/screenshots/money.png" alt="Daab: Money screen (demo data)" width="240">

### 🤝 Charity Operations Platform (UK) · Laravel · 2025 – 2026 · 🔒 private
A bilingual AR/EN platform that runs a charity's day-to-day work: beneficiaries and case management, events with QR check-in, a school (attendance, assessments, certificates), volunteers and a public form builder.
- 130 models, 180+ controllers and 258 migrations. The code is layered into actions, DTOs, repositories and services, with CQRS-style domain modules.
- 320+ PHPUnit test files. CI runs critical-path gates on every change and the full suite nightly.
- Security includes RBAC, step-up MFA (TOTP/SMS), break-glass access, CSP headers, rate limiting and file encryption.

`Laravel 10` `Livewire 3` `MySQL` `Redis` `Tailwind` `Spatie Permission`

### 🔑 Argon Lock · Flutter + TypeScript · 2026 · 🔒 private
A zero-knowledge password manager with a Chrome/Edge extension. It is pre-release. I designed the architecture and the security model.
- Argon2id key derivation, XChaCha20-Poly1305 encryption, device linking over X25519, and end-to-end encrypted sync on Supabase with forced RLS.
- Passkeys, TOTP, Android autofill, breach checks against HIBP using k-anonymity, and duress/decoy vaults.
- The Dart app and the TypeScript extension are checked against the same crypto test vectors. There are about 950 tests, including tamper and timing tests.

`Flutter` `Drift` `cryptography` `Supabase` `TypeScript` `Manifest V3` `Playwright`

### 📋 Benaa — Offline-First Field App · Flutter + PHP · 2025 – 2026 · 🔒 private
A field app for a relief organisation. Staff register families, log home visits, and manage sponsorships, partner associations and reports without a connection.
- All field work is captured offline in a local Drift/SQLite store with versioned migrations. Changed records are tracked per row and pushed to the server in paged two-way sync.
- I built both sides. The PHP/MySQL API has hashed bearer tokens, login lockout, and a transactional delta-sync endpoint with tombstones for deletes.
- Offline sign-in against a PBKDF2 hash in secure storage, Arabic name search with spelling normalisation over a large reference database, and PDF/Excel reports.
- 480+ tests. CI builds Android and iOS and ships to Firebase App Distribution.

`Flutter` `Riverpod` `Drift` `GoRouter` `PHP` `MySQL` `GitHub Actions`

### 🏫 [Education Center](https://github.com/OsamaHamad123/education-center) · Next.js · 2026
A management system for a multi-branch tutoring centre (Arabic, RTL, mobile-first): classes, timetables, attendance, fees, payroll, and teacher and parent portals.
- A modular monolith of 16 modules, with boundaries enforced by ESLint. Every mutation passes through one pipeline: auth → permission → Zod → tenant → audit.
- Each branch's data is isolated twice: in the app layer and by 76 Postgres Row Level Security policies. Database constraints make overlapping timetable slots impossible.
- Unit tests, integration tests on real Postgres and Playwright e2e tests. Deployed with Docker and Caddy, with encrypted backups.

`Next.js 16` `React 19` `TypeScript` `PostgreSQL` `Drizzle` `Better Auth` `Playwright`

<img src="https://raw.githubusercontent.com/OsamaHamad123/education-center/main/docs/screenshots/dashboard.png" alt="Education Center: super-admin dashboard with attendance and fees per branch (demo data)" width="100%">

### 🖼️ [Product Image Automation Pipeline](https://github.com/OsamaHamad123/product-image-automation-pipeline) · Python + Laravel · 2026
Finds a verified product photo for every SKU in a grocery catalogue kept in Google Sheets, and publishes it to Cloudinary. A person reviews anything the code cannot prove.
- Each SKU's brand, size, variant and barcode (GTIN) are parsed; candidates from Serper and Open Food Facts are scored, and conflicts are hard-rejected.
- Gemini Vision reads the label of the top candidates. Failures fail closed and open a circuit breaker, so a model outage never auto-publishes anything.
- Staff approve or reject in a Laravel 11 dashboard; rejections (by URL and pHash) change later searches. Sheet writes go through a MariaDB outbox that re-checks the target row.
- An offline evaluation harness runs in CI with a hard gate: zero wrong auto-publishes.

`Python` `Gemini` `OpenCV` `Cloudinary` `MariaDB` `Laravel 11` `pytest`

<img src="https://raw.githubusercontent.com/OsamaHamad123/product-image-automation-pipeline/main/docs/screenshots/overview.png" alt="Pipeline overview: Google Sheet, search and scoring, Gemini label reading, Laravel review, Cloudinary" width="100%">

### 🔗 [Argon Lock share page](https://github.com/OsamaHamad123/argon-lock-send) · JavaScript · 2026
The public, zero-knowledge page that opens Argon Lock share links: the key stays in the URL fragment and the browser decrypts with WebCrypto (AES-256-GCM). No build step, no third-party code, strict CSP. [Live page](https://osamahamad123.github.io/argon-lock-send/).

---

## Education

- 🎓 **B.Sc. Software Engineering**, Islamic University of Gaza, 2024

## Languages

🗣️ **Arabic**, native · **English**, good

---

## Tech stack

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Codemagic](https://img.shields.io/badge/Codemagic-F45E3F?style=flat-square&logo=codemagic&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

---

## Get in touch

[![Email](https://img.shields.io/badge/Email-osamahamad665%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:osamahamad665@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-OsamaHamad123-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/OsamaHamad123)
