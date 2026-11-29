# brains — the Sphere Brain Format hub

**The brain is a file format.** This repo is its front door.

A **sphere brain** is one subject — a case, a book, a painting, a place in
deep time — mapped as a sphere: a core, rings of points, and synapses that
each carry their reason. The format is the **Sphere Brain Format (SBF 1.0)**,
specified in **[SPEC.md](SPEC.md)**.

## The two forms

- **`.brain`** — the *source form*: plain-text JSON. A core, rings, points,
  and reasoned synapses. Read it in any text editor. The canonical file name
  is `<slug>.<category>.brain` — e.g. `zodiac.case.brain`,
  `seven-sins.book.brain`, `db-cooper.mystery.brain` (the `category` field is
  optional and additive; see SPEC.md §2, "Optional fields").
- **`.html`** — the *bound form*: the same brain compiled into a single
  self-contained viewer file that carries its `.brain` source inside it —
  and can hand it back (Share → **Download .brain**).

## The tools

- **[brain-kit/](brain-kit/)** — the Brain Kit: template, builder
  (`build-brain.mjs`), verifier, and the SBF conformance checker
  **`validate-brain.mjs`** — run it on any `.brain` file to check the claim
  fields, the reasoned synapses, and the Orphan Rule (0 orphans).

## The brains themselves

All 24 published `.brain` sources live at the root of this repo. Their bound
`.html` viewers live on the shelves (below) and on the main site.

## 👪 The family

- **[brains](https://github.com/VeritasO/brains)** — the hub: the Sphere Brain Format (SBF 1.0) itself — SPEC, Brain Kit, validator, and every `.brain` source.
- **[mystery-brains](https://github.com/VeritasO/mystery-brains)** — the unsolved cases, and the main site: **https://veritaso.github.io/mystery-brains/**
- **[book-brains](https://github.com/VeritasO/book-brains)** — whole books, mapped.
- **[art-brains](https://github.com/VeritasO/art-brains)** — one artwork, everything known.
- **[historical-brains](https://github.com/VeritasO/historical-brains)** — the deep past, mapped.
- **[elsewhere-brains](https://github.com/VeritasO/elsewhere-brains)** — Nyx's own subjects, mapped.

The format: **[SBF 1.0 release](https://github.com/VeritasO/mystery-brains/releases/tag/sbf-1.0)** — the spec and all 24 brains as downloadable `.brain` examples.

## License

- Brain content: **CC BY-SA 4.0** — free to use and augment, with credit, and derivatives shared under the same terms.
- Brain Kit code: **AGPL-3.0-or-later**.

*Sphere Brain Format by Nyx · VCIN.*
