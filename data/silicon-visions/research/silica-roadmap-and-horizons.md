# Silica's roadmap and horizons: what the record says about possible futures, device by device

Research notes for the companion book to *The Tao of Silica* (possible futures for Silica across every class of
machine). Compiled 2026-12-10.

**Sources read**

- Silica: `/Volumes/2T/silica`, checked out on branch `pqc-trials-coverage` at `ffbc11f8ed` (2026-12-09, "Published
  compilers for all five targets are built from this tree"). Files: `ROADMAP.md`, `PLAN_TRACKER.md` (a local working
  file since `0abe2db2fd`, 2026-11-16, built 2026-11-14 and stale in places, see the caution below),
  `open_items_2026-11-18.md`, `README.md`, `AI_POLICY.md`, `silica_KISS_design.md`, `docs/participate.md`, and in
  `compiler/design_documents/`: `target_platform_packs_design.md`, `execution-environments-hosted-vs-bare-metal.md`,
  `porting_for_os_free_targets.md`, `IPC_OS.md`, `IPC_RTOS.md`, `IPC_Bare.md`, `brokered_ipc_isolation_architecture.md`,
  `silica_actor_capabilities_specification.md`, `tls_quantum_safe_future.md`, `crypto-proposal-introduction.md`,
  `silica-formal-verification-specification.md`, `direct_machine_object_emitter_future.md` and `_plan.md`,
  `transport_serialization_design.md`, `transport_ble_plan.md`, `transport_esp32s3_wifi_plan.md`,
  `transport_hosted_status.md`, `esp32s3_board_peripherals_plan.md`, `stm32_flash_execution_design.md`,
  `dangerous_ffi_security_model.md`, `APPLICATION_IS_ONE_COMPILATION_UNIT.md`, and targeted sections of
  `silica-specification.md`; `compiler/src/emitter/RP2350_raw/README.md`; `examples/transit_mesh_tcp/README.md`;
  `benchmarking/README.md`; `git log --since=2026-11-01` (418 commits).
- `/Volumes/2T/silica-docs`: `README.md` ("Why Silica?") and the `being_revised/` listing. Last commit `9754664`,
  2026-04-02, so it predates almost everything below.
- `/Volumes/2T/silica-examples`: `README.md`, `esp32-s3/README.md` (last commit `c5b5f6b`, 2026-12-07).
- `/Volumes/2T/silica-esp-idf`: the four Silica commits (`git log --grep=Silica`) and `SILICA_INTEGRATION_PLAN.md`.
- For overlap with the first book: `data/tao-of-silica/research/chapter-map.md` and the appendix of
  `silica-subsystem-principles.md` in this repository (they have moved there from `research/`).
- No `.claude-memory` file was used for this note; nothing here is agent-recorded speech of the author.

**Citation conventions.** "Silica:" paths are relative to `/Volumes/2T/silica`; "DD/" means
`compiler/design_documents/` in that repository. `file:line` is a line in the file at `ffbc11f8ed`; long Markdown
table rows are one line, so a ROADMAP row number covers a whole chunk. Commit hashes are Silica commits unless
another repository is named. "Lee" is how the documents name the author (Lee Barney). Dates in the design documents
are the documents' own; "status 2026-11-18" means the document's audit note of that day.

**Two cautions before using any of this.**

1. **The documents lag the code by days, sometimes weeks.** Example: `open_items_2026-11-18.md` item 64 (line 478)
   says neither board has a network stack or radio driver, and `transport_esp32s3_wifi_plan.md:3` says Wi-Fi is
   deferred; yet route R1 (Wi-Fi with lwIP and Bluetooth on the ESP32-S3, the bare-metal runtime owning the chip)
   was merged to `main` on 2026-11-21 (`4d98ce8e67`, PR #87). `PLAN_TRACKER.md` still lists `call_with_timeout`,
   monitors and `:terminate_actor` as open; all three landed between 2026-11-28 and 2026-12-02. Where the two
   disagree, the git log is the later word.
2. **Designed is not built** (the first book's rule, chapter-map "Cautions"). The same holds for futures: many
   documents below are the author's own design of a future that is not scheduled. Each item says which.

---

## 1. Current state, December 2026 (brief)

| Fact | Source |
| --- | --- |
| Five compiler targets ("emit targets"): three hosted (Apple Silicon macOS, Linux AArch64, Linux x86-64), two raw/OS-free (ESP32-S3 Xtensa LX7; STM32-L476RG Cortex-M4F on the NUCLEO-L476RG). Published compilers for all five are built from one tree. | `ffbc11f8ed` (2026-12-09); ROADMAP.md:22-25, 160 |
| Hosted paths are self-hosting with byte-identical fixed points (gen3 = gen2); the Rust bootstrap is retired. Latest recorded fixed points 2026-11-15 on all three hosts. | ROADMAP.md:112-114; README.md:84 |
| Raw targets cannot host a compiler; their milestone is a "board release" from a cross compiler. Board cross compilers can now be built on Linux x86-64 as well as the Mac. | ROADMAP.md:10-12; `c326fb1868` (2026-12-04) |
| The Nucleo trials also run in QEMU with no board (`SILICA_BOARD_EMULATOR=qemu`); the ESP32-S3 in Espressif's QEMU. | `790a11b011`, `ab39e36fac` (2026-11-24); DD/target_platform_packs_design.md:98 |
| RP2350 (Raspberry Pi Pico 2 W): a README only, nothing built. | Silica: `compiler/src/emitter/RP2350_raw/README.md:3`; `aff91a6cd7` (2026-11-12) |
| Hosted actors run on carrier threads, one per logical core, many actors per carrier ("the BEAM pattern"); a dangerous (FFI) actor is its own thread. A million-actor spawn benchmark exists. | ROADMAP.md:67, 132; `benchmarking/run_million_actors.sh` |
| Raw actors are pinned exclusively to a core, one cooperative scheduler per core, nothing preempted. | ROADMAP.md:68 |
| Transport is in the language (derived `encode`/`decode`, ETF first, carriers, links). Hosted: `(:tcp)`, `(:udp)`, `(:serial)`, `(:stdin)`, `(:store)` carriers; IPv4 and IPv6; Mac-to-Linux TCP over real networks verified. | DD/transport_serialization_design.md:13-18; DD/transport_hosted_status.md:7-30; `c063517bd9` (IPv6) |
| Bluetooth LE `(:ble_gatt)`: built on the Mac (CoreBluetooth) and the ESP32-S3; Linux AArch64 central and peripheral open and close (Raspberry Pi 5, BlueZ); Linux x86-64 has none. Exchanged frames with an iPhone (nRF Connect) from the Mac. | DD/transport_ble_plan.md:3, 353-379; `b0891b063e` (2026-12-02) |
| ESP32-S3 radios: route R1 merged 2026-11-21: the board's `(:tcp)` carrier over lwIP on `(:wifi, 0)`, `(:ble_gatt)` over NimBLE, both radios in one image under Espressif's coexistence; Espressif's closed controller runs inside Silica's bare-metal runtime. | `4d98ce8e67`, `c5d9c55349`; DD/transport_ble_plan.md:1815-1818, 1883-1885 |
| Storage carriers: `(:memory)` everywhere, `(:backing)` file on hosts; the board medium (flash or SD) is not built. | ROADMAP.md:153; DD/transport_serialization_design.md:926-935 |
| Device access on boards: `map_device`, `peek`/`poke` by register name, only from `spawn_device` workers; hosted emitters reject them (E2220). Drivers in Silica for display, LEDs, buzzer, buttons, I2C accelerometer, UART, USB console; styled UTF-8 text on the eBadge display. | ROADMAP.md:27-36; DD/esp32s3_board_peripherals_plan.md:25-31; `91abc476b8` (2026-12-06) |
| Interrupts are never enabled by the raw runtimes (INTENABLE 0); the board polls. Exception: route R1 gives the radio's handler a real level-3 interrupt path. | open_items item 183 (line 1312); `24a4fa9e77` (2026-11-14) |
| New in December: constant-time functions (`con_time_fn`, `con_time_eq/lt/select`, `con_time_buf_eq`), `zeroize`, `random_bytes` under a new `entropy` effect (getentropy, getrandom, the ESP32-S3 RNG register, the STM32 RNG), `inline_fn`, byte-order buffer loads/stores, bulk `copy_buf/fill_buf/xor_buf`, `program_args()`. Branch names say "PQC". | `39ee9659ec`, `df9f8ec1e7`, `115dd9c338`, `6ad590e15e`, `d5bf04f80d`, `b569e5c85c` (2026-12-07 to 09); spec §3.4.1.3, §22.3.4-22.3.7 |
| Memory is cleared when released, on all five targets (stale-RAM attacker requirement). | `a3386f7b5b` (2026-12-02); `cd085f7cc1` |
| Users are pointed to `silica-cli` (macOS Apple Silicon, Linux AArch64, Linux x86-64); "pre-release notice: security review done, interfaces stabilized". | README.md:5; `b89555b905` (2026-11-24); silica-examples README "Install the CLI" |
| An ESP-IDF fork carries a `silica` language option (build glue, a `silica_rt` component hosting Silica on FreeRTOS), verified only against a placeholder compiler; "Track B (compiler) has not started". | silica-esp-idf `4b76941c5d`, `4628b525d7` (2026-09-11); `SILICA_INTEGRATION_PLAN.md:3-9` |

---

## 2. Planned, and designed-but-not-built

Status words: **built** (code and trials), **partly**, **planned** (named in ROADMAP or a plan with steps, not
started), **design only** (a document, nothing scheduled), **out of scope here** (moved to another project).

### 2.1 Targets and the way targets are made

| Item | Status | Source |
| --- | --- | --- |
| **Target platform packs**: every target becomes one ISA layer (aarch64, x86_64, xtensa, thumb2, later riscv) plus one platform pack (an OS pack or a board pack); chip and board layers disappear (chips detected at start on hosts, tables plus shared chip modules on raw boards). Built "for AI creation": a reviewed target sheet, gated slots each with a conformance trial, facts generated from vendor files (SVD, ACPI, device trees), emulator first, board last; ISA layers stay human-led. | Design, 2026-12-05; "Nothing in it is implemented." | DD/target_platform_packs_design.md:3, 19-37, 288-356 |
| Migration: inventory; one aarch64 layer with macos and linux packs; **two pilots built together, `thumb2 + pico2w` and `x86_64 + pc_uefi`**; re-express the existing raw targets; measure. | Planned steps, gated | DD/target_platform_packs_design.md:383-399 |
| **Raw x86-64 PC (`pc_uefi`)**: "a Ryzen board with no OS", one pack for every UEFI motherboard, cores from ACPI MADT, PCIe found by ECAM at boot, UEFI framebuffer console. Breaks the compile-time board contract in three named places (run-time windows, port I/O, PAT/MTRR memory types). | Design | DD/target_platform_packs_design.md:236-264 |
| Open decisions D1-D5 (rename to `<isa>-<platform>`, directory layout, hosted run-time dispatch on new instructions, x86 port I/O, which pilot first). | Open | DD/target_platform_packs_design.md:403-411 |
| **RP2350 / Pico 2 W**: Arm M33 cores; Wi-Fi and Bluetooth (CYW43439) with "everything else engineered in Silica" (gSPI, Wi-Fi host driver, BT HCI, host stack) and only the firmware blob foreign. Whether its Arm and Hazard3 RISC-V cores can run together is open. | README only; planned | RP2350_raw/README.md:3-32 |
| **Bare-metal AArch64**: first board pack QEMU `virt`, then real boards; chunk 14 brings MAIR memory spaces and SVE, NEON, MTE, PAC. "BEES lists raw AArch64 as a 1.0 platform." Not started, and "no longer next". | Planned, not started | ROADMAP.md:160-167; PLAN_TRACKER.md:68 |
| **RISC-V** ("after"), **Windows** ("later", x86-64, AArch64 "when there is demand"). | Named, no design | ROADMAP.md:160; docs/participate.md:67-68; PLAN_TRACKER.md:228, 277; open_items item 293 (line 2079) |
| Affinity backends for FreeBSD, Solaris/illumos, Windows. | No backend, no plan | PLAN_TRACKER.md:303; open_items item 144 (line 1035) |
| **Direct machine-object emitter**: Silica-owned instruction encoders and object writers replacing the external assembler, phases 0-6. | Future, not implemented | DD/direct_machine_object_emitter_future.md:3; open_items items 250-257 (lines 1769-1818) |
| The compiler compiling a whole application as one unit (today one unit per file, exit 75 between units, to save memory); goal of compiler size fit for a Raspberry Pi 5. | Intent stated; work-around in use | DD/APPLICATION_IS_ONE_COMPILATION_UNIT.md:1-50; DD/Phase3_memory_analysis.md:13 |

### 2.2 Runtime, isolation and processes

| Item | Status | Source |
| --- | --- | --- |
| **IPC_OS**: Erlang-like messaging between OS processes over Unix-domain datagrams, process supervisor, stable identities, for "macOS, Linux, iOS, Android". | Design only; "the starting point if cross-process messaging is ever added" | DD/IPC_OS.md:3, 9-14, 346 |
| **IPC_RTOS**: one actor per RTOS task (FreeRTOS, Zephyr, ThreadX, CMSIS-RTOS, RTEMS), static memory. | Design only; "No Silica target runs on an RTOS" | DD/IPC_RTOS.md:3, 7-20 |
| **IPC_Bare**: same-device applications exchanging bounded UTF-8 datagrams with no OS (STM32, RP2040, AVR, PIC, MSP430, ESP32). | Partly realised by the raw runtimes; datagrams, interrupts, mailbox-full policy absent | DD/IPC_Bare.md:3-22; open_items items 222-223 |
| **Brokered IPC**: safe app, broker process, unsafe worker process; the stronger alternative for untrusted C. | Design only | DD/brokered_ipc_isolation_architecture.md:3; DD/dangerous_ffi_security_model.md:296-308; ROADMAP.md:169-173 |
| **Actor capabilities**: protocol-typed actor references (no `commit` before `begin`), capability splitting. | Draft, not implemented (only the call/cast mode check E2237/E2238 exists) | DD/silica_actor_capabilities_specification.md:5 |
| **Interrupt runtime** (IRQ acked and enqueued to the owning device worker), DMA, USB OTG, USB CDC-NCM networking, SD card, filesystem on the ESP32-S3. | Not started (items H to L, Q) | DD/esp32s3_board_peripherals_plan.md:307-316; open_items items 183, 186, 187, 192 |
| **A Silica network stack** (IPv4, ARP, ICMP, DHCP, DNS, UDP and TCP as supervised actors, credit flow control), "the long-term, OS-free path"; lwIP behind a wrapper stands in now. | Planned (items O, P), not started | DD/esp32s3_board_peripherals_plan.md:314-315; DD/transport_esp32s3_wifi_plan.md:52-54 |
| **A Bluetooth host written in Silica** above HCI, replacing NimBLE: "the long-term path". | Outside the current plan | DD/transport_ble_plan.md:103-112 |
| One board holding several Bluetooth links (a board as a hub, or linked to a board and a phone at once). | Outside the plan; about 9 KB of ESP-IDF heap per link | DD/transport_ble_plan.md:114-118 |
| NUMA-local stack commitment and lazy page migration. | Blocked: no NUMA-reporting platform at hand | PLAN_TRACKER.md:76, 116; open_items item 124 |
| x86-64 MPK and CET shadow-stack FFI containment. | "PLANNED AND NOT IMPLEMENTED" | spec:8926-8927, 9890, 9949 |
| Chunk 14 chip features (SVE, NEON, MTE, PAC; Xtensa equivalents) and the remaining memory spaces. | Open, raw paths only | ROADMAP.md:76-79, 143 |
| Pooled FFI worker (lifts the cap on dangerous-actor threads). | Deliberately deferred | ROADMAP.md:132 |
| Calls from other languages into Silica. | "not planned" | ROADMAP.md:173 |

### 2.3 Transport, storage, distribution

| Item | Status | Source |
| --- | --- | --- |
| **BEAM distribution protocol** (`beam_distribution_protocol_design.md`): a `Distribution` actor over `(:tcp)` + `(:etf)`; EPMD, handshake v5/v6, links, monitors; remote actor references undecided. | Later design; the file does not exist in DD/ | DD/transport_serialization_design.md:1130-1147 |
| More wire formats: `(:silica_shape)`, `(:cbor)`, MessagePack, JSON, Protocol Buffers; ASN.1, Cap'n Proto, FlatBuffers "not planned"; a protocol such as MQTT becomes part of the language "or not at all". | Not built | DD/transport_serialization_design.md:1149-1176; open_items items 53, 54, 80 |
| Storage on boards: `(:flash_region)`, `(:sd_blocks)`; tamper evidence and encryption at rest not part of the design. | Not built | DD/transport_serialization_design.md:926-935; open_items items 41-45 |
| `(:usb_cdc)` carrier; `(:unix_dgram)` "only a possibility if IPC_OS is ever built". | Not started | open_items items 51, 55 |
| Network links on the STM32 (needs an external module). | Blocked, "decided later" | PLAN_TRACKER.md:333 |

### 2.4 Security, proof, tooling

| Item | Status | Source |
| --- | --- | --- |
| First-class quantum-safe TLS (TLS 1.3 + hybrid ML-KEM, one supervised dangerous actor per session). | **Out of scope for the language** (2026-11-14, Lee): "planned as part of Project BEES" | DD/tls_quantum_safe_future.md:3-5; ROADMAP.md:138 |
| Crypto labels (`Secret`/`Public`, `CtMask`, `proc[secret]`). | Out of scope for the language (same ruling); **but** a narrower constant-time and entropy toolkit landed 2026-12-07/09 (§1) whose spec names ML-KEM decapsulation as an intended use | DD/crypto-proposal-introduction.md:3-5; spec:15226 |
| Formal verification tooling; IDE/developer experience; tighter emission (chunk 8). | Not landed | DD/silica-formal-verification-specification.md:9-15; open_items item 349 |
| Packages (spec §14.3) and building C wrapper sources. | Future | open_items item 295 (line 2093) |
| `exec_command`, `write_file`, directory operations, `panic`, the registry calls `register`/`whereis`/`unregister`. | Not implemented | open_items items 5-10, 20; docs/participate.md:45 |
| Mutual TLS exists only as an example (`examples/transport_pairs/ethernet_direct_mtls`), "not language TLS". | Example | ROADMAP.md:153 |

---

## 3. By device class

Each class has four parts: **Record says exists**, **Record says planned**, **Inference** (what the design
implies is possible; this note's reasoning, not the documents'), **In the way**.

### 3.1 Bare-metal boards and embedded systems

- **Record says exists.** Two raw targets (ESP32-S3 eBadge, NUCLEO-L476RG) with board releases; every trial suite
  green on the board is the milestone (ROADMAP.md:10-12). Device workers, register-named `peek`/`poke`, pins,
  memory spaces the chip backs exactly (ESP32-S3: `normal`, `normal_writeback`, `normal_noncacheable`, `atomic`;
  Nucleo: three of those), with the board refusing other spaces at assembly (`b9bdc0d547`; ROADMAP.md:143).
  Supervision, monitors, links, timers, `call_with_timeout` on the boards (ROADMAP.md:140-141). Wi-Fi TCP and BLE
  on the ESP32-S3 by route R1 (§1). The STM32 can run from flash (link-verified; board checks not run:
  DD/stm32_flash_execution_design.md:3-10; open_items item 215). Board images are 45 KB code in RAM and 956 KB
  flash for the two-radio demo, with a heap of 273 KB (DD/transport_ble_plan.md:1823-1826).
- **Record says planned.** RP2350 (`thumb2 + pico2w` pilot), bare-metal AArch64 (QEMU virt first), RISC-V, "common
  MCU classes" via platform packs (docs/participate.md:63-69). Interrupt runtime, DMA, USB OTG, SD, filesystem,
  a Silica network stack, a Silica Bluetooth host (§2.2). The platform-packs design lists the cost of a new board
  on a known chip as "board tables plus `use` of the chip module", against 40,000-70,000 copied lines today
  (DD/target_platform_packs_design.md:268-277).
- **Inference.** The pieces are aimed at making a new microcontroller board mostly a data problem (vendor SVD to
  tables) that AI agents fill under gates, so the long tail of hobby, teaching and industrial boards becomes
  reachable without a human writing each port. The `has_hw_divide` and `fpu` flags (target_platform_packs_design.md:221-228)
  explicitly anticipate Cortex-M0-class parts. IPC_Bare's list (AVR, PIC, MSP430) is far smaller, and the
  porting document says outright that claiming them is not on the roadmap (DD/porting_for_os_free_targets.md:343).
- **In the way.** No interrupts (polling burns power and limits latency-sensitive peripherals); no DMA; storage on
  boards not built; device workers cannot yet be supervisor children on the ESP32-S3 (open_items items 62, 301);
  closed radio blobs (the controller "Not possible" to write in Silica: transport_ble_plan.md:120); board RAM is the
  limiting resource for two radios (transport_ble_plan.md:1883-1895); actors on both cores beside the radios were
  tried and not adopted (Wi-Fi TCP timed out while BLE was up: transport_ble_plan.md:1952-1957); board runs depend
  on one person ("Board runs are Lee's": ROADMAP.md:107-108).

### 3.2 Watches and wearables

- **Record says exists.** Nothing names watches or wearables. The nearest real device is the battery-powered BYU-I
  eBadge (display, buttons, LEDs, accelerometer, battery sense pin) on which Silica drives the display and talks
  BLE to a phone (DD/esp32s3_board_peripherals_plan.md:16, 144; DD/board_pin_builtins_design.md:109;
  DD/transport_ble_plan.md:27).
- **Record says planned.** Nothing wearable-specific. The storage design notes power loss mid-write on "a
  battery-powered badge" favours a log-structured store (esp32s3_board_peripherals_plan.md:144), and that "nothing
  is flushed on a low-power signal in this design" (transport_serialization_design.md:907).
- **Inference.** The ingredients of a wearable are already present in miniature: a small display with UTF-8 text,
  an accelerometer driver, BLE to a phone in both roles, an append-only store design. Supervision ("let it crash")
  matters on a device nobody can reboot by hand.
- **In the way.** No sleep or low-power modes in the raw runtimes (no record of deep sleep; the runtime polls with
  interrupts off, which is the opposite of what a battery wants); no interrupt runtime; BLE pairing has "no code",
  so any nearby device can pair (DD/transport_ble_plan.md:339-342); throughput "enough for readings, not for bulk
  data" (transport_ble_plan.md:345-346); no wearable OS target (watchOS, Wear OS) of any kind.

### 3.3 Phones and tablets

- **Record says exists.** Phones appear only as **peers**: a Silica program on the Mac exchanged segmented frames
  with an iPhone running nRF Connect (transport_ble_plan.md:353-379, 413); the board's BLE plan names "the Mac and
  a phone" as its peers and uses the Nordic UART Service "which phone test applications know"
  (transport_ble_plan.md:27, 132-135); an iPhone hotspot was tried as the board's Wi-Fi network and found IPv6-only
  (DD/transport_esp32s3_wifi_plan.md:471-479).
- **Record says planned.** IPC_OS names iOS and Android as intended hosts for cross-process actor messaging
  (DD/IPC_OS.md:9-14, 346), design only. The spec's power-management section claims "better battery life on mobile
  devices (Apple Silicon, ARM laptops)" from initial placement on efficiency cores (spec:8380-8390).
- **Inference.** Both phone platforms are AArch64 with an OS, so in the platform-pack design a phone would be one
  OS pack on the existing aarch64 layer (target_platform_packs_design.md:268-277, "OS: one OS pack"). The language's
  P-core/E-core pinning surface (ROADMAP.md:54-60) maps naturally onto phone SoCs.
- **In the way.** No iOS or Android pack, and no mention of one outside IPC_OS. "Calls from other languages into
  Silica are not planned" (ROADMAP.md:173), which closes the usual path of embedding a library inside a Swift or
  Kotlin app; libraries are source and dynamic loading of Silica code is not to be assumed
  (DD/APPLICATION_IS_ONE_COMPILATION_UNIT.md:62-64). Platform UI frameworks would be reached only through Fifi.
  The Mac's own BLE peripheral cannot pair (transport_ble_plan.md:340-342). On a hosted OS, hard core binding is
  not guaranteed (ROADMAP.md:67).

### 3.4 Personal computers (laptops, desktops)

- **Record says exists.** macOS on Apple Silicon is the lead path; Linux AArch64 and x86-64 are lock-step
  (ROADMAP.md:22-24). The CLI installs on all three (silica-examples README). Examples include a web server, a
  key-value server, map-reduce pinned per core, a keyboard game over standard input (silica-examples README).
  `get_cpu_topology()`, performance and efficiency core pinning are real on hosts (ROADMAP.md:54-60).
- **Record says planned.** Windows "later" (x86-64; AArch64 on demand), justified as lowering the barrier for
  contributors (docs/participate.md:68). `pc_uefi`: an x86-64 PC with **no OS at all** (§2.1). Chip detection at
  start so one compiler serves M4/M5/M6 or every Zen (target_platform_packs_design.md:137-143).
- **Inference.** `pc_uefi` is the most radical PC future in the record: a Ryzen or Intel desktop booting straight
  into a Silica runtime that owns every core, with device windows discovered over PCIe. The design calls it "the
  strongest argument for the design" (target_platform_packs_design.md:238).
- **In the way.** No Windows path; no Intel Mac path mentioned; file and process built-ins incomplete
  (`write_file`, directories, `exec_command`: open_items items 5-8); no GUI layer in the language (only Fifi); the
  hosted memory-space vocabulary is "discipline", not hardware guarantee
  (DD/execution-environments-hosted-vs-bare-metal.md:5); x86 MPK containment not implemented (spec:9890).

### 3.5 Servers and clusters

- **Record says exists.** Linux x86-64 and AArch64 fixed points; carriers that let "a hosted machine hold millions
  of actors" (ROADMAP.md:132); TCP between a Mac and a remote Linux x86-64 server verified, including with Erlang
  peers on either end (DD/transport_hosted_status.md:12-17, 50-55); a five-node full mesh over TCP and hub-and-spoke
  examples (examples/transit_mesh_tcp/README.md; `92330b5c41`); durable logs on disk with `F_FULLFSYNC`/`fdatasync`
  (transport_serialization_design.md:926-935). The transport design notes a Linux server build need not include BLE
  (transport_serialization_design.md:589-590).
- **Record says planned.** The BEAM distribution protocol (§2.3) so Silica nodes join Erlang clusters; Project BEES
  (other repository) owns TLS/authentication and the TRUST layer (PLAN_TRACKER.md:195, 206). NUMA work waits on a
  NUMA machine (PLAN_TRACKER.md:76, 116).
- **Inference.** The line from SwErl's node work to BEES (first book, SWB) ends here: Silica nodes speaking Erlang
  distribution natively, so a Silica process could sit inside an existing BEAM cluster. The `pc_uefi` design also
  implies a server could run with no OS between Silica and the cores.
- **In the way.** No language TLS by design (BEES owns it); no many-connection or malformed-packet trial suite yet
  (ROADMAP.md:139); NUMA unsupported; known load-sensitive report-ordering races (ROADMAP.md:140, the 2026-10-27
  open items); no `register`/`whereis`, which distribution's `REG_SEND` relies on (transport_serialization_design.md:1143;
  docs/participate.md:45).

### 3.6 Routers and network gear

- **Record says exists.** Nothing names routers, switches or firewalls. What exists is the machinery a network
  device needs: interface binding (`(:interface, n)`, `(:ethernet, n)`, `(:wifi, n)`) with listen and refusal rules
  (DD/transport_hosted_status.md:18-26); a strict IPv4 parser; IPv6 bind and dial; UDP; boards with Wi-Fi TCP.
- **Record says planned.** A Silica network stack on boards (IPv4, ARP, ICMP, DHCP, DNS, TCP as supervised actors;
  "connections and endpoints are actors; no sockets; credit-based flow control", decided 2026-10-01:
  transport_serialization_design.md:30-32; peripherals plan items O, P); SPI Ethernet add-on (item R); USB CDC-NCM
  (item Q).
- **Inference.** "Every connection an actor, supervised" is the shape of a fault-tolerant packet device, and the
  rule that "every received byte is untrusted input" (ROADMAP.md:139) plus decode-as-validation fits gear exposed
  to the internet. A router-class product would combine the board network stack with brokered IPC for any C it
  cannot avoid.
- **In the way.** Networking is outside the language on hosts (spec:12962-12968), so a host-based device leans on
  the OS's sockets through Fifi; no packet-level (raw socket, forwarding, NAT) design exists anywhere in the record;
  the board stack is not started; no interrupt or DMA support for line-rate I/O.

### 3.7 GPUs and accelerators

- **Record says exists.** Nothing. The only GPU mention is a tutorial's DMA example (`compiler/tutorials_and_howtos/memory_region_types.md:85`).
  SIMD exists as design (`vectorizable_trait_description_spec.md`; list SIMD fast paths optional and SVE
  reconciliation blocked: PLAN_TRACKER.md:252, 288).
- **Record says planned.** Chunk 14 SVE/NEON on raw AArch64 (ROADMAP.md:79); the platform-packs design names SME
  and AVX-512 only as optional run-time branches (target_platform_packs_design.md:141-143). RISC-V is justified by a
  "broad embedded/accelerator footprint" (docs/participate.md:67).
- **Inference.** The actor model and `device` memory space are the natural surface for a coprocessor that is driven
  by registers and DMA (an NPU or DSP on a board), more than for a shader GPU.
- **In the way.** No GPU target, no compute-kernel model, no DMA. Treat any GPU future as speculation unless the
  author supplies it.

### 3.8 Other machines found in the record

- **RTOS-hosted devices.** IPC_RTOS (design only) plus two real precedents: the ESP-IDF fork that would let Silica
  sit beside C in FreeRTOS firmware (silica-esp-idf `SILICA_INTEGRATION_PLAN.md:3-40`), and the BLE "guest runtime"
  in which Silica's two schedulers run as FreeRTOS tasks under ESP-IDF (DD/transport_ble_plan.md:44-66; trial target
  `ESP32-S3_idf`). Inference: Silica already has a working "guest" mode inside another embedded OS, which is the
  IPC_RTOS idea in a different shape (scheduler tasks, not one task per actor).
- **Single-board computers.** Raspberry Pi 5 ("pix") is a working Linux AArch64 host, with Bluetooth
  (transport_ble_plan.md:264); the compiler's size goal is to run on a Pi 5 (Phase3_memory_analysis.md:13).
- **Emulated machines.** QEMU is a first-class trial target for the Nucleo and planned first for every new raw
  target (target_platform_packs_design.md:323-329).
- **Mixed-ISA chips.** RP2350's Arm plus RISC-V cores, "open: sources disagree" (RP2350_raw/README.md:7-10).

---

## 4. Explicitly ruled out, deferred, or withdrawn

| What | Ruling | Why (as recorded) | Source |
| --- | --- | --- | --- |
| Cryptography and TLS in the language | Out of scope, 2026-11-14 | "planned as part of Project BEES" | DD/tls_quantum_safe_future.md:3; DD/crypto-proposal-introduction.md:3; ROADMAP.md:138 |
| Networking (sockets) in the language | Out; reached through Fifi | spec §20.4; transport (what crosses) stays in | spec:12962-12968 |
| Behaviour hot-swapping | "removed from the roadmap" | none given there; the core spec still calls behaviour switching a "future extension" at §15.2.3 (spec:8881-8882), and ROADMAP chunk 5 says returning a different behaviour works (ROADMAP.md:135). The three statements need reconciling in interview. | DD/silica_actor_capabilities_specification.md:5 |
| Dynamic loading of Silica code; separately compiled binary libraries | Not to be assumed | an application is one compilation unit | DD/APPLICATION_IS_ONE_COMPILATION_UNIT.md:62-64 |
| Calls from other languages into Silica | "not planned" | none given | ROADMAP.md:173 |
| A Bluetooth controller written in Silica | "Not possible" | the radio hardware is undocumented | DD/transport_ble_plan.md:120 |
| A second chip as a radio modem (route R3 for BLE) | "Dropped" | none given there | DD/transport_ble_plan.md:119 |
| Per-chip hosted compilers (M4/M5/M6, Zen 4/5) | Not provided | multiplies binaries, trial runs and fixed points "for little gain" | DD/target_platform_packs_design.md:141-143 |
| A third compiler-known layer (chip or board) | Rejected | "leaves, not levels"; defects live in boundaries | DD/target_platform_packs_design.md:39-54, 154-165 |
| Wi-Fi on the ESP32-S3 by route R2 | Deferred 2026-11-09, then overtaken by route R1 on a branch, merged 2026-11-21 | test networks failed (IPv6-only iPhone hotspot) | DD/transport_esp32s3_wifi_plan.md:469-479; `4d98ce8e67` |
| Actors on both ESP32-S3 cores beside the radios | Tried, not adopted | Wi-Fi TCP times out while BLE is up | DD/transport_ble_plan.md:1952-1957 |
| Bare-metal AArch64 as "next" | Demoted 2026-11-14 | STM32 then RP2350 came first | ROADMAP.md:160 |
| The `StateMachine` trait | Removed from the language, 2026-11-30 | ruling by Lee | open_items_2026-11-18.md:24 |
| Typed variant bindings | Decided against | ruling by Lee | ROADMAP.md:135 |
| Silica KISS (a personal macOS IDE) | Superseded 2026-11-14 | not relevant, not scheduled | silica_KISS_design.md:3 |
| Pooled FFI worker | Deliberately deferred | not given | ROADMAP.md:132 |
| AVR, PIC, MSP430 and the rest of IPC_Bare's list | Not claimed | non-goal | DD/porting_for_os_free_targets.md:343 |
| Promising `device` hardware attributes on macOS/Linux | Non-goal | the kernel owns those | DD/porting_for_os_free_targets.md:340; DD/execution-environments-hosted-vs-bare-metal.md:5 |
| ASN.1 DER, Cap'n Proto, FlatBuffers | Not planned | schema languages of their own | DD/transport_serialization_design.md:1164 |

---

## 5. Things worth noticing (synthesis for the writer; each is evidence-backed, the framing is this note's)

1. **The newest planning document is about who builds the future.** The 2026-12-05 platform-packs design is the
   only document that discusses *every* class of machine at once (Apple M6, new Ryzen, a microcontroller, a Ryzen
   board with no OS), and its organising question is how AI agents can create a new target "reliably with little
   human help" (target_platform_packs_design.md:19-21, 56-63). Contrast `AI_POLICY.md:12`: "We do not accept AI as
   co-contributors on commits", while the project's own recent commits carry Claude co-author lines (for example
   `1f48b52ef7`, `49f3ee55d5`). The author may distinguish the project's own agent work from outside contributions;
   ask.
2. **The crypto line moved in practice even as it held in principle.** Language TLS and crypto labels were ruled
   out on 2026-11-14, yet on 2026-12-07/09 the language gained compiler-checked constant-time functions, `zeroize`,
   and an `entropy` effect, with ML-KEM named in the spec (spec:15226). The first book's appendix lists "crypto
   labels" as design-only; that still holds, but the substrate for writing post-quantum cryptography in Silica now
   exists on all five targets.
3. **"Owning the chip" keeps winning.** On the ESP32-S3 the decided route was R2 (Silica as a guest of ESP-IDF);
   the merged route is R1 (Silica's bare-metal runtime owns the chip and hosts Espressif's closed libraries)
   (transport_esp32s3_wifi_plan.md:47-50; transport_ble_plan.md:311-328). `pc_uefi` is the same idea for PCs.
4. **Phones are peers, not hosts.** Every phone in the record is on the other end of a link. The only text that
   names iOS and Android as hosts is IPC_OS, design only.
5. **Long-term "written in Silica" paths are named but parked:** the network stack, the Bluetooth host, the
   direct object emitter, the RP2350 radio stack. Each has a stand-in (lwIP, NimBLE, the platform assembler, the
   blob) and a promise that programs would not see the replacement (transport_ble_plan.md:107-112).

---

## 6. Interview leads

1. **Scene: the Ryzen with no OS.** The platform-packs design calls `pc_uefi`, a PC booting straight into Silica,
   "the strongest argument for the design" (DD/target_platform_packs_design.md:236-264). What did you picture when you
   wrote that: a server, a kiosk, a workstation? Who would want a PC with no operating system, and what would it be
   the first to do well?
2. **Why? (AI-built targets).** The same document says a new chip or board should be created mostly by AI agents,
   with the ISA layer kept "human-led" (§11.8). Why draw the line there? What would go wrong if an agent wrote an
   ISA layer?
3. **Why not? (AI policy).** `AI_POLICY.md:12` refuses AI co-contributors on commits; the project's own commits
   carry Claude co-author lines. How do you reconcile those, and will outside contributors ever be invited to build
   platform packs with agents?
4. **Opportunity (the long tail of boards).** The design reduces a new board on a known chip to "board tables plus
   `use` of the chip module" (§10). If that works, which boards come first after the Pico 2 W, and for whom:
   students, hobbyists, industry?
5. **Why the Pico 2 W, and why "everything else in Silica"?** The RP2350 README insists only the CYW43439 blob is
   foreign and the Wi-Fi driver and Bluetooth host are written in Silica (RP2350_raw/README.md:29-32), while the
   ESP32-S3 uses lwIP and NimBLE. What changed your mind, or is the Pico the place you will prove the long-term path?
6. **Scene: the first R1 run.** On 2026-11-15 one Silica program ran Wi-Fi TCP and Bluetooth at once on the
   ESP32-S3, with Espressif's closed controller living inside Silica's runtime (`c5d9c55349`). Where were you, and
   why go back to R1 after deciding on R2 on 2026-11-09?
7. **Watches.** The eBadge has a battery, a display, an accelerometer and BLE to a phone, which is most of a
   wearable. Do you see Silica on a watch? What would have to change first: sleep modes, interrupts, pairing?
8. **Why no sleep?** The raw runtimes run with interrupts off and poll (open_items item 183). Is polling a stage
   on the way, or a principle about predictability? What does that mean for anything on a battery?
9. **Phones as hosts.** IPC_OS names iOS and Android (DD/IPC_OS.md:9-14). Every phone in the record so far is a
   peer over Bluetooth. Is a phone a Silica host in your future, or always the thing on the other end?
10. **Why not? (being called from Swift or Kotlin).** "Calls from other languages into Silica are not planned"
    (ROADMAP.md:173). That rules out the usual way a new language gets into phone apps. Was that deliberate, and
    what is the cost?
11. **Hot code upgrade.** Erlang's signature feature is upgrading running code. The capabilities spec says
    behaviour hot-swapping "has been removed from the roadmap", the core spec still calls behaviour switching a
    "future extension" (spec §15.2.3), and an application is one compilation unit with no dynamic loading. Why did
    hot upgrade go, and does anything replace it for a long-running server or a fielded device?
12. **Servers, and joining a BEAM cluster.** The distribution protocol is a "later design" whose file does not yet
    exist (transport_serialization_design.md:1130). What is the day you want: a Silica node in an Elixir cluster in
    production? Who benefits first?
13. **Beneficiary (BEES).** ROADMAP says BEES lists raw AArch64 as a 1.0 platform (ROADMAP.md:166), yet bare-metal
    AArch64 is "no longer next". What does BEES need from Silica's targets, and on what horizon?
14. **The crypto line.** You ruled cryptography out of the language on 2026-11-14, and three weeks later the
    language gained `con_time_fn`, `zeroize` and `random_bytes` with an `entropy` effect, with ML-KEM named in the
    spec. Where exactly is the line now between what Silica gives and what BEES builds?
15. **Routers.** Nothing in the record names network gear, but "every connection an actor, no sockets, credit flow
    control" (decided 2026-10-01) reads like a router's design. Have you imagined Silica in a router, firewall or
    switch? What would the first such device be?
16. **Why not a Silica TCP/IP stack yet?** The board network stack is "the long-term, OS-free path" and lwIP fills
    in (transport_esp32s3_wifi_plan.md:52-54). What would justify writing it, and what would it prove that lwIP
    behind a dangerous wrapper cannot?
17. **GPUs and accelerators.** The record has no GPU plan. Is that an omission, a judgement that GPUs are a
    different world, or a future you have thought about (an NPU driven like any device)?
18. **Windows.** Windows is "later", justified as lowering the barrier for contributors (docs/participate.md:68).
    What would Windows support say about who Silica is for, and why is it last?
19. **Cost.** The platform-packs design admits each change then needs more trial runs, not fewer
    (target_platform_packs_design.md:65-68). Who pays for testing five, ten or twenty targets, and what happens to
    the board-run rule ("Board runs are Lee's", ROADMAP.md:107) as boards multiply?
20. **Horizon: "Dates are deliberately absent."** (ROADMAP.md:16.) Why no dates? If a reader of the companion book
    picks it up in five years, what do you hope is true of where Silica runs?
21. **Brokered IPC.** The broker design is the answer for "untrusted, adversarial, parser-heavy" C
    (dangerous_ffi_security_model.md:303-305) and is still design only. Which device class needs it first, and why
    has it waited?
22. **Formal verification.** Chunk 8 has not landed. On which class of machine would proof matter most to you
    (medical device, router, satellite?), and is proof part of Silica's future or BEES's?
23. **The Raspberry Pi 5 goal.** The compiler is meant to shrink back to fit a Pi 5 (Phase3_memory_analysis.md:13).
    Is self-hosting on small machines (a Pi, a tablet) a goal in itself? Should a student be able to build Silica
    on a $60 computer?
