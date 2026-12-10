# Horizons: Project BEES, the to-silica transpilers, and the BEES-Silica request exchange

Research notes for the companion book on possible futures for Silica, Project BEES and Silica extensions.
Compiled 2026-12-10. Read-only: nothing in any source repository was changed.

**Sources read**

- Project BEES: `/Volumes/2T/project-bees`, branch as checked out, HEAD `ebb3bbf` (2026-11-23), 81 commits. Read:
  `README.md`; `documents/semp.md`, `trust.md`, `tempus.md`; `contract/so-you-want-to-write-a-compiler.md` (head),
  `contract/what-is-required-to-use.md`; `development-plan/roadmap.md` (header, §1, §2, Release 1.0, Post-1.0, §6
  decisions D1 to D48, §7 risks), `gap-ledger.md` (header, selected rows, §3 Track S rows, §5 Not provided),
  `tempus-design.md` (§13, §16, §17, OQ-15, OQ-18, NQ-6), `tempus-progress.md` (tail), `inter-nodal-modes.md` §5,
  `silica-defects.md` (latest sections), `spikes/S11-balancing-through-migrate.md`, `spikes/N0d-store-config.md`;
  `src/shim/bees_place.silica` (header comment); `examples/esp32s3_balance/run.sh` and its local, git-ignored build
  logs; the uncommitted `examples/esp32s3_trust_serial/`; `example_tempus_clients/README.md`; `git log`.
  Working tree at reading time: one modified file (`src/trust/bees_trust_frame.silica`, +145/-27) and one untracked
  directory (`examples/esp32s3_trust_serial/`, files dated 2026-11-22).
- to-silica: `/Volumes/2T/to-silica`, HEAD `04699dd` (2026-11-14), 5 commits, clean tree. Read: `README.md`,
  `HOWTO_language_creators.md` (§0 to §2 and headings), `APP_GAPS.md` and `SENDER_GAPS_STATUS.md` (heads, the
  "Proposed contract additions" table), `contract/tcp-transport-v1.md` (head, §1, §3, §7.4, H-table rows),
  `silica-sink/silica_sink_design.md` (§0), `silica-sink/STATUS.md` (head), the four `*-to-silica/README.md`.
- `/Volumes/2T/silica-requests.md` (BEES to Silica, headed "draft, 2026-11-18") and
  `/Volumes/2T/silica-requests-replies.md` (Silica to BEES, "Reply date: 2026-11-17").
- First book, for what is already said: `/Volumes/2T/The-Tao-of-Silica/research/precursors-swerl-and-bees.md`
  (compiled 2026-11-13) and `/Volumes/2T/The-Tao-of-Silica/chapters/ch12.tex`.

**Citation conventions**

- `BEES:` = `/Volumes/2T/project-bees`; `TS:` = `/Volumes/2T/to-silica`; `REQ:` = `/Volumes/2T/silica-requests.md`;
  `REP:` = `/Volumes/2T/silica-requests-replies.md`; `Tao:` = `/Volumes/2T/The-Tao-of-Silica`.
- Paths are relative to the repository root after the prefix. Commits are short hashes from that repository's log.
- Decision ids (D1 to D48), gap ids (S-n), Silica defect ids (SD-n), TEMPUS open questions (OQ-n, NQ-n) are BEES's own.
  Contract rule ids (T…, H…) are to-silica's.
- **[Inference]** marks anything that is my reading rather than something the record states. Everything else is
  sourced. Quotations are for the researcher; per the house rule, chapters paraphrase and keep short quotes for
  footnotes.

---

## 1. Two cautions before the facts

1. **The BEES documents lag the code.** `BEES: README.md` and `documents/semp.md` / `tempus.md` still say TEMPUS "is
   planned for after the first release and is not built yet". The log shows TEMPUS milestones T0 to T7 (in part) and
   clients C1 to C3 built 2026-11-18 to 11-21 (`f3af955`, `0568335`, `e7717d1`, `1e9d7f6`, `407e4f3`), after the
   owner ruled "all TEMPUS now, in parallel" (`BEES: development-plan/tempus-design.md` OQ-18, 2026-11-18), which
   explicitly "changes D12's placement". Treat the README's TEMPUS status as stale.
2. **The request/reply dates are inverted.** `REQ:` is headed "draft, 2026-11-18" and `REP:` "Reply date:
   2026-11-17". File times are 2026-11-17 14:39 (requests) and 21:42 (replies). The request file also refers to
   `/Users/yenrab/project-bees` and `/Users/yenrab/silica`, a different machine from the `/Volumes/2T` checkouts.
   [Inference] the header date is a slip; the reply came the same day. Ask the author (lead 19).

---

## 2. What has changed in BEES since mid-November 2026

The first book's snapshot is `Tao: research/precursors-swerl-and-bees.md` (54 commits, to 2026-11-10; quotes from the
tree of 2026-11-13). Since 2026-11-13 there are 22 more commits (to `ebb3bbf`, 2026-11-23); 21 are recorded as
co-authored by Claude models (Fable 5.2, Sonnet 5.5, Opus 5.5) (`git log --since=2026-11-13`). No commit after
2026-11-23; the board TRUST experiment of 2026-11-22 is uncommitted.

### 2.1 Timeline, 2026-11-13 to 2026-11-23

| Date | Change | Source |
| --- | --- | --- |
| 11-13 | Pin to `silica-999916` (SD-41 fixed); domain-addition PR merged | `69f6286`, `112e17d` |
| 11-16 | `bees.config` reader (N0.2), resolver and limits (N1), **TRUST over mutual TLS 1.3** (N4.1, OpenSSL 4.1.0 minimum) | `d55d167` |
| 11-16 | D43 pins-only peer trust (no CA needed), D44 per-peer opt-in to classical X25519, D45 one-at-a-time credit | `3a36fe0` |
| 11-17 | Reconnect with explicit redial (no defaults), multi-link nodes, ordered teardown; one resolver (D42 Option 1); three-node meshes in both modes | `b38c37c`, `0fc6a08` |
| 11-17 | `native/` restructured: common, `macos/`, placeholders for `linux/`, `esp32s3/`, `nucleo/`; goldens carry a platform id; parallel and remote trial runner | `e4ece02` |
| 11-18 | **Linux x86_64 port**: "No compile failure, no compiler crash" across the trial tree | `fc2157d`; `BEES: development-plan/silica-defects.md` 2026-11-18 |
| 11-18 | **Mac-Linux interchange**: BEAM mode and TRUST over TLS between two machines over a real network | `8ce3e38`; `spikes/X1-mac-linux-interchange.md` |
| 11-18 | **TEMPUS** design with 25 owner rulings and 7 follow-ups; T0 view, T1 store, T2 frames, C1 client codecs, T4 admission (Ed25519) | `f3af955`; `tempus-design.md` §13-14 |
| 11-18 | D46 run-time configuration through Silica's `(:store)` carrier; D47 one literal decode ceiling (both answers to Silica rejections, §5 below) | roadmap §6 |
| 11-19 | TEMPUS T3 (networked nodes), T5 (TLS link), T6 **bridge node** (TRUST and TEMPUS in one program), C2/C3 clients; **N5 TRUST multiplexing** (sessions, GOAWAY, backpressure); **N2T BEAM-mode TLS interoperating with stock OTP 27 and 28**; codec coverage; wire **fuzzer** (F1) | `0568335` |
| 11-19 | D48: logs go through the storage transport, not standard output (fuzzer finding F1-7: an undrained `println` stops a node) | `e7717d1`; roadmap D48 |
| 11-20 | **Five-node TRUST complete mesh** example, 20 directed pairs over mutual TLS 1.3; a config that asks BEAM mode for TRUST or TEMPUS is refused | `98201a2`; `examples/trust_mesh` |
| 11-20 | TEMPUS clock choices configurable, no defaults; test frames moved out of the library ("production nodes hold no tick or clock code") | `1e9d7f6` |
| 11-20 | **Swift and Kotlin** example TEMPUS clients (Swift over OpenSSL 4.1.0, Kotlin on JDK 27 alone) | `8041473` |
| 11-21 | Clients split into library + driver in four languages (Python, Kotlin, Swift, Silica) with **gossip discovery**; a **mixed four-language TEMPUS network** on one machine | `407e4f3`; `example_tempus_clients/README.md` |
| 11-21 | Compiler pins per platform (macOS, Linux x86-64, Linux AArch64); trials run on Mac, Linux x86-64 and **Linux AArch64** at once | `7185c86`, `acf4e24` |
| 11-22 | (uncommitted) **ESP32-S3 board answers TRUST `trust/1` frames over native USB serial** to a Mac peer; explicitly "NOT a TRUST node" (no TLS, identity, token or whitelist) | `BEES: examples/esp32s3_trust_serial/board/device_bees_board_serial.silica` header; `expected/` |
| 11-23 | **BEAM-style load balancing across cores** (`src/shim/bees_place.silica`): same code on hosted carrier threads and on raw board cores; trial `a06_place` on three hosted platforms; ESP32-S3 example | `ebb3bbf` |

### 2.2 The five changes that matter most for a futures book

1. **The balancer exists and ran on a chip.** `bees_place.silica` maps the BEAM's `check_balance` onto Silica: one
   run-queue actor per core, a coordinator that, after a budget of reported work, sets the migration limit at the
   average and pairs fullest with emptiest, moving processes with `migrate_actor` (header comment). Because "Silica's
   runtime reports no load, so the processes do" (same). Not built: work stealing, load compaction, per-priority
   limits, since Silica reports neither idle cores nor load (`ebb3bbf` message). On the ESP32-S3 (two cores), the
   balanced run ended "workers per core: 2 2" at 15,213 dispatches/s against the control's "4 0" at 7,748
   (`BEES: examples/esp32s3_balance/build/*.log`, local and git-ignored; the run script requires at least 1.5x).
   [Inference] roughly a doubling, i.e. the second core put to use; one run, unreviewed.
2. **TRUST is real, not "being rebuilt".** `Tao: chapters/ch12.tex` says the trust layer "is being rebuilt there".
   By 11-20 it runs over mutual TLS 1.3 with pins, whitelists, tokens, suspicion and quarantine, windowed
   multiplexing (N5), a five-node mesh, across Mac and Linux machines.
3. **TEMPUS jumped the queue.** Planned post-1.0 (D12), it was pulled forward by the owner on 11-18 (OQ-18) and built
   in about four days to the bridge stage, with BEES's design declared "the first TEMPUS wire specification,
   `tempus/1`, to be offered back to SEMP" (`tempus-design.md` header, OQ-1). Only T8 (churn and soak measurement)
   is not started.
4. **Three hosted platforms, one board in play.** Apple Silicon, Linux x86-64, Linux AArch64 all carry goldens
   (`acf4e24`). The ESP32-S3 has two working experiments (balancing, `trust/1` over serial).
5. **Interop with stock Erlang reached TLS.** BEAM mode with TLS against stock OTP 27 and 28 (`0568335`), and the
   live trial was adapted to OTP 29's hybrid post-quantum default (`tempus-progress.md` tail, `n2t_live`).

### 2.3 What has not changed

- Status line: "Currently BEES is in its inception phase." (`BEES: README.md`)
- No external language compiler has passed integration I3 (roadmap §7 names this as the top risk). to-silica's senders
  exist (§4) but no record says they pass BEES's conformance kit.
- `bees.config` reader exists (N0.2), but the store-carrier reader for D46 is in a probe/example form
  (`spikes/N0d-store-config.md`: "Not done here, by instruction: converting the existing trials").
- External security review (Release 1.0 item 6): no record of it.

---

## 3. BEES's stated scope, plans and horizons

### 3.1 The definition, unchanged

BEES "is the shim that lets BEAM languages (Erlang, Elixir, Gleam, LFE) be compiled to Silica", "built in Silica and
is meant to sit where a conventional BEAM would, while adding first-class support for running and balancing work
across many cores and across a network" (`BEES: README.md`). Rule: "possible, not easy" (D19). The target contract is
"for the author of any language-to-Silica compiler, BEAM language or not" (`BEES: contract/so-you-want-to-write-a-compiler.md`, status line).

### 3.2 Multi-core balancing

- Ownership: Silica schedules each core; BEES balances across cores through `migrate_actor()` (D3; README "Multi-core").
- Hosted: "balances BEAM-style between the Silica runtime's carrier threads, and exclusive placement is never
  guaranteed, because the OS owns the cores." Raw chip: "balances BEAM-style-ish directly onto the cores, and a pin is
  exclusive." (README)
- Built 11-23 (§2.2). Silica defect SD-60 found on the way: on hosted targets a spawn naming core 0 is not put on core
  0's carrier, so the balancer places actors with `migrate_actor` instead (`silica-defects.md`).
- Roadmap risk: "Balancing only through `migrate_actor()` is too coarse: the runtime gives no load data"; mitigation:
  BEES counts its own work and "asks Silica for scheduler statistics if they prove necessary" (roadmap §7).
- Gap ledger promises more than is built: "overload protection, runaway watchdog", "keeps cores reserved for blocking
  and dangerous actors" (gap-ledger §1.7).

### 3.3 Distribution and network

- **Two modes, never on one node.** SEMP/TRUST (default) and standard BEAM distribution ("an explicit downgrade").
  "No single node can be both a BEAM node and a SEMP node... a network of nodes is only as secure as its least secure
  node." Forking BEES to bridge them "is highly discouraged" (README, last section).
- **SEMP = TRUST + TEMPUS.** TRUST for "nodes that stay up", one request per connection, certificate identity (SHA-512
  of DER), whitelist per peer and per function, silent refusal, suspicion and quarantine, no EPMD, no cookie
  (`documents/trust.md`). TEMPUS for "phones, laptops, browsers and other short-lived members", Cyclon gossip,
  three peer groups (edge, bridge, sentinel), producer-signed short-lived tokens, proof of key possession, platform
  attestation for phone apps (`documents/tempus.md`).
- **Bridges** are a SEMP node running both TRUST and TEMPUS with two unlinked identities and two keys; "Nothing an edge
  sends is passed to a TRUST node as it arrived" (`tempus-design.md` §17.2, §17.4). Per-peer score, rate and in-flight
  bounds protect TRUST from ephemeral misbehaviour; all numbers are the bridge application's, BEES has "no defaults"
  (§17.5). Admitted limit: it cannot "stop an attacker who can get many valid tokens"; the producer's issuance
  (attestation) is that limit (§17.5).
- **Reachability limit (first build):** "every TEMPUS node, edges included, has a reachable listen address";
  relaying for edges behind address translation "is later work" (OQ-15 ruling). The design itself notes phones and
  browsers "usually cannot" accept connections.
- **Post-1.0 list** (roadmap): BEAM mode L3/L4 (remote spawn, BEES's own `erpc`, `rpc`, `net_kernel`, `global`, `pg`);
  hot code upgrade on Silica dynamic linking and `hot_swap` (S-12); `trust/2` remote links over TRUST (D9); "Ports to
  more Silica emitters"; native-edge retirement (TLS to Silica TLS intrinsics S-13, constant-time compare to `CtMask`).
- **Not yet decided:** D27, TLS 1.3 session resumption in TRUST, "decided on B1's latency numbers".
- **Name resolution:** BEES's own `getaddrinfo` edge by ruling (D42, 2026-11-12), with a "STATED GOAL (kept):
  resolution moves fully to Silica" once Silica offers IPv6 dialing and a resolver-capable transport (D42). Silica's
  reply of 2026-11-17 says its `(:tcp)` carrier now accepts "a name... resolved, with timeouts" and IPv6 (`REP:` "tcp
  carrier addresses"). [Inference] the precondition for retiring BEES's resolver may already be met; the record does
  not show BEES acting on it.

### 3.4 Raw-board running

- Platforms for 1.0 (D29, amended by D40): three hosted targets plus the ESP32-S3; NUCLEO-L476RG added as a TLS
  target. Bare-metal AArch64 dropped (2026-09-17).
- Boards reach TCP/IP (lwIP under ESP-IDF) and TLS (Mbed TLS) through the native edge; "Silica writes no TCP/IP stack"
  (Release 1.0 item 8; S-22). Configuration embedded at build time on targets without a filesystem (D26, D37).
- Boards are **not TEMPUS nodes** in the first build: Mbed TLS has no Ed25519 (NQ-6); "Mbed TLS is watched".
- Ports to external programs are "Not available on the ESP32-S3, which has no processes to spawn" (gap-ledger row
  for `open_port`).
- The 11-22 board experiment: the board image is 235 KB of IRAM text, heap 133,184 bytes, five actors
  (`examples/esp32s3_trust_serial/measure/out.txt`). The parts that ran on the board are "the parts of BEES that are
  pure Silica": frame codec, forbidden guard, framing (board source header).

### 3.5 Term model, ETS, ports, NIFs

- Term model: `bees_term` as Silica types; atoms are Silica atoms; binaries are `buf(uint8)` + bit length, "never a
  Silica `string`" (roadmap §1 item 1). But **any-type terms are the language transpiler's**: "an any-type term is not
  supported by Silica; the language transpiler handles it, not BEES and not Silica" (gap-ledger §2, `bees_etf` row).
- ETS: planned `bees_table`, actor-owned `wbt_map` tables (set, ordered_set, bag, duplicate_bag), deleted by the exit
  hub when the owner exits (gap-ledger §1.5). Concurrency guarantees are not provided: "Silica actors share no mutable
  memory, so every table access is serialized through the table's owner" (§5). Silica's transport design lists "BEES's
  ETS and DETS substrate" as later work (`Tao:` precursors note §2.5 iii). No record of ETS being built.
- Ports and NIFs: no `open_port`, no `load_nif`; each compiler reworks them into a Silica actor wrapping a foreign
  call in a `dangerous_*` module (D13). BEES's own `gen_tcp`, `gen_udp`, `inet`, `file` in Silica (D24).

### 3.6 Post-quantum cryptography

- Hosted TRUST requires the hybrid group **X25519MLKEM768**; OpenSSL minimum is "the latest release that supports"
  it, 4.1.0, enforced at compile, build and run time "with no exception" (`contract/what-is-required-to-use.md` §1-2).
- Boards: relaxed to classical X25519 because no Mbed TLS release has the hybrid group (D41); "revisited when Mbed TLS
  adds the group".
- Mixed fleets: a hosted node stays hybrid-only except for peers marked `classical_allowed_certs`; a classical
  connection from an unmarked peer is refused before any TRUST byte (D44).
- BEAM-mode interop: OTP 29 offers TLS 1.3 with x25519mlkem768 first; the live trial pins x25519 for the stock node
  in some scenarios, and "whether a scenario of a stock node on the hybrid group is wanted" is left for the owner
  (`tempus-progress.md` tail).
- [Inference] BEES treats post-quantum key exchange as a floor on capable machines and a known, per-peer, audited
  exception on small ones: a policy shape that could recur in any Silica fleet.

### 3.7 TRUST/SEMP and churn

- TEMPUS is the churn answer; T8 "Churn and soak measurements (hosted platforms...)" is "not started"
  (`tempus-design.md` §13). So no churn numbers exist.
- Membership by gossip spreads bridge load "without a balancer" (each edge holds a random subset of bridges, §17.3).
- Clock handling is explicit: `clock_back follow/hold/stop`, `clock_fail continue/pause`, no defaults; a node whose
  clock fails "admits nobody and stops ticking until it is read again" (`1e9d7f6`, `98201a2`).
- Ch. 12 of the first book already names BEAM_SEMP's ideas going forward in BEES: "peers that come and go, networks
  that drop and switch beneath a conversation, peers judged by how they behave over time" (`Tao: chapters/ch12.tex`).
  [Inference] "networks that drop and switch beneath a conversation" is not visible as a built feature; TRUST's one
  request per connection and reconnect-with-redial are the nearest things.

### 3.8 Performance figures in the record (useful as "where it stands")

- TLS TRUST rate about 40 calls per second with one-at-a-time credit, kept until Silica fixes SD-43 (D45).
- Plaintext distribution: 311 round trips per second, 6.3 MiB peak per node, one run (roadmap table, 2026-11-10).
- Spike S3 (2026-09-17): 4,093-actor ceiling on macOS when every actor was a pthread; on 2026-11-20 the default stack
  reservation is shown to follow machine memory plus swap (`silica-defects.md` notes).
- Carrier leak: about 500 MiB per million links before Silica's fix (`REQ:` A2); after the fix "some growth remains"
  (`REP:`).
- [Inference] these are prototype numbers; a futures chapter should not present them as capacity.

---

## 4. to-silica: any language can target Silica

### 4.1 What it is

"A collection of officially tracked transpilers from various languages to silica." (`TS: README.md`, line 2.) Created
2026-10-25 with reserved directories for Erlang, Elixir, Gleam **and Haskell** (`55f7cfc`); working content arrived
2026-11-14 (`647bed4`: "Add silica-sink, the contract, and Erlang, Elixir and Gleam senders (all at 0 gaps)").

**The architecture splits a compiler in two over TCP.**

- A **sender**, written by the language's owner "in any language you like" (in practice each PoC is in its own
  language: the Erlang sender in Erlang, Elixir in Elixir, Gleam in Gleam), parses, type-checks, decides every data
  type and numeric conversion, lowers its own language's semantics (e.g. code around a `receive`), and sends each
  top-level form as one ETF frame (`TS: HOWTO_language_creators.md` §1; `contract/tcp-transport-v1.md` §1-2).
- The **transpiler**, `silica-sink/`, is one Silica application shared by all languages. It "validates and stores
  frames and prints Silica. It infers and converts nothing." (README.) "Every byte the transpiler handles moves through
  Silica's transport": `(:tcp)` in, `(:store)` for everything it keeps, including output (contract §1). It writes the
  Silica units plus BEES manifests and the BEES lowering-choices file.
- The **schema is a Silica unit**: `contract/tcp_transport_v1.silica` is "Written in Silica, the one language every
  participant targets, so it favours no source language. It is a real Silica unit: its functions are the transpiler's
  decoders, so the schema and the implementation cannot differ." (contract §0, authority table.)
- Relationship to BEES: "a transpiler in this repository **is** a BEES language-to-Silica compiler, split in two at
  this contract" (contract, "Related").

### 4.2 Which languages, and how far

| Language | State | Source |
| --- | --- | --- |
| Erlang | PoC sender; `demo.erl` and `actors.erl` transpile `ok`, 0 gaps, and run as Silica programs; splits functions at a `receive` | `TS: README.md`; `APP_GAPS.md` |
| Elixir | PoC sender; both examples `ok`, 0 gaps | same; `SENDER_GAPS_STATUS.md` 2026-11-14 |
| Gleam | PoC sender; `demo.gleam` 46 of 47 calls match (the 47th is a `panic` that fails in both); `actors.gleam` 17 of 17 | `APP_GAPS.md` top table |
| Haskell | Directory reserved, one-line README, no code | `TS: haskell-to-silica/README.md`; `55f7cfc` |
| LFE | Named in BEES's scope; absent from to-silica | `BEES: README.md`; `TS:` tree |

Known differences after the 0-gap milestone (APP_GAPS top): floats printed to at most 15 decimal places, cut not
rounded ("Silica (limitation observed)"); selective receive not kept (warning `T4004`, open); a function that waits runs
only as a process (T9.13). Proposed contract additions P1 to P15 cover trapping exits, foreign calls, `try`/`catch`,
references, pins, rebinding, supervisors, monitors, number-to-text (Silica "has no integer-to-text or float-to-text
builtin", P14) and keeping selective receive (P13) (`SENDER_GAPS_STATUS.md` "Proposed contract additions").

### 4.3 Two profiles: through BEES, or straight to Silica

- `:bees` profile: output uses BEES units; untyped values become `bees_term` cells; "Every high-level construct is
  available." (T7.9)
- `:silica` profile: "the output uses no BEES unit. **Every value must have a type**"; process constructs H20-H25,
  H38, H39 are unavailable; "This profile is for statically typed languages that want plain Silica." (T7.10)
- [Inference] This is the record's clearest statement that BEES is one route among others: a dynamically typed BEAM
  language goes through BEES; a statically typed language (Haskell's reserved slot fits here, but no document says
  so) could target Silica directly. Worth confirming (lead 8).

### 4.4 The HOWTO for language creators

- Status 2026-11-13, "A guide, not a contract", "written to be given to an LLM together with the contract: it is
  ordered as the work is ordered, and every step names the rule it rests on." (HOWTO head.)
- The rule "most senders get wrong first": "The language side decides all data types. The transpiler never infers a
  type and never converts a value implicitly." (HOWTO §2; contract §8.6, decided 2026-11-13.)
- Route: copy the nearest PoC, get one function through **check mode** (validation with no storage), then work
  construct by construct (HOWTO §0, §4, §6). Gaps are declared, not hidden: the sink writes "a failing stub for each
  gap, and a diagnostic" (HOWTO §1).
- Same generation discipline as BEES's contract: "Do not invent", stop on "open" items, determinism byte for byte,
  "fix the sender, not the test" (contract §0).
- Constraint passed through from Silica: records decode with at most 4 fields and tuples with at most 8 elements
  (contract §0, measured 2026-11-12). Silica later lifted the four-field record limit for the derived decoder (`REP:`
  C1, "Done"). [Inference] the schema's nesting may be a fossil of a limit that no longer binds.

### 4.5 What it implies for the ecosystem

Record:

- Security posture of the transpiler itself: listens on 127.0.0.1 only, "no authentication and no encryption";
  "Remote and authenticated transpiling waits for BEES's TRUST mode and is **open**." (T3.1, T3.2.)
- The senders stay in their own ecosystems: "nothing is sent unless your own compiler accepted the program" (HOWTO §1).

[Inference], each to be tested with the author:

- **Language owners keep their front end.** Each community writes its sender in its own language and tools; Silica
  owns only the back half. The barrier to "a language targets Silica" becomes writing a codex and passing check mode.
- **LLM-generated senders are the intended path.** Both the BEES contract and to-silica's contract are written for a
  generator; the 0-gap results were reached in two days (11-13 to 11-14).
- **A shared transpiler is a single point of truth and of change.** Every language sees one printer, one set of BEES
  mechanics, one Silica limit set; a change in Silica lands once.
- **Transpiling as a networked service** becomes possible once TRUST can protect it (T3.2): a build farm or a device
  that receives frames rather than binaries.
- **The ecosystem bet**: Erlang/Elixir/Gleam programs on machines the BEAM cannot reach (ch12 already says this), and
  statically typed languages reaching Silica without BEES.

---

## 5. Silica and BEES: who changes for whom, and why

### 5.1 The rules of the relationship (record)

- First book: "When the two projects conflict, Silica wins and BEES changes. ... Silica provides transport; BEES
  manages it." (`Tao: chapters/ch12.tex`, "Speaking an old friend's language".)
- BEES: "BEES and Silica change only where something would otherwise be impossible" (roadmap §1); "BEES never fixes
  them in Silica" (`silica-defects.md` line 3); "BEES works around what it can, records the workaround, and does not
  change the Silica tree" (`REQ:` status).
- Silica: "A request is not a command; these are decisions with reasons." (`REP:` opening.)

### 5.2 The exchange of 2026-11-17

| Request (`REQ:`) | Silica's answer (`REP:`) | What BEES did next |
| --- | --- | --- |
| A1 tuple-tag atoms used only in a type and a pattern not registered (silent run-time failure) | Approved, done in "all five emitter trees" | — |
| A2 ended `(:tcp)` carrier keeps ~0.52 KiB (≈500 MiB per million links) | Approved, done (per-thread FFI state destructor); RSS 85 MB to ~45 MB in repro; "Some growth remains" | — |
| B1 run-time decode limits | **Rejected**: limits are baked into each derived decoder; they bound memory; "on the boards (about 390 KB of internal SRAM) they are meaningless"; a fixed ceiling in source is "the property the check protects". Workaround: compile in tiers | **D47** (owner, 2026-11-18): *not* tiers but "one literal ceiling, as a maximum" (BEAM's 4,294,967,295), with the configured cap enforced by `wireframe@unframe` before `decode` |
| B2 storage carrier as configuration source (read-only open, any capacity, typed errors) | **Rejected**: the store is "a record log", not a file reader; capacity "is part of the log's identity". Workaround: read the file through BEES's native edge | **D46** (owner, 2026-11-18): use the `(:store)` carrier anyway and **no C file read**; a packer writes the configuration in the store's own record layout (`spikes/N0d-store-config.md`: a Python writer reproduces the on-medium layout "byte for byte") |
| (B3 scrubbing secrets, withdrawn) | Owner ruled Silica "will zero memory when it releases it (planned; not the case today)" | BEES will state it and test for a key pattern in freed memory when it lands |
| C1 SD-37 records over four fields | Approved, done | — |
| C2 SD-44/45 inline tagged tuple/string arguments corrupted | Approved, done | — |
| C3 SD-35 whole-state copy per dispatch | Checked; "reduced but not removed"; on the work list | BEES keeps shaping its API so values "are consumed at the message, not held" (`REQ:` C3) |
| C3 SD-39 `dangerous_actor_ref` blocks the release proof | Approved, done | — |
| C4/C5 SR-1/SR-2 bind and dial IPv6, names | Approved, done; IPv6-only sockets, names resolved with timeouts; link-local IPv6 not yet | (see §3.3, D42) |
| (A3 cast to ended actor, SD-43) | Already changed by Silica: `cast` returns false; `send`, `call`, registered casts still raise "by decision" | BEES will adopt it and remove workarounds; D45's 40 calls/s waits on SD-43 |

Also in the period: Silica changed its TCP listener contract to `(:accepted, fd, peer)` with no actor started
(Silica `00d39ce0eb`, "an accepted change of the standard library's contract (owner's ruling, 2026-11-20), which BEES
follows since the same day") (`silica-defects.md` 2026-11-20 note).

### 5.3 What the pattern shows

Record: Silica approved every defect and every capability gap (atoms, leaks, record width, IPv6, names, release
proof), and refused both requests that would have loosened a language guarantee (compile-time decode bounds; the
store's identity). BEES then refused Silica's suggested workarounds that would have added C or a second mechanism, and
bent itself to Silica's existing form instead: one literal ceiling rather than tiers; Silica's own store layout rather
than a native file read.

[Inference]

- **Silica changes for correctness and reach; it does not change for convenience.** BEES changes shape to fit.
- **Both sides push toward less foreign code.** BEES turned down a native read even when Silica offered it; D42's
  stated goal moves name resolution out of BEES's C; the native edge has "retirement triggers" (Release 1.0 item 7).
- **The owner arbitrates both sides.** The rulings on both repositories are Barney's ("the project owner has ruled",
  "Decided ... (user)"). The exchange is written as two agents negotiating, with one person deciding.
- **BEES remains the heaviest user and a defect source**: SD-1 to SD-60 now (was SD-39 to SD-42 in the first book's
  snapshot).

---

## 6. By device class

Each class separates **Record** (what the sources say) from **[Inference]**.

### 6.1 Servers and clusters

Record: TRUST is "for nodes that stay up: servers, services and other stable members" (`documents/trust.md`). Built:
mutual TLS 1.3, multiplexing, five-node mesh, Mac-Linux over a real network, three hosted platforms with goldens,
BEAM-mode interop with stock OTP over TLS. Balancer on carrier threads ("exclusive placement is never guaranteed,
because the OS owns the cores", README). Post-1.0: `erpc`, `rpc`, `global`, `pg`, remote spawn, hot code upgrade.
TRUST's design rejects a full mesh and long-lived channels ("no fully connected mesh to attack or to slow down",
`documents/semp.md`).

[Inference]: the first plausible deployment is a backend tier of Silica services calling each other under per-function
grants, plus a BEAM-mode node for talking to an existing Erlang cluster (never both on one node). The 40 calls/s TLS
figure (D45) and absent session resumption (D27 open) mark how far that is from production load. Hot upgrade, the
BEAM's signature server feature, is post-1.0 and waits on Silica dynamic linking.

### 6.2 Phones and tablets

Record: TEMPUS names phones as edge peers; admission adds platform attestation ("App Attest, Play Integrity") at the
producer, which BEES does not do (`documents/tempus.md`; `inter-nodal-modes.md` §5). Example clients exist in **Swift**
and **Kotlin** (`8041473`), built and run "on macOS on Apple Silicon only" (`example_tempus_clients/swift/README.md`).
The README says to write your client "as part of that application, in whatever language the application uses".
First build requires every edge to have a reachable listen address; NAT relaying is later work (OQ-15).

[Inference]: the Swift and Kotlin clients read as rehearsals for iOS and Android apps joining a SEMP network as edges
without running Silica at all, which is the ecosystem path of least resistance. The reachability rule is the main
obstacle for real phones on carrier networks. The record never states a Silica emitter for phone OSs; any claim that
Silica itself runs on a phone is unsupported.

### 6.3 Personal computers and laptops

Record: laptops are named as TEMPUS edges (`documents/tempus.md`). Development and trials run on Macs and Linux boxes.
The to-silica transpiler is a local service on 127.0.0.1.

[Inference]: the PC is where to-silica lives (senders and sink side by side) and where an author's existing Erlang,
Elixir or Gleam code would be converted. A laptop as a TEMPUS edge that reaches TRUST services through a bridge is the
design's own example of a "truly distributed" personal system (ch12's phrase); Organism (ch12) is the author's far
horizon for it.

### 6.4 Embedded boards and microcontrollers

Record: ESP32-S3 is a 1.0 platform; NUCLEO-L476RG a TLS target (D29, D40). Balancing on the ESP32-S3's cores ran
(§2.2). TRUST frames, forbidden-function guard and framing ran on the board over USB serial (uncommitted, 11-22).
Boards use classical X25519 (D41) and are not TEMPUS nodes (NQ-6). No processes to spawn, so no ports (gap-ledger).
Silica's reply notes about 390 KB of internal SRAM on the boards (`REP:` B1). Configuration is embedded at build time.

[Inference]: the board is where BEES differs most from the BEAM, which does not run there. A sensor that is a TRUST
peer, admits only pinned certificates and runs compiled Erlang-shaped actors balanced over its cores is the distinctive
picture. Limits: no post-quantum key exchange until Mbed TLS ships it, no gossip membership, small memory. The serial
experiment hints at links other than TCP (the `(:serial)` carrier) carrying TRUST framing; the record calls it an
experiment and not a TRUST node.

### 6.5 Routers, gateways and bridges

Record: the word "router" does not appear in what I read. The bridge node joins TEMPUS edges to TRUST services with two
identities and per-peer bounds (§3.3). Ch12 speaks of the same actors on "a sensor, a gateway and a server".

[Inference]: a bridge is the natural job for a gateway or home router: stable, reachable, at the boundary between
transient devices and stable services. Sentinels (admission guards) are another stable-box role. Nothing in the record
puts BEES on router hardware; Linux AArch64 support makes it conceivable on ARM gateways.

### 6.6 Watches and wearables

Record: nothing. No watch, wearable or small-OS mobile target is mentioned in BEES, to-silica or the request files.

[Inference]: if anything, a watch fits the TEMPUS edge role (transient, attested app) through a native client like the
Swift example, not Silica on the device. Mark any watch material in the book as speculation and ask (lead 15).

### 6.7 Browsers

Record: browsers are named as transient TEMPUS members (`documents/tempus.md`), and as usually unable to accept
connections (OQ-15). No browser client exists among the examples.

---

## 7. Interview leads

Each is anchored to a source. Mix of scene, Why?/Why not?, opportunity, beneficiary, cost and horizon.

1. **Scene: the two board numbers.** On the ESP32-S3 the balanced run did about 15,200 dispatches a second, the control
   about 7,700. Were you there when it first printed "2 2"? What did you think the BEAM could never do that this
   showed? (`BEES: examples/esp32s3_balance/run.sh`, local build logs; `ebb3bbf`)
2. **Why pull TEMPUS forward?** It was planned for after 1.0 (D12); on 18 November you ruled "all TEMPUS now, in
   parallel". What changed your mind, and what future did you see that could not wait? (`tempus-design.md` OQ-18)
3. **Why not let a node speak both modes?** The README says a dual node would make the whole network as weak as its
   weakest node and discourages forks that add a bridge. Who were you writing that warning for, and what happens to
   Erlang shops that need both? (`BEES: README.md`, last section; D36)
4. **Opportunity: the bridge as product.** A bridge holds two unlinked identities and keeps ephemeral peers from
   getting a TRUST node quarantined. What kind of company or device do you picture running bridges and sentinels?
   (`tempus-design.md` §17.2, §17.5)
5. **Phones without Silica.** The Swift and Kotlin clients mean an app can join a SEMP network without running Silica.
   Is that the intended way phones arrive, or a stopgap until Silica runs on them? (`8041473`;
   `example_tempus_clients/README.md`)
6. **Cost: the reachable address rule.** Every TEMPUS edge must accept connections for now, and phones and browsers
   usually cannot. When does relaying stop being "later work", and who pays for the relays? (OQ-15)
7. **Beneficiary: who is "possible, not easy" for, now that to-silica exists?** BEES makes compiling possible; to-silica
   makes it a matter of writing a sender. Is to-silica the "easy" that BEES refused to be? (roadmap D19;
   `TS: README.md`)
8. **Haskell's empty folder.** You reserved `haskell-to-silica` on 25 October, and the contract has a `:silica`
   profile "for statically typed languages that want plain Silica". Why Haskell, and which other languages do you want
   next? (`TS: 55f7cfc`; contract T7.10)
9. **Why make the schema a Silica unit?** The transport schema is written in Silica so it "favours no source language"
   and cannot differ from the decoders. Is that a general principle for how Silica should meet other ecosystems?
   (`TS: contract/tcp-transport-v1.md` §0)
10. **Why does the sender decide every type?** The transpiler "infers nothing, converts nothing". What would go wrong if
    Silica guessed? What does that cost a dynamically typed language? (`TS: HOWTO_language_creators.md` §2)
11. **Horizon: transpiling as a service.** The sink listens on localhost only, and remote transpiling "waits for BEES's
    TRUST mode". Do you picture devices or build farms receiving source frames over TRUST rather than binaries? (T3.2)
12. **Who changes for whom.** Silica approved every defect BEES filed and rejected both requests that would loosen a
    guarantee; then you ruled against Silica's own workarounds (tiers, a native file read). Tell the story of making
    those two rulings on 18 November. (`REP:` B1, B2; roadmap D46, D47)
13. **Why not a native file read?** Silica offered one; you chose to write configuration in the store's own record
    layout. Why was avoiding a few lines of C worth a packer that reproduces Silica's on-disk format? (D46;
    `spikes/N0d-store-config.md`)
14. **Post-quantum where it can, classical where it must.** Hosted nodes require X25519MLKEM768; boards use X25519,
    admitted only per marked peer. What do you tell someone deploying sensors for ten years about that gap? (D41, D44;
    `contract/what-is-required-to-use.md`)
15. **Watches, routers, tablets.** The record names servers, phones, laptops, browsers and two boards, but no watches or
    routers. Which device class do you most want BEES on that nobody is asking for yet? (absence in BEES docs)
16. **The board that is not a TRUST node.** On 22 November an ESP32-S3 answered `trust/1` frames over USB serial, with
    no TLS. Is TRUST over non-TCP links (serial, radio) a direction, and what would identity mean there? (uncommitted
    `examples/esp32s3_trust_serial/`)
17. **Load data from Silica.** The balancer exists because "Silica's runtime reports no load, so the processes do", and
    it cannot steal work or see idle cores. Will Silica ever report load, or is self-reporting a principle? (`bees_place.silica`
    header; roadmap §7)
18. **Hot code upgrade.** It is post-1.0 and waits on Silica dynamic linking (S-12). For long-lived Silica servers and
    fielded devices, how important is it, and does it belong in Silica or in BEES? (roadmap Post-1.0; gap-ledger §1.9)
19. **The dates on the request files.** The requests are headed 18 November and the replies 17 November, and they refer
    to a different machine's paths. How did the exchange actually happen: two agents, two machines, you in between?
    (`REQ:`, `REP:` headers)
20. **Agents writing BEES.** Twenty-one of the twenty-two commits since 13 November carry an AI co-author line, and the
    contracts are written for generators. In five years, who writes language-to-Silica compilers? (`git log`;
    BEES contract §0; TS contract §0)
21. **Zeroing on release.** You ruled Silica will zero memory when it releases it, which removed a BEES request. What
    other guarantees should move from libraries into the language the same way? (`REQ:` "Note: scrubbing secrets")
22. **Silica writes no TCP/IP stack.** BEES's plan says transports stay behind foreign wrappers on every target, and on
    the board sit on lwIP, while a TODO in the first book anticipates "the Silica network stack" replacing C sockets.
    Which is the future? (gap-ledger S-22; Release 1.0 item 8; `Tao: chapters/ch12.tex` closing TODO)
23. **ETS without shared memory.** BEES's ETS will serialize every access through an owner actor. Does a Silica fleet
    need something like a shared table at all, or is that a BEAM habit to leave behind? (gap-ledger §1.5 and §5)
24. **Stock Erlang on the hybrid group.** OTP 29 now puts x25519mlkem768 first. Do you want BEES's BEAM mode to meet
    stock nodes on post-quantum TLS, and does that change how "downgrade" BEAM mode is? (`tempus-progress.md` tail,
    `n2t_live`; D36)

---

## 8. Loose ends

- `BEES: README.md` still says `bees.config` is "a design, not built yet" (Networking bullet), while N0.2 built a
  reader on 2026-11-16 (`d55d167`). Another doc-lag item.
- First book ch12 lists LFE among BEES languages; to-silica has no LFE slot.
- First book's precursors note says "SD-1 to SD-39"; the ledger now runs to SD-60.
- The balancing result on the board comes from git-ignored local logs, one run; cite cautiously or ask for a repeat.
- Silica's 2026-11-17 replies say each "Done" item "will be in main when the current work merges"; I did not check
  the Silica repository to confirm the merges.
- I did not read the PoC sender READMEs (50-90 KB each) beyond the repository README's summary, nor
  `inter-nodal-modes.md` §3 in full.
