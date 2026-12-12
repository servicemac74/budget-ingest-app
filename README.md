# budget-ingest-app

A single-page tool for ingesting Chris's raw bank-portal exports (one file
per account - BoA, Delta, Ameris), auto-categorizing transactions, and
letting Chris review/categorize anything the automatic matching couldn't
resolve - the mobile front end for Phase 2 of the budget automation
roadmap (see **Where things live** below).

If you are an AI coding assistant picking this repo up with no memory of
prior sessions, this file plus [`AGENTS.md`](AGENTS.md) are meant to be
everything you need to work on the app itself. The data contract this app
produces for Claude Code to consume, and the Excel-side reconciliation
pipeline it feeds into, live in a separate project (see below) - this repo
is the app only.

## Architecture

- **One file, no build step.** `index.html` is the entire app: HTML + CSS +
  vanilla JS inline. Same pattern as `ignite-trip-app` and `missionbudget01`
  - see `APP TEMPLATES/family-web-app/TEMPLATE_PROCESS.md` in the vault for
  the reusable process this is built on.
- **One pull at a time, built up from several per-account files, added as
  a batch.** `STATE.pull` holds the in-progress ingestion session - Chris
  selects all of his raw exports at once (multi-file picker), each gets
  auto-detected and queued (`PENDING_FILES`, transient - never saved),
  answers whatever per-file questions come up inline (BoA Joint/Hamly, a
  balance confirmation), then "Add all" merges everything in one pass
  (`mergeAccountDataCore()`, replace-by-account so re-adding an account
  never double-counts). Added 2026-11-27, replacing an earlier one-file-
  at-a-time flow Chris found tedious on a day with a long file list. There's
  no history of past pulls kept in this app - once a pull is marked ready
  and a Claude Code session has built the next handoff from it, "Start
  over" clears it for the next one.
- **Firebase Firestore for sync** - same `mcdonald-budget-01` project
  `missionbudget01`'s dashboard uses, first built 2026-12-06 per
  `APP TEMPLATES/missionbudget01/DESIGN - Firestore schema proposal for
  T1-T2-T3 budget system - 26.12.06.md`. The staged pull itself (the
  working/in-progress session - see `STATE.pull` above) lives at
  `ingestPull/current`. **Realtime Database was fully retired from this
  app 2026-12-12**, at Chris's explicit direction - the old
  `budget/ingest/current` RTDB path is no longer written or read anywhere
  in this app; see **Firestore collections** below for the full current
  set, which now includes the staged pull alongside what was already
  additive (`categoryReference`, `transactions`).
- **Hosting moved from GitHub-Pages-only to GitHub Pages + Firebase
  Hosting on 2026-12-06** - see **Published, live** below for the full
  history and the current official deploy target.

## What this app does and doesn't do

**Does:**
- Parses Chris's raw per-institution bank-portal exports, one file per
  account, added as a batch (select all of them at once, added 2026-11-27)
  - BoA (`parseBoAFile`), Delta (`parseDeltaFile`), Ameris
  (`parseAmerisFile`), ported from the Claude-side
  `_budget_ingest_analysis/parse_raw_bank_exports.js` (validated there
  first against all six of Chris's real files - see that project's
  `AUTOMATION_ROADMAP.md`). BoA excludes pending/not-yet-posted rows;
  Ameris has no balance column at all, so its balance always comes from
  a manual field instead of the file.
- **Auto-detects which account a file belongs to** (added 2026-11-16,
  Chris: "having to make note of which account slows down the process").
  `sniffFileType()` tells BoA/Delta/Ameris apart from the file's own
  header shape; `resolveDeltaAccount()` reads Delta's own "Account Name :"
  line (fully automatic - Delta always says which account it is);
  `resolveAmerisAccount()` reads the last 4 digits Ameris's own filename
  always embeds (`AMERIS_LAST4` lookup, extend it if a new Ameris account
  starts producing files). **BoA is the one exception** - its exports
  carry no account-identifying text or filename pattern at all (checked
  both real files directly), so the app can tell it's a BoA file but not
  which one; it asks a single Joint-or-Hamly question only in that case.
  A "Not right? Choose account manually" link is always available as a
  fallback if detection gets it wrong or can't tell at all.
- Flags when a parsed balance isn't safe to trust automatically - a BoA
  file with pending transactions, or any Ameris file - and asks Chris to
  type the confirmed balance instead of silently applying what the file
  says (same `balanceNeedsConfirmation` contract as the Node-side parser;
  caught a real bug there on BoA Joint before this port even started).
- Auto-categorizes each transaction using the same logic the Excel
  reconciliation pipeline already uses: the Amazon/Kroger-fuel/Kroger-
  McDonald's-ChickfilA-Walmart special cases, then a lookup against
  `archive_reference_full.csv` (Chris selects this file too, each session -
  see **Known limitations**).
- **Re-checks against the reference file if it arrives late** (added
  2026-11-27, after Chris uploaded it *after* adding his account files
  once and everything fell through to low-confidence as a result):
  uploading or re-uploading `archive_reference_full.csv` automatically
  re-runs `categorize()` on anything still unresolved
  (`recategorizeNeedsReview()`) - never touches something already
  resolved or flagged, those are Chris's own decisions. A
  "Re-check unresolved transactions against the reference file" button
  does the same thing on demand, without needing to re-select the file.
- Lets Chris pick a category for anything that didn't match (a dropdown of
  every known sub, or type a new one).
- Lets Chris flag anything - on purpose, or automatically when he types a
  brand-new sub name - as "needs Claude," since a new sub usually means a
  new catalog row decision this app can't make on its own.
- **"Mark ready" no longer blocks on unresolved review items** (added
  2026-11-27, Chris: on a day with a long transaction list he'd rather
  finish the rest directly in the Excel handoff) - clicking it with items
  still unresolved confirms how many and explains they'll go in as
  low-confidence, instead of silently disabling the button until
  everything's done.
- Saves the whole staged pull to Firebase so a Claude Code session can read
  it when asked to build the next handoff.

**Does not do (by design, v1):**
- **Cross-pull dedup.** If the same transaction appears in two overlapping
  bank exports, this app does not know that - it has no memory of what's
  already been ingested in a *previous* pull. That safety net stays with
  the existing Claude-side reconciliation script
  (`dedupAndCategorize()` in `_budget_ingest_analysis/handoff_v26_build_writeplan.js`
  and its predecessors), which already does this correctly against the
  live T1 table. Practical effect: if Chris uploads a CSV that overlaps
  with the last pull, the overlapping rows will show up again as "needs
  review" here - redundant tapping, not a data error, since Claude's own
  build step still dedups correctly either way.
- **The actual reconciliation.** Shape 1/2/3 matching against T2, week-
  rollover, balance-snapshot writing into the real T1 table, building the
  handoff workbook, rebuilding the dashboard, and pushing - all of that
  stays in a Claude Code session, reading this app's staged output instead
  of a raw CSV.

## Data contract (what this app saves to Firebase)

Path: `ingestPull/current` (Firestore) in `mcdonald-budget-01`. Migrated
from the Realtime Database path `budget/ingest/current` 2026-12-12, at
Chris's explicit direction - same shape below, same single-doc,
overwritten-each-time semantics, just a different database technology.

```json
{
  "kind": "budget-ingest",
  "version": 2,
  "savedAt": "...",
  "pull": {
    "pullDate": "2026-11-20",
    "status": "staging | ready",
    "transactions": [
      {"id":"...", "dateStr":"11/20/2026", "serial":0, "description":"...",
       "amount":12.34, "isDebit":true, "account":"...",
       "sub":"...", "main":"...", "logistics":"...", "priority":"...", "schedule":"...",
       "confidence":"high|medium|low|needs-review",
       "resolved":true, "flaggedForClaude":false, "claudeNote":""}
    ],
    "balances": [{"account":"...", "balance":0, "source":"file|manual-confirmed|carry-forward"}],
    "filesAdded": [{"account":"...", "txnCount":0, "balance":0, "source":"...", "addedAt":"..."}]
  }
}
```

`account` values match the Excel pipeline's own `ACCOUNT_NAME` convention
exactly (`boa joint`, `boa hamly`, `delta pay from`, `delta savings`,
`delta money market`, `ameris macs tax`, `ameris macs rox`) - see
`ACCOUNTS` in `index.html`. Keep these in sync if the Excel side ever
renames an account.

A Claude Code session reads this (plain REST GET against the open rules,
no SDK needed - see `read_ingest_pull.js`/`fetch_ingest_pull_snapshot.js`
in `_budget_ingest_analysis`) when asked to build the next handoff, instead
of taking a raw CSV path. See `_budget_ingest_analysis/AUTOMATION_ROADMAP.md`
for the full roadmap this fits into.

## Firestore collections

First build of the design in `APP TEMPLATES/missionbudget01/DESIGN -
Firestore schema proposal for T1-T2-T3 budget system - 26.12.06.md`
(`categoryReference`/`transactions`, 2026-12-06), extended 2026-12-12 to
also carry the staged pull itself (`ingestPull`) once Realtime Database
was fully retired from this app. Rules deployed via `firestore.rules`
(open read/write on these specific collections, no auth).

- **`ingestPull/{docId}`** - the staged pull, single doc `current` (see
  **Data contract** above). This is the working/in-progress session data -
  distinct from `transactions` below, which is the already-committed
  record.
- **`categoryReference/{key}`** - the merchant-lookup rulebook
  (`archive_reference_full.csv`), ported so Chris no longer has to
  re-upload that CSV every session. Loaded into `REF` on page load
  (`FS.loadCategoryReference()`); written back whenever the CSV is
  (re)loaded (`FS.saveCategoryReference()`), so the most recently uploaded
  copy becomes the one every future session starts from. The CSV upload
  still works exactly as before - this is additive, not a replacement, and
  if Firestore is unreachable the app behaves exactly as it did before
  this collection existed.
- **`transactions/{txnId}`** - the T1 port. Written once per pull, when
  "Mark ready for Claude" is clicked (`FS.writeTransactions()`), one doc
  per transaction - `sub`, `origDescription`, `description`, `debit`,
  `credit`, `account`, `date` (Firestore Timestamp), `priority`, `main`,
  `logistics`, `schedule`, `week`, `year` (derived from `date`, never
  stored separately), `sourceRef: 'ingest-app'`, `confidence`, `resolved`,
  `flaggedForClaude`, `claudeNote`, `createdAt`/`updatedAt`. Lets the data
  be reviewed/queried directly in Firestore - the actual reason Chris
  asked for a real database - distinct from `ingestPull` above, which is
  the pre-commit working pull a Claude Code session reads to build the
  handoff.
- **`budgetLines` (T2) / `budgetBaseline` (T3) are reserved in
  `firestore.rules` but NOT written anywhere yet.** Those are populated by
  the Excel-side reconciliation build script
  (`_budget_ingest_analysis/handoff_v30_build_writeplan.js` and its
  predecessors - a separate repo/project, not this one), which this build
  deliberately did not touch - see `PROJECT_STATUS.md`'s 2026-12-06 entry
  for why.

## Known limitations (v2, 2026-11-16)

- **The reference file is uploaded each session, not fetched automatically.**
  `archive_reference_full.csv` isn't committed into this repo (it's
  categorization metadata from the Excel pipeline, kept there, not here) -
  Chris selects it once per session, before or while adding account files.
  Skipping it is fine; everything just lands in "needs your review" instead
  of being auto-categorized. Uploading it after some accounts are already
  added does not retroactively re-categorize those - upload it first.
- **No cross-pull dedup** - see above.
- **No historical "known transactions" bootstrap.** The bank pulls already
  ingested before this app existed (and before the raw-portal-file format
  existed) aren't reflected here in any way - this only matters if a future
  pull overlaps with one of those specific dates, which is unlikely but
  possible.
- **Week boundaries are hardcoded to November 2026** (`WK_BOUNDS` in
  `index.html`), same limitation as the rest of this pipeline. Update when
  this app is used past November.
- **No icons/manifest yet** - "Add to Home Screen" works but without a
  custom icon. Low priority, not blocking.
- **The per-account add flow (file select -> parse -> two-step balance
  confirmation -> merge) was verified live in a browser** against all six
  of Chris's real files, driving the actual click handlers, the day it
  was built (2026-11-16).
- **The auto-detection added the same day (`sniffFileType()` /
  `resolveDeltaAccount()` / `resolveAmerisAccount()`) was verified against
  all six real files too, but only at the function level in Node** - every
  id the UI wiring references was cross-checked against the rendered HTML
  by hand, but the live click-through (file picked -> detection banner ->
  BoA Joint/Hamly buttons -> Add enabled) was not re-verified in an actual
  browser this round. A sandboxed permission check blocked starting a
  local test server twice in a row (once via a raw background process,
  once via the sanctioned `preview_start`/`launch.json` path) for reasons
  that weren't about the code itself - flagged here rather than
  overclaimed; worth a real click-through next time a server can run.
- **The batch-upload flow (2026-11-27) was verified by simulating the
  exact shipped pipeline in Node against all six real files** - detection,
  the BoA Joint/Hamly answers, the balance confirmations, and the final
  batch merge all reproduced the known-good result (121 transactions, all
  7 balances correct). **Not verified live in a browser** - Chris had a
  real pull already in progress in the live app when this was built, and
  a live test would have meant touching that real staged Firebase data
  mid-session, which wasn't worth the risk for a change this well-covered
  by the Node simulation. Worth a real click-through once there's a
  natural gap between pulls.

## Where things live

- This repo: the app's own code and these two docs.
- `_budget_ingest_analysis/AUTOMATION_ROADMAP.md` (separate project, not in
  this repo) - the roadmap this app is Phase 2 of, including the Firebase-
  openness privacy flag that was explicitly accepted before building this.
- `_budget_ingest_analysis/handoff_v26_build_writeplan.js` and its
  predecessors - the Excel reconciliation pipeline this app's output feeds
  into.
- `missionbudget01` - the separate bill-tracker dashboard app (same family-
  web-app pattern, same Firebase project, different path:
  `budget/bills/...`). Not the same app as this one, despite living in the
  same Firebase project.

## Published, live

Public repo: `github.com/servicemac74/budget-ingest-app`. Published
2026-11-16 via the GitHub CLI (`gh repo create --public --source=. --push`,
then `gh api .../pages` to enable Pages) - `gh` is installed and
authenticated on this machine, so a future app in this family no longer
needs the GitHub Desktop GUI steps `TEMPLATE_PROCESS.md` describes;
`gh repo create` covers repo creation + first push in one step, `gh api`
covers Pages.

**Hosting history:** from publishing through 2026-12-06, this app was
hosted exclusively on GitHub Pages at
`https://servicemac74.github.io/budget-ingest-app/`. On 2026-12-06, as
part of a fleet-wide move off GitHub Pages (Chris's call - one unified
hosting system, and getting away from needing public repos just to run
Pages), this app was also deployed to Firebase Hosting, as a second
Hosting *site* within the shared `mcdonald-budget-01` project (this app
has no dedicated Firebase project of its own - it reuses
`mcdonald-budget-01`, same project `ingestPull`/`transactions`/
`categoryReference` live in), at
`https://budget-ingest-app.web.app`. Chris then asked to keep GitHub
Pages live rather than fully cut over, so as of this writing both URLs
serve the app in parallel.

The README/AGENTS.md pair that documented the GitHub-Pages-only era is
preserved unchanged, in this same folder, at
`README.archived-pre-firebase-hosting-2026-12-06.md` /
`AGENTS.archived-pre-firebase-hosting-2026-12-06.md`, for reference only.
**This file and `AGENTS.md` are the current, official instructions** -
don't follow the archived copies for anything hosting-related; they
describe a phase that has ended.

**Current state, going forward:**
- **Firebase Hosting (`https://budget-ingest-app.web.app`) is the
  official live platform.** Every code change should be deployed here:
  `firebase deploy --only hosting --project mcdonald-budget-01` from this
  checkout (the `site: "budget-ingest-app"` field in `firebase.json`
  targets the right site within the shared project). Treat this as a
  required step after any `index.html` change, not optional.
- **GitHub Pages (`https://servicemac74.github.io/budget-ingest-app/`)
  stays live**, at Chris's explicit instruction, kept available during
  the migration period. It continues to auto-redeploy from `git push` to
  `main` as a side effect of normal version control - no separate action
  needed to keep it alive, but it is no longer the platform these
  instructions are written around.
- See `APP TEMPLATES/family-web-app/TEMPLATE_PROCESS.md` in the vault for
  the dual-hosting process shared across the fleet, including the full
  registry of every app's URLs.

Verified live in a real browser (not just a local file): page loads with
0 console errors, Firebase connects and the sync badge shows "synced."
The actual upload-a-CSV flow hasn't been verified through browser
automation (file pickers can't be driven that way) - the categorization
logic itself was validated separately, directly against real data, before
this was ever committed.
