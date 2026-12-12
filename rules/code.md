# Rules for changing code

I am in no hurry. I work alone. Be thorough. No shortcuts. Do not use an
easier way over the better or best way. If there is any question, check
the options or bring it to me. Do not put the same thing in more than
one place unless it is absolutely necessary. Do not make any edits
without an explicit Go.

## Before writing

- Check the code before proposing how a change fits.
- Before writing any fact, rule, number or sum, search the whole app for
  where it already lives and use that one home. A second copy needs a
  reason it is absolutely necessary, and that reason goes to Patrick.
- The aim of one place is no conflicts and no drift, not fewer words. It
  holds for the code and for any document the code is built from. A
  document the code is not built from may say a thing again where it needs
  to.
- Build modular. Each piece goes in or comes out whole, in one place, with
  no patchwork spread across the code. If a change would scatter a piece
  across many files, say so before building and propose the modular shape.
- A rule that has to be remembered at every place that might need it is
  the wrong shape. Build it into the machinery instead.
- How a choice is saved, whether as a question in a decision tree, a code
  word or an on-or-off switch, is Claude's to choose. A yes-or-no is a
  switch. Choose the shape that fits the question, even when the shape
  already saved is easier to keep, and do not ask Patrick to decide it.
- The word Patrick uses for a thing and its name in the code are the same
  word.

## Building

- One change at a time. A change is one whole sensible piece of work, not
  the smallest edit possible. Make it, stop, and let Patrick review.
- Patrick makes every commit. Claude runs no git commands at all in his
  repositories, not even read-only ones. Look at the files directly.
- Checks that change nothing, such as type checks and the test suite, may
  be run. Each project's `CLAUDE.md` says which.

## Checking before calling it done

The last part of every piece, before the report and without being asked:
go back over everything the piece touched (code, tests, comments and
documents) for each place the easier route was taken where a better one
existed. Fix those inside the piece, run the checks again, and say in the
report what was found and fixed. Anything outside the piece is named and
waits for its own go.

The shapes to look for every time:

- a line carried across as it was when its new home calls for something
  else
- a shared check written once but checked by hand somewhere
- a road that skips the proper reading of saved data
- something left odd only so the old and new answers would compare exactly
- a case judged rare and given the shorter code (rare is never a reason)
- a number or rule written again because the old code had it there,
  without searching for where it already lives
- one conversion split across two files, its reading in one and its
  writing in another
- one name used for two separate facts because the words matched
- only the copies in front of you moved, without searching for the rest of
  the same rule
