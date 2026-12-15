# Rejected pitches

Pitches that won't become libraries of their own, newest first, with the
reason the maintainer gave or the record shows. Their ideas also must not be
pitched again. Withdrawn and folded-in pitches are listed here too, marked
as such.

| Pitched | Pitch | Status | Reason |
|---|---|---|---|
| 2026-12-10 | CL-WARRANT (working name): auditing declarations against what the code actually does | Folded in | Folded into [cl-falsify](https://github.com/thephoeron/cl-falsify) as the basis of its v0.3 (declaration audit and type profile), by the maintainer's decision. Not a separate library. |
| 2026-12-02 | CL-MUTATION (working name): mutation testing for test suites | Withdrawn | Not novel: an earlier survey had found mutation testing in `nerima-lisp/cl-weave` and `KUrushi/nabla`. Withdrawn by the maintainer's decision. |

No pitch has been rejected outright yet.

To add an entry: when the maintainer rejects, withdraws or folds in a pitch,
open a pull request that adds a row at the top with the pitch's date, its name and one line, the
status (Rejected, Withdrawn or Folded in) and the reason in the
maintainer's words where given.
