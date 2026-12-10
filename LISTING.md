# Timo — Microsoft Edge Add-ons submission cheat sheet

Everything Partner Center asks for, in the order it asks. Copy and paste straight from here.
Files referenced live in this folder (`store/`). Fields marked **YOU** need something only you can supply.

---

## Before you start (one-time)

1. Register as an extension developer: https://partner.microsoft.com/dashboard/microsoftedge/ (free for individuals).
2. Optional but recommended: host the privacy policy (see **Step 6 → Privacy policy** below).

---

## Step 3 — Packages

Upload: **`timo-edge-1.0.0.zip`** (this folder). `manifest.json` is at the zip root, as required.
To regenerate after changes: `npm run package`.

## Step 4 — Availability

| Field | Value |
| --- | --- |
| Visibility | **Public** |
| Markets | All markets (default) |

## Step 5 — Properties

| Field | Value |
| --- | --- |
| Category | **Productivity** |
| Website | optional — **YOU** (your site or the GitHub repo) |
| Support contact | **YOU** — an email address or a support-page URL |
| Mature content | Leave unchecked |

## Step 6 — Privacy

**Single Purpose Description**

> Timo has a single purpose: it shows a customizable stopwatch as floating text over web pages, and keeps a private, on-device history and statistics of the user's own timing sessions.

**Permission justification — `storage`**

> Used to save the user's settings (color, font, size, position, site list), the stopwatch's current state (stored as timestamps so it stays accurate across page reloads and browser restarts) and the user's session history. Everything is kept locally with chrome.storage.local. Nothing is transmitted anywhere.

**If asked about access to all websites (the floating timer's content script)**

> The floating timer is drawn on top of the page the user is viewing, so a small content script must be present on http and https pages. It reads no page content, form data, cookies or URLs. It only compares the current hostname, on-device, with the user's own "show / hide on these sites" list. The extension contains no network code, so nothing from any page can be transmitted.

**Are you using remote code?** → **No, I am not using remote code.**

**Data usage — "What user data do you plan to collect…?"** → **Select none.** Timo collects no user data.

**Certifications ("I certify that the following disclosures are true")** → **Tick all of them.** They are true: no data is sold or transferred to third parties, none is used for unrelated purposes, none is used for creditworthiness or lending.

**Privacy policy URL**

Timo collects nothing, so Microsoft does not strictly require a policy URL — but adding one speeds review and builds trust. A ready-made policy is included:

- Text: `PRIVACY_POLICY.md` · Hostable page: `../docs/index.html`
- Easiest hosting (free): push this project to a GitHub repo → **Settings → Pages → Build from branch → `main` / `/docs`**. Your URL will be `https://<your-username>.github.io/<repo-name>/`.
- **YOU:** replace `YOUR_NAME — YOUR_EMAIL_HERE` at the bottom of the policy (in both files) before publishing it.

## Step 7 — Store listing (English)

**Extension name** (from the manifest — read-only): `Timo — Floating Stopwatch`

**Short description** (from the manifest — read-only, 117 chars):

> A minimal stopwatch that floats over any page as plain, customizable text. Private: everything stays in your browser.

**Description** (required: 250–10,000 characters):

```
Timo is a stopwatch that floats over any web page as plain, beautiful text — no box, no border, no clutter. Just the time, exactly where you want it.

HOW IT WORKS
• Click the timer to start, pause or resume it. Double-click to open your dashboard.
• Drag it anywhere — even while it's running — and pull the corner handle to resize it.
• It floats on every page you visit and never blocks your clicks, except on the digits themselves.

MAKE IT YOURS
• Any color, opacity from 0 to 100%, five font styles, any weight and size.
• Show exactly the units you want: hours, minutes, seconds, milliseconds.
• Clock style (01:25:42) or letter style (01h 25m), with your choice of separators and leading zeros.
• Choose where it appears: all sites, only the sites you list, or everywhere except some.
• Live preview on light, dark and colorful backgrounds while you tune it.

ALWAYS ACCURATE
Timo works from timestamps instead of ticking counters, so it stays correct through tab switches, page reloads, computer sleep and browser restarts.

DASHBOARD
• A smooth, animated stopwatch with a seconds ring.
• Session history grouped by day, with the option to delete any session.
• Statistics: today, this week, this month, daily average, longest session, streak and a 14-day chart.
• Export your history as CSV or JSON.
• Light, dark or system theme.

KEYBOARD FRIENDLY
Alt+Shift+S start/pause · Alt+Shift+X reset & save · Alt+Shift+H show/hide (all changeable in your browser's shortcut settings). Press Space in the dashboard to start or pause.

PRIVATE BY DESIGN
Timo has no servers, no accounts, no ads and no analytics — and its code contains no network requests. Your settings and history never leave your browser. It asks for a single permission: storage.

TIP
Tabs that were already open when you installed Timo need one refresh before the floating timer appears there.
```

**Extension logo** (300×300): `assets/logo-300x300.png`
**Small promotional tile** (440×280): `assets/promo-small-440x280.png`
**Large promotional tile** (1400×560): `assets/promo-large-1400x560.png`

**Screenshots** (1280×800, up to 6, upload in this order):

| # | File | Suggested caption |
| --- | --- | --- |
| 1 | `assets/screenshot-1-floating-timer.png` | Just the time, floating over any page |
| 2 | `assets/screenshot-2-dashboard.png` | A smooth, focused stopwatch dashboard |
| 3 | `assets/screenshot-3-statistics.png` | See where your time goes |
| 4 | `assets/screenshot-4-history.png` | Every session, grouped by day |
| 5 | `assets/screenshot-5-appearance.png` | Style it with a live preview |
| 6 | `assets/screenshot-6-display-light.png` | Choose exactly which units to show |

_The screenshots are real captures of the extension using sample data._

**YouTube video URL:** leave empty.

**Search terms** (7 terms, 13 words — within the 7-term / 21-word limits):

```
stopwatch
floating timer
time tracker
focus timer
productivity timer
overlay clock
work timer
```

## Step 8 — Notes for certification

Paste this:

```
Timo needs no account, login or special setup.

How to test:
1. Install the package and open any normal http/https web page (tabs that were open before installation need one refresh).
2. The timer appears as plain text at the top right of the page. Click it once: it starts. Click again: it pauses (dotted underline, dimmed). 
3. Double-click it: the dashboard opens in a new tab. Drag the timer to move it; hover it and pull the small corner handle to resize.
4. Click the toolbar icon for the popup (Start/Pause/Reset). Press Reset on a running timer to save a session, then see it under History and Statistics.
5. Dashboard → Settings lets you change appearance, units, behavior (including per-site show/hide), and export or clear data.

Permissions: only "storage". The content script runs on http/https pages because the timer is drawn over the page; it reads no page content and the extension contains no network code (no fetch, XHR, WebSocket or remote code). All data is stored locally with chrome.storage.local.
The extension page CSP is: script-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'.
```

---

## After you submit

Certification can take up to 7 business days. Watch the status in Partner Center; if it asks a question, the **"If asked about access to all websites"** answer above covers the most common one.

To publish an update later: bump `"version"` in `package.json`, run `npm run package`, then upload the new zip under **Packages**.
