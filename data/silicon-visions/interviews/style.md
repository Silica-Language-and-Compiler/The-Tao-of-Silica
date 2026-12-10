# Style decisions — *Silicon Visions*

Decisions about the book's voice and conventions. The `visions` interview skill
reads this before every session. The standing rules are inherited from *The Tao
of Silica* (`data/tao-of-silica/interviews/style.md`) because the author asked
that the new work follow that book's voice (2026-12-10).

## Standing rules (inherited)

- **Voice: third person.** A narrator describes Barney and the work, in the
  formal, plain register of *The Tao of Silica*.
- **Quotation rule.** The author is never quoted in chapter body text, not from
  interviews and not from the author's own documents. The body paraphrases.
  Short quotes (a phrase or one sentence) may appear in footnotes with their
  source. Full statements are kept in `data/silicon-visions/interviews/`.
- Quoting other people (papers, standards bodies, documentation) in the body is
  fine with attribution. Epigraphs must not be the author's words unless the
  author explicitly allows it.
- **Ideas, not how-to.** No code listings, tutorials or syntax walk-throughs.
  Code terms appear only where they carry an idea.

## Rules specific to this book

- **Not binding; flexibility is key (author's instruction, 2026-12-10).**
  Nothing in this work constrains the Silica steering committee, anyone who
  builds a new compiler, or anyone who forks the repositories. The visions
  should be strongly considered, but they are not a mandate. Barney cannot
  predict what will happen, so flexibility must be a major key to Silica's
  future. Consequences:
  - The book says this plainly at the start (preface and Chapter 1) and does
    not contradict it later: no "Silica will", "must" or "shall" about the
    future; visions are offered, not decreed.
  - Flexibility is a theme in every chapter: what should stay open, what others
    may decide differently, where Barney may be wrong.
  - What stays fixed is the roots (the principles), and even those are offered
    as a compass, not a map.

- **Vision, not specifics (author's instruction, 2026-12-10).** This work does not
  focus on specifics. It is a vision of what Silica could accomplish and what it
  could be, and of how it keeps true to its roots while looking forward, not
  backward. Consequences:
  - No inventories of features, boards, benchmarks, commits or dates. A specific
    appears only when it is the clearest way to make a vision believable, and
    then briefly, as a glimpse, not a report.
  - History is not retold; *The Tao of Silica* holds it. The roots appear as the
    principles that stay fixed while everything else changes, and each vision
    is tested against them.
  - The research notes are background for the interviewer, not material to
    summarise in the chapters.

- **Purpose (author's instruction, 2026-12-10).** Capture Barney's own view of
  possible futures for Silica, Project BEES and Silica extensions, across every
  kind of computing: boards and embedded systems, watches, phones, tablets,
  personal computers, servers, routers and anything else.
- **Vision, plan, fact.** Each claim about the future is one of three kinds and
  the text says which:
  - *fact*: built and in the record as of the date given;
  - *plan*: in a roadmap, design document or stated intention;
  - *vision*: something Barney imagines as possible, with no plan behind it.
  Never present a vision as a plan, or a plan as built.
- **The narrator does not invent futures.** Visions in the body come from the
  author's interviews. Where the record implies a possibility the author has not
  spoken to, it is marked `% TODO-INTERVIEW` and is not printed as the author's
  view.
- **Shape of a chapter:** the vision → how it stays true to the roots → what
  stands in the way, and what it would ask of people → who it is for → what it
  opens up. No "where it stands today" section.

## Decided

- **Title: *Silicon Visions*** (author's choice, 2026-12-10; author preferred the
  pun on silicon over "Silica Visions").

## Open decisions

- Subtitle (provisional: *Possible Futures for Silica, from Sensor to Server*).
- Chapter list and order (provisional, in `research/chapter-map.md`).
- Whether the Tao's acknowledgments page applies to this book unchanged (it is
  shared for now).
- Cover image (`images/silicon-visions-cover.jpg`; a solid colour until then).
