# Rules by kind of work — a proposal to try

Patrick's idea, from Memory's session 209-new on 2026-12-11. Steps 1 and 2
of "How to try it" are done, and the trial, step 3, is running. Nothing
that is in place now is deleted or changed until this has proved itself in
practice.

## Why

The way things are done now, every rule is written down and read at the
opening of a session, along with the handoff, the index and everything
else. By the time a rule is needed, hours later, it has faded. In 209-new
the index was read at the start, and the pending list was still written
into against what the index and the list's own opening say. Patrick has had
to say how to build, and what the documents are for, three or four times a
session.

The rules are also spread across the root `CLAUDE.md`, each project's
`CLAUDE.md`, the rulings files, the handoffs and Claude's memory notes, so
the same rule is written in several places and the copies drift apart.

## The idea

Only two things are needed up front, in every session:

1. **How Patrick wants to converse.** This is already most of the root
   `CLAUDE.md`: full sentences, one question at a time and asked openly,
   writing less, the report shapes he reads best, the workbench tone, and
   understanding what he says instead of proving Claude right.
2. **The trigger,** below.

How a session opens belongs in the handoff. Everything else is looked up
by the kind of work, only when that work comes up, and only that kind's
rules are read.

## The trigger

Nothing is done without a go. That is already the rule, and it is what
makes the trigger work: every piece of work has to pass through a go, so
nothing can slip past it.

The trigger is on Claude's side. Before asking for a go, Claude names the
kind of work, opens that kind's rules file, and shapes the plan to fit it.
The rules are opened before the plan is made, not after the go, so the
plan Patrick approves already follows them. The go names which rules the
plan was made under, so he can see them before he approves it.

Patrick gives only the go. If the trigger does not hold, his fallback is
to name the rules himself in the go, for example "Go, code rules". He
would rather not have to.

## The lines for the root `CLAUDE.md`

Ready to add when the trial begins:

> Nothing is done without a go. Before asking for one, name the kind of
> work (reading, analysis, writing documents, or changing code), open that
> kind's rules file, and shape the plan to fit it. The go names which rules
> the plan was made under.

They go in the root `CLAUDE.md` rather than a handoff because that file
arrives on its own at every session, in every project, and stays in front
of Claude the whole session. A handoff is read once, at the opening, and
that kind of reading is what fades.

## The rules files still to be made

One short file for each kind of work, each short enough to be read whole
every time it is opened.

**Each of the four files opens with this paragraph, word for word**
(Patrick: every time he has said it, the work was still done wrong):

> Do not use an easier way over the better or best way. If there is any
> question, check the options or bring it to me. Do not put the same thing
> in more than one place unless it is absolutely necessary. Do not make any
> edits without an explicit Go.

This is the one place where the same words are kept in more than one file
on purpose. Each rules file is opened on its own, at the moment of the
work, so a rule kept anywhere else is not in front of Claude when it
counts.

The four files:

1. **Rules for reading.**
2. **Rules for analysis.**
3. **Rules for writing documents.** What each document is for and what goes
   into it belongs here, or a pointer to each project's index.
4. **Rules for changing code.** Patrick's standing word belongs here: do not
   use an easier way over the better or best way; if there is any question,
   check the options or bring it to him; the same thing is not done in more
   than one place unless it is absolutely necessary.

The files are Claude's to use, so where they live is Claude's to choose.
They hold across every project, so they live in App-Docs, in a folder of
their own:

- `App-Docs/rules/reading.md`
- `App-Docs/rules/analysis.md`
- `App-Docs/rules/writing.md`
- `App-Docs/rules/code.md`

Anything that belongs to one project stays in that project. The rules for
writing documents point to each project's own index for what its documents
are for.

## What would move, later

The root `CLAUDE.md` now mixes conversation rules with rules for particular
kinds of work. Under this idea, these would move to their kind's file once
the trial has proved itself, and not before:

- the long opening procedure in rule 1, which would move to the handoff
- the git rule, rule 10, which would move to the rules for changing code
- the end-of-session refresh, rule 17, which would move to the rules for
  writing documents.

## How to try it

1. Make the four rules files, gathering each rule from where it now lives.
   Nothing is deleted from its old place yet.
2. Add the lines above to the root `CLAUDE.md`, beside rule 8, not in place
   of it.
3. Run sessions this way and see whether the rules hold at the moment they
   are needed.
4. Only when Patrick is satisfied are the old copies taken out, so that each
   rule has one home.
