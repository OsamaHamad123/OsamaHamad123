# Hi, I'm Osama Hamad 👋

**Flutter Developer** — iOS & Android apps shipped to both stores · backend & automation when needed

> **Hire me:** available for Flutter contracts on [Upwork](https://www.upwork.com/freelancers/~01cde93d6900eefa3b) (ID verified): app fixes, new features, App Store / Google Play releases, MVPs.

**Highlights:** 2 live client apps · thousands of automated tests · Arabic/RTL · offline-first · [open-source package on pub.dev](https://pub.dev/packages/persisted_sync_queue)

📄 **[Download my CV (PDF)](https://github.com/OsamaHamad123/OsamaHamad123/blob/main/Osama-Hamad-Flutter-Developer-CV.pdf)**

### What I can do for you

| You need | What I do |
|---|---|
| **Publish your app** | Get your Flutter app onto the App Store and Google Play, and set up repeatable releases (Codemagic, Fastlane). |
| **Fix crashes & bugs** | Find why the app crashes, freezes or misbehaves, fix it, and add tests so it stays fixed. |
| **Build an MVP** | Turn your idea into a working iOS + Android app with a backend (Firebase, Supabase or Laravel). |

I build production software end to end: Flutter apps shipped to the App Store and Google Play, Laravel and Next.js backends, and Python automation pipelines. Most of what I ship is Arabic/RTL-first, works offline, and is backed by thousands of automated tests and CI gates.

---

## Featured work

### 🛍️ Boulevard Super App · Flutter · Mar 2026 – present · mobile developer
A production super app for the UAE, live on the [App Store](https://apps.apple.com/app/id6755862955) and [Google Play](https://play.google.com/store/apps/details?id=net.royex.boulevard).
- Took over a live app from a previous agency and have worked on most parts of it since.
- About 13 verticals in one app (grocery, restaurants, retail, beauty, medical, hotel & flight booking, motors, real estate, insurance, laundry and more), with a shared cart, memberships and MyFatoorah payments.
- 1,500+ Dart files, thousands of automated tests and 70+ custom CI guard scripts (secret leaks, dependency direction, startup budget, untranslated strings). I ship the releases to both stores through Codemagic and Fastlane: 20+ store builds and 11 versions in 2026.
- The cart mutation queue survives the app being killed. Security includes certificate pinning and Firebase App Check. JSON is parsed off the main thread, and p95 startup and frame times are tracked against budgets.

`Flutter` `GetX` `Bloc` `Firebase` `MyFatoorah` `Google Maps` `UAE Pass` `Mixpanel` `Codemagic` `Fastlane`

<img src="assets/boulevard-showcase.png" alt="Boulevard: screens from the public store listing, with App Store and Google Play QR codes" width="100%">

### 🏠 Z3 UAE Property · Flutter · Aug 2026 – present · sole mobile developer
An Arabic-first property marketplace for the UAE, live on the [App Store](https://apps.apple.com/app/id6839225402) and [Google Play](https://play.google.com/store/apps/details?id=ae.z3.aqar): map search, listings, off-plan reservations, short stays, a price index, agency subscriptions and an AI assistant.
- Clean Architecture, with the layering rules enforced as architecture tests in CI.
- About 1,800 tests, including golden, RTL and accessibility tests, behind a 70% coverage gate. The Widgetbook design system has 15 catalogs.
- MyFatoorah card entry with Apple Pay and Google Pay, Mapbox clustering and Firebase phone auth.

`Flutter` `Bloc` `go_router` `GetIt/Injectable` `freezed` `Dio` `Mapbox` `Widgetbook`

<img src="assets/z3-showcase.png" alt="Z3: screens from the public store listing, with App Store and Google Play QR codes" width="100%">

### 🌱 [Daab — Personal Life OS](https://github.com/OsamaHamad123/yawmi) · Flutter + Supabase · 2026
An Arabic RTL app I use every day: log prayers, habits, sleep and expenses in a few taps, and see only this week's steps of a 12-month plan.
- Offline-first: every write lands in an encrypted Hive cache first, then a persisted sync queue replays it to Supabase (Postgres + Row Level Security). Today opens from cache with no network.
- Feature-first Clean Architecture with Cubits, local notifications computed from prayer times, a home-screen widget in 3 sizes (native Kotlin views), and a demo mode with fictional data.
- 1,100+ unit, bloc and widget tests. CI runs analyze, tests in two time zones, a generated-code check and gitleaks.

📲 **[Try it: download the Android demo APK](https://github.com/OsamaHamad123/yawmi/releases/latest/download/daab-demo.apk)** (fictional demo data, no account needed) · [release notes](https://github.com/OsamaHamad123/yawmi/releases/tag/v2.7.2-demo)

`Flutter` `Bloc/Cubit` `Supabase` `Hive` `go_router` `get_it` `freezed` `fl_chart` `Kotlin` `GitHub Actions`

<img src="https://raw.githubusercontent.com/OsamaHamad123/yawmi/main/docs/screenshots/today.png" alt="Daab: Today screen (demo data)" width="240"> <img src="https://raw.githubusercontent.com/OsamaHamad123/yawmi/main/docs/screenshots/week.png" alt="Daab: Week screen (demo data)" width="240"> <img src="https://raw.githubusercontent.com/OsamaHamad123/yawmi/main/docs/screenshots/money.png" alt="Daab: Money screen (demo data)" width="240">

### 🏫 [Education Center](https://github.com/OsamaHamad123/education-center) · Next.js · 2026
A management system for a multi-branch tutoring centre (Arabic, RTL, mobile-first): classes, timetables, attendance, fees, payroll, and teacher and parent portals.
- A modular monolith of 16 modules, with boundaries enforced by ESLint. Every mutation passes through one pipeline: auth → permission → Zod → tenant → audit.
- Each branch's data is isolated twice: in the app layer and by 76 Postgres Row Level Security policies. Database constraints make overlapping timetable slots impossible.
- 730 tests: unit, integration on real Postgres, and Playwright e2e on desktop and mobile. Deployed with Docker Compose and Caddy, with encrypted backups.

`Next.js 16` `React 19` `TypeScript` `PostgreSQL` `Drizzle` `Better Auth` `Playwright`

<img src="https://raw.githubusercontent.com/OsamaHamad123/education-center/main/docs/screenshots/dashboard.png" alt="Education Center: super-admin dashboard with attendance and fees per branch (demo data)" width="100%">

### More work

- **Charity Operations Platform (UK)** · Laravel 10 + Livewire 3 · 2025 – 2026 · private — a bilingual AR/EN platform: case management, events with QR check-in, a school (attendance, assessments, certificates), volunteers and a public form builder. 130 models, 180+ controllers, 258 migrations in CQRS-style modules (actions, DTOs, repositories, services). RBAC, step-up MFA (TOTP/SMS), break-glass access, CSP, rate limiting, file encryption. 320+ PHPUnit test files; critical-path CI gates plus a nightly full suite. `MySQL` `Redis` `Tailwind` `Spatie Permission`
- **Argon Lock** · Flutter + TypeScript · pre-release · private — a zero-knowledge password manager with a Chrome/Edge extension; I designed the architecture and the security model. Argon2id + XChaCha20-Poly1305 on device, X25519 device linking, end-to-end encrypted Supabase sync with forced RLS, passkeys, TOTP, Android autofill, HIBP breach checks (k-anonymity), duress/decoy vaults. About 950 tests, with shared crypto test vectors and tamper/timing tests. `Drift` `cryptography` `Manifest V3` `Playwright`
- **Benaa** · Flutter + PHP/MySQL · private — an offline-first app designed for the field teams of a relief organisation, with Drift two-way delta sync (tombstones for deletes); I built the app and the API (hashed bearer tokens, login lockout). PBKDF2 offline sign-in, Arabic name search, PDF/Excel reports. 480+ tests; CI builds Android and iOS and ships to Firebase App Distribution. `Riverpod` `GoRouter`
- **[Argon Lock share page](https://github.com/OsamaHamad123/argon-lock-send)** · JavaScript — the public page that opens Argon Lock share links: the key stays in the URL fragment and the browser decrypts with WebCrypto (AES-256-GCM). No build step, no third-party code, strict CSP. [Live page](https://osamahamad123.github.io/argon-lock-send/).
- **[persisted_sync_queue](https://pub.dev/packages/persisted_sync_queue)** · Dart package on pub.dev [![pub package](https://img.shields.io/pub/v/persisted_sync_queue.svg)](https://pub.dev/packages/persisted_sync_queue) — a backend-agnostic, persisted operation queue for offline-first Flutter apps: writes replay in order when the backend is reachable, with retry and backoff, idempotency keys, coalescing and dead letters, stored in Hive CE so nothing is lost when the app is killed offline. 55 tests, 99% coverage. [Source](https://github.com/OsamaHamad123/persisted_sync_queue).
- **[Flutter store release pipeline](https://github.com/OsamaHamad123/flutter-store-release-pipeline)** · Codemagic + Fastlane — a public template for releasing a Flutter app to the App Store and Google Play: build numbers read from the stores, signing through env groups, release notes and CI checks, with a step-by-step guide.
- **[Product Image Automation Pipeline](https://github.com/OsamaHamad123/product-image-automation-pipeline)** · Python + Laravel 11 — parses brand, size, variant and GTIN, scores candidates from Serper and Open Food Facts with hard rejects, reads labels with Gemini Vision (fails closed behind a circuit breaker), cuts out with OpenCV and publishes to Cloudinary. Staff review in a Laravel dashboard; rejections (URL + pHash) change later searches; sheet writes go through a re-checking MariaDB outbox. An offline evaluation harness gates CI: zero wrong auto-publishes.

---

## Skills

- **Mobile:** Flutter & Dart for Android and iOS · GetX, Bloc/Cubit, Riverpod · Clean Architecture · offline-first sync · MyFatoorah, Apple Pay, Google Pay · Google Maps, Mapbox · Firebase
- **Backend & web:** Laravel 10/11 (Livewire, Sanctum, RBAC, Redis queues) · Next.js 16 + TypeScript + PostgreSQL/Drizzle · Node · Supabase · MySQL
- **AI & automation:** Python · Gemini text & vision · OpenCV image processing · Google Sheets/Drive pipelines
- **Security:** certificate pinning, Firebase App Check, step-up MFA, Postgres Row Level Security, end-to-end encryption (Argon2id, XChaCha20-Poly1305, X25519)
- **Quality & delivery:** unit, widget, golden, integration and e2e tests · GitHub Actions & Codemagic pipelines · Fastlane releases to the App Store and Google Play · Firebase App Distribution
- **Arabic & English:** RTL-first UX and full localization

## Education & languages

- **B.Sc. Mobile Computing and Smart Device Applications**, Islamic University of Gaza, 2026
- **Arabic**, native · **English**, good

<details>
<summary><b>Tech stack</b></summary>

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Codemagic](https://img.shields.io/badge/Codemagic-F45E3F?style=flat-square&logo=codemagic&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

</details>

---

## Get in touch

[![Email](https://img.shields.io/badge/Email-osamahamad665%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:osamahamad665@gmail.com)
[![Upwork](https://img.shields.io/badge/Upwork-Hire_me-14A800?style=flat-square&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~01cde93d6900eefa3b)
[![GitHub](https://img.shields.io/badge/GitHub-OsamaHamad123-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/OsamaHamad123)
