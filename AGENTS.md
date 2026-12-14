# AGENTS.md — Workout

A personal workout tracker: a single-page web app meant to be added to the home screen on iOS/Android and used one-handed at the gym, offline. All data lives in the browser's `localStorage` on the device. No backend, no accounts, no sync.

## Repository layout

| File | What it is |
|---|---|
| `index.html` | **The whole app** (~2,000 lines): `<style>`, markup shell, and one `<script>`. |
| `sw.js` | Service worker for offline use and "update available" detection. |
| `LICENSE` | BSD 3-Clause. |

There is no build step, no package manager, no framework, no dependencies, and no test suite. **Keep it that way**: the single-file, zero-dependency design is intentional (even the web manifest and icons are inlined as `data:` URLs so the app stays one file). Don't add npm, bundlers, CDNs, or extra asset files. The service worker caches only `index.html`, so a separate file would not work offline.

### Reading `index.html` safely
Lines 14–30 hold very long base64 icon data (the `<link rel="apple-touch-icon">` and the `png512` string in the manifest script). Don't `cat` the file whole. Use `grep -n`, or `sed -n 'A,Bp' index.html | cut -c1-240`. Never retype or regenerate those base64 strings. Edit around them with targeted replacements.

Rough map of `index.html` (line numbers drift; grep the `/* ===` section banners):
- `<head>`: meta tags for standalone/PWA mode, inline icons, an IIFE that builds the manifest
- `<style>`: CSS custom properties in `:root` with a `prefers-color-scheme: dark` override, iOS-style look, `env(safe-area-inset-*)` padding
- Body shell: `#topbar` (title, History, Body, lb/kg toggle, Export), `#scroller > #main`, `#tabbar`, `#modal-root`, `#toast`, `#update-bar`
- Script sections, in order: Utilities → Storage → Weights & display format → Queries → Icons → Sheets, dialogs, toast → Views → Body measurements → Chart (SVG) → Rendering & navigation → CSV export → Actions → Set entry → Swipe → Boot

## Features (what the user sees)

- **Exercises tab**: body parts (e.g. "Chest"), each with an ordered list of exercises, a default set count (1–12) and default reps per set (one number, or one per set like `12, 10, 8`; 10 if unset). Rename, reorder (move up/down), and delete. There's a "sample set" (Chest/Back/Legs/Shoulders/Arms, Mon–Fri) and "Erase all data…".
- **Schedule tab**: assign body parts to days. **Weekly** (Mon–Sun) or **Monthly** (days 1–31; days 29–31 fall on the last day of shorter months). Only the active format's entries count.
- **Workout tab (home)**: today's date and status (scheduled / in progress / done), Start/Resume Workout, Ad-hoc Workout (pick any body part), "Log a past workout" (any day in the last month), and the 10 most recent workouts.
- **Workout screen**: one section per body part. Each set is one entry box (`parseEntry`/`setEntry`): `135` = that set's default reps at 135; `8.135` = 8 reps at 135; `8.22.5` = 8 reps at 22.5 (a second dot for a fractional weight). Commas count as dots. Anything else, including reps without a weight (`12.`), is invalid: the box turns red and no record is kept. The box shows just the weight when the reps are the default and the weight is whole. Placeholders show the previous session's sets in the same form (or the unit when there's none), and a "last time" summary links to that exercise's history. Every keystroke saves. Per-day controls:
  - +/− change the set count for that day only
  - Swipe an exercise left to show **Delete** (removes it from *this day only*; it can be restored with a "Removed today" chip) and a **note** field (300 chars, per exercise per day; marked with a red `*`)
  - Add or remove a body part in the workout; **Done** marks the day complete
- **History** (clock button in the top bar): pick an exercise. Two SVG charts: "Over time" (top weight and average reps per session on dual axes, with individual sets as dots) and "Weight vs reps" scatter (identical sets merge into bigger dots; older dots fade). Also shows stats (session count, heaviest set, last done) and the session list with notes. Opened from a workout, it jumps to the exercise last touched there.
- **Body** (ruler button): daily body measurements (weight, neck, shoulder, bust, belly, waist, hip, thigh), with day stepping limited to the last month. Height and sex are single settings. Calculated values: **BMI**, **body fat %** (U.S. Navy tape method; men use neck and belly, falling back to waist; women use neck, waist and hip), and **lean mass**. History list below.
- **Units**: lb/kg toggle in the top bar (also used for body weight); in/cm toggle on the Body screen. Every value is shown converted, and the stored value keeps the unit it was typed in.
- **CSV export** (download button): on the Body screen it exports measurements (every value in both units). Elsewhere it exports workouts in a wide format: one row per exercise, with columns `#N Date / Set Count / Note / Set k Reps / Set k Weight (unit)`. The user picks the unit. Files have a UTF-8 BOM and CRLF line endings. In iOS standalone mode, export goes through `navigator.share` because `<a download>` doesn't work there.
- **Offline and updates**: see the Service worker section below.

## Architecture

### State and storage (`Store`)
Every record is its own `localStorage` key with the prefix `wt.`. `Store.load()` reads them all into in-memory `Map`s at boot. `Store.put/del` write through to both. **Always go through `Store`**; never touch `localStorage` directly for app data.

| Key | Value |
|---|---|
| `wt.bp.<id>` | body part `{id,name,order,deleted?}` |
| `wt.ex.<id>` | exercise `{id,bpId,name,sets,reps?,order,deleted?}`; `reps` is default reps per set (missing means 10; a shorter list repeats its last value) |
| `wt.sch.<w\|m><day>_<bpId>` | schedule entry `{fmt,day,bpId}` (weekly `day` = 0–6 with Sunday = 0; monthly = 1–31) |
| `wt.set.<date>_<exId>_<n>` | one set `{date,exId,bpId,set,reps,weight,unit,ts}` |
| `wt.note.<date>_<exId>` | note `{date,exId,bpId,text,ts}` |
| `wt.meas.<date>_<metric>` | measurement `{date,metric,v,u,ts}`, where `u` is lb/kg/in/cm as typed |
| `wt.cfg.<key>` | settings and per-day flags (below) |

`cfg` keys: `unit` (lb\|kg; the default comes from `navigator.language`), `lenUnit` (in\|cm), `schedFmt` (w\|m), `histEx`, `histChart` (time\|scatter), `height` `{v,u,ts}`, `sex` (m\|f), and the per-day keys `sets.<date>_<exId>` (set-count override), `skip.<date>_<exId>` (exercise removed that day) and `done.<date>`.

Invariants to keep:
- **Dates** are local `YYYY-MM-DD` strings (`dstr`, `pdate`, `today`). Never use `toISOString()`, because it's UTC and shifts the day.
- **IDs** come from `uid()` (base36, no `_`). Composite keys are split on `_`, so don't introduce IDs that contain `_`.
- **Lossless units**: set weights and measurements are stored in the unit they were entered in and converted only for display (`conv`, `convM`). Never rewrite stored values when the user toggles units. `saveSetInput` keeps the original weight and unit when the weight typed equals the one shown (`data-w0/u0/wv` on the box).
- **Soft delete**: an exercise or body part that has any sets or notes gets `deleted: true` instead of being removed, so history, charts and CSV still work (`removeExercise`, `removeBodyPart`). Filter with `bps()` and `exsOf()` for active items. `woExercises()` deliberately brings back deleted exercises that have sets on that date.
- **No migrations exist.** Real user data is on real phones. Any schema change must read old records unchanged (add optional fields with defaults; don't rename keys or fields). If a migration ever becomes unavoidable, run it in `init()` after `Store.load()`, make it idempotent, and keep the old data readable.
- `localStorage` writes can throw when storage is full; `Store.put` already catches this and shows a toast. `navigator.storage.persist()` is requested at boot.

### Views, rendering and actions
- `view` is a plain object (`{name, date?, bpIds?, exId?, from?}`). Views are `home`, `past`, `pick`, `workout`, `exercises`, `schedule`, `history` and `body`. `go(v)` sets it, saves it in `sessionStorage['wt.view']` (so a reload returns to the same screen) and calls `render()`.
- `Views.<name>(view)` returns an HTML **string**, which `render()` assigns to `#main.innerHTML`. Then the optional `Mount.<name>(view)` attaches listeners and draws charts. Re-rendering the whole view is normal and cheap.
- **Escape everything user-provided** with `esc()` when building HTML (names, notes, anything from `Store`).
- **Events are delegated.** Clickable elements carry `data-act="<name>"` plus `data-*` arguments, and one document-level click handler dispatches to `A[<name>](el, e)`. To add a button, add a `data-act` and an entry in `A`. Clicks inside `#modal-root` are not dispatched; sheets handle their own clicks.
- **Typing never re-renders.** The `input` handlers (`saveSetInput`, `saveMeasInput`, `saveHeightInput`, notes) update `Store` and patch just the affected DOM, so focus and the on-screen keyboard survive. Don't call `render()` from an input handler. Enter moves to the next input.
- History and Body are "overlays" toggled from the top bar. `histReturn` remembers where to go back to, including scroll position.
- Modals: `sheet()` (bottom sheet; returns a Promise), and on top of it `actions()`, `confirmSheet()` and `formSheet()`. Escape or a backdrop tap closes the top sheet. Use these, never `alert/confirm/prompt`.
- `toast(msg)` for brief feedback.
- Charts are hand-built SVG strings (`drawHistoryChart`, `drawScatterChart`, scale helpers `niceScale`/`tightScale`), redrawn on width change. No chart library.
- Swipe-to-reveal on `.ex` rows uses pointer events with horizontal/vertical intent detection and a capture-phase "tap shield". It's fiddly, so test on a touch device or emulator after touching it.

### Display conventions
- A set is written `reps ⋅ weight`. Repeated back-to-back sets compress to `3⨉ 10 ⋅ 100` (`fmtSet`, `fmtSets`). Spaces inside a set are U+202F (narrow no-break, the `NB` constant), so lines break only after commas. Keep using `NB`.
- Weight rounding: kg to whole numbers, lb to 0.1 (`roundW`). Lengths: in to 2 decimals, cm to 1 (`numM`).
- Dates are formatted with `en-US` locale strings (`fmtDate`, `fmtDateLong`).
- Colors: weight is orange (`--weight`), reps are blue (`--reps`). Use the CSS variables, and check light **and** dark mode. Respect `env(safe-area-inset-*)` for anything fixed to an edge.
- Number inputs are `type="text"` with `inputmode` (numeric/decimal; set entry is always decimal) so mobile keyboards stay compact and commas are accepted as decimal points.

### Service worker (`sw.js`)
- It caches only `index.html` (cache `workout-v1`). Navigations are served cache-first, then the cache refreshes in the background.
- Update detection **compares the page text**: if a refetched `index.html` differs from the cached copy, it stores a flag. The page sends `{type:'check'}` at launch and on return to the foreground (throttled to once per 30 s), and shows `#update-bar` when the worker replies `update-ready`. **You don't need to bump a version for app changes**; any edit to `index.html` triggers the prompt. Change the `CACHE` name only if the caching strategy itself changes (old caches are deleted on activate).
- Paths are resolved against `registration.scope`, so the app works from a subfolder (e.g. `/workout/`). Keep URLs relative.
- The SW registers only over http(s). Opening the file directly via `file://` works but has no offline support or update logic.

## Working on it

- **Run locally:** `python3 -m http.server 8000` in this folder, then open `http://localhost:8000/`. Use the browser's device emulation at phone width (~375–430px), with touch enabled for swipe. During development, use DevTools → Application to bypass or unregister the service worker, or you'll be served the cached page.
- **Test data:** "Use a sample set" on the Exercises tab, or seed `wt.*` keys from the console and reload. Clear test data with "Erase all data…" (it removes only `wt.*` keys).
- **Check manually** (there are no automated tests): start/resume a workout; enter sets in both units and toggle lb/kg; add/remove sets; swipe-delete and restore an exercise; notes; log a past day; weekly and monthly schedules; History (both charts) and Body (BMI, body fat for each sex); both CSV exports; light/dark mode; no console errors.
- Keep the existing code style: `'use strict'`, terse helpers, `const` arrow functions, template-literal HTML, a short `/** */` comment explaining the *why* of anything non-obvious, and the section banners.
- Keep user-facing copy short and in the existing voice. Destructive actions always confirm with a danger-styled `confirmSheet` that says what will be lost.
- Git: remote `origin` is `github.com/kirked/workout`. Commit messages are short, lowercase and imperative ("add body measurements"). Don't commit or push unless asked.
