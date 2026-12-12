# AGENTS.md — budget-ingest-app

Model-neutral editing instructions for this repo. Applies to any coding
assistant (Claude, Codex, or otherwise). Read [`README.md`](README.md)
first for architecture/data-model/known-limitations; this file is the
rules for safely changing the code.

## Invariants — do not break these without understanding why they exist

All of this is implemented in `index.html`; search for the function name
to find it.

1. **Every write goes through `saveLocal()` + `FB.scheduleWrite()`.** Don't
   mutate `STATE` and skip either one - that desyncs the UI, local storage,
   and Firebase from each other, same rule every other app in this family
   follows.
2. **Never call `FB`'s internal write function (`_doWrite`) directly from a
   UI handler.** `scheduleWrite()` debounces (300ms) so rapid edits coalesce
   into one write.
3. **Firebase reads must go through `_fbArr()`** before being used as
   arrays. Originally a Realtime Database quirk (it silently turned JS
   arrays into numeric-keyed objects on write) - RTDB was fully retired
   from this app 2026-12-12, so this is now mostly a defensive no-op
   (Firestore stores real arrays), but kept in place rather than stripped,
   in case any data written before the migration still needs it.
4. **The `savedAt` guard (`_lastSavedAt`) stops a device from echoing its
   own write back to itself.** Don't remove it when touching the sync
   listener.
5. **Firebase is additive, never required.** The app must still render and
   be usable (from `localStorage` alone) if the Firebase SDK fails to load
   or the network is down.
6. **Any change to the shape of `STATE.pull` or its `transactions`/
   `balances` entries** requires, together, in the same change:
   - Bump `SCHEMA_VERSION` by 1.
   - Update `_normalize()` in the FB module so older saved data gets the
     new field defaulted sanely instead of dropped or crashing.
   - Update the version-history note near the top of `index.html`'s script
     block.
   This is what makes `showStaleBlock()` work - a client behind the saved
   schema version gets blocked from editing instead of silently
   overwriting newer data. Skipping the bump is the one mistake that
   causes real, hard-to-notice data loss.
7. **The update-check banner (the `UPDATE CHECK` block near the end of the
   script) must stay present.** Ported from `ignite-trip-app`/
   `missionbudget01` - keeps a phone that's "Added to Home Screen" from
   missing a new push for days. If you ever remove or change it, do the
   same in those two repos (they're meant to stay in sync on this one
   feature) and update `missionbudget01/build/build_budget_tracker.js`'s
   build-time check if it also checks this repo somehow (it doesn't today
   - each repo's check only covers its own template).
8. **Categorization logic (`categorize()`, `normalizeDesc()`) must stay a
   faithful port of the Excel pipeline's own logic**
   (`normalize_lib.js` + `dedupAndCategorize()` in
   `_budget_ingest_analysis/handoff_v26_build_writeplan.js` and its
   predecessors - a separate repo, not this one). If that pipeline's
   categorization rules change, port the change here too, or this app and
   the Excel pipeline will categorize the same transaction differently.
9. **No cross-pull dedup logic belongs in this app** - see README's "What
   this app does and doesn't do." Adding it here would duplicate (and risk
   diverging from) the dedup already proven correct in the Excel pipeline.
   If duplicate-across-pulls ever becomes a real problem, that's a
   `_budget_ingest_analysis/AUTOMATION_ROADMAP.md` design discussion
   (a "known transactions" ledger, most likely), not a quick patch here.
10. **The `FS` (Firestore) module, added 2026-12-06, is additive - never
    make it required.** Every call site checks `typeof FS!=='undefined'`
    first, and every Firestore call inside the module is wrapped so a
    failure is swallowed, never thrown. The app must keep working (CSV
    upload alone, exactly as before this module existed) if Firestore is
    slow, unreachable, or its SDK script fails to load. See README's
    "Firestore collections" section for what each function does.
11. **`FIREBASE_CONFIG` is shared between `FB` (the staged-pull sync
    module) and `FS` (categoryReference/transactions).** Both are
    Firestore-backed as of the 2026-12-12 RTDB retirement. Don't fork a
    second copy of the config object - both modules call
    `firebase.apps.length ? firebase.app() : firebase.initializeApp(FIREBASE_CONFIG)`
    so only one `initializeApp()` call ever actually runs, whichever
    module's `init()` happens to run first.
12. **`budgetLines`/`budgetBaseline` are reserved in `firestore.rules` but
    this app does not write to them.** Don't add that here without reading
    `PROJECT_STATUS.md`'s 2026-12-06 entry first - those collections are
    meant to be populated by the Excel-side reconciliation build script,
    a decision made deliberately, not an oversight.

## Workflow

- **Discuss → edit → test → push.** Same pattern as `ignite-trip-app`.
- The `gh` CLI is installed and authenticated on this machine (as of
  2026-11-16) - `gh repo create <name> --public --source=. --push` and
  `gh api .../pages` cover creating a new repo and enabling Pages in one
  step, no GitHub Desktop GUI needed anymore. Routine pushes to an
  already-published repo work fine from a terminal either way (Git
  Credential Manager, same as every other app here).
- **Never commit `archive_reference_full.csv` or any real transaction/
  balance data into this repo.** This repo is (or will be) public. The app
  is designed around Chris uploading the reference file fresh each
  session specifically so it never needs to live here - don't "simplify"
  that by bundling a copy in, even temporarily.

## Hosting (see README.md's "Published, live" for the full history)

As of 2026-12-06 this app is hosted at both `budget-ingest-app.web.app`
(Firebase Hosting, a second site within the shared `mcdonald-budget-01`
project, now the official platform - `firebase deploy --only hosting
--project mcdonald-budget-01` after any code change) and
`servicemac74.github.io/budget-ingest-app` (GitHub Pages, kept live at
Chris's request during the migration, auto-redeploys from `git push`).
The AGENTS.md/README.md pair from before this change is archived
unchanged, in this same folder, at
`AGENTS.archived-pre-firebase-hosting-2026-12-06.md` /
`README.archived-pre-firebase-hosting-2026-12-06.md` - don't follow it
for hosting; it describes a phase that has ended.

## What's out of scope here

- The Excel reconciliation pipeline this app feeds - that's
  `_budget_ingest_analysis`, a separate project/repo structure entirely.
- The bill-tracker dashboard (`missionbudget01`) - a different app, same
  Firebase project, different path. Don't assume code here applies there
  or vice versa without checking.
- Building the actual "known transactions" dedup ledger - still not
  built, still a `_budget_ingest_analysis/AUTOMATION_ROADMAP.md` design
  discussion if it's ever needed (see invariant 9 above).
- **Wiring Claude's build scripts to read from this app's Firebase
  output is built, but on the other side of the fence** -
  `_budget_ingest_analysis/read_ingest_pull.js` and
  `reconcile_balances.js` (built 2026-11-16), not anything in this repo.
  Both are unit-tested but haven't yet been exercised inside a real
  `handoff_vNN` build, since no real pull has gone through this app yet.
