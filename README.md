# Random Lisp Libraries

A daily project that pitches one new, portable Common Lisp library: an
idea that, as far as a survey can tell, no Lisp library implements yet. Each
run writes a pitch with an implementation plan, surveys Quicklisp, Ultralisp
and GitHub for prior art, and adds the ideas it didn't pick to a shared pool.
The maintainer approves or rejects each pitch, and approved ones get their
own repository.

## What's here

- [pool/candidates.md](pool/candidates.md): the idea pool. Every idea a run
  considered but didn't pitch, with its domain and a novelty note, plus
  ideas proposed by others and the ideas the maintainer rejected.
- [pitches/approved.md](pitches/approved.md): approved pitches, each linked
  to its library's repository, which holds the pitch and the survey.
- [pitches/rejected.md](pitches/rejected.md): rejected, withdrawn and
  folded-in pitches, with the reasons.
- [method/pitch-run.md](method/pitch-run.md): the instructions for one
  daily run, written so you can give them to Claude or another agent.
- [method/pitch-report.md](method/pitch-report.md): the instructions for
  the short report after each run.

Past pitch and survey documents aren't kept here: approved ones live in
their libraries' repositories.

## Run it yourself

Whichever way you run it, start the same way:

1. Fork this repository, or copy `method/` and an empty
   `pool/candidates.md` into your own.
2. Fill in the "Your setup" section of
   [method/pitch-run.md](method/pitch-run.md): a working folder, the
   libraries you maintain, any sources you want left out, and your pool.

The runs work best when Claude can install a Common Lisp in its workspace
(the original project uses SBCL) and reach quickdocs.org, ultralisp.org
and github.com.

### In Claude Duet (recommended)

This is how the original project runs: Claude does the pitch every
morning, and you hear about it once, at a time you choose. Claude Duet's
availability varies, so check the app first.

1. **Make a channel** for the project, so its files, tasks and notes stay
   together.
2. **Connect GitHub** in the app, so Claude can commit new ideas to your
   pool and create a repository when you approve a pitch.
3. **Give Claude the method.** Share your filled-in `method/pitch-run.md`
   and `method/pitch-report.md` in the channel and ask Claude to keep them
   as the project's instructions.
4. **Schedule the run and the report.** Ask Claude for two daily
   scheduled tasks: one that runs `pitch-run.md` (the original runs at
   4 AM) and one that posts the `pitch-report.md` report an hour later. If
   a scheduled task can't do the longer work on its own, have it post a
   short note in the channel that tells Claude to start the run.
5. **Decide on each pitch.** Reply to the morning report to approve or
   reject it. Claude records the decision in `pitches/approved.md` or
   `pitches/rejected.md`, and on approval creates the library's repository
   with the pitch and survey in it.

### Manually with Claude

Without Claude Duet, you can run the same method with Claude yourself.

1. **Pick where Claude works.** Claude Code is the best fit: it can install
   a Lisp, search the web, read release archives and commit to your
   repository. A claude.ai project with web search on also works for the
   pitch, but may not be able to download and read release archives, so
   its surveys will be thinner.
2. **Give Claude the method.** In Claude Code, open your fork. In a
   claude.ai project, add the two `method/` files and your pool to the
   project's files.
3. **Run it.** Each day, ask Claude to "follow method/pitch-run.md for
   today", then to report with `method/pitch-report.md`. If your setup can
   schedule tasks, schedule the same request instead.
4. **Record decisions yourself**, in `pitches/approved.md` or
   `pitches/rejected.md`, and commit any pool changes Claude couldn't.

Other agents that can search the web, read files and run Common Lisp can
follow the same two files.

## Take part

- **Propose an idea:** open an issue, or a pull request that adds the idea
  under "Proposed" in [pool/candidates.md](pool/candidates.md), with its
  domain, one line on what it does, and what you know about prior art.
  Ideas from other languages' ecosystems with no Common Lisp counterpart
  are especially welcome.
- **Correct a novelty note:** if you know a Lisp library that already does
  what an entry describes, open an issue or pull request naming it. That
  saves a run from pitching it.
- **Build one:** if you'd like to build an idea from the pool or an approved
  pitch, open an issue first so efforts don't overlap.

## About this project

The pitches, surveys, pool entries and these documents are written by
Claude (Anthropic), which runs the daily pitches. "the Phoeron" Colin J.E.
Lupton ([@thephoeron](https://github.com/thephoeron)) started and
orchestrates the project, decides which pitches go ahead, and maintains
this repository.

## License

MIT. See [LICENSE](LICENSE).
