# Workout Tracker: Handoff

_Last updated: 2026-12-07_

## What this is
"Progressive" is a single-file PWA-style workout tracker (`index.html`, no build step, no backend).
All data lives in the browser's `localStorage` on the phone (keys `plt_history_v1`, `plt_active_v1`,
`plt_prefs_v1`, `plt_templates_v1`). Backups are JSON exports, saved by hand to Google Drive
as `workout-backup-YYYY-MM-DD.json`.

## Repo / branches
- Repo: `RJGalloway/workout-tracker`
- `main`: v2 (backup/restore + templates)
- `claude/serene-goodall-b8mknj`: **new features below, pushed but NOT merged to main yet**

## Done this session (on `claude/serene-goodall-b8mknj`)
1. **Swap machine**: an "⇄ Swap machine" chip on every exercise card.
   - Lists comparable **machines** in the gym and **free weight / cable** alternatives, grouped by movement
     (catalog `SWAPS` in the `//<pure>` block of `index.html`). Also pulls matching names from history.
   - Text box to type any substitute.
   - Sets already checked off stay on the original. Remaining sets move to the substitute, prefilled
     from the substitute's own last session. With no history, the load carries over machine→machine
     only (free weights start at 0). Card shows "swapped in for X". History stores `subFor`. Undo toast.
   - **To verify at the gym:** three machine names were inferred, not confirmed:
     `NewTech Pec Fly`, `Hammer Strength Pec Fly`, `Panatta Pec Deck`. Fix the names in `SWAPS` to match the plates.
2. **Units: lb default, per-machine kg**
   - "lb → kg" chip per exercise converts that exercise's sets and remembers kg for that machine
     (`PREFS.units`, keyed by normalized name).
   - Old history has no unit field and is treated as **lb** (e.g. 66 lb shows as 30 kg on a kg machine).
   - Imports with no unit = lb, converted to the machine's remembered unit. Markdown accepts `@ 30 kg`
     or `unit: kg`. JSON accepts `"unit": "kg"`.
   - Volume, the e1RM/progress chart and the plate calculator stay in lb. Plates are hidden for kg exercises.
3. Add-exercise modal: autocomplete from history plus the gym catalog, and an lb/kg selector.

Tested: unit tests on the pure helpers (Node), plus a headless-Chromium run of a real workout covering swap,
kg toggle, finish and the remembered unit. No console errors.

## Open decisions / next steps
1. **Merge `claude/serene-goodall-b8mknj` → `main`?** (awaiting the user's OK)
2. **Hosting, decided: Cloudflare, not Tailscale.** Reason: no VPN needed on the phone at the gym, and
   Seer is already on Cloudflare.
   - Plan: **Cloudflare Pages** connected to this GitHub repo (auto-deploy on push).
     Build command: _(blank)_. Output dir: `/`. Production branch: `main` (after the merge).
   - Custom domain: `workout.<domain>`. **Domain not yet given by the user.**
   - Lock down with **Cloudflare Access** (Zero Trust → Access → Applications → Self-hosted → that
     hostname → Allow: user's email only, One-time PIN or Google login).
   - Progress: user was logged in to the Cloudflare dashboard, about to do Workers & Pages → Create →
     Pages → Connect to Git.
   - ⚠️ **Before switching URLs: Export a backup from the History tab at the old URL, then
     import it at the new URL.** localStorage is per-origin, so the new URL starts empty.
   - The current hosting location of the app was never confirmed (the earlier handoff doc the user
     mentioned wasn't found in the repo, Drive or Gmail).
3. **Seer (behind Cloudflare Tunnel): security checklist, not yet verified**
   - [ ] Private/incognito window → the Seer URL must show the **Cloudflare Access** login, not Seer's own login.
         If it shows Seer's login, add an Access application for that hostname (allow specific emails only).
   - [ ] No router port forwards (tunnel needs none). Remove any forward for 5055 or other services.
   - [ ] Only Seer is published. Sonarr/Radarr/Prowlarr etc. must not have public hostnames.
   - [ ] Optional WAF: block non-US countries, rate-limit login.
   - [ ] Keep Seer updated. Disable new-account sign-up if it's family-only.

## Why the last session got stuck
It ran as a **cloud** session. Claude in Chrome only works when the session can reach the user's computer.
`list_computer_folders` returned **no shared folders**, so it couldn't attach.
Fix: Claude desktop app → Settings → Claude Code → Remote Control → turn it on **and add a folder**
(not home, hidden or `~/Library`), keep the app open. Or start a **local** Claude Code session from the
desktop app, which can use Chrome directly.

## Prompt for the next session
> Read `HANDOFF.md` on branch `claude/serene-goodall-b8mknj` of RJGalloway/workout-tracker.
> Use Claude in Chrome. I'm logged in to Cloudflare. Merge the branch to main, set up Cloudflare Pages +
> Access for the workout app at workout.<my domain>, then audit Seer's Cloudflare setup against the checklist.
