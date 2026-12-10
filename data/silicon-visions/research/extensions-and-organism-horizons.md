# Horizons: Silica extensions and the Organism draft

Research notes for the companion book on possible futures for Silica and Silica extensions. Compiled 2026-12-10.

**Sources read** (read-only; nothing in any source repository was modified)

- PQC_encrypt: `/Volumes/2T/PQC_encrypt` (git, 34 commits, 2026-12-08 to 2026-12-10, last `9a4b5eb`). `README.md`,
  `docs/boards.md`, `docs/packaging.md`, `docs/partner-protocol.md`, `docs/needed-silica-changes.md` (summary table,
  items 14, 18), the `boards/` tree, `git log`. No code was run.
- Columnar: `/Volumes/2T/Columnar` (git, one commit, `8f3a3f3`, 2026-11-01). `README.md`, `DESIGN_PRINCIPLES.md`.
- Motherlode: `/Volumes/2T/motherlode` (git, 6 commits, all 2026-10-31). `README.md`, `design/README.md` (v0.3),
  `design/ordered_multiset.md` §1–§2, heads of `field_motion_and_variable_buckets.md` and
  `ordered_multisets_for_beginners.md`, heading lists of the rest.
- data_structures: `/Volumes/2T/data_structures` (not a git repo). File listing, `Makefile` head,
  `structure_registry.silica` and `OrderedMap.silica` heads, file dates. Compared with the listing of
  `/Volumes/2T/silica/compiler/stdlib/data_structures`.
- Organism: `/Volumes/2T/organism/organism_specification_v_0_3_integrated.md` (480 lines, file date 2026-06-01; not a
  git repo). Read in full.
- Silica: `/Volumes/2T/silica`, branch `pqc-trials-coverage` at `ffbc11f8ed` (2026-12-09). `git grep`-style searches for
  "extension"; read `compiler/design_documents/APPLICATION_IS_ONE_COMPILATION_UNIT.md` in full; passages of
  `ROADMAP.md` (chunks 9, 13; "Transport and storage carriers"; "Later paths"), `silica_device_actor_specification.md`
  head, `esp32s3_board_peripherals_plan.md` status table, `transport_ble_plan.md` head, `tls_quantum_safe_future.md`
  (lines 5, 39, 266), `silica-specification.md` §21.5.1 (AMX).
- First book: `/Volumes/2T/The-Tao-of-Silica/chapters/ch12.tex` ("Fork the language", "What it opens up", "Beyond the
  operating system"), `research/silica-core-principles.md` §1.13, `research/chapter-map.md`.
- Side checks: `/Volumes/2T/swift_metal`, `/Volumes/2T/esp_chip_tooling`, `/Volumes/2T/apple-neural-engine-guide.pdf`,
  `/Volumes/2T/silica_builder`, `/Volumes/2T/SEMP Design` (see §6).

**Citation conventions.** Paths are relative to each repository's root unless written in full. Prefixes:
"PQC:" = `/Volumes/2T/PQC_encrypt`; "COL:" = `/Volumes/2T/Columnar`; "ML:" = `/Volumes/2T/motherlode`;
"DS:" = `/Volumes/2T/data_structures`; "ORG:" = the Organism v0.3 file, cited by its section number;
"Silica:" = `/Volumes/2T/silica`; "DD/" = `Silica:compiler/design_documents/`; "Tao:" = `/Volumes/2T/The-Tao-of-Silica`.
Quotations are verbatim from the file named. Anything marked **INFERENCE** is mine, not the record's. Per the
author's standing rule, quotes here are for the ghostwriter's use; in chapters, paraphrase and keep only short quotes
in footnotes.

---

## 0. Timeline in one table

| Date | Event | Source |
| --- | --- | --- |
| 2021-12-27 to 2022-06 | `swift_metal`: Barney's Swift-to-Metal GPU explorations (pre-Silica) | `/Volumes/2T/swift_metal/swift_metal/main.swift` header; file dates |
| 2026-05-08 | `esp_chip_tooling/experiments`: hand-built ESP32 assembly "hello" apps | file dates |
| 2026-06-01 | Organism Draft Specification v0.3 (local file date) | ORG file stat |
| 2026-06-20 | `silica_builder`: "Build With Silica" Xcode app, initial commit, template only | its `git log` |
| 2026-06-22 to 06-29 | `data_structures` snapshot of the stdlib data structures | DS file dates |
| 2026-10-31 | Motherlode: ideas, goals, "possible Silica implementation designs", icons, in one day | ML `git log` |
| 2026-11-01 | Columnar: initial commit (ideation) | COL `git log` |
| 2026-11-13/14 | Interviews behind ch12's Organism and "disposable software" passages | Tao:`chapters/ch12.tex` footnotes |
| 2026-12-07 | PQC "needed Silica changes" list written | PQC:`docs/needed-silica-changes.md` line 3 |
| 2026-12-08 | PQC_encrypt started: README, Silica change list, CNSA 2.0 flow diagram | PQC `git log` `26be8d2` |
| 2026-12-09 | Silica merges PQC-driven builtins (PRs #107, #109, #110, #113, #115, #116, #117) | PQC:`docs/needed-silica-changes.md` lines 13–40; Silica `git log --grep=pqc` |
| 2026-12-09 | PQC: actors, ML-KEM, ML-DSA, Nucleo pack, partner-protocol design, PQNoise pqKK adopted | PQC `git log` |
| 2026-12-10 | PQC: LMS verification; AES block function; board results on Nucleo and two ESP32-S3 boards | PQC `git log`; PQC:`README.md` "Status" |

The arc: the extensions are very recent. Two (Motherlode, Columnar) were written down in two consecutive days at the
end of October 2026 and are pure ideation. One (PQC_encrypt) went from an empty repository to tested ML-KEM-1024 on
an 80 MHz microcontroller in three days, and pulled about a dozen general-purpose features into the compiler as it
went.

---

## 1. What a "Silica extension" is, per the record

### 1.1 The term

The phrase "Silica Extension" appears in exactly one repository I read, PQC_encrypt:

> "A Silica Extension that implements all the algorithms for PQC 2.0 as expressed by the NSA of the US government."
> (PQC:`README.md` line 3)

> "The algorithms are Silica extensions (reusable packages written in Silica), plus applications where one is useful."
> (PQC:`README.md`, paragraph under the algorithm table)

So, in the record's own words, an extension is a **reusable package written in Silica**. A search of Silica's
`docs/`, `compiler/design_documents/`, `README.md` and `ROADMAP.md` found no definition of "Silica extension"; every
hit for "extension" there means something else (draft spec extensions, ARM's SVE/MTE/SME "extensions", lifetime
extension rules, the `.silica` file extension). **The term is not yet part of the language project's vocabulary.**
Motherlode and Columnar call themselves "library components" and "a Silica library" (ML:`README.md` line 3;
COL:`README.md` line 2).

### 1.2 Libraries are source; one compilation unit

The governing rule is DD/`APPLICATION_IS_ONE_COMPILATION_UNIT.md`, "Stated by Lee, the project owner, on 2026-09-19"
(line 4), headed "Read this before designing anything in Silica: language features, runtime behaviour, libraries…"
(line 3).

- A Silica application is one compilation unit, including "every library it uses, including the standard library …
  Libraries are `.silica` source that is compiled in with the application. They are not separately compiled binary
  modules." (lines 8–14)
- Rule 4: "**Libraries are source.** Design libraries as `.silica` source compiled into the application. Do not assume
  a separately compiled library format, a stable binary interface between separately built modules, or dynamic
  loading of Silica code." (lines 62–64)
- Whole-program facts: one atom table; "at most one" uniqueness rules; type/effect/trait checks over the whole
  application (lines 16–24).
- Today's per-file split build (exit 75 between units, `.iface` files) "exists **only** to keep the compiler's memory
  down. It is not part of the language, and nothing may rely on it." (lines 26–38)

The first book already states this as a principle (Tao:`research/silica-core-principles.md` §1.13; chapter-map line
142). A tension the earlier research flagged: `hot_swap` is listed as a built-in effect for dynamic code load, while
rule 4 rules out dynamic loading (Tao:`research/silica-core-principles.md` open question 12).

### 1.3 How an extension is packaged and shared, in practice (PQC_encrypt)

PQC_encrypt shows what "libraries are source" means when a library must serve very different machines.

- **A program compiles a package, not the library.** `tools/package.py` writes, per program, only the actors and
  functions that program asks for (PQC:`README.md` "How an application uses it"; PQC:`docs/packaging.md`).
  Reason 1: "A program should carry only what it uses" (1 MB flash, 128 KB RAM on the Nucleo). Reason 2: Silica has
  one visibility rule, `export`, with "no way to export a function to some modules and not others, and no way to
  compile a module differently for different targets" (PQC:`docs/packaging.md` "Why there is a packaging tool").
- **Hosted packages merge source.** For macOS/Linux the tool concatenates the chosen modules into one module,
  `pqc_encrypt_actors`, renames `M@F` to `M_F`, and exports only the actors' behaviours, so the buffer functions become
  private and the compiler refuses direct calls (error E1011). For the Nucleo, modules stay separate and exported
  (PQC:`docs/packaging.md` "How the hosted merge works").
- **Installing = listing files in `silica.config`.** The package writes `silica.config.lines`; a program pastes them
  after `Supervisor.silica` and before its own modules. "A program keeps its own copy" of `Supervisor.silica`, "as the
  Silica guide says" (PQC:`docs/packaging.md` "A hosted program").
- **An extension is a supervision tree.** `PqcEncrypt` root supervisor with groups `PqcDigests` and `PqcKeys`; the
  program either starts it as its own tree or adds it as a child of one of its supervisors (PQC:`README.md`).
  Communication is by cast with a single shared message record; "the requester is never blocked."
- **Secrets never leave the extension.** Key-holding actors answer with *handles*; "A program never holds a secret that
  the extension made." (PQC:`README.md` "Keys stay inside the extension")
- **Board packs overlay source.** `lib/` → `boards/<target>/` → `boards/<target>/variants/<name>/`; a same-named module
  in a later layer replaces the earlier one and must keep its interface. "Never change `lib/` or `tools/gen_*.py` to
  suit one board." (PQC:`docs/boards.md`). A planned `pack.json` manifest declares links, roles (partner, controller,
  bridge), whether ML-DSA signing fits, and where keys live (PQC:`docs/partner-protocol.md` "The pack manifest").
- **Generated, not typed.** SHA-2 and Keccak modules are produced by Python generators that compute every round
  constant from the standard: "Edit the generator, not the generated file." (PQC:`README.md` "Testing")
- **Extensions drive the language, by request, not by bundling.** "Cryptography itself stays out of the language …
  Every item below is a general-purpose language or runtime feature that crypto code happens to need heavily."
  (PQC:`docs/needed-silica-changes.md` line 9). And: "A module is written only once every Silica feature it needs is
  in a published compiler." (PQC:`README.md` "Status")

### 1.4 Forking

The first book's ch12 records Barney's advice for data formats: fork the compiler and add the format; offer it back
"with their reasoning and whatever evidence they have gathered", in an era where software is "disposable"
(Tao:`chapters/ch12.tex` "Fork the language", footnote: Interview 2026-11-14). That advice is about *formats inside
the compiler*, not libraries. The record does not say whether extensions are expected to be forked per project in
the same way, but PQC's per-program package generation and board-pack overlays behave like a controlled, local fork of
the source (**INFERENCE**). There is no package registry, version scheme, or dependency manager in anything I read.

---

## 2. The extensions

### 2.1 PQC_encrypt: CNSA 2.0 cryptography in pure Silica

- **Purpose.** All CNSA 2.0 algorithms in pure Silica: ML-KEM-1024 (FIPS 203), ML-DSA-87 (FIPS 204), LMS and XMSS
  (SP 800-208), AES-256, SHA-384/512 (PQC:`README.md` table). The list comes from a `PQC-Gap-Analysis` repository
  (same). Apache 2.0.
- **Status: built and tested, largely.** Done and tested on macOS (Apple Silicon) and Linux AArch64 (Raspberry Pi 5,
  Debian 13) as of 2026-12-09: SHA-2, SHA-3/SHAKE, HMAC, HKDF, AES-256-GCM (constant time), ML-KEM-1024, ML-DSA-87,
  HSS/LMS verification (no signing, by design), all five actors. XMSS not started. Not built on Linux x86-64
  (PQC:`README.md` "Status").
- **Boards named.** ST NUCLEO-L476RG (Cortex-M4, 80 MHz, 128 KB RAM, 1 MB flash; the design target) and two ESP32-S3
  boards. Board results 2026-12-10: on the Nucleo, all function KATs pass from flash, plus ML-KEM timing and the
  key-deriver actor test; the KEM and signer actors run out of actor memory. On ESP32-S3, only the AES and MAC/KDF tests
  fit in RAM, because the board runtime cannot yet run code from flash (Silica change item 21) (PQC:`README.md`;
  PQC:`docs/boards.md` table).
- **Numbers worth a scene.** ML-KEM-1024 on the Nucleo: 1.50 s keygen, 1.73 s encapsulate, 2.81 s decapsulate; on a Mac
  0.65/0.73/0.90 ms. A pqKK handshake costs a Nucleo about 6–9 s; two Nucleos about 15 s (PQC:`docs/partner-protocol.md`
  "Speed on the Nucleo"). Code sizes on Cortex-M4: ML-KEM 288 KB (pack) vs 389 KB (shared); ML-DSA 478 KB, too big
  beside the partner modules; "even a one-line function costs about 870 bytes" because the compiler keeps
  AArch64-style 64-bit virtual registers in memory (same, "Will it fit?").
- **Design principles in evidence.** Actors as the API; handles not secrets; expected failures are answers (atoms such
  as `:pqc_gcm_tag_mismatch`), not crashes; repetition is tail recursion ("Silica has no loops"); descriptive
  `pqc_`-prefixed atoms; constant time; generated constants; known-answer tests against Python/OpenSSL references
  (PQC:`README.md`). Adopt a published, analysed handshake (PQNoise pqKK, CCS 2022) "message for message, with no
  changes", because "A homemade handshake is the most likely place for a serious flaw" (PQC:`docs/partner-protocol.md`
  "The handshake").
- **The partner vision (designed, not built).** Every device, "a NUCLEO-L476RG, an ESP32-S3, a Linux machine or a BEES
  node", is a **full partner** (own keys, end-to-end) and a **subservient partner** (trust from one controller;
  firmware only from the firmware authority). No terminating gateways; **bridges** forward ciphertext they cannot read
  (e.g. ESP32-S3 carrying a Nucleo's UART onto Wi-Fi). "Any device can be the controller, including a BEES node."
  Clusters of boards acting as one partner: "possible, not recommended" (PQC:`docs/partner-protocol.md` "Goal";
  PQC:`docs/boards.md`). Links planned: UART, BLE, Wi-Fi, TCP, USB serial; frames ≤ 4,096 bytes; a link actor
  registered as `:pqc_link` (PQC:`docs/partner-protocol.md` "The link interface").
- **Who uses it.** "Project BEES is the first user, but nothing here is specific to BEES" (PQC:`README.md`). Note: a
  search of `/Volumes/2T/project-bees` found no reference to PQC_encrypt yet; BEES mentions PQC only in the context of
  OTP's own TLS (`contract/what-is-required-to-use.md` line 46). The tests are the only users in the record.
- **What it drove into Silica.** Items merged 2026-12-09: `bxor`, `inline_fn`, `random_bytes` and the `entropy` effect,
  `con_time_fn`/`con_time_eq/lt/select`/`zeroize`, `sar`, `rotl`/`rotr`, bitwise ops on all unsigned widths, byte-order
  loads/stores, `copy_buf`/`fill_buf`, `xor_buf`, `con_time_buf_eq`. Still planned: read-only tables in flash (8),
  buffer views (10), bounds-check hoisting (12), actor memory budget (13), optional host crypto intrinsics behind
  feature detection (14: AESE/AESMC, PMULL, SHA, Armv8.2 SHA-3 `EOR3`/`RAX1`/`XAR`/`BCAX`), Cortex-M4 code size (20),
  ESP32-S3 run-from-flash (21) (PQC:`docs/needed-silica-changes.md` summary). A design ruling visible here: Lee chose
  whole-buffer `xor_buf` over a counted form "for safety, because a count that is in range but wrong gives a silently
  partial XOR" (same, item 18).
- **What it implies (INFERENCE).** (a) Extensions are where Silica meets real workloads and discovers missing
  primitives; the extension stays pure, the language grows general features. (b) The board-pack overlay plus
  per-program packaging is a working pattern for one library spanning servers to microcontrollers. (c) The partner
  protocol is a concrete, small-scale precursor of Organism's "organs" and "capability membranes": a fleet of unequal
  devices with end-to-end trust rooted in enrolment, not in any one machine.

### 2.2 Columnar: a GPU library (ideation)

- **Purpose.** "A Silica library to enable GPU computations." (COL:`README.md` line 2)
- **Status.** "ideation phase … interfaces and implementation choices are not yet settled" (COL:`README.md`); the
  principles are "suggestions for discussion, not settled requirements or claims about implemented functionality"
  (COL:`DESIGN_PRINCIPLES.md` lines 3–4). One commit, 2026-11-01. No code.
- **Principle 1, explicit platform knowledge.** Follows "Silica's principle that programmers know the platform they are
  targeting: the chipset and, where present, the operating system." Targets named: NVIDIA, Apple Silicon, AMD, "and
  future targets". Differences to keep visible: memory (shared vs device memory, transfers, sync), execution
  (workgroup/subgroup, dispatch limits), capabilities (numeric formats, atomics, matrix ops), and environment
  ("OS-managed GPU access versus direct device control on an OS-free target"). "Unsupported operations should fail
  clearly, at compile time where the target and its capabilities are known. CPU fallback should be an explicit
  choice." Common contract candidates: ownership, lifetime, submission, completion, error reporting
  (COL:`DESIGN_PRINCIPLES.md` "Explicit platform knowledge").
- **Principle 2, mathematical vocabulary.** Replace graphics words: shader → compute function/kernel; draw/dispatch →
  submit computation; texture → multidimensional array; render target → output buffer; graphics pipeline → compute
  plan. Rule: "**name the computation by its mathematical meaning, and name hardware controls by their actual execution
  behavior.**" Justified as "in line with Silica's principle of hiding nothing from the developer"
  (COL:`DESIGN_PRINCIPLES.md` "Mathematical vocabulary").
- **Who uses it.** Nobody yet. Motherlode is the obvious consumer (§2.3).
- **Evidence in Silica.** A search of Silica's docs and design documents found **no** mention of "GPU". The spec covers
  CPU-side accelerators only: SVE/SVE2, NEON, SME, and Apple's AMX (`has_amx()`, spec §21.5.1). Motherlode's survey
  likewise says the SIMD map spec "is not evidence of an existing GPU offload pipeline" (ML:`design/ordered_multiset.md`
  §2).
- **Precursor.** `/Volumes/2T/swift_metal` (Swift + Metal compute: `add.metal`, `simplex.metal`, `MetalAdder.swift`,
  `gCompute.swift`), created by Barney 2021-12-27, comment "explorations of how to make calls from Swift to Metal",
  including selecting an external (removable) GPU. Not Silica, but it shows GPU compute interest predates Silica.
- **What it implies (INFERENCE).** GPU support would come as an extension, not a language feature, but Columnar's own
  principles call for compile-time knowledge of target capabilities, which may require compiler cooperation (like
  PQC's item 14 feature detection). On phones, tablets and PCs the GPU is the largest compute resource; Columnar is
  the record's only route to it.

### 2.3 Motherlode: data storage, manipulation, retrieval and mining (ideation)

- **Purpose.** "Library components for data storage, manipulation, retrieval, and mining, built using Silica."
  Goal: "a modern library of composable behaviors … that brings Silica's expressive capabilities together with tight
  GPU integration." (ML:`README.md`)
- **Status.** "initial ideation; all library components, implementation modules, and APIs in this directory are
  proposals." Version 0.3, 2026-10-31 (ML:`design/README.md`). All six commits on 2026-10-31. No code. Its designs
  "do not establish that the compiler currently provides GPU offloading, frozen device buffers, or any proposed
  implementation."
- **Eight peer components.** OrderedMultiset; grouped aggregates; column batches and joins; sparse vectors and
  matrices; time-series and windows; selection sets and bitmap indexes; mergeable sketches; graph analytics. Later
  possibilities: distribution statistics, quantized histograms, vector similarity search (ML:`design/README.md`
  index).
- **Design principles.**
  - Silica's first-class structures, tuples, records, functions, lambdas and actors as foundations; functional,
    immutable values; actors coordinate concurrent work (ML:`README.md` Goals).
  - **CPU and GPU developed concurrently** from the start, with paired conformance checks; "completing the CPU component
    is never a prerequisite for beginning GPU work"; "silent CPU fallback does not satisfy a required GPU path"
    (ML:`design/README.md` "Concurrent CPU and GPU development").
  - Execution request names `backend: CPU | GPU(device_id) | Auto`, `fallback: AllowCPU | RequireRequestedBackend`,
    memory budget, output limit, numeric policy (ML:`design/README.md` "Execution and resources").
  - Immutable publication; no partial results returned as success; exact integer arithmetic or a documented error,
    never wraparound; floating point separately gated (same, "Shared contracts").
  - Actors coordinate coarse batches only: "Do not create an actor per element or assume arbitrary device pointers can
    be shared between actors." Multi-GPU and distributed execution need their own designs (same).
  - Arrow interchange is "a design goal, not a zero-copy promise" (same).
  - User-experience goal: "Enhance and enlighten the user experience by making data operations expressive and
    understandable, helping users reason about their work and discover insights in their data." (ML:`README.md`)
- **Possible uses listed** (as potential, not implemented): big-data processing, in-memory analytical databases,
  telemetry and observability ("Summarize device activity, detect gaps…"), ML feature preparation, search and
  recommendation, fraud and security analysis, scientific analysis, dependency/impact analysis, interactive
  exploration, large-file reconciliation, bounded-memory batch services (ML:`README.md` "Possible uses").
- **Silica grounding.** The OrderedMultiset design records inspection of a pinned Silica commit (`a9f181b687…`) and
  builds on the existing `OrderedMap`/`OrderedSet`/WBT and CSR graph modules, noting that `graph_csr_core`'s freeze is
  "a useful local precedent for immutable snapshots over buffers" (ML:`design/ordered_multiset.md` §2). Fixed decision
  "from the user": two parallel immutable ordered sequences (values, counts) suited to data-parallel work
  (§1.1). The `field_motion_and_variable_buckets.md` note is a mathematical reference for mapping a size to a location
  ("an engineered mathematical representation, not a derivation of the Brazil-nut effect").
- **Who uses it.** Nobody yet.
- **What it implies (INFERENCE).** On servers: an analytics stack in a memory-safe actor language. On personal
  devices: Organism's "memory tissue" of immutable, content-addressed, causally versioned objects (ORG §5) shares
  Motherlode's commitment to immutable publication, which makes Motherlode a plausible query layer over it. Telemetry
  summaries via mergeable sketches fit fleets of small devices that report to larger ones.

### 2.4 data_structures: the standard-library data structures (built, snapshot)

- **What it is.** `/Volumes/2T/data_structures` is not a git repository and has no README. It holds 33 `.silica`
  modules with compiled `.sams` beside them, `silica.config*` files, and a `Makefile` whose header reads "Makefile for
  standard_data_structures generated modules. Compiled with the self-hosted silica-compiler (silica.config batch mode)"
  and points at `../../src`, i.e. it was copied out of the compiler tree. File dates 2026-06-22 to 06-29.
- **Contents.** Traits (`OrderedMap`, `OrderedSet`, `SearchTree`, `Heap`, `PriorityQueue`, `Tree`, `DirectedGraph`,
  `UndirectedGraph`, `WeightedGraph`); B-tree map/set over CSR and node-id representations with adapters; binary and
  d-ary heaps; adjacency, CSR, dense and dense-bitset graphs; a `structure_registry` ("Phase 0 — design-document
  structure family registry", 24 families). Copyright line "Lee Scott Barney — Apache License 2.0". Two stray
  `… copy.silica` files.
- **Relation to today's stdlib.** The current `Silica:compiler/stdlib/data_structures` (2026-12-09) has different
  implementations: Brodal–Okasaki priority queues, skew random-access lists, WBT maps/sets, CSR/dense/WBT graphs, rose
  and binary trees. The June B-tree and heap modules are not there. So DS is a **superseded mid-2026 snapshot** of
  the standard library, not a separate extension (**INFERENCE** from listings; consistent with ROADMAP's record of the
  data-structure redesign, chunk 15).
- **Principle in evidence.** Learn-Silica: persistent structures are each "defined by a **trait** (the queries) and
  one or more **construction modules**", and recursive tuples are only for "building non-naive data structures" inside
  the standard library; application code uses the built-ins (Silica:`docs/learn-silica.md` lines 312, 372).
- **What it implies.** The data structures are the one "library" that ships with the compiler; Motherlode builds on
  them. The record shows the standard library being replaced wholesale within months, which matches the
  "disposable" stance of ch12.

---

## 3. Organism v0.3: what bears on futures across devices

Status: draft, not built. The local file has **no git history, no author line and no date inside**; its file date is
2026-06-01. The first book cites it as `https://github.com/yenrab/organism`, "Draft Specification v0.3"
(Tao:`chapters/ch12.tex`).

**Discrepancies with the first book, to verify:**
- ch12's footnote says "The operating system wars are over. Everybody lost." is "also the opening line of the Organism
  draft". The local v0.3 file opens "# Organism / ## A Distributed Personal and Collective System" and does not contain
  that line (grep for "wars" and "everybody": no hits). Perhaps the GitHub version differs.
- ch12 says "its own pages list the research it still needs". The local v0.3 file has **no research or open-questions
  section** (sections are 1 Purpose, 2 Principles, 3 System Model, 4 Messaging, 5 Memory Tissue, 6 Interfaces,
  7 Networking, 8 Failure Model, 9 Summary). Either the GitHub copy is newer, or ch12 is wrong.
- The file never names Silica except in §2.6 ("Foreign actors are introduced as Silica source structures").

### 3.1 Summary, by section

- **§1 Purpose.** "persistent computational continuity rather than individual machines"; a person's or group's
  devices as "a unified computational organism". Eight adjectives: actor-native, distributed-first, identity-centric,
  capability-secured, persistent by default, self-healing, device-agnostic, collective-aware. "Not derived from" Unix,
  Windows, POSIX, process/thread models, hierarchical filesystems.
- **§2.1 The organism is primary.** Devices are "temporary organs"; the organism persists through device replacement,
  partition, power loss, hardware failure, mobility.
- **§2.2 Actors are the kernel primitive.** No processes or threads exposed. Actors may persist beyond device lifetime,
  migrate between organs, replicate, be supervised.
- **§2.3 Messaging.** Asynchronous only; "no distinction between" local, IPC, RPC, network. Differences are only
  "latency, trust, consistency, availability".
- **§2.4 Persistence is intrinsic.** A kernel capability; survives restart, migration, replication, disconnection,
  organ failure; "not delegated to applications".
- **§2.5 Capabilities.** No global namespaces, no ambient authority, no user/group permissions. Capabilities are
  delegable, revocable, composable, cryptographically verifiable. "Cross-organism trust is never assumed."
- **§2.6 Minimize foreign code.** Foreign actors arrive "as Silica source structures rather than opaque binaries" and
  are analysed, capability-derived, resource-evaluated, behaviourally inspected, **locally compiled**, and run inside
  isolated actor kernels. "Analysis is preventative but not authoritative. Isolation remains mandatory even after
  successful analysis."
- **§3.1 Organism.** Actors, memory tissues, organs, capabilities, routing and supervision structures; a cryptographic
  root identity, continuity history, causal lineage metadata.
- **§3.2 Collective organisms.** Individuals, families, teams, research groups, organisations, communities; nesting and
  federation (Personal participates in Family, Research, Open Source organisms).
- **§3.3 Organs.** Examples: **phone, laptop, home server, wearable, vehicle, cloud node**. Organs contribute
  computation, storage, sensors, interfaces, network access, **energy**. Not authoritative roots; may join, depart,
  sleep, partition, fail.
- **§3.4 Hypervisor.** Minimal substrate: compartment creation, memory isolation, resource accounting, membrane
  enforcement, message routing, compartment destruction, quarantine. No traditional OS abstractions.
- **§3.5 Actor kernels.** Isolated address spaces and private heaps; host one actor, a supervision family or a trust
  domain; compromise is local failure.
- **§3.6 Actors.** Properties: ActorId, IncarnationId, Mailbox, State, Capabilities, PlacementPolicy, PersistencePolicy,
  SupervisionLinks, LineageMetadata. Cannot share mutable memory or map arbitrary memory.
- **§4 Messaging.** Messages asynchronous, immutable, causally tracked, capability constrained; transient, durable or
  replicated. Membranes serialise, validate capabilities, enforce policy, support revocation and quarantine; "No raw
  pointers or shared references cross membrane boundaries."
- **§5 Memory tissue.** No hierarchical filesystem as a primitive. Persistent information is immutable object graphs:
  objects immutable, **content-addressed**, causally versioned, capability protected; may reference objects, actors,
  streams, capabilities. Persistent memory is reached "exclusively through capability-mediated interaction".
- **§6 Interfaces are projections.** "temporary manifestations of actor behavior"; one actor may expose graphical,
  voice, API, notification and ambient-display interfaces simultaneously.
- **§7 Networking.** "not a distinct subsystem"; local, wireless, internet and relay transport are "interchangeable
  routing layers".
- **§8 Failure model.** Organs disconnect, actors crash, kernels fail, messages delay, partitions occur, **clocks
  diverge**, capabilities expire. Correctness from supervision, causality, replication, reconciliation, capability
  security, compartment isolation, "not perfect connectivity".
- **§9 Summary.** "Actors become the fundamental unit of existence. Devices become organs."

### 3.2 Where Organism meets what exists (INFERENCE unless cited)

| Organism idea | Nearest thing in the record |
| --- | --- |
| §2.6 foreign code as source, locally compiled | Silica rule 4 "Libraries are source" (DD/`APPLICATION_IS_ONE_COMPILATION_UNIT.md`); PQC's per-program source packages |
| §2.5 capabilities, cryptographically verifiable | PQC partner protocol: enrolment pins, controller trust lists, revocation; ML-DSA signatures; DD/`silica_actor_capabilities_specification.md` (draft, "mode- and protocol-typed actor capabilities", DD/`README.md` line 116) |
| §3.3 organs of unequal power | PQC partners: Nucleo, ESP32-S3, Linux, BEES node, with bridges and controllers (PQC:`docs/partner-protocol.md`) |
| §4.2 membranes serialise and validate | Silica transport: compiler-generated checks of arriving data (Tao:`chapters/ch12.tex` "A safer edge") |
| §5 immutable, content-addressed objects | Motherlode immutable publication; PQC SHA-2/SHA-3 hashes as the addressing primitive; Silica storage carriers `(:store)` with `(:memory…)` and `(:backing, "<name>.sildat"…)` (Silica:`ROADMAP.md` "Transport and storage carriers") |
| §7 interchangeable routing layers | Silica carriers: TCP, UDP, serial, BLE GATT, Wi-Fi plan (Silica:`ROADMAP.md`; DD/`transport_ble_plan.md`); PQC `:pqc_link` actor and bridges |
| §3.4 hypervisor, §3.5 actor kernels | Silica's OS-free board targets (ESP32-S3, STM32) already run without an OS; nothing in the record yet is a hypervisor |
| §6 projections (GUI, voice, ambient) | ESP32-S3 ST7789 display driver and buzzer as device workers (DD/`esp32s3_board_peripherals_plan.md` items A, C); nothing hosted |

---

## 4. Gaps: extensions Silica would need per class of device (INFERENCE throughout)

Everything in this section is my inference about what would be needed. Evidence that exists is cited in the last
column; where the column says "none", I found nothing in the record.

| Need | Device classes | Evidence in the record today |
| --- | --- | --- |
| **UI / display / windowing / text rendering / input** | phones, tablets, watches, PCs; Organism §6 | ESP32-S3: `device_st7789.silica` over SPI2 redraws a picture; buttons via GPIO worker (DD/`esp32s3_board_peripherals_plan.md` items A, D). Hosted: none. `silica_builder`'s "Build With Silica" Xcode app is an untouched SwiftUI template (2026-06-20). No toolkit, font, layout or accessibility work. |
| **Graphics and GPU compute** | phones, tablets, PCs, servers (ML) | Columnar (ideation); Motherlode's GPU plans; spec covers SVE/NEON/SME/AMX only. Swift/Metal precursor outside Silica. |
| **Neural accelerators** | phones, tablets, PCs, watches | A 307-page "Apple Neural Engine" PDF (LaTeX via pandoc) sits at `/Volumes/2T`; contents not readable here (no PDF text tool), no link to Silica found. Spec mentions AMX, not ANE. |
| **Audio** (playback, capture, codecs, voice for §6) | phones, watches, PCs, embedded | ESP32-S3 buzzer on LEDC at 440/880/2730 Hz (item C). Nothing else. |
| **Storage / persistence / content-addressed store** | all; Organism §2.4, §5 | Storage carriers `(:store)`, memory and hosted file backing (`.sildat`) verified on Apple Silicon and Linux (ROADMAP). Motherlode (ideation). PQC hashes. No flash filesystem on boards; PQC asks where each board's key store lives (open question). |
| **Networking stack** | routers, servers, all connected devices | Hosted TCP/UDP through Fifi socket wrappers in `dangerous_` actors (ROADMAP chunk 9). Ch12: an "early goal" is a network stack in Silica itself. BLE GATT on Linux AArch64 and ESP32-S3 plans; Wi-Fi plan; Ethernet plan (`transport_hosted_ethernet_plan.md`). No routing, NAT, firewalling, packet forwarding, or IPv6 work seen. |
| **Security / crypto / TLS** | all | PQC_encrypt (built); `tls_quantum_safe_future.md` (future; "Do not start from a C-to-Silica or assembly-to-Silica conversion of a TLS library", line 266); BEES TLS engine spikes. |
| **Sensors** | watches, phones, embedded, vehicles (Organism §3.3) | MMA8452Q accelerometer worker over I2C0 on the ESP32-S3 (item G, partly done, `silica_34`–`silica_37`). Device-worker model (DD/`silica_device_actor_specification.md`). No SVD generator yet ("Not implemented"). |
| **Power management / sleep / energy accounting** | watches, phones, embedded; Organism §3.3 lists "energy", "sleep" | None found specific to Silica power states. PQC notes entropy on ESP32-S3 is truly random "only while the radio or the ADC entropy source is on" (PQC:`docs/boards.md`), a hint that power and radio state matter to libraries. |
| **Time and clocks** | all; Organism §8 "clocks diverge" | Not examined in this pass. |
| **Hardware crypto and accelerator intrinsics** | PCs, servers, phones | PQC item 14 (planned): optional intrinsics behind feature detection (§21.0), software fallback. |
| **Platform/OS bridges** (iOS, watchOS, Android, Windows) | phones, watches, PCs | Hosted targets are macOS (Apple Silicon), Linux AArch64, Linux x86-64; boards ESP32-S3, STM32-L476RG; RP2350 started (README only); bare-metal AArch64 not started; RISC-V after; "Windows later (no Windows path exists)" (Silica:`ROADMAP.md` "Later paths"). Nothing for iOS/watchOS/Android. |
| **Data and analytics** | servers, PCs | Motherlode (ideation); stdlib data structures (built). |
| **Fleet trust, enrolment, firmware update** | embedded, routers, IoT | PQC partner protocol (designed), LMS verification (built). |

Observations (INFERENCE):
- The record's extension effort has gone first to the two ends of the spectrum, servers/BEES and microcontrollers,
  with security first. The middle (phones, tablets, watches, PCs with screens) has almost nothing: no UI, audio,
  graphics or OS bridge.
- Every peripheral that exists (display, buzzer, LEDs, accelerometer, UART, BLE, Wi-Fi) exists on the ESP32-S3 badge as
  a device worker. Device workers may be the template for "drivers as extensions".
- PQC's board-pack overlay and `pack.json` are the record's only answer to "one library, many devices". Columnar
  proposes the same idea for GPUs (shared contract, visible per-target differences).

---

## 5. Interview leads

Questions for Barney, each anchored in the record. Tags: [scene] [why] [why-not] [opportunity] [beneficiary] [cost]
[horizon].

1. [why] PQC_encrypt's README is the only place the phrase "Silica Extension" appears. What makes something an
   extension rather than a library, a package, or part of the standard library? Will the term enter the language
   project's own documents? (PQC:`README.md` line 3; no hits in Silica docs)
2. [why-not] "Libraries are source" rules out binary libraries and dynamic loading. For a phone or PC user who
   expects to install apps, what replaces the app store binary? Is Organism §2.6's "locally compiled" source the
   answer? (DD/`APPLICATION_IS_ONE_COMPILATION_UNIT.md` rule 4; ORG §2.6)
3. [cost] PQC needs a Python tool to cut a package per program because Silica has one `export` rule and no per-target
   compilation. Is that a temporary crutch or the intended way extensions are shared? Would you rather the language
   grow a visibility or target mechanism? (PQC:`docs/packaging.md`)
4. [scene] PQC went from an empty repository on 2026-12-08 to ML-KEM-1024 running on an 80 MHz Nucleo by 2026-12-10,
   with about a dozen language features merged on the 9th. What were those three days like? Who or what did the
   work? (PQC `git log`; PQC:`docs/needed-silica-changes.md`)
5. [why] "Cryptography itself stays out of the language" yet transport is in the language. Where is the line between
   what belongs in the compiler and what belongs in an extension? (PQC:`docs/needed-silica-changes.md` line 9;
   Tao:`chapters/ch12.tex`)
6. [why-not] You chose whole-buffer `xor_buf` over a counted form because a wrong count "gives a silently partial
   XOR". How often do extension authors ask for something and get a safer, narrower thing instead? (PQC item 18)
7. [opportunity] [scene] The partner protocol: a Nucleo, an ESP32-S3, a Linux machine and a BEES node, all full and
   subservient partners, with bridges that cannot read what they carry. Describe a real setting where you picture
   this running: a farm, a hospital, a home? (PQC:`docs/partner-protocol.md` "Goal")
8. [cost] A handshake costs a Nucleo 6 to 9 seconds, and a one-line function costs about 870 bytes of Cortex-M4 code.
   What does it take for Silica to be the obvious choice on such small chips, and when? (PQC:`docs/partner-protocol.md`
   "Speed on the Nucleo", "Will it fit?")
9. [beneficiary] Who is PQC_encrypt for beyond BEES? Defence contractors bound by CNSA 2.0, device makers, hobbyists?
   Why the NUCLEO-L476RG as the yardstick? (PQC:`README.md`)
10. [why] Clusters of boards are "possible, not recommended". Why write a design you advise against? Does Organism's
    picture of many organs acting as one face the same security objections? (PQC:`docs/boards.md`;
    PQC:`docs/partner-protocol.md` "Clusters")
11. [horizon] Columnar and Motherlode were both written on 2026-10-31 and 2026-11-01 and have not moved since. Where
    are they now in your plans, and what would start them? (ML and COL `git log`)
12. [why] Columnar renames shaders "compute functions" and textures "multidimensional arrays". Is that only for
    honesty, or is it also about who you want using GPUs: mathematicians and analysts rather than game programmers?
    (COL:`DESIGN_PRINCIPLES.md` "Mathematical vocabulary")
13. [why-not] Columnar insists CPU fallback be explicit and unsupported operations fail at compile time. On a phone,
    where the GPU varies by model, does that mean one binary per device? How does that sit with "libraries are
    source"? (COL:`DESIGN_PRINCIPLES.md`)
14. [scene] `swift_metal` shows you calling Metal from Swift in December 2021, picking an external GPU. What were you
    trying to compute then, and what did it teach you that shows up in Columnar? (`/Volumes/2T/swift_metal`)
15. [opportunity] Motherlode lists telemetry, fraud detection, recommendation and ML feature preparation. Which one do
    you most want to see, and who would benefit first? (ML:`README.md` "Possible uses")
16. [why] Motherlode's goal includes to "enhance and enlighten the user experience … helping users … discover insights
    in their data". What does an enlightening data experience look like to you? (ML:`README.md` Goals)
17. [horizon] The local Organism v0.3 file has no research section and no "operating system wars" line, though ch12
    says both. Is there a newer draft? What research does it list? (ORG; Tao:`chapters/ch12.tex`)
18. [scene] Organism lists phone, laptop, home server, wearable, vehicle and cloud node as organs. Walk me through one
    ordinary day of a person whose devices are organs: what do they see when their phone dies, or when they pick up a
    borrowed laptop? (ORG §3.3, §2.1, §6)
19. [why] Organism says organs contribute "energy". What does it mean for a device to contribute energy to a
    computational life? (ORG §3.3)
20. [why-not] Organism has a hypervisor and actor kernels, but Silica already runs on boards with no operating system.
    Why a hypervisor at all, rather than Silica's own runtime on bare metal? (ORG §3.4–§3.5; Silica OS-free targets)
21. [opportunity] A family organism, a research organism, an open-source organism. Which collective would you build
    for first, and why? (ORG §3.2)
22. [cost] Organism replaces files with content-addressed, immutable objects. What do people lose? How does someone
    hand a document to a person outside their organism? (ORG §5, §2.5 "Cross-organism trust is never assumed")
23. [horizon] Which extensions would Organism need before a first organ could run: storage, display, a network stack
    in Silica, capabilities? What is the smallest Organism you could build next year? (ORG; §4 above)
24. [why-not] Phones, watches and PCs are almost absent from the record: no UI, audio, graphics or iOS/Android path,
    and Windows is "later". Is that a choice of order, a judgement that those platforms are closed, or a sign that
    Organism, not apps, is how Silica reaches them? (Silica:`ROADMAP.md` "Later paths")
25. [scene] The ESP32-S3 badge already drives a display, a buzzer, 24 LEDs, buttons and an accelerometer from Silica.
    Is that badge a tiny prototype of a watch or a wearable organ? What would you build on it next? (DD/
    `esp32s3_board_peripherals_plan.md`)

---

## 6. Side checks: other directories

| Path | Silica-related? | Notes |
| --- | --- | --- |
| `/Volumes/2T/swift_metal` | Not Silica; precursor | Xcode project, Swift + Metal compute experiments by Barney, 2021-12-27 to 2022 (one file touched 2025-06-06). Relevant to Columnar's background. |
| `/Volumes/2T/esp_chip_tooling` | Yes, tooling | `esp-idf` plus `experiments/` (hand-written assembly `hello.s`, build/flash scripts), 2026-05-08. CMake logs reference `/Users/yenrab/2T/silica/AArch64/silica-compiler/src`. Early ESP32 bring-up work behind the ESP32-S3 port. |
| `/Volumes/2T/apple-neural-engine-guide.pdf` | Unclear | PDF metadata: title "Apple Neural Engine", 307 pages, producer "LaTeX via pandoc". Text not extracted (no `pdftotext`/`pypdf`). No Silica link found. Possible accelerator research; ask (lead 24 or add one). |
| `/Volumes/2T/silica_builder` | Nominally | "Build With Silica" SwiftUI Xcode app, one commit 2026-06-20, still the "Hello, world!" template; plus `start_mlx.sh` / `server_start_mlx.sh`, which launch a local MLX chat model (DeepSeek-R1-Distill-Qwen-7B-4bit). Intent unknown: perhaps a Mac front end for building Silica with a local LLM. Ask. |
| `/Volumes/2T/SEMP Design` | Precursor | Four Mermaid diagrams (client and server connection FSMs, TRUST full and token handshakes over TLS 1.3, ALPN "trust/1"). Belongs to BEAM_SEMP, covered in Tao:`research/precursors-swerl-and-bees.md`. |

---

## Resolution (added 2026-12-10, after this note was compiled)

The two conflicts with *The Tao of Silica* ch12 noted above come from the local
copy (`/Volumes/2T/organism/organism_specification_v_0_3_integrated.md`), which is
older than the published one. The GitHub README (github.com/yenrab/organism,
Draft Specification v0.3) opens with "The OS wars are over. Everybody lost." and
has a "Potential future research areas" section (README line ~1079). Ch12 is
correct. **Cite the GitHub version, not the local file.** It also states
Organism's scope directly: laptops, phones, servers, tablets, wearables and
embedded systems as organs; execution on an Organism hypervisor hosting one slim
actor kernel per actor.

## Author note on PQC_encrypt (2026-12-10)

The author says PQC_encrypt is well underway for boards *and* hosted
environments. Read "partly on boards" above in that light: by 2026-12-10 the
AES-256 block function and AES-256-GCM are tested on macOS, Linux AArch64, the
Nucleo and both ESP32-S3 boards [c:79869a6, c:f708aea]; ML-KEM-1024 runs on the
Nucleo from a smaller pack module [c:a205955]; the PQNoise pqKK handshake was
adopted [c:017a4af]. See `data/silicon-visions/interviews/progress.md`.
