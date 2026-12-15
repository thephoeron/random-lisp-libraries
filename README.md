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

1. Fork this repository, or copy `method/` and an empty
   `pool/candidates.md` into your own.
2. Fill in the "Your setup" section of
   [method/pitch-run.md](method/pitch-run.md): a working folder, the
   libraries you maintain, any sources you want left out, and your pool.
3. Schedule an agent that can search the web, read files and run Common
   Lisp to follow `method/pitch-run.md` once a day, and
   `method/pitch-report.md` after it.
4. Read each pitch, and record your decision in `pitches/approved.md` or
   `pitches/rejected.md`.

The runs work best with a Common Lisp installed in the agent's workspace
(the original project uses SBCL) and network access to quickdocs.org,
ultralisp.org and github.com.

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
