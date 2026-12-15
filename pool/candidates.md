# Candidate pool

Library ideas that a daily pitch run considered but didn't pitch, plus ideas
proposed by others. Anyone can browse it. A run may pitch an idea from here
when it beats every new candidate on the decision criteria: novelty, the gap
it fills, usefulness to Common Lisp programmers, then fit with existing
libraries.

Rules:
- Each run adds its unused candidates under Open, under a heading with the
  run's date, each with its domain, a one-line description and a novelty
  note. An idea already listed gets its entry updated, not a duplicate.
- An entry moves to Rejected only on the maintainer's word. A rejected idea
  is never pitched.
- Novelty notes marked "from memory" are unchecked until a survey runs.
  "I" in a note is the agent that ran that day's pitch.
- Sources the maintainer has barred are never named here or used as sources.
- To propose an idea, open an issue or a pull request that adds it under
  "Proposed", in the same form as the entries below. See the README.

## Proposed
(none yet)

## Open

### 2026-12-13 (test run, step 2)
(Photonic quantum simulation was pitched on 2026-12-13 as cl-photonic (see `pitches/approved.md`), so it left this list.)
1. **CRDTs** (distributed systems): data types that copies edit apart and merge without conflicts, like Automerge and Yjs; offline apps, collaborative editors. Broadly useful. Novelty from memory: maybe 1 in 3 chance a small CL version exists on GitHub.
2. **Geodesics** (geospatial): ellipsoidal distances and paths after Karney's GeographicLib, which publishes test data. Moderate audience. Novelty from memory: I know of no CL port of GeographicLib; unchecked.
3. **ZX-calculus** (quantum computing): diagram rewriting to simplify circuits, like PyZX; pairs with quilc. Narrow audience. Novelty from memory: I know of no CL version; unchecked. The 2026-12-13 survey's grep of quilc found no photonics code but didn't look for ZX rewriting.
4. **Noise protocol** (cryptography): handshakes and channels on Ironclad primitives; useful for peer-to-peer apps; mistakes are security flaws. Novelty from memory: I know of no CL implementation; unchecked.
5. **Business calendars** (finance): holidays, business days, day counts like ACT/360; holiday data needs upkeep. Novelty from memory: I know of no CL library for day-count conventions; unchecked.
6. **Conformal prediction** (machine learning): prediction intervals with guaranteed coverage, like MAPIE; small CL ML audience. Novelty from memory: I know of no CL version; unchecked.
7. **Wave function collapse** (games): generates maps and textures from example tiles; narrow. Novelty from memory: unsure; a small CL version may exist on GitHub.
8. **Parquet reader** (data formats): big job; partial prior art may exist (unchecked).
9. **UAX #29 grapheme and word segmentation** (text): uax-14 covers line breaking (from memory), so this adds less. Novelty from memory: SBCL's sb-unicode has grapheme and word splitting, but it isn't portable; I know of no portable library; unchecked.
10. **Build-time profiler** (developer tools): barred from the 2026-12-13 pick by the variety rule only, and again on 2026-12-14. Novelty from memory: SBCL's sb-sprof profiles run time, not build time; I know of no build-time profiler; unchecked.

### 2026-12-14 (daily run)
(A flexbox layout engine was pitched on 2026-12-14 as cl-flexbox (see `pitches/approved.md`). ZX-calculus and the build-time profiler above were again excluded by the variety rule. No entry above ranked first; CRDTs ranked second overall.)
1. **age file encryption** (cryptography): the age format for encrypting files to keys or passphrases, on Ironclad's X25519, ChaCha20-Poly1305, HKDF and scrypt; published test vectors; security-critical. Novelty from memory: I know of no CL implementation; unchecked.
2. **Password strength estimation** (security): realistic strength scores and feedback, like zxcvbn; for CL web apps; frequency lists need licence checks and upkeep. Novelty from memory: I know of no CL port; unchecked.
3. **Chebyshev function approximation** (numerics): represent functions by Chebyshev series for roots, integrals and derivatives to machine precision, like Chebfun. Novelty from memory: I know of no CL library; unchecked.
4. **Fluent localisation** (text and internationalisation): Mozilla's Project Fluent message format with plurals and gender; CL has gettext-style tools already. Novelty from memory: I know of no CL Fluent implementation; unchecked.
5. **Unicode confusables, UTS #39** (text and security): detects look-alike and mixed-script identifiers for user names and domains; narrow. Novelty from memory: I know of no portable CL library; unchecked.
6. **JMESPath JSON queries** (data formats): a JSON query language with an official compliance suite. Novelty from memory: a CL version may already exist; unchecked.
7. **Hexagonal hierarchical geospatial index** (geospatial): cell indexing like Uber's H3; a large port, small CL audience. Novelty from memory: I know of no CL port; unchecked.
8. **Article extraction** (web): pulls the main text from web pages, like Mozilla's Readability. Novelty from memory: the Nyxt browser may have something like it; unchecked.
9. **CSL citation processor** (document generation): formats citations and bibliographies from CSL styles, like citeproc-js; very large specification, niche. Novelty from memory: I know of no CL processor; unchecked.
10. **Behaviour trees** (games and AI): decision logic for game agents and robots; narrow. Novelty from memory: small CL versions may exist; unchecked.
11. **Hybrid logical clocks** (distributed systems): timestamps that order events across machines; small, and would fit inside a CRDT library (entry 1 of 2026-12-13). Novelty from memory: unsure; unchecked.
12. **Dependency version solving, like PubGrub** (developer tools): resolves package versions with clear conflict explanations; barred from the 2026-12-14 pick by the variety rule only. Novelty from memory: I know of no CL implementation; unchecked.

### 2026-12-15 (daily run)
(An HNSW approximate nearest-neighbour index was pitched on 2026-12-15 as CL-HNSW (working name; awaiting a decision). ZX-calculus, the build-time profiler and PubGrub above were excluded by the variety rule. No entry above ranked first; CRDTs ranked second overall. A quick web search this run found no CL CRDT library, which leaves entry 1 of 2026-12-13 unchanged as a likely gap.)
1. **Roaring bitmaps** (databases and data structures): compressed sets of 32- and 64-bit integers with a documented cross-language file format and test files; used by Lucene, Spark, Druid and ClickHouse. Ranked third. Novelty checked this run: **cl-roaring** (dtenny, MIT) is an experimental, partial CFFI wrapper over the C library, with no serialization; a pure portable version is partly novel.
2. **HTTP Structured Field Values, RFC 9651** (networking): parse and serialize typed HTTP header values; a public test suite exists. Novelty: a quick web search this run found no CL version; otherwise unchecked.
3. **Brotli decoder** (data formats and compression): decompress Brotli streams for HTTP clients. Novelty from memory: a CL compression library may already include it; unchecked.
4. **Language identification** (text): detect the language of a text, like lingua or whatlang; needs trained model data with licence checks. Novelty from memory: I know of no CL library; unchecked.
5. **Snowball stemmers** (text): stemmers for many languages from the Snowball project; cl-porter-stemmer covers English Porter only. Novelty from memory: unchecked.
6. **Plain-text double-entry ledger** (finance): a ledger engine and file format like Beancount, with balance checks and reports. Novelty from memory: I know of no CL engine; unchecked.
7. **Loudness metering, ITU-R BS.1770 and EBU R128** (audio): integrated loudness and true peak, like libebur128 and pyloudnorm. Novelty from memory: I know of none; unchecked.
8. **Kalman filters** (numerics and signal processing): linear, extended and unscented filters, like filterpy. Novelty from memory: unsure; unchecked.
9. **Discrete-event simulation** (games and simulation): process-based simulation like SimPy. Novelty from memory: older CL simulation packages may cover it; unchecked.
10. **Simple-features geometry** (geospatial): geometries and spatial predicates, like Shapely and GEOS; very large. Novelty from memory: I know of no portable CL version; unchecked.
11. **OpenTelemetry tracing SDK with OTLP export** (developer tools and observability): spans, context and export to collectors; barred from the 2026-12-15 pick by the variety rule only. Novelty from memory: I know of no CL SDK; unchecked.

## Rejected
(none yet)
