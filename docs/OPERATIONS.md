# Running Tidemark

The runbook: deploying the website, prices and offers, releasing the app, and the rules for copy. The
[README](../README.md) explains what Tidemark is and how it's built; this file is for whoever operates it.

- [Deploying the website](#deploying-the-website)
- [Prices and offers](#prices-and-offers)
- [Asking for a rating](#asking-for-a-rating)
- [Releasing the app](#releasing-the-app)
- [Before you change any copy](#before-you-change-any-copy)
- [Rebuilding the diagrams](#rebuilding-the-diagrams)

---

## Deploying the website

`.github/workflows/pages.yml` runs on every push to `main` and publishes:

| Address | What it is |
| :--- | :--- |
| `tidemark.ysbdesigns.uk/` | The website: what Tidemark does, Free and Plus, support questions and the full privacy policy. It's the App Store **Support URL** |
| `/privacy.html` | The privacy policy on its own, which every app build links to. This is the page that has to stay up |
| `/terms.html` | The terms, including what Tidemark is for (its intended purpose) |
| `/app/` | The web build of the app: the owner's private test tool, not a product. `noindex`, linked from nowhere, Plus locked behind the owner's passphrase |
| `/classic/` | The original single-file tracker, kept for the owner's old data. `noindex` |

**Settings → Pages → Source** must be **GitHub Actions**, not a branch, and **Enforce HTTPS** must be ticked. The
pages also upgrade themselves if they're ever opened over http.

### How the site is built

The home page is `site/index.html`, with its styles in `site/site.css` and behaviour in `site/site.js`; it reads fine
without either. A comment at the top of `index.html` lists its sections and build contracts. The app screens in
`site/shots/` are real screenshots: replace them when the app changes, and only ever show what's in the app today.

`mobile/scripts/pages-site.js` assembles the site. It:

- fills the privacy section from `privacy.html`, so the policy has one source;
- adds each page's title, description, link preview, favicons and breadcrumbs;
- writes `robots.txt` and `sitemap.xml`;
- keeps one side of the `<!--LIVE-->` / `<!--SOON-->` marker pairs (below).

Then `mobile/scripts/check-site.js` checks every internal link and #anchor, alt text, titles, descriptions and
canonical addresses, and scans for anything shaped like a secret key. **If any check fails, nothing is published.**
Run it locally with `node scripts/check-site.js <site-dir> --external` to fetch outside links too.

`site-check.yml` loads the main pages every 6 hours and fails (which makes GitHub email you) if one is down. Only the
deploy job can publish: the build job, which installs packages, has read access only, and every action is pinned to a
commit.

### Launch day

Set the repository variable **`APP_LIVE` to `true`** (Settings → Secrets and variables → Actions → Variables), then
re-run the "Deploy website to Pages" workflow. Until then the site says "Coming soon to the App Store"; afterwards the
same places link to the listing (`apps.apple.com/gb/app/id6822237050`). Only set it once the app is live, or the
button opens a missing page.

### The web test build

**Plus in the web build needs the owner's passphrase.** Only its SHA-256 is in the repo (`EXPO_PUBLIC_WEB_PLUS_HASH`
in `pages.yml`); the passphrase is never committed. Unlock once per browser with `/app/?plus=<passphrase>` or from
**Settings → Unlock owner preview**. It's a lock against casual use, not real security: the web build runs in the
browser and could be patched. The web build keeps its data in browser storage for `tidemark.ysbdesigns.uk` only, and
photos are off on web.

### Visit counting

Off. To turn it on, make a free [GoatCounter](https://www.goatcounter.com) site and set the repository variable
`GOATCOUNTER_CODE` to its code. The next deploy adds the counter to the public pages and changes the privacy policy's
website paragraph to say what it records. GoatCounter sets no cookies and stores nothing on the device, so the site
still needs no cookie banner.

> [!CAUTION]
> **The custom domain lives in two places**: **Settings → Pages → Custom domain** and the CNAME record at the DNS. The
> workflow builds every address for that domain. Change the domain and update both in the same change, or every
> script and icon on the live site 404s. The app's privacy link (`mobile/src/support.ts`) is fixed into every build,
> so keep `/privacy.html` working at the old address too.

> [!WARNING]
> **The website doesn't show a registered office address yet.** The Companies Act requires a company's website to
> show its name, number and registered office. The name and number are on the site and in the policy. The registered
> office is the owner's home, so it stays off this public repo until the company uses a registered office service;
> then add that address to the site footer and the policy.

---

## Prices and offers

| | |
| :--- | :--- |
| **Tidemark** | Free |
| **Plus, monthly** | £3.99 a month |
| **Plus, yearly** | £19.99 a year, 7 days free (58% less than monthly) |
| **Plus, lifetime** | £49.99 once |

Why these prices (checked against the UK App Store in October 2026): Happy Scale charges £1.99/£11.49/£39.99 lifetime
for a trend-only app; Shotsy £29.99–£39.99 a year and Glapp £39.99 a year for GLP-1 tracking. Plus sits above the trend
apps and below the GLP-1 apps. Lifetime is 2.5× yearly so it doesn't undercut the subscription, and monthly is £3.99 so
that yearly is the obvious deal. The research behind this is in
[`reports/Tidemark paywall and purchase triggers.md`](../reports/Tidemark%20paywall%20and%20purchase%20triggers.md).

**The prices live in App Store Connect, not in the code.** The paywall shows whatever Apple returns, in the person's
own currency. The "Save 58%" badge and the "£1.67 a month" line are worked out at runtime, and the percentage is
rounded down so it can never overstate the saving. Change a price in App Store Connect and the paywall follows; then
update this table and the prices in `site/index.html` by hand, because they quote it.

**One introductory offer per subscription.** Apple allows a free trial *or* an introductory price, not both. The
paywall reads whichever is set and words it ("£11.99 for the first year, then £19.99 a year"), and someone who has
already had one sees the plain price. When raising a subscription price, choose "keep the current price for existing
subscribers".

Rules that hold whatever the price:

- **Nothing a person entered is ever hidden behind the paywall.** Without Plus, everything already entered stays on
  show and in the CSV export; only adding more, and the analysis, need Plus.
- **The paywall keeps the terms Apple requires**: the billed price most prominent, the trial and what follows it,
  auto-renewal and how to cancel, Terms and Privacy links, and Restore.
- **No dark patterns.** No countdown timers, no fake "only today" prices, no pre-ticked anything, and every prompt
  closes with one tap.
- **When Plus is offered** is decided in `mobile/src/core/plusNudge.ts`; the README shows the rules.

---

## Asking for a rating

Tidemark only uses Apple's own rating prompt (guideline 5.6.1). iOS decides whether it appears, at most three times a
year, so the app only chooses the moment (`mobile/src/core/reviewAsk.ts`): right after today's weigh-in is saved, and
only when there are at least 14 weigh-ins over 21 days, it's been a good week for the plan, and it's 90 days since the
last ask. Never with *Hide my weight* on, the day after a side effect, during setup, or after a purchase or an error.
Unhappy people get **Send feedback or get help** in Settings → About; **Rate Tidemark** sits next to it.

---

## Releasing the app

**App Store Connect, one-off set-up**

1. **Business → Agreements**: the Paid Apps agreement, with bank and tax details. Without it, purchases fail even in
   testing.
2. **The Small Business Program** (15% commission instead of 30%). Join before the first sale.
3. **The app**: bundle ID `com.yameenbux.tidemark`, listed as "Tidemark: Weight Trend Tracker". *Done.*
4. **The products**: a subscription group with `com.yameenbux.tidemark.plus.monthly` and `.yearly`, and the
   non-consumable `com.yameenbux.tidemark.plus.lifetime`. Each needs a price, availability, a display name, a
   description and a review screenshot of the paywall.
5. **`APP_STORE_ID`** in `mobile/src/support.ts` (6822237050), so Settings can link to the review page. *Done.*

**Every release**

1. `npx eas-cli build -p ios --profile production` (Xcode 26.4 or later), then `npx eas-cli submit -p ios --latest`.
2. **Export compliance** for each build in TestFlight: the build makes no claim in its Info.plist, because claiming
   non-exempt encryption without an approved code is rejected at upload (ITMS-90592). `mobile/COMPLIANCE.md` has the
   answers. Keep France out of availability until a French encryption declaration is approved.
3. **The device test plan** in `mobile/README.md`: buy, restore and cancel with a sandbox tester, and check Health,
   backups, widgets and reminders on a real phone.
4. **App Review notes**: no account (nothing to delete beyond Settings → Delete all my data); automatic backups leave
   out Apple Health readings (guideline 5.1.3); the medication log records and never advises; protein is a number the
   person sets; Plus is offered once after setup and through small cards on Today; the first report is free.
5. **Release manually**, then set `APP_LIVE` (above).

Risky features can be switched off for a build without touching code: set `EXPO_PUBLIC_DISABLE_MEDICATION=1` or
`EXPO_PUBLIC_DISABLE_PROTECTED_BACKUPS=1` under the build profile's `env` in `mobile/eas.json`.

---

## Before you change any copy

> [!CAUTION]
> **Tidemark is a record, not medical advice.** Its intended purpose, word for word in the app, the terms and the App
> Store description: *"Tidemark is for keeping your own record of your weight, habits and medication, and sharing it
> with your clinician if you choose. It doesn't diagnose, treat or advise on medication."* (`INTENDED_PURPOSE` in
> `mobile/src/support.ts`). No dose suggestions, no "this side effect is normal", no targets calculated for the
> person. Copy that crosses that line could make the app a medical device under UK MHRA rules.

- **Never claim a feature that isn't built.** iCloud sync and an Apple Watch app are not built.
- **Never round a saving up.** £19.99 against twelve months at £3.99 is 58.2%, so the badge says 58%. A rounded-up
  discount is a misleading price under UK consumer law.
- **"Data Not Collected" is a commitment.** It stays true only while nothing in the app sends data anywhere. Check it
  whenever a dependency is added.
- **British English**: *colour*, *programme*, *licence* (the noun); kilograms first, with stones and pounds for anyone
  who chooses them.

---

## Rebuilding the diagrams

The README's diagrams are SVGs built from the mermaid sources in `assets/diagrams/*.mmd`. GitHub renders mermaid but
can't animate it, so they're built rather than inlined; the sources stay as text you can edit and diff.

```bash
PUPPETEER_EXECUTABLE_PATH=/path/to/chrome node scripts/build-diagrams.mjs
```

The script holds the palette and the animation in one place. It declares colours light-first and redefines them under
`prefers-color-scheme`, so the diagrams follow GitHub's theme, and keeps a `prefers-reduced-motion` guard.

> [!NOTE]
> **Don't add a `font-family` override to that stylesheet.** Mermaid sizes every box for the font it measured with
> before the stylesheet is added, so changing the face afterwards clips the last line of a label.
