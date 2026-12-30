<div align="center">

<img src="mobile/assets/icon.png" alt="Tidemark" width="96">

# Tidemark

**A private iPhone weight tracker that shows the trend, not the noise.**

Weigh-ins, the trend, a plan and an optional GLP-1 medication log, kept on the phone and nowhere else.
No account, no server, and nothing leaves the phone unless you send it.

![Expo](https://img.shields.io/badge/Expo-SDK%2057-2A1E45?style=flat-square&labelColor=2A1E45&color=4B2E73)
![React Native](https://img.shields.io/badge/React%20Native-0.86-2A1E45?style=flat-square&labelColor=2A1E45&color=4B2E73)
![TypeScript](https://img.shields.io/badge/TypeScript-6-2A1E45?style=flat-square&labelColor=2A1E45&color=4B2E73)
![Tests](https://img.shields.io/badge/tests-378%20passing-12B886?style=flat-square&labelColor=2A1E45)
![Server](https://img.shields.io/badge/server-none-FF6B5E?style=flat-square&labelColor=2A1E45)
![Privacy](https://img.shields.io/badge/App%20Store%20privacy-Data%20Not%20Collected-12B886?style=flat-square&labelColor=2A1E45)

[Website](https://tidemark.ysbdesigns.uk) · [How it's built](#how-its-built) · [Engineering](#engineering-practice) ·
[Run it](#run-it-locally) · [Operations](docs/OPERATIONS.md)

</div>

---

## At a glance

| | |
| :--- | :--- |
| **What** | A consumer iPhone app for weight loss, with a freemium subscription (Tidemark Plus) sold through the App Store |
| **Built by** | A solo founder at YSB Ventures Ltd: product, design, engineering, compliance, pricing and the marketing site |
| **Platform** | iOS (iPhone), from one TypeScript codebase that also exports a web build for testing |
| **Stack** | Expo SDK 57 · React Native 0.86 · React 19 · TypeScript 6 · StoreKit 2 · HealthKit · WidgetKit · Swift |
| **Size** | ~10,400 lines of app code, ~4,100 lines of tests across 48 test files, 378 tests |
| **Delivery** | GitHub Actions CI on every push, cloud-signed iOS builds with EAS, TestFlight, GitHub Pages |
| **Status** | In TestFlight testing on real iPhones; App Store release in preparation |

## Highlights

What this project shows, in short:

- **Shipped a complete product end to end, alone**: a native iPhone app, an in-app subscription business, a marketing
  website, a privacy policy and terms, and the App Store submission, from first commit to TestFlight.
- **Designed the core algorithm**: trend weight using Holt's linear exponential smoothing, which follows the direction
  of change instead of trailing a week behind it, with gap-aware steps and a slope cap against bad entries.
- **Privacy by architecture**: health data never leaves the device. No account, no backend, no analytics or crash SDK,
  so the App Store label reads *Data Not Collected*. Files are encrypted by iOS while locked, and backups can be
  password-protected with scrypt and XChaCha20-Poly1305 (audited `@noble` libraries).
- **Payments without a server**: StoreKit 2 purchases, restores, free trials, introductory prices, billing grace
  periods, offline entitlement, and trial-ending and renewal reminders, all handled on the device.
- **Native iOS integration from a Windows machine**: Apple Health read and write, Home and Lock Screen widgets, Face ID
  lock, local notifications, a custom Swift module for automatic backups to a chosen folder, and three Expo config
  plugins that harden the production build. Native changes compile in CI on a macOS runner.
- **Regulation as a design input**: kept the app outside UK medical-device rules (MHRA) by design and by a stated
  intended purpose; met App Store subscription rules (3.1.2), the Health data rule (5.1.3) and UK consumer law on
  pricing; answered export compliance correctly after diagnosing an upload rejection (ITMS-90592).
- **Evidence-led monetisation**: researched conversion benchmarks, competitor pricing and GLP-1 users' needs, then built a tailored paywall and rules-based purchase prompts that never fire at a bad moment.
- **Quality gates**: strict TypeScript, zero-warning lint, 378 unit, UI and whole-app tests with a coverage floor,
  automated contrast checks for light and dark mode, dependency auditing, and a website build that refuses to publish
  a broken link or anything shaped like a secret.

---

### How to read the diagrams

Every diagram uses the same four colours, and the dashed connectors animate in the direction information travels.

| | Means |
| :--- | :--- |
| 🟪 **Plum, coral border** | Tidemark itself: code running on the phone, or the pipeline that builds it |
| 🟩 **Pale mint** | Built and working today |
| 🟨 **Sand, dashed border** | Not built yet, and never described as built |
| ⬜ **Stone** | A person, or something outside the app |

---

## The problem

A bathroom scale gives one number a day, and that number swings by a kilo or more with salt, water, sleep and a late
meal. Someone doing everything right sees it go *up* on a Tuesday and decides it isn't working. That's the day most
people stop.

<img src="assets/diagrams/01-the-problem.svg" alt="The same week read two ways: daily scale readings that jump around, against the trend weight, weekly rate and plan Tidemark shows" width="100%">

Plenty of apps log weight. Tidemark **reads the numbers properly**: a trend that one odd day can't drag far, an honest
weekly rate, and a plan to hold it against. The target line is a guide, not a verdict, and nothing in the app scolds.

---

## What it does

One app, free to download. The whole core is free; **Tidemark Plus** adds analysis and extras.

<img src="assets/diagrams/02-free-and-plus.svg" alt="What's free, what's in Tidemark Plus at £3.99 a month, £19.99 a year or £49.99 once, and what is not built yet" width="100%">

### One morning, end to end

<img src="assets/diagrams/03-one-morning.svg" alt="A morning: wake, the reminder, log weight in two taps, the trend moves on the phone, Today shows the pace; on a dose day, one tap marks the dose taken" width="100%">

Two details that matter more than they look:

- **Logging opens on your last weight**, with − and + steppers, so most weigh-ins are a tap or two. That's the
  difference between a habit and a chore.
- **Notifications never contain a number.** A lock-screen notification is visible to anyone near the phone; the dose
  reminder doesn't even name the medication.

---

## How it's built

**Everything that matters runs on the phone.** The only things on the internet are static files and Apple's store.

<img src="assets/diagrams/04-architecture.svg" alt="Architecture: the Tidemark app, src/core and on-device storage inside the iPhone; StoreKit for purchases; backup files out through the share sheet; GitHub Actions publishing the website and web test build to GitHub Pages" width="100%">

### Key design decisions

**1. No server and no account.** Weight, medication and body photos are health data, a special category under UK GDPR.
A server would mean a lawful basis, processors, breach duties, round-the-clock security, and a privacy label that no
longer says *Data Not Collected*. The trade-offs are accepted and stated: no cross-device sync (a new phone restores
from a backup), and no remote kill switch (risky features can be switched off per build instead).

**2. A pure, tested core.** `mobile/src/core` is plain TypeScript with no React and no device APIs: the trend, the
plan, medication schedules, backups, encryption, entitlements and the purchase-prompt rules. Screens only display it.
That keeps the logic fast to test and identical on the phone and the web build.

**3. A trend that doesn't lag.** Plain exponential smoothing (the classic "Hacker's Diet" trend) trails a steady loss by
about half a kilo, so someone exactly on plan looked behind. Tidemark uses Holt's linear smoothing, which tracks the
slope as well as the level:

```text
expected = trend_prev + slope_prev · Δt                      Δt = days since the last weigh-in
trend    = expected + a · (weight − expected)                a = 1 − (1 − 0.1)^Δt
slope    = slope_prev + b · ((trend − trend_prev)/Δt − slope_prev)    b = 1 − (1 − 0.08)^Δt,  |slope| ≤ 0.3 kg/day
```

The factors compound over a gap, so a weigh-in after a week away moves the trend further than tomorrow's would, and the
slope cap stops one wild entry from tilting it. The weekly rate is separate: a least-squares line through the last 28
days of weigh-ins, shown only once there's enough data to mean something (`mobile/src/core/trend.ts`).

**4. Data you can always take with you.** Backups are a single file through the share sheet, optionally locked with a
password: scrypt derives the key and XChaCha20-Poly1305 encrypts, with the system's secure randomness. Every restore
snapshots the current data first, and data that fails validation on load is copied aside, never overwritten.

**5. Purchases with no purchase SDK.** StoreKit 2 through `expo-iap`, verified on the device. The entitlement logic
handles lifetime purchases, renewals, refunds, billing grace periods, a three-day offline grace, and a clock moved
backwards (`mobile/src/core/plus.ts`).

**6. Compliance designed in, not bolted on.** One sentence states what Tidemark is for, the same in the app, the terms
and the store listing, and every feature stays inside it: the app records and describes, and never advises on
medication or works out a target for someone. `mobile/COMPLIANCE.md` tracks each rule against the code that meets it.

### Where data goes

Only where you send it.

<img src="assets/diagrams/05-where-data-goes.svg" alt="Data leaves the phone only when you export a backup, email an error report, or your iPhone backs itself up; buying Plus sends nothing of yours; there are no analytics, ads, crash SDKs or accounts" width="100%">

| It leaves when… | What goes | Where |
| :--- | :--- | :--- |
| You export a backup or CSV | Everything, or the table of weights, measurements and logs | A file you choose where to put; backups can be password-locked |
| You tap *Email the error to support* | The error text and app version, never a weight | Your mail app, so you see it before you send it |
| Your iPhone backs itself up | The app's files, like every app's | iCloud or your computer, under your Apple account |
| You buy Plus | Nothing of yours | Apple takes the payment and tells the app |

### When Plus is offered

Selling well and respecting people aren't in conflict if the timing is right. Plus is offered once after setup, when a
Plus feature is tapped, and at moments that matter to someone's progress, through rules in
`mobile/src/core/plusNudge.ts`:

<img src="assets/diagrams/08-when-plus-is-offered.svg" alt="When Plus is offered: once after setup, when a Plus feature is tapped, and at moments that matter, but only after a check that it is a good moment; otherwise nothing is shown" width="100%">

- **Tailored**: the paywall's headline and its three lead benefits match the person (medication users see the dose
  analysis and prescriber report first). A free user sees their own dose history with the results locked, and gets one
  full report free, so they know exactly what they'd pay for.
- **Never at a bad moment**: not after a weigh-in that went up, not on the day of or after a side effect, not in the first
  three days, at most one card a week, and never twice for the same occasion.
- **Never holding data hostage**: everything a person entered stays visible and exportable without Plus.

---

## The stack

<img src="assets/diagrams/06-tech-stack.svg" alt="The stack in four layers: TypeScript, React Native, react-native-svg and @noble; an iOS build and a web export; the iPhone and GitHub Pages; StoreKit 2 and nothing else" width="100%">

| Layer | What and why |
| :--- | :--- |
| **TypeScript 6** (strict) | Every file. Health numbers are no place for `undefined` |
| **Expo SDK 57** · React Native 0.86 · React 19 | One codebase for the iPhone app and a web test build, developed on Windows; macOS only in the cloud (EAS and CI) |
| **react-native-svg** | Charts drawn by hand: no chart library to fight in dark mode or at large text sizes |
| **AsyncStorage** + files | On the phone, encrypted by iOS while it's locked (`NSFileProtectionComplete`) |
| **@noble/hashes, @noble/ciphers** | scrypt and XChaCha20-Poly1305 for password-protected backups |
| **StoreKit 2** via `expo-iap` | Subscriptions and lifetime purchase, with no account and no purchase SDK |
| **HealthKit** via `@kingstinct/react-native-healthkit` | Weights in from a smart scale, weigh-ins out to Apple Health |
| **WidgetKit** via `expo-widgets` | Home Screen and Lock Screen widgets, blank while the app is locked |
| **Swift** (`mobile/modules/backup-folder`) | A native module for automatic backups into a folder the person picks |
| **Expo config plugins** (`mobile/plugins`) | Production hardening, a widget privacy manifest, and no push entitlement |
| **Local notifications** | Weigh-in, dose, trial-ending and renewal reminders, all scheduled on the phone |
| **GitHub Actions → GitHub Pages** | CI on every push; the website and web test build deployed from `main` |

---

## Engineering practice

<img src="assets/diagrams/09-how-a-change-ships.svg" alt="How a change ships: a pull request runs typecheck, lint, 378 tests and a dependency audit; native changes compile on macOS; main builds the app with EAS for TestFlight and the App Store, and builds and checks the website for GitHub Pages, which is checked every six hours" width="100%">

| Gate | What it catches | Where |
| :--- | :--- | :--- |
| **Typecheck** | Type errors, in strict mode | `ci.yml` |
| **Lint** | Any warning fails the build | `ci.yml` |
| **378 tests** | Logic, screens and whole-app flows (setup, logging, purchases, locking, restore) | `mobile/src/**/__tests__` |
| **Coverage floor** | Untested code creeping in; 100% required on the app lock | `mobile/package.json` |
| **Contrast tests** | Text that fails WCAG AA in light or dark mode | `theme.test.tsx` |
| **Dependency audit** and config check | New high or critical advisories; a production build losing its hardening | `ci.yml` |
| **Native build** | Swift, widgets or config plugins that don't compile, on a macOS 26 runner | `ios-build.yml` |
| **Site check** | Broken links or anchors, missing alt text or meta tags, anything shaped like a secret key | `pages.yml` |
| **Uptime check** | The website or privacy policy going down (App Store review needs them) | `site-check.yml`, every 6 hours |
| **Device test plan** | What only a real phone can prove: purchases, Health, widgets, overnight reminders | `mobile/README.md` |

Practices worth noting:

- **Accessibility**: every control is labelled, touch targets are at least 44 points, large numbers cap their font
  scaling, text colours are AA-checked in both themes, and animations respect *Reduce Motion*.
- **Dark mode**: a live palette swapped at runtime, with every style rebuilt per theme.
- **Small, reviewed changes**: work lands through focused pull requests, each with a description of what changed and how
  it was checked.
- **Honest product copy**: nothing is described as built until it is, and a saving is always rounded down.

---

## The website

[tidemark.ysbdesigns.uk](https://tidemark.ysbdesigns.uk) is a static marketing site: a live, canvas-drawn trend chart
as the hero, a scroll-driven story through real app screenshots, the plan picker, an FAQ with search, and the privacy
policy built in from its single source. It loads no third-party fonts or scripts and sets no cookies. See
[docs/OPERATIONS.md](docs/OPERATIONS.md#deploying-the-website) for how it's built and checked.

---

## Repository map

```text
mobile/            the iPhone app: Expo, React Native, TypeScript (start here)
  src/core/        the pure logic: trend, plan, medication, backups, encryption, Plus, purchase prompts
  src/screens/     setup, the four tabs, Settings and its pages
  src/components/  cards, charts, sheets, the paywall
  src/widgets/     Home and Lock Screen widgets
  modules/         the Swift backup-folder module
  plugins/         Expo config plugins for the production build
site/              the marketing website: tidemark.ysbdesigns.uk
docs/              the operations runbook
reports/           product research, with its notes in research_notes/
.github/workflows/ CI, the iOS build, the website deploy and the uptime check
assets/diagrams/   the diagrams in this file, as mermaid source and SVG
brand/             the logo, its generator and the brand sheet
privacy.html       the privacy policy (one source for the app, the site and the store)
index.html         the original single-file web tracker, served at /classic
```

<details>
<summary><b>Where things live</b>: which file to open for a given change</summary>

| What you want to change | File |
| :--- | :--- |
| How the trend is worked out | `mobile/src/core/trend.ts` |
| The plan, paces and breaks | `mobile/src/core/plan.ts` |
| Medication: due, taken, missed, stopped | `mobile/src/core/medication.ts` |
| What Plus unlocks, prices, the paywall's order | `mobile/src/core/plus.ts` |
| When Plus is offered | `mobile/src/core/plusNudge.ts`, `mobile/src/components/PlusNudge.tsx` |
| Talking to the App Store | `mobile/src/purchases.ts`, `mobile/src/plus.tsx` |
| The paywall | `mobile/src/components/Paywall.tsx` |
| The tabs (Today, Trend, Habits, Body) | `mobile/src/screens/Tabs.tsx` |
| Setup, one question per screen | `mobile/src/screens/Onboarding.tsx` |
| Settings and its pages | `mobile/src/screens/SettingsScreen.tsx`, `mobile/src/screens/settings/` |
| Apple Health sync | `mobile/src/core/health.ts`, `mobile/src/useHealth.ts` |
| Backups, plain and protected | `mobile/src/core/backup.ts`, `mobile/src/core/vault.ts` |
| Automatic backups | `mobile/src/core/autoBackup.ts`, `mobile/modules/backup-folder/` |
| What's saved, and how it's checked on load | `mobile/src/core/storage.ts` |
| Reminders and notifications | `mobile/src/reminders.ts` |
| When to ask for an App Store rating | `mobile/src/core/reviewAsk.ts` |
| Intended purpose, support and legal links | `mobile/src/support.ts` |
| Colours and type, light and dark | `mobile/src/theme.ts` |
| Switching risky features off for a build | `mobile/src/features.ts` |
| The website | `site/index.html`, `mobile/scripts/pages-site.js` |
| What App Review and UK rules need | `mobile/COMPLIANCE.md` |

</details>

---

## Run it locally

Run it on your own iPhone, free, with no Apple developer account:

```bash
cd mobile
npm install
npx expo start      # scan the QR code with the iPhone Camera; it opens in Expo Go
```

Use `npx expo start --tunnel` if the phone can't reach your computer. Health, widgets and purchases need a real build
(`eas build`), because Expo Go doesn't include those native modules.

```bash
cd mobile
npm test            # unit, UI and whole-app tests
npm run typecheck
npx expo lint
```

---

## When something goes wrong

<img src="assets/diagrams/07-support.svg" alt="Support path: something goes wrong; a data problem is restored from a backup or the snapshot; an app problem is emailed from the error screen, reproduced, fixed, tested and released to everyone, and we reply" width="100%">

Most problems are data problems, and people fix those themselves: every restore takes a snapshot first. The rest
reach `support@ysbdesigns.uk` from the error screen with the error and app version attached, never a weight. Purchases
and refunds go through Apple.

---

## Documentation

| Document | For |
| :--- | :--- |
| [`mobile/README.md`](mobile/README.md) | Every feature in detail, the security notes and the 24-step device test plan |
| [`mobile/COMPLIANCE.md`](mobile/COMPLIANCE.md) | App Store, UK GDPR, MHRA and export rules, each mapped to the code |
| [`docs/OPERATIONS.md`](docs/OPERATIONS.md) | Deploying the website, prices and offers, releasing the app, copy rules |
| [`reports/`](reports) | Product research: conversion benchmarks, competitors, GLP-1 users' needs |

---

## Licence

All rights reserved, YSB Ventures Ltd. Not open source. The fonts in `fonts/` are under the SIL Open Font Licence, and
the app lists every library it uses, with its licence, under Settings → About.
