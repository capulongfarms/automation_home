# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

> **Migration status (2026-12-04):** Home Automation, the Soil Tester and the Incubator run on the farm's own server (`automation.capulongfarms.org`, home VM, Cloudflare Access) and their pages here are "moved" notices. **Only `irrigation.html` (Headend + Node) still works through Firebase from this repo**, and it moves next. Everything below about Firebase now applies to irrigation only, and to the fallback.

`automation_home` is the GitHub Pages-hosted remote control web app for Capulong Farms' ESP32-based home/farm automation devices. It is the frontend half of a three-part system: **ESP32 firmware** (device) + **this repo** (web app) + **Firebase** (backend/auth).

Live site: https://capulongfarms.github.io/automation_home/

## Architecture

- **`index.html` is a dashboard/landing page, not a device page** (changed 2026-07-13) — pure navigation (three cards linking out), no Firebase calls of its own. Local source: `Home/index.html` in the workspace. Each page is self-contained (own HTML/CSS/JS, no shared includes), deployed via GitHub Pages directly from `main` / root on every push:
  - `index.html` — **Dashboard** (links to the pages below)
  - `button.html` — Button_LED. **Since 2026-11-29 only a "moved" notice** redirecting to `https://automation.capulongfarms.org/button.html`; the working page is served from the home VM. Don't restore the Firebase page here except as the deliberate fallback (`Home/Firebase_Backup/`).
  - `incubator.html` — Incubator. **Since 2026-12-04 only a "moved" notice** to `https://automation.capulongfarms.org/incubator.html`; the working page is `12.Incubator/index.html`, served from the VM. Firebase version: `12.Incubator/Firebase_Backup/`.
  - `irrigation.html` — Irrigation Headend **and** Zone Node, tabbed (see below)
  - `soil.html` — Soil Tester. **Since 2026-12-04 only a "moved" notice** to `https://automation.capulongfarms.org/soil.html`; the working page is `15.Soil_Tester/index.html`, served from the VM. Firebase version: `15.Soil_Tester/Firebase_Backup/`.
- **Firebase Authentication** (email/password) gates access on each device page — only signed-in users can read or write device state. The dashboard itself has no auth gate since it shows no device data.
- **Cloud Firestore** (project `automation-home-4b86f`) holds live device state, one document per device under the `devices` collection (e.g. `devices/button_led`).
- Real-time sync on the web side via Firestore's `onSnapshot` listener — no polling.
- ESP32 firmware source is **not** in this repo — it lives in the Capulong Farms workspace (a separate, private repo), under `Project Details/4.Automation/0Master/`:
  - `1.Button_LED/1.Button_LED.ino`
  - `12.Incubator/12.Incubator.ino`
  - `13.Headend/13.Headend.ino`
  - `14.Nodes/14.Nodes.ino`
  - That folder also has a `Home/` subfolder — no firmware, just the dashboard's local source, the reference documents (in `Home/Files/`, including `architecture-diagram.html`), a multi-root `.code-workspace`, and a `README.md` describing this whole deployment strategy (including how to add a new project's page).

## Devices

Five boards, four pages — Irrigation is two boards on one page.

| Firestore document | Device | Page | Description |
|---|---|---|---|
| `devices/button_led` | ESP32 Button_LED | `button.html` | Home LED toggle via physical button (GPIO 25), local web page (AP fallback), or this remote app |
| `devices/incubator` | ESP32 Incubator | `incubator.html` | Egg incubator: heater/humidifier (auto + manual override), fan, light, egg-turner. Also has a fully standalone local OLED + keypad menu, no WiFi required — this remote page is a convenience, not a dependency. |
| `devices/irrigation_headend` | ESP32 Irrigation Headend | `irrigation.html` (Headend tab) | Pump room: duty/standby pumps (auto-alternating), fertigation, filtration, exhaust fan, water level + pressure + rain sensors, and the irrigation calendar |
| `devices/irrigation_node1` | ESP32 Irrigation Zone Node | `irrigation.html` (Zone Node tab) | Six zone control valves, shared soil-moisture probe, rain sensor, one manual button per valve. Field-mounted — usually **out of WiFi range**. |
| `devices/soil_tester` | ESP32 Soil Tester | `soil.html` | Portable RS485 probe carried into a field. Readings are taken on a button press, stamped from its own RTC, queued to flash, and uploaded when it next sees WiFi — so this page mostly shows history, not live state. The only device with a `readings/` **subcollection** rather than just a state document. N/P/K are deliberately absent: the probe derives them from conductivity and they are not measurements. |

### Irrigation is the one page that breaks the usual patterns

Three deliberate exceptions, all worth knowing before editing `irrigation.html`:

1. **Two boards, one page.** They are one irrigation system that happens to be split across two ESP32s, so they share one login and get a tab each, with a live status dot per tab so a fault on the tab you are *not* looking at stays visible.
2. **It watches two documents.** The Zone Node tab reads `devices/irrigation_node1` when fresh, and falls back to the Headend's mirror of that state (`nodeValves`, `nodeSoilMoisture`, `nodeLinkAlive` inside `devices/irrigation_headend`) when the node has been silent for over a minute — the expected normal state. In mirror mode the tab is read-only and says so, because valve commands still need the node's own WiFi.
3. **The safety interlock does not run through Firebase at all.** The pump/valve interlock runs board-to-board over LoRa. Nothing on this page is load-bearing for safety, and nothing added here should become so — a control path that depends on the internet cannot be a safety path.

Its local source is `13.Headend/index.html` in the workspace. `14.Nodes/` deliberately has **no** web page — one deployed page, one source file.

## Firebase Project

- Project ID: `automation-home-4b86f`
- **One shared device account for every ESP32** (`device@automation-home.local`), plus a personal login used by this web app. Devices are separated by **Firestore document path only**, not by credential.
- Security Rules restrict all reads/writes to those UIDs — managed in Firebase Console → Firestore Database → Rules (not tracked in this repo).

**This is a settled decision, confirmed 2026-08-15 — do not propose changing it.** An earlier version of this file recommended one dedicated Auth account per device and called reuse a "known divergence." That guidance has been retired. The owner was shown the trade-off explicitly — any one device's credentials can read and write every other device's document, which matters more now that the irrigation Node lives outside a locked building — and chose to keep the shared account, because document-level separation gives the state isolation actually wanted. Revisit only if the owner raises it, or if a device is lost or stolen.

## Page conventions added 2026-10-23

### `PAGE_VERSION` — bump it on every edit

GitHub Pages serves these files with a cache lifetime, so a browser can sit on
an old copy long after a fix is deployed — and **a stale page is
indistinguishable from a broken device**. Each page carries
`const PAGE_VERSION = 'YYYY-MM-DDx'` and prints it in the live indicator.
**Bump it whenever you change that file**, or the stamp lies and is worse than
nothing.

### The live indicator has four distinct states

| Indicator | Meaning |
|---|---|
| `Live 15:42:03 · from server · page …` | Healthy |
| `Offline — showing this browser's own writes` | `snap.metadata.fromCache` — the Listen stream is not getting through |
| `Waiting for the device to report in...` | The document does not exist |
| `Listener error: …` | Firestore refused the read, usually security rules |

**`fromCache` is the one that earns its keep.** Firestore runs **separate
Listen and Write streams**, and the SDK applies local writes immediately for
latency compensation. So with Listen blocked but Write working, `onSnapshot`
fires at once with a document assembled from nothing but the page's **own**
writes: `exists()` is true, `render()` runs, the indicator says "Live", and not
one field the device published is present.

That is indistinguishable from a board that has never reported. It cost most of
a session on 2026-10-23 while the device was provably publishing correct values
a second earlier. A ten-second watchdog also now reports a listener that never
delivers anything at all.

### The device clock ticks locally, on every page that shows one

`currentEpoch` only changes when a push arrives, so rendering it straight from
the snapshot left the clock frozen until the page was reloaded. Each page keeps
the last published epoch **plus the local time it arrived** and advances from
that, re-rendering every second — and still shows the **device's** time, never
the browser's wall clock, so a laptop with a wrong clock cannot quietly rewrite
what the board reports.

`incubator.html`'s `dateTimeInput` is deliberately **not** ticked: it is a
field the operator types into, and one that retimes itself every second cannot
be used.

### Times on `irrigation.html` and `button.html` are farm time (UTC+8)

A `datetime-local` input carries no timezone and was parsed with `new Date()`,
i.e. the **browser's** zone — so a schedule set from a machine on UTC+3 fired
**five hours late** at the farm. Both pages now read and render through
`Asia/Manila` and label the unit.

`localInputToEpoch()` returns **`null`, never `NaN`**: the old
`new Date(val).getTime()` produced `NaN`, `JSON.stringify` wrote `"start":null`,
and the firmware read it back as **epoch 0** — the origin of the phantom
schedule entries dated 1 January 1970.

**`incubator.html` and `soil.html` still show UTC.** The fleet is inconsistent
until they are converted.

## Key Gotchas

- **The `firebaseConfig` values in the pages are not secret.** `apiKey`, `projectId`, etc. are meant to be public; real access control is enforced server-side by Firestore Security Rules, not by hiding this config.
- **A client-side password prompt is not a security boundary.** The whole page downloads before any JS check runs, so it can be read or bypassed. Auth must go through Firebase Authentication + Security Rules, not app-level checks.
- **The ESP32 side has no real-time listener.** Firestore access via the Firebase-ESP-Client Arduino library is REST-based, so devices poll every ~3 seconds rather than subscribing to a stream. The web app, by contrast, updates instantly via `onSnapshot`.
- **Page filenames are lowercase, and GitHub Pages is case-sensitive.** A mixed-case name has already caused a 404 on a hand-typed URL once (`Button.html` → `button.html`, 2026-07-13). The local Windows filesystem will not catch this for you.
- **Every page here is a deployed *copy*.** The editable source lives in the workspace repo under each project's folder as `index.html`; deploying means copying it in under its deployed name and pushing here. Editing a page in this repo directly means the next deploy silently overwrites it.
- **Adding a new device:** create a new document under `devices/`, reuse the existing `device@automation-home.local` account and the same `API_KEY`/`FIREBASE_PROJECT_ID` constants (see the Firebase Project section above — do not provision a new account), deploy its page here under its own lowercase name (e.g. `newdevice.html`), and add a card for it to `index.html` (the dashboard) — full checklist in the workspace's `Home/README.md`.
