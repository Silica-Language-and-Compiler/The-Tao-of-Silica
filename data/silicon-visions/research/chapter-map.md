# Chapter map: *Silicon Visions*

Which themes belong in which chapter. Used by the `visions` skill.

| Short | Note |
|---|---|
| ROAD | `silica-roadmap-and-horizons.md` |
| BEES | `bees-and-to-silica-horizons.md` |
| EXT | `extensions-and-organism-horizons.md` |
| TAO | *The Tao of Silica*: `data/tao-of-silica/interviews/` and `chapters/` |

## Cautions for drafting

- **Vision, not specifics; forward, not backward** (author, 2026-12-10). The
  "doorways" below are specifics the interviewer can open a question with, or
  the text can use as a single glimpse. They are not content to report.
- **Offered, not decreed** (author, 2026-12-10). Nothing binds the steering
  committee, new compilers or forks. No "will", "must" or "shall" about the
  future. Flexibility is a theme in every chapter.
- **Fact, plan, vision.** Say which. The record is often ahead of its own docs
  (ROAD §5, BEES §1): check the git log before calling something unbuilt.
- **Quotation rule** as in the Tao.
- **Already said in the Tao.** Barney has spoken about the future there; build
  on it rather than re-asking: disposable software and forking the language
  (TAO ch12, 2026-11-14), the end of one size fits all and the churn vision
  (TAO ch05, 2026-11-13), the Dutch masters' studio (TAO ch06, ch08), users who
  can see and choose (TAO ch09), portability not needed and device-specific
  code (TAO ch11), Organism (TAO ch12), the unimagined opportunity (TAO ch07).
- **Hot code upgrade:** author asked to leave it out of the Tao (2026-11-14).
  Ask before raising it here. The record disagrees with itself (ROAD §4).

---

## Part I — Roots That Reach Forward

### 1. Seeing Forward
Why a book of visions follows a book of principles; offered, not decreed;
flexibility because the future can't be predicted; how fact, plan and vision
are told apart.
- Doorways: ROADMAP's "dates are deliberately absent" (ROAD §5); disposable
  software (TAO ch12).

### 2. A Compass, Not a Map
The principles as what stays fixed while machines, targets, libraries and even
the compiler change; *Why?* and *Why not?* turned on the future; room for others
to disagree and still keep the roots.
- Doorways: Silica changes for correctness and reach but refuses to loosen a
  guarantee (BEES §5.3); "cryptography stays out of the language" yet the
  language gained what crypto needed (EXT §2.1; ROAD §2.4).

## Part II — What Silica Could Accomplish

Each chapter: the vision → true to the roots → what stands in the way → left
open → who it is for → what it opens up.

### 3. The Smallest Machines
Boards, sensors, the embedded systems that keep life going (power, water,
farming, transport: TAO ch06). Device-specific, "laser-focused" code (TAO ch11).
- Doorways: ROAD §3.1; BEES §3.4, §6.4; EXT §2.1 (crypto on a Nucleo).

### 4. The Machines We Carry
Watches, phones, tablets. Nearly absent from the record: the chapter rests on
interview.
- Doorways: an iPhone talking to a Silica program over Bluetooth (ROAD §3.3);
  TEMPUS clients in Swift and Kotlin (BEES §6.2); the badge as near-wearable
  (ROAD §3.2); no inbound calls into Silica (TAO ch09).

### 5. The Machines We Sit Before
Personal computers: what a PC could be when it isn't a copy of every other PC
(TAO ch12, "a mess"). A machine that boots straight into Silica (ROAD §2.1).
- Doorways: ROAD §3.4; BEES §6.3.

### 6. The Machines We Share
Servers and clusters: millions of single-use actors around a small persistent
core (TAO ch05); balancing written to fit, not imposed.
- Doorways: ROAD §3.5; BEES §3.2–3.3, §6.1.

### 7. The Space Between
Routers, gateways, the network itself; transport as language; a network stack
in Silica; trust by default; peers that come and go.
- Doorways: ROAD §3.6; BEES §3.3, §3.7, §6.5; EXT §2.1 (partner protocol,
  bridges that forward what they cannot read).

### 8. Beyond the Processor
GPUs and accelerators, honestly exposed rather than hidden behind a portable
model (TAO ch11).
- Doorways: EXT §2.2 (Columnar), §2.3 (Motherlode); ROAD §3.7.

## Part III — What Silica Could Be

### 9. A Language That Grows
Extensions; libraries are source; fork the language; who decides what goes in;
the steering committee and forks as equals in the not-binding sense.
- Doorways: EXT §1, §2.1; ROAD §2.1 (AI agents making new targets).

### 10. Many Languages, One Ground
BEES and to-silica: other languages arriving on Silica's ground; what they keep,
what Silica keeps.
- Doorways: BEES §4, §5.

### 11. After the Operating System
Organism: one persistent computational life, devices as organs. Cite the GitHub
version (EXT, "Resolution").
- Doorways: EXT §3; TAO ch12.

### 12. The Unimagined
What can't be predicted; what could go wrong; where Barney may be wrong; an
invitation to the steering committee, compiler builders, forkers and everyone
else.
- Doorways: TAO ch07 (the unimagined opportunity).
