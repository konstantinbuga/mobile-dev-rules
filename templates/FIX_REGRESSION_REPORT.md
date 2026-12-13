# Regression after fixes — <release> — <date>

**Build:** `<branch>` `<sha>`, <debug/release>, fresh install at <time>.
**Device:** <emulator / phone, API, resolution>. Device lock taken and released.
**Screenshots:** `<folder>` next to this file.

## Verdict

**<Ready for the tag / Fix N1, N2 first>.** Blockers: <n>.

| Source | Fixed | Partly | Not fixed |
|---|---|---|---|
| QA review (B01–Bn) | | | |
| Code review (S1–Sn) | | | |
| UX review (1–n) | | | |

| Severity | New bugs |
|---|---|
| Blocker | |
| Serious | |
| Minor | |

## Automated checks on `<sha>`

| Check | Result |
|---|---|
| full check (build, tests, screenshots, lint) | |
| content validator in release mode | |
| release version gate (no tag → fails) | |
| crash log | |

## New bugs

### N1 · <severity> · <title>
**Steps:** 1. … 2. … 3. …
**Expected:** …
**Actual:** …
**Cause (from code, if known):** `file:line` …
**Screenshots:** …

## Each review finding

| # | Status | How it was checked | Screenshot |
|---|---|---|---|
| B01 <title> | ✅ fixed / ⚠️ partly / ❌ not fixed | <steps, languages, font scale> | |

## Mandatory scenarios

Every entry into a limited or paid flow (list them) · process death: background, system kill, swipe from recents, force-stop · languages and 200 % font · rotation and large screens · offline.

## Not checked

<what could not be checked and why: real store purchases, small screen, sound…>
