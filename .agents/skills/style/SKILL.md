---
name: style
description: Write or edit pages of merc-website (definitions, theorems with their proof status, algorithms, and the architecture of the merc Rust code) and add new pages to the zensical.toml nav. Use when asked to document a concept, algorithm, crate or design decision, to add or restructure a page, or to bring a page in line with the code or the Lean formalisation.
---

# style

**Read [`style.md`](style.md) first.** It holds the rules, S1 to S7 and R1 to
R8. This file is the mechanics; where it is silent, `style.md` decides.

## 1. Gather the facts

Nothing is written from memory or from another page alone.

- **Code.** Read the code in `../merc` that implements the topic, and note the
  public path of every item you will name.
- **Lean.** Search `../merc-verified`; its `AGENTS.md` says where specs and
  proofs are. A claim is proved only if its proof has no `sorry`:
  `grep -rn sorry <file>` rather than assume.
- **Papers.** Cite with the paper's own numbering.
- **Sibling pages.** Read the section's other pages for the notation and
  anchors the new text continues.

If the code, the Lean statement and a page disagree, tell the user instead of
picking one.

## 2. Statements

- A statement is a bold label at the start of a line, numbered per page and
  per kind from 1, after an inline anchor with a kind prefix (`def-`, `thm-`,
  `lem-`, `cor-`, `prop-`, `conj-`) and the concept's name:

  ```markdown
  <a id="def-name"></a>**Definition 1 (name).** ...
  ```

- Use `<a id>`, not `{#id}`: `lychee` sees `{#id}` only on headings.
- Keep an anchor when renumbering. Then find the links into the page with
  `grep -rn "<page>.md#" docs` and fix their numbers.
- Every theorem states its proof status in its own paragraph: proved in Lean
  (linked), proved on paper (cited), or open. An unproved claim is a
  conjecture.
- A short *Proof idea* is welcome; full proofs belong in Lean or the paper.

## 3. Links and formatting

- **Rust**: rustdoc at `https://mercorg.github.io/merc/<crate>/<module path>/`,
  `<kind>.<Item>.html` for an item, `index.html` for a crate or module,
  `#method.<name>` for a method. Use the path the item is re-exported at; the
  link text is the item name in backticks. Never link source files.
- **Lean**: `https://github.com/MERCorg/merc-verified/blob/main/<path>.lean`.
- **Pages**: relative, `[text](page.md#anchor)`.
- **Math**: `$...$` inline, ```` ```math ```` for display, ```` ```math algorithm ````
  for `algpseudocode`, ```` ```math_preamble ```` before the title for
  packages and macros. A long `\Comment` goes on its own `\Statex` line.
- **Admonitions**: `!!! note "Title"`, only for what the reader must not miss.
- A page starts with `# Title` and has no frontmatter.
- A Rust name left as a plain code span is checked against `../merc` with
  `grep -rn`, since no link checker will.

## 4. Adding a page

1. Pick the section from `nav` in `zensical.toml`. Create a new section only
   when the user asks.
2. Create the page in that section's folder with a kebab-case slug: a concept
   page goes to `docs/design/<area>/<section>/<slug>.md`, and the other page
   types to the folders that `style.md` gives under Layout.
3. Add it to `nav` after the pages whose definitions it uses.
4. Link to it from the sibling pages and the section index.

When a page passes about 300 lines (`wc -l`), propose a split instead of
appending.

## 5. Before handing back

1. Reread the page against `style.md`.
2. Run the `check` skill.
3. Have the `reviewer` subagent review the changed pages in a fresh context.
   Fix its findings or say why one is wrong.
4. Report which claims you and the reviewer verified and which you could not.
