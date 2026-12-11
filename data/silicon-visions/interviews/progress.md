# Interview progress — *Silicon Visions*

Running log kept by the `visions` skill.

## Coverage by chapter

| Ch | Title | Sessions | Status |
|---|---|---|---|
| 1 | Seeing Forward | 1 | woven 2026-12-10 (sections: Why imagine at all; The freedom that was hoped for; Who holds the hand; A house on the rock; Offered, not decreed; Vision, plan and fact) |
| 2 | A Compass, Not a Map | 1 | woven 2026-12-10 (sections: What stays fixed; Where the compass bends; Why and why not, looking forward; Room to disagree) |
| 3 | The Smallest Machines | 1 | interviewed 2026-12-11 (water); weave proposed |
| 4 | The Machines We Carry | 0 | stub |
| 5 | The Machines We Sit Before | 0 | stub (large boards material from ch02 session) |
| 6 | The Machines We Share | 0 | stub |
| 7 | The Space Between | 0 | stub |
| 8 | Beyond the Processor | 0 | stub |
| 9 | A Language That Grows | 0 | stub |
| 10 | Many Languages, One Ground | 0 | stub |
| 11 | After the Operating System | 0 | stub |
| 12 | The Unimagined | 0 | stub |

## Open threads

- **The Silica steering committee** (first mentioned 2026-12-10): hoped role
  now answered (ch01 session); still open: who is on it and how it decides.
  Name members only with permission.

- Threads carried over from *The Tao of Silica* that look forward: Organism and
  SEMP's churn ideas; the Silica TCP/IP stack; capabilities and brokered
  isolation; hot code upgrade (author asked to leave it out of the Tao for now,
  2026-11-14: ask before using it here).

## Notes from the author (outside sessions)

- 2026-12-10: "Also to be considered, PQC_encrypt is well underway for boards
  and hosted environments." (*fact*.) Treat PQC_encrypt as a working extension
  on both boards and hosted machines, not as partial board support. The record
  agrees (git log to 2026-12-10): ML-KEM-1024, ML-DSA-87, AES-256-GCM and the
  AES-256 block function, SHA-2/Keccak, HMAC/HKDF and LMS verification, tested
  on macOS, Linux AArch64, the NUCLEO-L476RG and both ESP32-S3 boards (LMS not
  yet on the ESP32-S3s); the PQNoise pqKK handshake adopted; boards as full,
  subservient partners (user guide and design, 2026-12-09). Feeds Ch 3, 7, 8
  and 10.

- 2026-12-10: "This new work isn't to focus on specifics, but a vision of what
  silica could accomplish, what it could be, and how it keeps true to its roots
  while being forward focused, not backward focused." Recorded in `style.md`.
- 2026-12-10: "Nothing in this new work is to be considered constraining to the
  work of the silica steering committee nor anyone who builds new compilers or
  forks the repos, though they should be strongly considered. I can't predict
  what will happen so flexibility has to be a major key to silica's future."
  Recorded in `style.md`; must appear in the preface and Chapter 1.

## Sessions

### 2026-12-10 — Chapter 1 (Seeing Forward)
Transcript: `sessions/2026-12-10-ch01-seeing-forward.md`. 17 questions.

Learned:
- **Why a book of visions** (*vision*): Barney can't predict the future but hopes
  for a bright one for computing *and* people; the Tao told where Silica came
  from; this book holds the dreams of what would be possible.
- **The person in the bright future** (*vision*): easily controls their computing;
  knows it is secure; depends on no one for the computation in their life;
  interacts with others in dramatically secure ways; accomplishes what *they*
  want rather than what others make available; experiences the freedom earlier
  computing leaders hoped for. Closest lineage: Berners-Lee, Bush, Licklider,
  but Barney's vision is stronger: each person creates their own computational
  environment, easily and securely, on hardware others make, bent to the user's
  will and needs.
- **Hardware is generic** (*vision*, reconciles with Tao ch11): hardware may be
  specific and have strengths, but it must not determine how it is used. The
  software field built the dependence: "we" decided to control the future of
  computing in detail and made users dependent on us. Barney includes himself:
  every application written for business carries the business's desires, with
  users' desires reworked into them.
- **The user as master of the studio** (*vision*; extends Tao ch06/ch08): the
  software carries the user's intention; users become masters by leveraging
  LLMs and other AI tools. Why Silica: other languages were built for humans and
  LLMs are made to fit them; Silica is AI-friendly and human-readable, so tools
  match users' intentions more closely and more securely.
- **The rock** (*vision*): users know their system is secure because it is built
  on a secure foundation; the parable of the wise man's house on the rock.
  Silica with BEES is the rock (irony noted: silica is sand). With BEES and its
  descendants, the utmost possible security can be accomplished; what those
  descendants are can't be predicted.
- **The steering committee and the root of the roots** (*vision*): the committee
  as a light guiding hand and a repository of memory and wisdom: decisions made,
  principles to follow; above all the founding concern for people. When a
  principle would hurt people: **people, every time**; the purpose of all
  computing is people and their goals, except someone who wants to control
  others. The line: the organization's repos always increase security and
  never reduce what someone can do. More control of the hardware is more
  freedom; hiding the hardware reduces freedom and breeds dependence.
- **Where Barney may be wrong** (*vision*): LLMs may not prove viable for
  ordinary people to generate quality software in Silica, though Barney doubts
  it.

New open threads:
- Who are "we" in the software field, concretely: a scene of dependence being
  built (Barney gave the principle, not a scene).
- BEES's descendants: what "utmost possible security" asks of them.
- The name: silica is sand, yet the rock. Ask whether Barney wants that irony
  in the book.
- If LLMs prove not viable for ordinary people: what then for the vision?

To verify (others' words; body quotes allowed with attribution):
- Bush, "As We May Think", *The Atlantic*, July 1945 (memex).
- Licklider, "Man-Computer Symbiosis", 1960; Licklider & Taylor, "The
  Computer as a Communication Device", 1968.
- Engelbart, "Augmenting Human Intellect: A Conceptual Framework", 1962.
- Berners-Lee: the web's decentralised design; Solid.
- (Offered but not chosen: Kay 1972, Nelson 1974, Stallman 1985, Weiser 1991.)
- The wise and foolish builders: Matthew 7:24–27.

Woven (author approved): ch01, all six sections. Others' words paraphrased with
cited sources (TODO-VERIFY on Bush, Licklider, Solid). Irony of sand/rock left
as a TODO-INTERVIEW. Also, at the author's request, *The Tao of Silica* ch12
updated: TRUST is complete.

### 2026-12-10 (second) — Chapter 2 (A Compass, Not a Map)
Transcript: `sessions/2026-12-10-ch02-compass.md`. 12 questions.

Learned:
- **All ten principles hold** (*vision*): none could go without harming people;
  each helps people trust (in the ordinary sense, not the TRUST protocol) the
  software they make and use.
- **Where flexibility lives** (*vision*): in the API and in the quality of the
  encryption. "If it isn't broke, don't fix it" produced backward compatibility,
  which has strangled forward progress (looking backward, not forward), and
  decades-old deprecations in Java, C++ and others. With LLMs, large API
  changes can be made and reacted to readily: backward compatibility is no
  longer needed. The user's side: take the newest compiler, tell their AI to
  update the code, regularly, so there are never huge multi-changes.
- **Encryption** (*vision*): the contest between encryptors and unwanted
  decryptors never ends, like an arms race between countries; so which
  encryption is used must stay flexible.
- **Nothing beyond the question, not even actors** (*vision*): the *Why?* Barney
  hopes someone asks of Silica: why are the actors the way they are, and is there
  a better way? There is always a better way to do anything people conceive.
- **Not credit, a better solution** (*vision*): a fork that replaces actors needn't
  be called Silica; what matters is whether it is better, generally or for a
  niche. Silica should adopt better things when found. A family of compilers is
  within the vision. The community is not bound by a compiler and binds no one:
  people join freely and choose to stay to help others. Barney's correction: not
  a family but **an association of good people with goals that uplift people**.
- **The *Why not?*: large boards instead of computers** (*vision*): on a board you
  add software through the built-in port; making your software the only
  software on a computer (no OS) is unnecessarily difficult. Being the only
  software running means control of the device, maximal freedom, not limited to
  what someone else or a business allows. (Also feeds Ch 5.)

New open threads:
- "Large boards": what such a machine is, who would make it, and what it would
  take (Ch 5).
- How the association decides which "better thing" to adopt, and how that sits
  with the steering committee as a light guiding hand.
- Regular small updates assume people keep up: what of systems left alone for
  years (e.g. embedded devices in the field)?

To verify:
- ~~"Oldest still-existing deprecation" in Java and C++~~ VERIFIED 2026-12-10:
  `java.util.Date` methods (e.g. `getYear()`) deprecated as of JDK 1.1 (1997),
  still in the OpenJDK 25 API; C++ `strstream` deprecated in C++98, removed in
  C++26 by P2867R2. Cited in ch02 footnotes.

Woven (author approved): ch02, four sections (new: Where the compass bends).
Large boards introduced briefly, with a pointer to Ch 5.

### 2026-12-11 — Chapter 3 (The Smallest Machines)
Transcript: `sessions/2026-12-11-ch03-smallest-machines.md`. 5 questions.

Learned:
- **Water, decided locally** (*vision*): clean water is scarce in many places
  and governments often can't provide it. Why must it be centralized? Each
  location could watch over its own spigots and supplies and decide what to do
  with its own water: local solutions to local problems, worked out with
  chemists and biologists. Homes could work together to find holes in the pipes,
  which both lose and contaminate water, so repairs are faster and weak pipes
  are replaced sooner. Beyond that: who knows; people's imagination is
  unbounded.
- **Problem-solving as untapped resource** (*vision*): people's problem-solving
  is among the earth's largest untapped resources; using it for oneself and
  one's neighbors is the essence of self-reliance. Tools people build are most
  of what's needed, not all of it; others help by sharing.
- **Built together, from abundance** (*vision*): the village builds the tools
  together, not one person. What they need to know: that problems can happen.
  What they need in hand: simple sensors and cheap computational devices, which
  already exist if people share from their abundance. Wealth and power gathered
  are fleeting; lifting others and sharing changes the world and helps every
  later generation of a family: millions and billions of people.
- **The deep ethos of open source** (*vision*): it is sharing to improve the
  lives of others, not bragging rights, power or esteem.
- **Why village projects die, and the remedy** (*vision*): they are dreamed up
  by people who don't live there, built with tools not available there, and
  depend on support from people not there. The remedy is sharing knowledge and
  sharing production: the means to make boards and sensors, if not in every
  village then nearby in the same country or region. Silica is one of the
  tools available there.

New open threads:
- What stands in the way of decentralized water: utilities, governments,
  vendors; safety standards and accountability when water makes people sick.
- A sensor on every spigot is also a watcher: what Silica should never become
  on small machines (privacy, control).
- Field devices that are never updated (carried from ch02).
- Farming, electricity, transportation: not yet discussed.
- How Silica's particular roots (readable code, no hidden behavior, no cloud
  dependence, PQC on boards) make it fit to be a "tool available there":
  Barney answered at the level of ethos; the technical link is untouched.

To verify: none (no outside facts cited).
