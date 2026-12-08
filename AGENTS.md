# merc-website

Source of the documentation site of `merc`
(<https://mercorg.github.io/merc-website/>), built with
[Zensical](https://zensical.org). Pages are Markdown under `docs/`, the
navigation is the `nav` array in `zensical.toml`, and math is rendered by the
`latex_math` extension from the `plugins/zensical-latex-math` submodule (see
`README.md`). `site/` is build output; never edit it.

## What this site documents

The definitions `merc` is built on, the theorems it relies on with their
proof status, and the architecture that implements them. It is not a tutorial
and does not restate rustdoc.

Claims are checked against the sources, not against other pages:

- `../merc` ([MERCorg/merc](https://github.com/MERCorg/merc)): the Rust code.
  Its rustdoc is at <https://mercorg.github.io/merc/>.
- `../merc-verified` ([MERCorg/merc-verified](https://github.com/MERCorg/merc-verified)):
  the Lean definitions and proofs. Its `AGENTS.md` explains which files are
  human-vetted specs and which are generated proofs.

When a page disagrees with the code or the Lean files, the page is what to
fix, or the disagreement is what to flag if the code looks wrong.

## When instructions and code disagree

If these instructions name a file, command or item that does not exist, or describe the code
differently from how it is, follow the code and list each mismatch in your final reply. This does
not apply to rules, contracts and specifications: code that violates one of those is a defect to
report, not a reason to ignore the rule.

## Commands

```bash
git submodule update --init                  # plugins are submodules
python3 -m venv .venv                        # `python` on Windows
source .venv/bin/activate                    # Linux, macOS
source .venv/Scripts/activate                # Windows, Git Bash
.venv\Scripts\Activate.ps1                   # Windows, PowerShell
pip install -r requirements.txt              # needs latex and dvisvgm on PATH
zensical serve                               # live preview at http://127.0.0.1:8000
zensical build --strict                      # what CI builds
```

CI is `.github/workflows/doc.yml`. Run the `check` skill before saying a
change is done.

## Writing

The house style is `.agents/skills/style/style.md`, and the `style`
skill has the mechanics. Read both before writing a page.

## Skills and subagents

Skills are in `.agents/skills/<name>/SKILL.md`. List them with
`grep -H "^description:" .agents/skills/*/SKILL.md` and read every skill that
matches the task.

Subagent definitions are in `.agents/agents/`. If your harness cannot
register them, give a general-purpose subagent the file as its instructions.
`reviewer` reviews pages in a fresh context; every page written or
substantially edited goes through it.

Bridges for a specific harness, such as a `CLAUDE.md` or links in `.claude/`,
are optional and local. Never commit them.
