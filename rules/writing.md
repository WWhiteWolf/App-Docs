# Rules for writing documents

I am in no hurry. I work alone. Be thorough. No shortcuts. Do not use an
easier way over the better or best way. If there is any question, check
the options or bring it to me. Do not put the same thing in more than
one place unless it is absolutely necessary. Do not make any edits
without an explicit Go.

## Where a thing goes

- What each document is for, and what goes into it, is in that project's
  own index, `docs/index.md`. A project without one names its files in its
  own `CLAUDE.md`. Before anything is written into a project's documents,
  find its home there. If there is no home, ask Patrick; never invent one.
- An index line says only the file's name, what goes into it, and what
  comes out of it. It carries no history. A file added, retired or renamed
  changes its line at the same time. A stale index is worse than none.
- The handoff holds live work, open questions, and the rulings needed every
  session, and stays under 400 lines. A finished task does not stay in it.
  Nothing is deleted from it until it exists in the history or the design.
- Every session has an entry in the history, written at its close, newest
  on top.

## How it is written

- A decision is written the moment it is made, in that turn, not saved for
  the end.
- Write the condition, not the ceremony: say what must be true, which can
  be checked, rather than what to perform.
- No rule or note is tagged with a name or a session number.
- A choice Claude recommended and Patrick agreed is recorded that way, not
  as his ruling.
- Describe only what is there now. Never explain, or contrast with, a thing
  that was removed or replaced; the reader knows nothing about it.
- A document the code is built from says each rule once, in its home, and
  points to it elsewhere. Any other document may repeat a thing where it
  needs it; why is in `code.md`.
- No old reference is ever edited, such as a past chain name or a past
  history entry.
- In chat, quote a document's own words rather than its line numbers, which
  Patrick cannot see. Code line numbers he can see, and they help.

## Made copies and build sheets

- A document made from another, such as a Word copy or a test document
  built by a script, is never edited by hand. Change the source, make it
  again, and check that the two agree.
- A build sheet is done only when the sitting after it can do the whole
  work from the sheet alone, reading nothing else. It carries the changes
  themselves, word for word, checked before it is called done, for example
  by applying them to test copies. If any reading or deciding is left, say
  so and do not call it done.

## Changes and the close

- Document changes go in whole pieces, one at a time, as code does: see
  `code.md`.
- The end-of-session docs refresh is not pre-approved. It gets its own go
  every time. Each project's `CLAUDE.md` names the files its refresh
  touches.
- Claude may draft the commit texts, in the shape the root `CLAUDE.md`
  gives for them, at the close of a session, when Patrick asks for them.
  Patrick writes his own opener note.
