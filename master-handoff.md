# Master hand-off — cross-project state (all projects)

App-Docs (this folder) is the single home for cross-project
docs (Patrick's decision, #71). **The Reminder Engine's picture and
document no longer live here** — they moved to
`Projects/Reminder Engine/docs` at Reminder Engine 1, which is now that
project's home. It is a git repo; Patrick makes
every commit. Keep this file to four things only: the projects
and their folders, one line of status each, what is true across
them all, and the loose ends belonging to no single project.
Session history lives in the projects' own history files.
This file is brought current at every session's docs refresh and
is never left to lag — a project's own docs hold the detail, and
this one holds where everything stands (Patrick, Y-15).

## The projects

1. **Mystery Tracker — web** — live at elyfont.com, Beta. Folder:
   `Projects/MysteryTracker`. Status: ARCHIVED (Y-1, 2026-08-07) — the
   finished archive of the old web app, opened only when something
   needs tracing. The Beta site stays as it is until the rebuilt web
   page replaces it.
2. **Mystery Clues Track Sheet — mobile, App Store, FREE — and the
   rebuild's home.** Folder: `Projects/MysteryCluesTracker`. Status:
   LIVE on the App Store since 2026-08-06, with the Y-chain rebuild
   whole at 179 tests; at Y-52 (2026-10-11) iPhone version 1.1 (3)
   is on the phone and Waiting for Review, and the Android load is
   next.
3. **Daily Reminders — iPhone and Android** — Alpha.
   Folder: `Projects/elderlyassistant`. Earlier names were A Place To
   Remember and My Reminders. Status: version 1.1.0, build 128, is on
   the App Store. Expo 57 is on the phone as build 137; then 58. Options plug-in is built, all five steps (190-new), Flexible is saved as a switch, and the docs' wording has caught up; the seven shortcuts a check of the option work found are fixed, with one options list per kind; the date words and a month's length are each kept in one place, and If it is missed takes its short while from the kinds' table (193-new); a code analysis is under way, its findings in `docs/code-analysis.md`: part one, the engine and its 44 test files, is read (195-new), with 38 findings; the engine's fixes go in Patrick's order: step 1, the leftovers, findings 15 to 22 (197-new), step 2, one home for dates and times in `constants/dates.ts` with question D built (198-new), and step 3, the saved day in one fixed form with questions A and C (201-new), are done, on the Mac only; the age is out of Birthdays; the Time zone option is dropped (199-new); Patrick's standing ruling: do not worry about past saves (201-new); the 12-hour clock on the log lines is decided, not built; step 4, the rules written in several places, has its first three pieces built on the Mac, findings 7, 8, 5 and 6 (202-new), with snooze and delay kept as two words; the Timer is to come out and every early reminder is to get only OK, both decided, not built; finding 4, a snooze judged once for every kind, is built on the Mac and approved by Patrick (203-new); a Snooze, by minutes, ends at midnight and a Delay, by days, stands, each named by its word, and Appointments have no Snooze, both Patrick's rulings, built on the Mac (204-new) and accepted by Patrick (205-new); Patrick's standing ruling: Bucket List is not a reminder (205-new); finding 9, one missed-line length for each kind, is built on the Mac and accepted by Patrick (205-new); finding 10, with two faults on flexible Weeklies found by running the engine, is built on the Mac, and Patrick said it is not to be gone over again; marking it accepted waits for his word (208-new); 750 tests pass; the two design documents share about twenty drifted passages, and the build sheet for their merge into one home each is complete, every edit word for word and tested on copies, not yet applied: the next sitting applies it, from `docs-ref/build-sheets/build-sheet-one-home-design-docs.md`, and reads nothing else (208-new); then findings 12, 13 and 14; what the next sitting picks up is at the top of "What is open" in `docs/handoff.md`. The Options redesign, holidays included, designed in
   `docs/options.md`, is built through Step 6 and is not on the phone
   yet. Step 7, the User's Guide, goes with the guide rewrite.
   The detail is in that project's `docs/handoff.md`.
4. **Students-Assistant — iPhone and web** — Alpha, and it is on his
   phone. Folder: `Projects/Students-Assistant`. Status: Patrick said
   on 2026-09-22 that it is going away. Its last recorded working state
   remains SA-21: the new reminder engine is in, 61 of 61 tests pass,
   and `tsc` is silent.
5. **Memory — web** — DROPPED (#72). elyfont.com gets a pointer to the
   App Store listing only.
6. **The Reminder Engine — retired historical baseline, not an app.**
   Folder: `Projects/Reminder Engine`, with a space. Status: retired at
   Reminder Engine 4 (2026-08-28). It preserves the original shared
   reasoning, drawing, inventory, and build sheet. Memory moved on in
   its own live design, and Students-Assistant is going away, so the
   folder is not brought current as a second copy.
7. **stray apps** — not a running app. Folder: `Projects/stray apps`,
   with a space. Status: #76-new (2026-09-06). Source copies of
   Memory's Timer Alerts, Vault, Shopping List, and Memory Test page
   files. Shopping List is now also its own app.
8. **Shopping List — iPhone.** Folder: `Projects/shopping`. Status:
   4-Shopping (2026-09-24). Apple accepted it; Pending Developer
   Release. TestFlight on the phone has Build 2, cart badge.
   Badge: Shopping.
9. **Clues Tracker Sheet — new, not on a store.** Folder:
   `Projects/CluesTrackerSheet`. Status: CTS-12 (2026-10-26).
   The work is the web version. Test Spec §§1–2 exist under
   `docs-ref/`; §3 not started. elyfont.com DNS is on Cloudflare
   Free; site still from `WWhiteWolf/mystery-tracker` GitHub
   Pages. Network Solutions hosting/Secure Xpress cancelled.
   elyfont.com is registered with Network Solutions, reached through
   Domain.com with the same sign-in (two doors, one front room), paid
   through 2029-05-22 (registry lookup, 171-new). The Hosting Shared
   plan expired on purpose; its renewal emails are sales mail.
   Cloudflare Access for per-app login is mid-setup: zone was
   still Pending for the Access Domain dropdown; One-time PIN
   missing from Add IdP list in the UI; no custom passcode IdP.
   Guide left-to-right turn-order line still stale. Repository
   `WWhiteWolf/CluesTrackerSheet`, public.
10. **Night Vitals — new, not on a store.** Folder:
    `Projects/NightVitals`. Status: Night Vitals -3
    (2026-11-01). Store name Night Vitals accepted in App Store
    Connect; Bundle ID `com.molliedog.nightvitals`; Prepare for
    Submission. Docs desk and `docs/design-spec.md` written; no
    app code yet. November 1 export in Downloads is the phone and
    watch sample; record shape in `docs-ref/health-record.md`.
    First build still ahead: Apple Health only, stacked raw
    waveforms. O2Ring sample CSVs still in `Projects/Health`.
11. **Buzzards Bay Phantom — fiction, not an app.** Folder:
    `Writing/Buzzards-Bay-Phantom`. The `Writing` tree sits
    beside `Projects`, at `/Users/patsmactop/Writing`, and is
    not inside it. Status: Phantmom-14 closed (2026-11-01).
    The story is done. Chapters 1 through 14 are locked. The
    title stays Buzzards Bay Phantom. Read
    `Buzzards Bay Phantom.docx`. Page numbers are on that
    file. The title page is page 1. Detail is in
    `Writing/handoff.md`.

## True across them all

- **Where the session rules live, settled at Y-18.** The conduct
  rules are `Projects/CLAUDE.md`, at the root of the parent folder.
  That location is the whole point: a `CLAUDE.md` arrives on its own
  only when it sits at the root of a *connected* folder, and the old
  `App-Docs/CLAUDE.md` sat a level below and so never did. Each
  project keeps its own `CLAUDE.md` for its own laws, and none of
  them is duplicated at the root. `App-Docs/CLAUDE.md` is deleted.
  The `Projects` root is a git repository of its own, added at the
  end of Y-18 so the rules file keeps a version history.
  `Projects/.gitignore` lists all five project folders, each already
  a repository, so   the root one tracks only the loose files at its
  own level and never nests.
- **Patrick is one person, not a team** (Patrick, #66-new). He works
  alone. He makes the rules. Stop responding to him as subject to the
  rules, and stop telling him about the rules he already knows
  (Patrick, #136-new). Rule 27 of `Projects/CLAUDE.md`. Do the work.
  Leave the rules out of the replies.
- **The root folder and its repository have different names
  (Patrick, SA-5).** The folder on the Mac is `Projects` and always
  will be, because both rules files, the session-opening procedure
  and every hand-off name it. Its repository on GitHub is
  `Build-root`, private, published at SA-5. Patrick chose that name
  because placeholders already named "Projects" sat in the account
  and had confused him once; the name says the place rather than the
  contents, since the repository holds only `CLAUDE.md`, the
  `.gitignore` and the few loose files at the root level. Nothing
  requires the two names to match.
- **Every project now has a remote (SA-5).** `Build-root` and
  `Students-Assistant` were the two without one, so until that
  afternoon their whole history existed only on Patrick's MacBook
  Air. Both are private. `Students-Assistant` could not be published
  from VS Code because an empty placeholder of that name already
  existed on GitHub, so it was connected to that placeholder from the
  terminal instead — thirty-one objects, `main` tracking
  `origin/main`.
- **Rule 22 no longer names Patrick's usage percentage (Patrick,
  Y-42).** Its closing sentence — "Patrick reports his usage
  percentage at checkpoints; fold it into stop-or-continue advice" —
  was struck from `Projects/CLAUDE.md`. His usage is a budget meter
  and not a quality one, and it is not the gauge for whether Claude's
  checking is thinning. He was sure the old meter goes, said he is not
  yet sure what replaces it, and asked for no placeholder. The rest of
  rule 22 stands untouched.
- **Rule 1 no longer tells Claude to report when a rules file did not
  arrive on its own (Patrick, #21-new).** Its closing sentence — "If a
  rules file did not arrive on its own, say so plainly before the
  status report instead of covering the gap quietly (SA-20)" — was
  struck from `Projects/CLAUDE.md`. The session had opened with exactly
  that report and it was false: both files had arrived and were in
  front of Claude from the first moment. Patrick said the same false
  sentence has appeared a dozen times in Students-Assistant, and his
  own argument closed it — reading a file by hand and having it arrive
  amount to the same thing once it is read, and how the file got there
  is plumbing he never asked to be kept posted on. The rule's own
  defence does not survive that: in a session where Claude never thinks
  to read the file it also never thinks to report, so the warning can
  only fire in sessions where nothing is wrong, and a warning that
  fires at random teaches him to stop reading it. **The two folder asks
  and the reasoning behind them stand unchanged** — the asks are what
  make the files arrive, and only the reporting went.
- **The opening asks for two folders, not one (Y-18, overturning
  MT#5).** The parent `Projects` folder first, then the folder of the
  session's goal, so that project's own `CLAUDE.md` arrives on its
  own as well. The first connection has to come from Patrick's opener
  note, since nothing is connected before it. His opener now needs
  only the two folders and the chain name and goal.
- The chains: bare numbers or "MCTS" are the old shared chain,
  "#nn-new" is Memory, "MT#nn" is Mystery Tracker. "Y-n" (no
  "#" before numbers) is the converged Mystery rebuild, begun
  Y-1 (2026-08-07); the MT and MCTS chains are closed as
  history. "SA-n" is Students-Assistant, begun SA-1
  (2026-08-19). "CTS" is Clues Tracker Sheet, folder
  `Projects/CluesTrackerSheet`, named by Patrick on 2026-10-13.
  "Phantmom-n" is Buzzards Bay Phantom, folder
  `Writing/Buzzards-Bay-Phantom`. Phantmom-14 closed
  2026-11-01. The story is done.
  No old reference is ever edited.
- The build-and-test commit rhythm: the code commit comes
  before the build, the docs commit after the device test — so
  at a session start the code should be committed but the docs
  may lag. If the docs say "awaiting test," ask how it went.
- `Publishing-Strategy.docx` is the north star for
  publishing/business sessions. It is updated only when
  something moves the strategy (Patrick, #146) — not at the
  routine refresh.
- At session end: the docs refresh gets its own rule-8 go,
  every time. Claude drafts nothing at session end — no opener
  note and no commit texts; Patrick writes his own (Y-1).
- At session end, always ask Patrick whether he wants the
  project's pending list updated (Patrick, MT#7) — pending goes
  stale on major decisions and new docs files, not just code
  changes. If yes: header line first. The pending.docx reading
  copies were retired at Y-1, and that retirement no longer covers
  Memory or Mystery. **Settled at Y-22, and changed at Y-53:**
  Mystery's list was `docs/pending.rtf`, so the large type traveled
  inside the file. At Y-53 Patrick chose Memory's way. The source
  kept current is `docs/pending.md`. The copy he reads is
  `docs/pending.docx`, made by `docs/make-pending-docx.py` when he
  asks, proved word for word, and never hand-edited. The rtf is
  retired and not kept current.

  **Memory uses the same pair, at Patrick's word (#31-new).** Its
  reading copy is `docs/pending.docx`. The rtf that replaced an
  earlier Word copy at #12-new is retired to history. It is generated
  by `docs/make-pending-docx.py`, which proves it matches the txt
  word for word. **Memory's changed at #152-new:** the txt is
  Claude's, kept current as things happen, and the Word copy is made
  at the close of each session. Memory's own source list is still
  `docs/pending.txt`.

  **His ruling behind that is general and worth carrying: write the
  condition, not the ceremony.** A rule saying what to perform does
  the work whether or not it is needed and fails silently the once it
  is skipped. A rule saying what must be true can be checked.

- **Sessions can run in Cursor as well as the Claude app (#30-new).**
  Cursor has the assistant built into the editor and the model is
  chosen per chat from the picker beside the message box, so one chat
  can be Claude and the next one Grok. The two folder asks and
  everything else in the opening procedure are unchanged. The detail,
  including which model suits which kind of work and how the two
  billing pools differ, is in `Projects/My-Tools-and-Extensions.md`.

## Loose ends belonging to no single project

- The Cowork "Projects" feature: explored, then parked; an
  accidental "App-Docs" project sits harmless in the panel, and
  whether a chat inside a project can connect a second folder
  is untested.
- elyfont.com home page: add a Mystery Clues Track Sheet card
  linking privacy-policy.html and support.html — both pages
  live, unlinked (deferred by Patrick, #130).
- The 266-step web test procedure as a tickable web page
  remains a liked idea.
- **This file was trimmed back to the four things its own header
  names** (Reminder Engine 3, 2026-08-28), from 3,003 lines to its
  present length. The check came first: every session named in the
  Mystery Clues, Memory and Students-Assistant entries was confirmed
  to have its own section in that project's build history before a
  line was cut. Two known gaps are recorded rather than lost —
  Memory's #14-new and #15-new have no build-history sections and
  live in `elderlyassistant/docs/reminder-rebuild.md`, and the App
  Store go-live date of 2026-08-06 lives in
  `MysteryCluesTracker/docs-ref/ROADMAP.md`. The pointers to each
  project's own CLAUDE.md and reads were dropped from the entries at
  Patrick's ruling.
