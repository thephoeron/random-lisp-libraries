# Random Lisp Libraries

A daily project that pitches one new, portable Common Lisp library: an
idea that, as far as a survey can tell, no Lisp library implements yet. Each
run writes a pitch with an implementation plan, surveys Quicklisp, Ultralisp
and GitHub for prior art, and adds the ideas it didn't pick to a shared pool.
The maintainer approves or rejects each pitch, and approved ones get their
own repository.

## What's here

- [pool/candidates.md](pool/candidates.md): the idea pool. One ranked list
  of the ideas runs considered but didn't pitch and ideas proposed by
  others, each with its domain and a novelty note; the approved pitches;
  and the rejected ideas, with how and why.
- [pitches/approved.md](pitches/approved.md): approved pitches, each linked
  to its library's repository, which holds the pitch, the survey and a
  build plan, with each library's status.
- [pitches/rejected.md](pitches/rejected.md): rejected, withdrawn and
  folded-in pitches, with the reasons.
- [pitches/set-aside/](pitches/set-aside/): pitches the maintainer set
  aside, neither approved nor rejected, each with its novelty survey. File
  names inside them that start with `claude/` are in the pitch run's
  working folder, not in this repository.
- [method/pitch-run.md](method/pitch-run.md): the instructions for one
  daily run, written so you can give them to Claude or another agent.
- [method/criteria.md](method/criteria.md): the decision criteria that rank
  candidate ideas, and [method/domains.md](method/domains.md): the domains
  a run draws them from. Edit both to suit your own runs.
- [method/pitch-report.md](method/pitch-report.md): the instructions for
  the short report after each run.

Other past pitch and survey documents aren't kept here: approved ones live
in their libraries' repositories.

## Run it yourself

Whichever way you run it, start the same way:

1. Fork this repository, or copy `method/` and an empty
   `pool/candidates.md` into your own.
2. Fill in the "Your setup" section of
   [method/pitch-run.md](method/pitch-run.md): a working folder, the
   libraries you maintain and your pool. Adjust `method/criteria.md` and
   `method/domains.md` if you like. Tell Claude about any sources or ideas
   you want left out; it keeps those in its memory, not in the repository.

### What the workspace needs

Claude works in a cloud workspace, and each run needs two things there:

- **A working SBCL,** from the latest binary release on sbcl.org, or the
  system's package if that fails. The run uses it for its scripts and to
  check release archives.
- **A working Quicklisp,** installed with the installer from quicklisp.org
  and loaded in SBCL, for libraries the run's scripts need.

Ask Claude to install both and show `sbcl --version` and a loaded
Quicklisp before the first run. Workspaces can be reset between sessions,
so the run checks both at the start and reinstalls whatever is missing.

The workspace's network allowlist must also include these sites. How you
change the allowlist depends on the app.

| Site | Used for |
|---|---|
| `sbcl.org`, `www.sbcl.org` | SBCL downloads and release notes |
| `downloads.sourceforge.net`, `*.dl.sourceforge.net` | SBCL binary downloads |
| `quicklisp.org`, `beta.quicklisp.org` | The Quicklisp installer, its dist, and release archives for surveys |
| `quickdocs.org` | Searching the Quicklisp dist |
| `ultralisp.org`, `dist.ultralisp.org` | Searching Ultralisp, and its release archives |
| `github.com`, `api.github.com`, `codeload.github.com`, `raw.githubusercontent.com` | Reading candidate libraries, searching GitHub, and opening pull requests |
| `common-lisp.net`, `gitlab.common-lisp.net` | Reading libraries hosted there |

Web searches don't need allowlist entries. A run that can't reach a site
carries on and lists it under "Refused sites" in its status file, so you
can add it.

### In Claude Duet (recommended)

This is how the original project runs: Claude does the pitch every
morning, and you hear about it once, at a time you choose. Claude Duet's
availability varies, so check the app first.

1. **Make a channel** for the project, so its files, tasks and notes stay
   together.
2. **Connect GitHub** in the app, so Claude can open a pull request with
   each run's new ideas and create a repository when you approve a pitch.
   Set up the workspace as above.
3. **Give Claude the method.** Share your filled-in `method/pitch-run.md`
   and `method/pitch-report.md` in the channel and ask Claude to keep them
   as the project's instructions.
4. **Schedule the run and the report.** Ask Claude for two daily
   scheduled tasks: one that runs `pitch-run.md` (the original runs at
   4 AM) and one that posts the `pitch-report.md` report an hour later. If
   a scheduled task can't do the longer work on its own, have it post a
   short note in the channel that tells Claude to start the run.
5. **Decide on each pitch.** Reply to the morning report to approve or
   reject it, and merge the run's pool pull request when you're happy with
   it. On approval, Claude creates the library's repository with the
   pitch, the survey and a build plan, and opens a pull request that
   records the decision.

### Manually with Claude

Without Claude Duet, you can run the same method with Claude yourself.

1. **Pick where Claude works.** Claude Code is the best fit: it can install
   SBCL and Quicklisp, search the web, read release archives and open pull
   requests on your repository. In a cloud workspace, set it up as above;
   on your own computer, install SBCL and Quicklisp there. A claude.ai
   project with web search on also works for the pitch, but may not be
   able to download and read release archives, so its surveys will be
   thinner.
2. **Give Claude the method.** In Claude Code, open your fork. In a
   claude.ai project, add the two `method/` files and your pool to the
   project's files.
3. **Run it.** Each day, ask Claude to "follow method/pitch-run.md for
   today", then to report with `method/pitch-report.md`. If your setup can
   schedule tasks, schedule the same request instead.
4. **Review and record.** Merge each run's pool pull request, and open one
   yourself for any pool change Claude couldn't. Record decisions in the
   pool and in `pitches/approved.md` or `pitches/rejected.md`.

Other agents that can search the web, read files and run Common Lisp can
follow the same two files.

## Take part

Changes to the pool come as pull requests, each one separate: to your own
fork's pool if you run the project yourself, or to this repository to
share an idea here. A merged pull request makes you a contributor; it
doesn't give push access to main.

- **Propose an idea:** open a pull request that adds the idea to Open in
  [pool/candidates.md](pool/candidates.md) at the rank you think it
  deserves, with its domain, one line on what it does, what you know about
  prior art, and the date. Ideas from other languages' ecosystems with no
  Common Lisp counterpart are especially welcome.
- **Correct a novelty note:** if you know a Lisp library that already does
  what an entry describes, open a pull request that names it in the note.
  That saves a run from pitching it.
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
