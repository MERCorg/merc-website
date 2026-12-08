---
name: check
description: Validate the merc-website docs the same way CI does before pushing or opening a PR — strict Zensical build, link check, and orphaned-page detection. Use after editing or adding pages under docs/, or when the user asks to check/validate the docs, check for broken links, or check the nav.
---

# check

Runs the checks of `.github/workflows/doc.yml` locally, plus one CI lacks.
Run it before saying a docs change is done. If the environment is missing
(modules, plugins, `latex`, `dvisvgm`), run the `preview` skill's setup first.

## Steps

1. **Strict build.** Fix every error before continuing.

   ```bash
   source .venv/bin/activate 2>/dev/null || source .venv/Scripts/activate
   zensical build --strict
   ```

2. **Orphaned pages.** The strict build does not flag a page missing from
   `nav`. This prints every page under `docs/` that `nav` in `zensical.toml`
   does not list:

   ```bash
   comm -23 \
     <(cd docs && find . -name "*.md" | sed 's#^\./##' | sort) \
     <(sed -n '/^nav = \[/,/^\]/p' zensical.toml | grep -oE '"[A-Za-z0-9/_.-]+\.md"' | tr -d '"' | sort -u)
   ```

   Add each to `nav`, or confirm with the user that it is meant to be unlisted.

3. **Links.** The strict build does not check external links or anchors.
   Run `lychee` with the `args` of the link-check step in
   `.github/workflows/doc.yml`. If `lychee` is not installed, skip this step
   and say so; do not install it without asking.

## Reporting

Report pass, fail or skipped for each of the three steps, never only "docs
look good".
