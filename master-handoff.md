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
   Remember and My Reminders. Status at 283-new (2026-12-30): version
   1.1.0, build 128, is on the App Store; build 155, from the Expo 58 set, is
   on his phone, and it carries the piece bringing Home and Chalendar to the
   one header, at one height and in one band, to try, the fix for the
   Home badges that would not slide after Edit Home Screen, which he tried
   and said works, and the sending of the App's log from Feedback, which he
   tried on 2026-12-30. The test set went on
   through Replace on 2026-12-22 and did as designed, with Replace and
   Merge. The Clock tests, in the test clock build, a second app named
   Reminders Test whose clock he sets, were run on 2026-12-26 from that
   project's `docs/clock-tests.md`: all matched, and he deleted Reminders
   Test from his phone. Its build is let in at Apple with an App Store
   Connect team key because the tool's Apple ID sign-in has been broken
   since 2026-12-23. One fault was found in it: Save in the Test Clock
   window sets the clock, but the row on Settings keeps its old words until
   Settings is opened fresh; its fix is not written. The tests that need an
   alert to arrive use Merge files of test reminders, made by the Mac script
   for the moment he will tap Merge, his real reminders kept. File A was run
   on 2026-12-26 and file B on 2026-12-27, from `docs/merge-tests.md`, and
   everything he tried matched; file C is not run, the Clock tests having
   shown nearly all of it, and its two leftovers were made by hand. The last
   four test reminders were run on the morning of 2026-12-28 and everything
   matched, which finishes the files; no test reminder is left on his
   phone. Every line to try on his list was then held against
   the tests, the same day: what a test had shown, and nine lines he verified
   on his phone himself, came off, so Built & To Be Tested holds only what
   is still his to try or to say he has. His decision of 2026-12-27: Delay 1
   Month is to go by the date, not by 30 days; it is not written. A new feature, a
   means of sending the App's log to him, is in build 155: a button on
   Feedback opens a
   letter in the phone's own Mail holding the form's answers, with one file
   attached that holds the whole App's log, the reminders and the settings as
   they stand, and the app and phone details, names and typed notes X-ed
   out; a link in the Feedback pop-up opens the User's Guide at a new section
   on it; and a plain message points to the Guide when Mail is not set up.
   He sent one on 2026-12-30, and its file was held on the Mac against a
   backup of the same morning: no name or note is in it and every reminder is
   whole; what is left to try is on his list. His design of 2026-12-30: New
   and Edit are finished before anything else, the ordinary practice for a
   page that must be finished first. Leaving with a change not saved brings a
   pop-up of Leave or Save, and nothing else covers the page, a tap on an
   alert included. At 283-new it was written on the Mac at his go, all but
   the New Year notice waiting: the pop-up offers Leave and Save, a tap on
   an alert does nothing while New or Edit is open and the alert stays on
   the phone's list, and a New or Edit open when the free month ends keeps
   its Save, the payment pop-up waiting until it is closed. The same day the
   five Expo parts that were one small step behind the 58 set were brought
   up to date. The Mac tests pass and Expo's bundling of the app for the
   iPhone passes; none of it is in a build or on a phone. His decision of
   2026-12-30, not written: the free month ends at midnight, never in the
   middle of a day, with the payment pop-up at the first opening after it
   and a warning one day before. At 280-new the design document was
   held against the code, part by part, and 21 differences were found. At
   281-new that work was checked against his rule and the design document
   was brought in line with the app, with no code changed; what is left of
   it is in that project's `docs/handoff.md`. Every build sent to the App
   Store was found to write backup version 3, the one the app takes. A Mac test now fails when the Guide in the app and the Guide
   document differ. He
   writes the updated User's Guide himself, with an overview and links. Still
   his: the words written after he agreed to the drafts. Found on 2026-12-29: the Daily Reminders store page says "Data
   Not Collected" and links to the Mystery Clues Track Sheet privacy page,
   which covers that app only; a privacy page for Daily Reminders is drafted
   in that project's `docs/connect-submit.md`, not approved and not on the
   site. Noted on 2026-12-27: Calendar is to show the holidays that are in play, not designed, and
   whether an Appointment keeps the Holidays option is his to think over. One
   build sheet is
   one session, at his word. His decisions:
   the testing is done once, on the finished app; and the large changes, the
   User's Guide rewrite and the medicines log, are set aside for now. The
   pending list is his tracking list and is kept in his plain words. The App Store page still names the
   Bucket List; the list for the next store upload is in that project's
   `docs/connect-submit.md`. The detail is in its `docs/handoff.md`, and the
   test count in its `docs/testing.md`.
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
   Cloudflare Access for per-app login is not set up, and no
   Access application exists: one covering the whole site with no
   policy, made after CTS-12, sent every visitor to a sign-in page,
   the privacy and support pages included, and he deleted it on
   2026-12-29, so the site is open again. His Cloudflare account is
   reached through the Apple button on its sign-in page.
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
- **Rules by kind of work are on trial.** The plan is
  `App-Docs/rules-by-kind-of-work.md`. The four rules files are in
  `App-Docs/rules/`, and the trigger lines are at the end of rule 8 of
  `Projects/CLAUDE.md`. The old copies of each rule stay where they
  are until Patrick is satisfied the trial has proved itself.
  In its first full use the files gave the right yardstick, but what
  depended on Claude remembering slipped: the closing check, and naming
  the rules in each go. A piece's report now ends with "What the closing
  check found", so a skipped check shows.
  Each rules file now opens with Patrick's line "I am in no hurry. I work
  alone. Be thorough. No shortcuts.", on trial to see whether it cuts the
  shortcuts he still finds when he asks at the end of a piece.
- **How Claude reports in the chat is one rule, rule 19 of
  `Projects/CLAUDE.md`.** It stays in the root file rather than a rules
  file, because it applies to every reply and that file always arrives.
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
  every time. Claude drafts no opener note; Patrick writes his
  own. Claude drafts the commit texts at the close, when Patrick
  asks for them.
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
