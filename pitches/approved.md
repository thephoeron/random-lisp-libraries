# Approved pitches

Pitches the maintainer approved, newest first. Each links to the library's
own repository, which holds its pitch and novelty survey (and, for pitches
approved from 2026-12-15 on, a separate build plan) or, once built, its
code. Pitch and survey documents aren't kept in this repository. The pool's
Approved section lists the same libraries.

| Pitched | Library | What it is | Status |
|---|---|---|---|
| 2027-01-02 | [cl-openpgp](https://github.com/thephoeron/cl-openpgp) | OpenPGP (RFC 9580) in pure, portable Common Lisp: verify, sign, encrypt and decrypt, with no GnuPG and no C library; version 0.1 verifies signatures only. | Pitch only: pitch, survey and build plan, no code yet. |
| 2026-12-31 | [cl-modern-series](https://github.com/thephoeron/cl-modern-series) | A "drop-in replacement" for SERIES that can sit beside it, on the modernized kernel of cl-power-series: the package `cl-modern-series`, nicknamed `modern-series`, with the nickname `series` in an opt-in second system. | Pitch only: pitch, survey and build plan, no code yet. |
| 2026-12-31 | [cl-time-series](https://github.com/thephoeron/cl-time-series) | A time series data type with exact time, honest gaps and lag operators: regular, irregular or ordinal time indexes, typed columns and a record of which values were observed, with lag operators through cl-power-series in an optional system. | Pitch only: pitch, survey and build plan, no code yet. |
| 2026-12-31 | [cl-p-adic](https://github.com/thephoeron/cl-p-adic) | p-adic numbers that know their own precision, as an algebraic data type built on cl-power-series. | Pitch only: pitch, survey and build plan, no code yet. |
| 2026-12-31 | [cl-power-series](https://github.com/thephoeron/cl-power-series) | Formal power series that compute their own coefficients, on a modernized SERIES, in portable Common Lisp. | Released: tag v0.0.4, the modernized SERIES kernel only; power series themselves are planned for 0.2. |
| 2026-12-31 | [cl-changepoint](https://github.com/thephoeron/cl-changepoint) | Change point detection for time series: exact segmentation by PELT, approximate searches, E-Divisive and Bayesian online detection, with stated rules for uneven spacing and degenerate segments, reading its input through cl-time-series. | Pitch only: pitch, survey and build plan, no code yet. |
| 2026-12-27 | [cl-oqs](https://github.com/thephoeron/cl-oqs) | Open quantum systems in continuous time: master equations, quantum trajectories, steady states and the noise channel of a driven gate, exact in rationals where the input is. | Released: tag v1.0.0, with a stable interface. |
| 2026-12-26 | [protocol-beta](https://github.com/thephoeron/protocol-beta) | Protocol Buffers in pure, portable Common Lisp, with its own `.proto` compiler, messages as CLOS classes and a decoder that is safe by default, to be measured by Google's conformance suite. | Pitch only: pitch, survey and build plan, no code yet. |
| 2026-12-26 | [cl-caveat](https://github.com/thephoeron/cl-caveat) | Capability tokens that their holders can narrow offline: macaroons, and Biscuit read through protocol-beta, with an authorizer built on cl-datalog. | Pitch only: pitch, survey and build plan, no code yet. |
| 2026-12-24 | [cl-dmrg](https://github.com/thephoeron/cl-dmrg) | Matrix product states and operators for one-dimensional quantum many-body problems: ground states by DMRG and time evolution by TEBD, in floating point with controlled truncation. | Built in part: the first of seven milestones on main, version 0.0.1, no release tag yet. |
| 2026-12-19 | [cl-fermion](https://github.com/thephoeron/cl-fermion) | Fermionic operators and fermion-to-qubit mappings (Jordan–Wigner, parity, Bravyi–Kitaev) that turn molecular integrals and lattice models into qubit Hamiltonians, with Quil output for quilc and qvm. | Pitch only: pitch, survey and build plan, no code yet. |
| 2026-12-18 | [cl-structural-diff](https://github.com/thephoeron/cl-structural-diff) | Structural diff, patch and three-way merge for Lisp code, comparing trees instead of lines; free text, other Lisp dialects and other languages are on the roadmap through one syntax definition language. | Released: tag v0.1.0. |
| 2026-12-17 | [cl-palette](https://github.com/thephoeron/cl-palette) | Portable colour quantization and dithering for truecolour images (median cut, octree, Wu, k-means; error-diffusion and ordered dithering), for GIF, PNG8 and terminal output. | Pitch only: pitch, survey and build plan, no code yet. |
| 2026-12-16 | [cl-passkey](https://github.com/thephoeron/cl-passkey) | Portable WebAuthn and passkey verification for Common Lisp web servers: builds the options and checks the registration and sign-in responses. | Pitch only: pitch, survey and build plan, no code yet. |
| 2026-12-15 | [cl-hnsw](https://github.com/thephoeron/cl-hnsw) | A portable approximate nearest-neighbour index (HNSW graphs) for embedding vectors and other similarity search. | Pitch only: pitch, survey and build plan, no code yet. |
| 2026-12-14 | [cl-flexbox](https://github.com/thephoeron/cl-flexbox) | A portable, toolkit-independent flexbox layout engine: styled boxes in, a position and size for every box out. | Pitch only: pitch and survey, no code yet. |
| 2026-12-13 | [cl-photonic](https://github.com/thephoeron/cl-photonic) | Simulation of programmable linear-optical (photonic quantum) processors, as a hardware back end of open-blackfire. | Released: tag v0.8.0. |
| 2026-12-03 | [cl-residue](https://github.com/thephoeron/cl-residue) | Finds tests that leak state, and the tests they break. | Built: code and tests, version 0.1.0, no release tag yet. |
| 2026-12-03 | [cl-falsify](https://github.com/thephoeron/cl-falsify) | A test framework that treats every test as an experiment. | Released: tag v0.1.3. |
| 2026-12-01 | [cl-assay](https://github.com/thephoeron/cl-assay) | Property tests for the contracts of Common Lisp's own extension points. | Built: code and tests, version 0.1.0, no release tag yet. |
| 2026-11-30 | [cl-feature-matrix](https://github.com/thephoeron/cl-feature-matrix) | Per-implementation projection and checking of `#+`/`#-` code in Common Lisp systems. | Built: code and tests, version 0.1.0, no release tag yet. |
| 2026-11-29 | [cl-interleave](https://github.com/thephoeron/cl-interleave) | Controlled scheduling and systematic interleaving tests for threaded code. | Built: code and tests, version 0.0.1, no release tag yet. |
| 2026-11-28 | [cl-failpoints](https://github.com/thephoeron/cl-failpoints) | Named fault-injection points and systematic failure sweeps. | Built: code and tests, version 0.0.1, no release tag yet. |
| 2026-11-27 | [cl-api-ledger](https://github.com/thephoeron/cl-api-ledger) | Semantic-versioning checks for Common Lisp libraries. | Built: code and tests, version 0.0.1, no release tag yet. |

To add an entry: when the maintainer approves a pitch and its repository
exists, open a pull request that adds a row at the top with the pitch's date, a link to the
repository, one line on what the library does and its status. Update the
status when the library is built or released.
