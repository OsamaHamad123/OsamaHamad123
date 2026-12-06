# Hi, I'm Osama Hamad 👋

**Flutter Developer** — iOS & Android apps shipped to both stores · backend & automation when needed

> **Hire me:** available for Flutter contracts on Upwork: app fixes, new features, App Store / Google Play releases, MVPs.
<!-- TODO: Upwork link -->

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

### 🛍️ Boulevard Super App · Flutter · 2024 – present
A production super app for the UAE, live on the [App Store](https://apps.apple.com/app/id6755862955) and [Google Play](https://play.google.com/store/apps/details?id=net.royex.boulevard).
- About 13 verticals in one app (grocery, restaurants, retail, beauty, medical, hotel & flight booking, motors, real estate, insurance, laundry and more), with a shared cart, memberships and MyFatoorah payments.
- 1,500+ Dart files, about 4,900 tests and 70+ custom CI guard scripts. Releases go to both stores through Codemagic and Fastlane.
- The cart mutation queue survives the app being killed. Security includes certificate pinning and Firebase App Check. JSON is parsed off the main thread, and p95 startup and frame times are tracked against budgets.

`Flutter` `Firebase` `MyFatoorah` `Codemagic` `Fastlane`

### 🏠 Z3 UAE Property · Flutter · 2026
An Arabic-first property marketplace for the UAE, live on the [App Store](https://apps.apple.com/app/id6839225402) and [Google Play](https://play.google.com/store/apps/details?id=ae.z3.aqar): map search, listings, off-plan reservations, short stays, a price index, agency subscriptions and an AI assistant.
- Clean Architecture, with the layering rules enforced as architecture tests in CI.
- About 1,800 tests, including golden, RTL and accessibility tests, behind a 70% coverage gate. The Widgetbook design system has 15 catalogs.
- MyFatoorah with Apple Pay and Google Pay, Mapbox clustering and Firebase phone auth.

`Flutter` `Clean Architecture` `Mapbox` `MyFatoorah` `Firebase` `Widgetbook`

### 🌱 [Daab — Personal Life OS](https://github.com/OsamaHamad123/yawmi) · Flutter + Supabase · 2026
An Arabic RTL app I use every day: log prayers, habits, sleep and expenses in a few taps, and see only this week's steps of a 12-month plan.
- Offline-first: every write lands in an encrypted Hive cache first, then a persisted sync queue replays it to Supabase (Postgres + Row Level Security). Today opens from cache with no network.
- Feature-first Clean Architecture with Cubits, local notifications computed from prayer times, a home-screen widget in 3 sizes, and a demo mode with fictional data.
- 800+ unit, bloc and widget tests. CI runs analyze, tests in two time zones, a generated-code check and gitleaks.

`Flutter` `Bloc/Cubit` `Supabase` `Hive` `go_router` `get_it` `freezed` `fl_chart` `GitHub Actions`

<img src="https://raw.githubusercontent.com/OsamaHamad123/yawmi/main/docs/screenshots/today.png" alt="Daab: Today screen (demo data)" width="240"> <img src="https://raw.githubusercontent.com/OsamaHamad123/yawmi/main/docs/screenshots/week.png" alt="Daab: Week screen (demo data)" width="240"> <img src="https://raw.githubusercontent.com/OsamaHamad123/yawmi/main/docs/screenshots/money.png" alt="Daab: Money screen (demo data)" width="240">

### 🏫 [Education Center](https://github.com/OsamaHamad123/education-center) · Next.js · 2026
A management system for a multi-branch tutoring centre (Arabic, RTL, mobile-first): classes, timetables, attendance, fees, payroll, and teacher and parent portals.
- A modular monolith on Next.js 16, TypeScript and PostgreSQL; lint rules forbid deep imports between modules.
- Each branch's data is isolated twice: in the app layer and by 76 Postgres Row Level Security policies, tested against a real database.
- Unit and integration tests plus Playwright end-to-end tests on desktop and mobile. Deployed with Docker Compose and Caddy, with encrypted backups.

`Next.js 16` `React 19` `TypeScript` `PostgreSQL` `Drizzle` `Better Auth` `Playwright`

<img src="https://raw.githubusercontent.com/OsamaHamad123/education-center/main/docs/screenshots/dashboard.png" alt="Education Center: super-admin dashboard with attendance and fees per branch (demo data)" width="100%">

### More work

- **Charity Operations Platform (UK)** · Laravel 10 + Livewire 3 · 2025 – 2026 · private — case management, events with QR check-in, a school module and volunteers; RBAC, step-up MFA, CSP, rate limiting, encrypted files; 320+ PHPUnit test files.
- **Argon Lock** · Flutter + TypeScript · pre-release · private — a zero-knowledge password manager with a Chrome/Edge extension; Argon2id key derivation and XChaCha20-Poly1305 on device; about 950 tests.
- **Benaa** · Flutter + PHP/MySQL · private — an offline-first field app for a relief organisation, with Drift two-way delta sync; I built the app and the API; 480+ tests.
- **[Argon Lock share page](https://github.com/OsamaHamad123/argon-lock-send)** · JavaScript — the public page that opens Argon Lock share links: the key stays in the URL fragment and the browser decrypts with WebCrypto (AES-256-GCM). [Live page](https://osamahamad123.github.io/argon-lock-send/).
- **[Product Image Automation Pipeline](https://github.com/OsamaHamad123/product-image-automation-pipeline)** · Python + Laravel 11 — finds and scores product photos (Serper, Open Food Facts), reads labels with Gemini Vision (fails closed), cuts them out with OpenCV and publishes to Cloudinary, with a review dashboard.

---

## Skills

- **Mobile:** Flutter & Dart for Android and iOS · Bloc/Cubit · Clean Architecture · offline-first sync · MyFatoorah, Apple Pay, Google Pay · Mapbox · Firebase
- **Backend & web:** Laravel 10/11 (Livewire) · Next.js 16 + TypeScript + PostgreSQL · Node · Supabase · MySQL
- **AI & automation:** Python · Gemini Vision · OpenCV image processing · Google Sheets pipelines
- **Security:** certificate pinning, Firebase App Check, step-up MFA, Postgres Row Level Security, Argon2id + XChaCha20-Poly1305 encryption
- **Quality & delivery:** unit, widget, golden, integration and e2e tests · GitHub Actions & Codemagic pipelines · Fastlane releases to the App Store and Google Play
- **Arabic & English:** RTL-first UX and full localization

## Education & languages

- **B.Sc. Software Engineering**, Islamic University of Gaza, 2024
- **Arabic**, native · **English**, good

<details>
<summary><b>Tech stack</b></summary>

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Codemagic](https://img.shields.io/badge/Codemagic-F45E3F?style=flat-square&logo=codemagic&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

</details>

---

## Get in touch

[![Email](https://img.shields.io/badge/Email-osamahamad665%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:osamahamad665@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-OsamaHamad123-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/OsamaHamad123)
