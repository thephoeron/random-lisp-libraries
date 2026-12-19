# Candidate pool

Library ideas that a daily pitch run considered but didn't pitch, ideas
proposed by others, the pitches the maintainer approved, and the ideas that
were rejected. Anyone can browse it. A run may pitch an Open idea when it
beats every new candidate on the decision criteria in
[method/criteria.md](../method/criteria.md).

Rules:
- **Open** is one list, ranked by the decision criteria in
  [method/criteria.md](../method/criteria.md): novelty, the gap it fills,
  usefulness to Common Lisp programmers, then fit with existing libraries.
  Domains come from [method/domains.md](../method/domains.md). Each entry
  gives its domain, a one-line
  description, a novelty note and the date it was added. A new idea goes in
  at its rank, and an entry moves when a survey changes its novelty note.
  An idea already listed gets its entry updated, not a duplicate.
- **Approved** lists the pitches the maintainer approved, each linking to
  its library's repository, with its status: pitch only (pitch and
  survey, no code yet), built (code and tests, no release tag yet), or
  released (with its latest release). Update an entry's status when its
  library is built or released. [pitches/approved.md](../pitches/approved.md)
  keeps the same list as a table.
- **Rejected** lists ideas that won't be pitched, with how and why. An
  entry moves there only on the maintainer's word, and a rejected idea is
  never pitched.
- Novelty notes marked "from memory" are unchecked until a survey runs.
  "I" in a note is the agent that ran the pitch that added it.
- Sources a user has excluded are never named here or used as sources.
- Every change to this file comes as its own pull request: to your fork's
  copy if you run the project yourself, or to this repository to share an
  idea here. See the README.

## Open

1. **Roaring bitmaps** (databases and data structures): compressed sets of 32- and 64-bit integers with a documented cross-language file format and test files; used by Lucene, Spark, Druid and ClickHouse. Novelty checked on 2026-12-15: **cl-roaring** (dtenny, MIT) is an experimental, partial CFFI wrapper over the C library, with no serialization; a pure portable version is partly novel. Added 2026-12-15.
2. **CRDTs** (distributed systems): data types that copies edit apart and merge without conflicts, like Automerge and Yjs; offline apps, collaborative editors. Broadly useful. Novelty checked on 2026-12-17: partial prior art. cxxxr/crdt on GitHub is a WOOT sequence CRDT with no README, and a sandbox repository has a grow-only counter; neither dist has a CRDT library, and a web search found none. Added 2026-12-13.
3. **Mapbox vector tiles** (geospatial): encode and decode the protobuf tile format that web maps use, with clipping and simplification to tile coordinates; needs a protobuf library; small CL mapping audience. Novelty checked on 2026-12-17: no CL implementation found on Quickdocs, Ultralisp or GitHub code search. Added 2026-12-17.
4. **Xor and binary fuse filters** (databases and storage): static approximate-membership filters that are smaller and faster than bloom filters, like the xorfilter libraries in Go, C and Rust. Novelty checked on 2026-12-17: no CL implementation found; cl-bloom and cl-bloom-filter already meet the same need with bloom filters. Added 2026-12-17.
5. **Pure-CL SQLite file reader** (databases and storage): read SQLite database files (pages, B-trees, records) without the C library, for ABCL and other places where a foreign library is awkward; cl-sqlite already meets most needs through CFFI. Novelty checked on 2026-12-19 (quick check, no full survey): Quickdocs and Ultralisp list only bindings (cl-sqlite, coalton-sqlite), and a web search found no CL reader. Added 2026-12-19.
6. **Rollback netcode** (games and simulation): input prediction, state snapshots and resimulation for networked games, like GGPO; narrow audience. Novelty checked on 2026-12-17: no CL implementation found. Added 2026-12-17.
7. **OFX and ISO 20022 bank statement parsing** (finance): read bank and card statements in the OFX format and ISO 20022 camt.053 XML into transactions, for ledgers and bookkeeping; narrow audience. Novelty checked on 2026-12-18: no CL code found on Quickdocs, Ultralisp or GitHub code search. Added 2026-12-18.
8. **Ink narrative scripting runtime** (games and simulation): runs stories written in inkle's ink language from its compiled JSON format, for dialogue and interactive fiction; narrow audience. Novelty checked on 2026-12-18: no CL implementation found. Added 2026-12-18.
9. **Streaming sketches** (numerics and scientific computing): small summaries of huge data streams, such as t-digest and KLL for quantiles, HyperLogLog for distinct counts and count-min for frequencies, like Apache DataSketches; for metrics and analytics. Novelty checked on 2026-12-17: partial prior art. cl-data-structures (in Ultralisp) has HyperLogLog, count-min and MinHash; no t-digest or KLL was found. Added 2026-12-16.
10. **age file encryption** (cryptography): the age format for encrypting files to keys or passphrases, on Ironclad's X25519, ChaCha20-Poly1305, HKDF and scrypt; published test vectors; security-critical. Novelty from memory: I know of no CL implementation; unchecked. Added 2026-12-14.
11. **Noise protocol** (cryptography): handshakes and secure channels on Ironclad primitives; useful for peer-to-peer apps; mistakes are security flaws. Novelty from memory: I know of no CL implementation; unchecked. Added 2026-12-13.
12. **Shamir secret sharing and SLIP-39 shares** (cryptography and security): split a secret into threshold shares, with the SLIP-39 mnemonic encoding; security-critical. Novelty: unclear on 2026-12-19; GitHub code search found a newLISP version and a few unread mentions in CL code, and Quickdocs had nothing. Added 2026-12-19.
13. **HTTP Structured Field Values, RFC 9651** (networking): parse and serialize typed HTTP header values; a public test suite exists. Novelty: a quick web search on 2026-12-15 found no CL version; otherwise unchecked. Added 2026-12-15.
14. **HTTP caching semantics, RFC 9111** (web): freshness, validation, Vary and storability decisions for HTTP clients and caches, like http-cache-semantics. Novelty checked on 2026-12-19 (quick check): partial prior art likely. CL-HTTP has Cache-Control and freshness code (code search, unread); no standalone library was found. Added 2026-12-19.
15. **Geodesics** (geospatial): ellipsoidal distances and paths after Karney's GeographicLib, which publishes test data. Moderate audience. Novelty from memory: I know of no CL port of GeographicLib; unchecked. Added 2026-12-13.
16. **Map projections** (geospatial): convert between latitude and longitude and projected coordinates such as transverse Mercator, UTM and Lambert conformal conic, a subset of PROJ. Novelty: unclear on 2026-12-18; GitHub code search found transverse Mercator only inside SRI's f3d, which wasn't read. Added 2026-12-18.
17. **Polygon clipping and offsetting** (graphics): boolean operations on polygons (union, intersection, difference) and inflating or shrinking outlines, like Clipper2; for CAD, plotting, laser cutting and games; robustness is fiddly. Novelty checked on 2026-12-17: partial prior art. cl-geometry (Quicklisp, 2016) has polygon union, intersection and difference in exact rational arithmetic and says it is not heavily tested; no offsetting was found. Added 2026-12-16.
18. **Audio feature extraction** (audio and media): spectrograms, MFCCs, onset, tempo and pitch detection, like librosa and aubio. Novelty checked on 2026-12-17: partial prior art. cl-aubio binds libaubio, bdef calls aubio's tools, belambert/cl-mfcc and kar7hik/mfcc compute MFCCs, and Clamps has onset detection; no portable library covers the whole job. Added 2026-12-17.
19. **Constrained Delaunay triangulation with robust predicates** (numerics and scientific computing): triangulate points and polygons with required edges, using exact orientation tests, like Triangle and CDT; for meshing, terrain and games. Novelty checked on 2026-12-18: partial prior art. Plain Delaunay triangulation exists inside cl-matplotlib, weyl and cafemielk on GitHub; robust predicates and constraints weren't found. Added 2026-12-18.
20. **Pseudo-terminal processes with expect-style automation** (operating-system interfaces): run programs on a pseudo-terminal and script them by waiting for output patterns, like pexpect; for testing command-line tools and REPLs. Novelty checked on 2026-12-18: partial prior art. Several projects have their own PTY code (common-term, nshell, pty-backend-native, Lem's terminal); expect-style scripting wasn't found. Added 2026-12-18.
21. **Sparse matrices with iterative solvers** (numerics and scientific computing): compressed sparse storage with conjugate gradient, GMRES and preconditioners, like scipy.sparse; for simulation and engineering. Novelty checked on 2026-12-18: partial prior art. Conjugate gradient appears inside applications such as cl-mpm; the "sparse" hits on Ultralisp (cl-num-utils, cl-data-structures) weren't read. Added 2026-12-18.
22. **High-quality sample-rate conversion** (audio and media): band-limited polyphase resampling of audio, like libsamplerate and soxr. Novelty checked on 2026-12-18: partial prior art. cl-mixed binds libmixed, which resamples in C; no pure-CL resampler was found. Added 2026-12-18.
23. **Navigation meshes and pathfinding** (games and simulation): build walkable meshes from level geometry and find paths across them, like Recast and Detour. Novelty checked on 2026-12-18: partial prior art. glaw on GitHub has a navmesh module; generation from geometry wasn't found. Added 2026-12-18.
24. **STUN and ICE NAT traversal** (networking and protocols): discover public addresses and connect peers behind NATs, as WebRTC and VoIP do. Novelty checked on 2026-12-18: partial prior art. gr8s and cl-sip on GitHub each have STUN code; full ICE wasn't found. Added 2026-12-18.
25. **Gradient-boosted decision trees** (machine learning): histogram-based boosting like LightGBM and XGBoost. Novelty checked on 2026-12-19 (quick check): partial prior art. masatoi/cl-gbdt wraps LightGBM and XGBoost behind one API; a pure-CL trainer wasn't found. Added 2026-12-19.
26. **Business calendars** (finance): holidays, business days and day counts like ACT/360; holiday data needs upkeep. Novelty from memory: I know of no CL library for day-count conventions; unchecked. Added 2026-12-13.
27. **Time value of money** (finance): NPV, IRR, XIRR and amortization schedules, like numpy-financial; XIRR needs day counts like those in the business calendars entry. Novelty: unclear on 2026-12-19; Quickdocs had nothing, and GitHub code search found XIRR in spreadsheet projects (unread). Added 2026-12-19.
28. **Chebyshev function approximation** (numerics): represent functions by Chebyshev series for roots, integrals and derivatives to machine precision, like Chebfun. Novelty from memory: I know of no CL library; unchecked. Added 2026-12-14.
29. **Rigorous interval and ball arithmetic** (numerics and scientific computing): enclosures with directed rounding, like MPFI or Arb. Novelty: unclear on 2026-12-19; "interval arithmetic" appears in several CL code bases (mjrcalc, numcl and others, unread), and ratmath has rational intervals. Added 2026-12-19.
30. **Plain-text double-entry ledger** (finance): a ledger engine and file format like Beancount, with balance checks and reports. Novelty from memory: I know of no CL engine; unchecked. Added 2026-12-15.
31. **UAX #29 grapheme and word segmentation** (text): portable text segmentation; uax-14 covers line breaking (from memory). Novelty from memory: SBCL's sb-unicode has grapheme and word splitting, but it isn't portable; I know of no portable library; unchecked. Added 2026-12-13.
32. **Unicode Collation Algorithm, UTS #10** (text and language): language-aware sorting and comparison of strings from the Unicode collation tables, with tailoring per locale. Novelty: a quick web search on 2026-12-16 found only the specification; SBCL has its own collation (from memory), so only a portable version would be new. Added 2026-12-16.
33. **Unicode confusables, UTS #39** (text and security): detects look-alike and mixed-script identifiers for user names and domains; narrow. Novelty from memory: I know of no portable CL library; unchecked. Added 2026-12-14.
34. **Password strength estimation** (security): realistic strength scores and feedback, like zxcvbn; for CL web apps; frequency lists need licence checks and upkeep. Novelty from memory: I know of no CL port; unchecked. Added 2026-12-14.
35. **OpenTelemetry tracing SDK with OTLP export** (developer tools and observability): spans, context and export to collectors. Novelty from memory: I know of no CL SDK; unchecked. Added 2026-12-15.
36. **Loudness metering, ITU-R BS.1770 and EBU R128** (audio): integrated loudness and true peak, like libebur128 and pyloudnorm. Novelty from memory: I know of none; unchecked. Added 2026-12-15.
37. **Kalman filters** (numerics and signal processing): linear, extended and unscented filters, like filterpy. Novelty from memory: unsure; unchecked. Added 2026-12-15.
38. **Snowball stemmers** (text): stemmers for many languages from the Snowball project; cl-porter-stemmer covers English Porter only. Novelty from memory: unchecked. Added 2026-12-15.
39. **Language identification** (text): detect the language of a text, like lingua or whatlang; needs trained model data with licence checks. Novelty from memory: I know of no CL library; unchecked. Added 2026-12-15.
40. **Log-structured key-value store, like Bitcask** (databases and storage): an append-only file store with an in-memory key directory and compaction. Novelty: no CL Bitcask found on 2026-12-17; from memory, bknr.datastore and cl-prevalence cover similar persistence, so partial. Added 2026-12-17.
41. **iCalendar recurrence expansion, RRULE** (data formats and parsing): expands repeat rules into dates, like python-dateutil's rrule. Novelty checked on 2026-12-17: partial prior art. cl-icalendar and soiree on GitHub and iclendar handle RRULE; how fully they expand rules wasn't read. Added 2026-12-17.
42. **Dependency version solving, like PubGrub** (developer tools): resolves package versions with clear conflict explanations. Novelty from memory: I know of no CL implementation; unchecked. Added 2026-12-14.
43. **Build-time profiler** (developer tools): measures where build time goes. Novelty from memory: SBCL's sb-sprof profiles run time, not build time; I know of no build-time profiler; unchecked. Added 2026-12-13.
44. **ZX-calculus** (quantum computing): diagram rewriting to simplify circuits, like PyZX; pairs with quilc. Narrow audience. Novelty from memory: I know of no CL version; unchecked. A grep of quilc on 2026-12-13 didn't look for ZX rewriting. Added 2026-12-13.
45. **OpenQASM 3 parser** (quantum computing): parses OpenQASM 3 programs into a syntax tree for compilers such as quilc. Novelty checked on 2026-12-17: partial prior art. quilc parses OpenQASM 2.0; no version 3 parser was found. Added 2026-12-17.
46. **Conformal prediction** (machine learning): prediction intervals with guaranteed coverage, like MAPIE; small CL ML audience. Novelty from memory: I know of no CL version; unchecked. Added 2026-12-13.
47. **Fluent localisation** (text and internationalisation): Mozilla's Project Fluent message format with plurals and gender; CL has gettext-style tools already. Novelty from memory: I know of no CL Fluent implementation; unchecked. Added 2026-12-14.
48. **Simple-features geometry** (geospatial): geometries and spatial predicates, like Shapely and GEOS; very large. Novelty from memory: I know of no portable CL version; unchecked. Added 2026-12-15.
49. **Hexagonal hierarchical geospatial index** (geospatial): cell indexing like Uber's H3; a large port, small CL audience. Novelty from memory: I know of no CL port; unchecked. Added 2026-12-14.
50. **Hybrid logical clocks** (distributed systems): timestamps that order events across machines; small, and would fit inside a CRDT library (entry 1). Novelty from memory: unsure; unchecked. Added 2026-12-14.
51. **Behaviour trees** (games and AI): decision logic for game agents and robots; narrow. Novelty from memory: small CL versions may exist; unchecked. Added 2026-12-14.
52. **Wave function collapse** (games): generates maps and textures from example tiles; narrow. Novelty from memory: unsure; a small CL version may exist on GitHub. Added 2026-12-13.
53. **Discrete-event simulation** (games and simulation): process-based simulation like SimPy. Novelty from memory: older CL simulation packages may cover it; unchecked. Added 2026-12-15.
54. **CSL citation processor** (document generation): formats citations and bibliographies from CSL styles, like citeproc-js; very large specification, niche. Novelty from memory: I know of no CL processor; unchecked. Added 2026-12-14.
55. **EPUB 3 writer** (document generation): builds valid EPUB e-books from HTML or s-expressions. Novelty: cl-markless-epub in both dists already writes EPUB from Markless documents (name only, not read on 2026-12-16), so partial prior art. Added 2026-12-16.
56. **Brotli decoder** (data formats and compression): decompress Brotli streams for HTTP clients. Novelty from memory: a CL compression library may already include it; unchecked. Added 2026-12-15.
57. **JMESPath JSON queries** (data formats): a JSON query language with an official compliance suite. Novelty from memory: a CL version may already exist; unchecked. Added 2026-12-14.
58. **Apache Arrow columnar format and IPC** (data formats and parsing): read and write Arrow's in-memory columns and IPC files to exchange tables with Python, R and DuckDB. Novelty: cl-arrowframe in Ultralisp may cover part of it (name only, not read on 2026-12-16). Added 2026-12-16.
59. **Article extraction** (web): pulls the main text from web pages, like Mozilla's Readability. Novelty from memory: the Nyxt browser may have something like it; unchecked. Added 2026-12-14.
60. **Parquet reader** (data formats): reads Apache Parquet files; a big job. Novelty from memory: partial prior art may exist; unchecked. Added 2026-12-13.
61. **CoAP, the Constrained Application Protocol** (networking and protocols): RFC 7252 client and server for small devices over UDP; small CL audience. Novelty: no dist system named for it on 2026-12-16; otherwise unchecked. Added 2026-12-16.
62. **JSON Patch and JSON Merge Patch, RFC 6902 and 7396** (data formats and parsing; web): apply and compute patches to JSON documents. Novelty checked on 2026-12-17: prior art found. egao1980/json-patch on GitHub implements RFC 6902 and 6901. Added 2026-12-17.
63. **mDNS and DNS-SD service discovery** (networking and protocols): find and announce services on a local network. Novelty checked on 2026-12-17: prior art found. 0conf is a pure CL implementation of RFC 6762 and 6763. Added 2026-12-17.
64. **XLSX writer** (document generation): write Excel workbooks with formatting. Novelty checked on 2026-12-17: prior art found. cl-excel in Ultralisp reads and writes .xlsx and .ods. Added 2026-12-17.
65. **Spell checking with Hunspell dictionaries** (text and language): check and suggest spellings from Hunspell's affix and word files. Novelty checked on 2026-12-17: prior art found. Spell (Robert Strandh) and spellcheck already check spelling in CL. Added 2026-12-17.
66. **Minimum-weight perfect matching decoder** (quantum computing): decodes surface-code errors with the blossom algorithm, like PyMatching. Novelty checked on 2026-12-17: prior art found. anatevka is in Quicklisp (from memory: a distributed blossom algorithm). Added 2026-12-17.
67. **Option pricing and Greeks** (finance): prices options and computes their sensitivities. Novelty checked on 2026-12-17: prior art found. wallstreetflets calculates options Greeks. Added 2026-12-17.
68. **Uncertainty propagation** (numerics and scientific computing): numbers that carry their errors through calculations, like Python's uncertainties. Novelty checked on 2026-12-17: prior art found. physical-quantities has numbers with units and uncertainty and propagates errors automatically. Added 2026-12-17.
69. **Raft consensus** (concurrency and distributed systems): leader election and a replicated log for fault-tolerant services, like etcd's raft; hard to test well. Novelty checked on 2026-12-18: prior art found. atgreen/cl-raft on GitHub (MIT, version 0.1.0) is a transport-independent Raft core; it isn't in Quicklisp or Ultralisp yet. Added 2026-12-16.
70. **Knuth–Plass line breaking** (document generation): break paragraphs into lines by minimizing total badness, as TeX does. Novelty from memory: prior art likely; Didier Verna's ETAP experiments with Knuth–Plass in CL; unchecked. Added 2026-12-18.
71. **Debug Adapter Protocol server** (developer tools): lets editors such as VS Code debug Lisp programs through DAP. Novelty checked on 2026-12-18: prior art found. dotcl-dap and cl-cc's dap-server on GitHub, and Lem's DAP plug-ins, already implement it. Added 2026-12-18.
72. **Pure-CL Zstandard decoder** (data formats and parsing): decompress zstd data without the C library. Novelty checked on 2026-12-18: prior art found. modus-lisp/zstd-pure in Ultralisp is a pure CL implementation; cl-zstd binds the C library. Added 2026-12-18.
73. **Stabilizer-tableau simulator** (quantum computing): simulates Clifford circuits efficiently with the Aaronson–Gottesman tableau, like Stim. Novelty checked on 2026-12-18: prior art found. quilc has a stabilizer tableau in src/clifford/stabilizer.lisp. Added 2026-12-18.
74. **Aho–Corasick multi-pattern search** (text and language): find many keywords in one pass over text. Novelty checked on 2026-12-18: prior art found. cl-string-match implements Aho–Corasick. Added 2026-12-18.
75. **2D rigid-body physics** (games and simulation): collisions, constraints and a solver, like Box2D or Chipmunk. Novelty checked on 2026-12-19: prior art found. zkat/squirl on GitHub is a native Lisp port of Chipmunk, and bodge-chipmunk binds the C library. Added 2026-12-19.
76. **FlatBuffers** (data formats and parsing): schema compiler and zero-copy access to FlatBuffers data. Novelty checked on 2026-12-19: prior art found. simoninireland/vl-infer on GitHub has a FlatBuffers parser and builder, and atgreen/cl-arrow and egao1980/arrow-protocol each have FlatBuffers code for Arrow metadata. Added 2026-12-19.
77. **DOCX writer** (document generation): write Office Open XML word-processing files, like python-docx. Novelty checked on 2026-12-19: prior art found. cl-docx in Quicklisp is a reader and writer for DOCX files, and splittist's docxplora works with them too. Added 2026-12-19.
78. **Clifford+T synthesis of single-qubit rotations** (quantum computing): approximate rotations by Clifford+T gates, like gridsynth. Novelty checked on 2026-12-19: prior art found. quilc's discrete compilation approximates RZ by Clifford+T after Ross and Selinger and decomposes the result exactly. Added 2026-12-19.

## Approved

Approved pitches, newest first. Each links to its library's repository.

1. [cl-fermion](https://github.com/thephoeron/cl-fermion) (quantum computing), pitched 2026-12-19: fermion-to-qubit mappings (Jordan–Wigner, parity, Bravyi–Kitaev) and second-quantized Hamiltonians from molecular integrals and lattice models, with Quil output. **Status: pitch only, no code yet.**
2. [cl-structural-diff](https://github.com/thephoeron/cl-structural-diff) (developer tools), pitched 2026-12-18: structural diff, patch and three-way merge for Lisp code, with free text and other languages on the roadmap. **Status: pitch only, no code yet.**
3. [cl-palette](https://github.com/thephoeron/cl-palette) (graphics), pitched 2026-12-17: portable colour quantization and dithering for truecolour images, for GIF, PNG8 and terminal output. **Status: pitch only, no code yet.**
4. [cl-passkey](https://github.com/thephoeron/cl-passkey) (web; cryptography and security), pitched 2026-12-16: portable WebAuthn and passkey verification for Common Lisp web servers. **Status: pitch only, no code yet.**
5. [cl-hnsw](https://github.com/thephoeron/cl-hnsw) (machine learning), pitched 2026-12-15: a portable approximate nearest-neighbour index using HNSW graphs. **Status: pitch only, no code yet.**
6. [cl-flexbox](https://github.com/thephoeron/cl-flexbox) (user interfaces), pitched 2026-12-14: a portable, toolkit-independent flexbox layout engine. **Status: pitch only, no code yet.**
7. [cl-photonic](https://github.com/thephoeron/cl-photonic) (quantum computing), pitched 2026-12-13: simulation of programmable linear-optical (photonic quantum) processors. **Status: released, v0.1.0.**
8. [cl-residue](https://github.com/thephoeron/cl-residue) (testing), pitched 2026-12-03: finds tests that leak state, and the tests they break. **Status: built, version 0.1.0, no release tag yet.**
9. [cl-falsify](https://github.com/thephoeron/cl-falsify) (testing), pitched 2026-12-03: a test framework that treats every test as an experiment. **Status: released, v0.1.1.**
10. [cl-assay](https://github.com/thephoeron/cl-assay) (testing), pitched 2026-12-01: property tests for the contracts of Common Lisp's own extension points. **Status: built, version 0.1.0, no release tag yet.**
11. [cl-feature-matrix](https://github.com/thephoeron/cl-feature-matrix) (developer tools), pitched 2026-11-30: per-implementation projection and checking of `#+`/`#-` code. **Status: built, version 0.1.0, no release tag yet.**
12. [cl-interleave](https://github.com/thephoeron/cl-interleave) (concurrency), pitched 2026-11-29: controlled scheduling and systematic interleaving tests for threaded code. **Status: built, version 0.0.1, no release tag yet.**
13. [cl-failpoints](https://github.com/thephoeron/cl-failpoints) (testing), pitched 2026-11-28: named fault-injection points and systematic failure sweeps. **Status: built, version 0.0.1, no release tag yet.**
14. [cl-api-ledger](https://github.com/thephoeron/cl-api-ledger) (developer tools), pitched 2026-11-27: semantic-versioning checks for Common Lisp libraries. **Status: built, version 0.0.1, no release tag yet.**

## Rejected

1. **Declaration auditing** (CL-WARRANT, working name; testing), pitched 2026-12-10. Folded in: the maintainer decided it was more useful as a test-framework feature than as a library of its own, so it became the basis of [cl-falsify](https://github.com/thephoeron/cl-falsify)'s v0.3 (declaration audit and type profile).
2. **Mutation testing** (CL-MUTATION, working name; testing), pitched 2026-12-02. Withdrawn: not novel, since an earlier survey had found mutation testing in `nerima-lisp/cl-weave` and `KUrushi/nabla`.
