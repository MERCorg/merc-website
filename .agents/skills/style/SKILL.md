---
name: style
description: Write or edit pages of merc-website (definitions, theorems with their proof status, algorithms, and the architecture of the merc Rust code) and add new pages to the zensical.toml nav. Use when asked to document a concept, algorithm, crate or design decision, to add or restructure a page, or to bring a page in line with the code or the Lean formalisation.
---

# style

**Read [`style.md`](style.md) first.** It is the house style: the reader, the
structure rules S1 to S7 and the register rules R1 to R8. This file is the
mechanics; where it is silent, `style.md` decides.

## 1. Gather the facts

Nothing is written from memory or from another page alone.

- **Code.** Read the crate in `../merc` that implements the topic. Note the
  crate and module path of every item you will name or link.
- **Lean.** Search `../merc-verified` for the topic; its `AGENTS.md` says
  where the specs and proofs are. A claim is *proved in Lean* only if its
  proof contains no `sorry`: grep for it rather than assume.
- **Papers.** Have the paper's own numbering at hand so the page can cite it.
- **Sibling pages.** Read the other pages of the section for the notation and
  anchors the new text continues.

If the code, the Lean statement and a page disagree, tell the user instead of
picking one.

## 2. Page structure

- Start with a `# Title` heading; no frontmatter. A ```` ```math_preamble ````
  block may come first for LaTeX packages or macros.
- Follow the layers of S1 and omit the ones with nothing to say.
- When a page passes about 300 lines, propose a split instead of appending.

## 3. Statements and proof status

- A statement is a bold-labelled paragraph at the start of a line, numbered
  per page and per kind from 1, preceded by an anchor named after the concept
  with a kind prefix (`def-`, `thm-`, `lem-`, `cor-`, `prop-`, `conj-`):

  ```markdown
  <a id="def-filter"></a>**Definition 1 (filter).** For an Even vertex $v$, ...
  ```

  Use inline HTML anchors, not `{#id}`: `lychee` only sees `{#id}` on
  headings. Keep an anchor when renumbering, so that links stay valid.
- A bare `Definition 3` is on the current page. A statement on another page is
  a link naming that page, `[Parity games, Def. 1](parity_games.md#def-parity-game)`.
  After renumbering, grep the site for links into the page.
- A paper's numbers are cited with the paper: "([EG21], Definition 4)".
- Every theorem states its proof status in its own paragraph: proved in Lean,
  proved on paper (cite where), or open. An unproved claim is a conjecture,
  never a fact in prose.
- A formalised statement links its Lean `def ... : Prop` in that paragraph,
  and says how the Lean statement differs if it does. No "theorem | Lean"
  tables, and no Lean code as pseudocode.
- A short *Proof idea* is welcome; full proofs belong in Lean or the paper.

## 4. Implementation

Follow S5: which public type realises which definition, the phases, the
invariants and the reason for each design decision. A measurement that
supports one claim goes next to that claim, with the input and what is
measured; only a comparison that several pages cite goes to
`docs/benchmarks/`.

## 5. Links and formatting

Link key items only (S6): the crate once per page, the public types that
realise a definition at first mention, and every Lean declaration the page
names. Other public items are plain code spans; check in `../merc` that they
exist, since nothing else will.

- **Rust**: rustdoc, link text in backticks matching the item:
  `` [`Item`](https://mercorg.github.io/merc/<crate>/<module/path>/<kind>.Item.html) ``,
  `` [`name`](https://mercorg.github.io/merc/<crate>/<module/path>/index.html) ``
  for crates and modules, and `#method.name` on the type's page for methods.
  Use the path an item is re-exported at. No links to source files.
- **Lean**: the source file on GitHub,
  `` [`Name`](https://github.com/MERCorg/merc-verified/blob/main/<path>.lean) ``,
  with `<path>` the file's path in that repository.
- **Pages**: relative links, `[text](other-page.md#anchor)`.
- **Math**: `$...$` inline, ```` ```math ```` for display, ```` ```math algorithm ````
  for `algpseudocode`. Put a long `\Comment` on its own `\Statex` line (see
  `README.md`).
- **Papers**: cite by key, `[LWW22]`, with a `## References` section (R8).
- **Admonitions**: `!!! note "Title"`, only for what the reader must not miss.

## 6. Adding a page

1. Pick the section from `nav` in `zensical.toml` and the directories under
   `docs/`. A page covers both the theory and the code of its topic. Create a
   new section only when the user asks.
2. Create `docs/<section>/<slug>.md` with a kebab-case slug.
3. Add it to `nav` after the pages whose definitions it uses.
4. Link to it from the sibling pages that should point to it.

## 7. Before handing back

Reread the page against `style.md` and run the `check` skill. Then have
the page reviewed by the `reviewer` subagent
(`.agents/agents/reviewer.md`), so that the review does not share the
context the page was written in. Name the changed pages in its prompt, fix
its findings or say why one is wrong, and report which claims you and the
reviewer verified and which you could not.
