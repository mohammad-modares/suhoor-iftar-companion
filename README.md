# Suhoor & Iftar Companion

A calm, mobile-first Ramadan companion web app built for the **BuildGood Ramadan Global Buildathon** (LaunchGood × Replit, Productivity track, solo entry).

**▶ Live demo: https://suhoor-iftar-companion.pages.dev/** · 🎬 Demo video: https://youtu.be/RwwyXLa_OHs

**One file. No build step. No API keys. No account. Works fully client-side** — prayer times are computed on the device with a PrayTimes-style solar calculation, and all personal data stays in the browser's `localStorage`.

## Features

1. **City picker + geolocation** — searchable list of 48 major cities (Tehran, Budapest, Istanbul, Dubai, London, New York, Kuala Lumpur, Jakarta, Cairo, Karachi, Dhaka, Riyadh, Toronto, Sydney, and more), each with coordinates, IANA timezone, and a sensible default calculation method. "Use my location" uses the browser Geolocation API with the device timezone.
2. **Client-side prayer times** — a from-scratch implementation of the PrayTimes solar algorithm (Julian date, solar declination, equation of time, hour angles). Methods: Muslim World League, ISNA, Egyptian General Authority, Umm al-Qura (Makkah), Tehran/Jafari (17.7° / 14°, Maghrib 4.5°), and University of Karachi — plus Standard/Hanafi Asr. Shows Fajr (suhoor ends), Sunrise, Dhuhr, Asr, Maghrib (iftar), and Isha. Includes a high-latitude angle-based fallback so twilight times never break in summer at northern latitudes. Timezone offsets (including DST) are derived per city/date via `Intl`, so times are correct for the selected city even when browsing from another timezone.
3. **Live countdowns** — "Suhoor ends in" and "Iftar in", updating every second, with clear states (eating window / fasting now), the next event highlighted, and a progress bar showing how much of today's fast has elapsed. After Maghrib, countdowns roll over to tomorrow's Fajr automatically.
4. **Daily dua** — 30 short, authentic Ramadan duas with Arabic text, transliteration, English translation, and source attribution (Qur'an, Sahih al-Bukhari, Sahih Muslim, Abu Dawud, Tirmidhi, Ibn Majah…). One per day of Ramadan, with previous/next browsing.
5. **Fasting & hydration tracker** — mark today's fast complete, a streak counter with a 30-day dot history, and a tap-to-fill water tracker (goal 8 glasses). Stored in `localStorage` (`sic_fasts`, `sic_water`) — nothing leaves the device.
6. **Ramadan day counter** — current Hijri date via `Intl.DateTimeFormat` (`islamic-umalqura` calendar). During Ramadan it shows "Ramadan day N"; otherwise it estimates the days until the next Ramadan by scanning forward for 1 Ramadan.
7. **English / فارسی toggle** — full UI label translation with RTL layout for Persian (dua translations remain in English).

Design: dark-teal night-sky theme with a gold crescent motif (inline SVG, no external images), glassy cards, and clean system typography. No external fonts, scripts, or images — the page works offline once loaded.

## How to run

Just open `index.html` in any modern browser:

```bash
# or serve it locally
npx serve .
# then open the printed URL
```

## How to deploy on Replit

1. Create a new Repl (HTML/CSS/JS template, or a blank Repl).
2. Replace the Repl's `index.html` with this folder's `index.html` (paste the whole file — CSS and JS are inline).
3. Press **Run**. Replit serves `index.html` automatically; use the webview URL / deployment link as the submission link.
4. No environment variables, secrets, or packages are needed. Geolocation works on the Replit HTTPS URL (browsers require a secure context for location).

## Verification (prayer-time math)

The shipped math was extracted from `index.html` and tested in Node against published timetables for **18 February 2026 (1 Ramadan 1447)**:

| City / method | Fajr | Sunrise | Dhuhr | Asr | Maghrib | Isha |
|---|---|---|---|---|---|---|
| **Budapest (MWL) — this app** | 05:02 | 06:45 | 11:58 | 14:42 | 17:12 | 18:49 |
| Budapest (MWL) — published consensus* | 05:02–05:04 | 06:44–06:45 | 11:58–12:01 | 14:42–14:44 | 17:12 | 18:49 |
| **Tehran (MWL) — this app** | 05:23 | 06:48 | 12:18 | 15:23 | 17:49 | 19:09 |
| Tehran (MWL) — published† | 05:23 | 06:48 | 12:18–12:21 | 15:24 | 17:49 | 19:10–19:15 |
| **Tehran (Tehran/Jafari) — this app** | 05:24 | 06:48 | 12:18 | 15:23 | 18:07 | 18:55 |

\* al-habib.info, gotopray.com, esalah.com February 2026 Budapest timetables (MWL). † thehouseofislam.com and salat.habibur.com February 2026 Tehran timetables (MWL). The Tehran/Jafari row uses the standard PrayTimes Institute of Geophysics parameters (Fajr 17.7°, Maghrib 4.5°, Isha 14°); its Fajr 05:24 matches the Tehran-University-method timetable, while Maghrib/Isha follow the 4.5°/14° angles exactly, so they can differ by a few minutes from locally published Iranian azan times.

Additional checks performed:

- `node --check` passes on the extracted script (no syntax errors).
- Headless Chromium render (390×844): zero console/page errors; countdowns tick, city switching updates times + method, fast/water tracking persists to `localStorage`, streak and 30-day dots update, Persian RTL toggle renders correctly.
- Ordering sanity: Fajr < Sunrise < Dhuhr < Asr < Maghrib < Isha with no NaNs across sample cities/dates, including Stockholm at the June solstice (high-latitude fallback).

> Note: computed times can differ by a minute or two from a local mosque timetable (elevation, precautionary minutes, local conventions). The app says so in the UI — users should follow their local mosque for the fast.

## Files

- `index.html` — the entire app (HTML + CSS + JS, ~51 KB).
- `_headers` — Cloudflare Pages response headers for the live deployment.
- `README.md` — this file.

## Demo script idea (30–45 seconds)

1. Open the app → point at the Hijri date + "days until Ramadan" banner.
2. Pick **Tehran** (method auto-switches to Tehran/Jafari) → show Fajr/Maghrib highlighted as suhoor ends / iftar.
3. Point at the live countdown ticking and the fasting-state line.
4. Scroll to the daily dua → tap Next.
5. Mark today's fast complete → streak +1; tap three water glasses → close on "May your fast be accepted."
