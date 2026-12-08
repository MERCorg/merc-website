---
name: preview
description: Set up the local environment and run a live-reloading preview of the merc-website docs (Zensical/Material). Use when the user wants to serve, preview, or "see" the docs locally, or is starting fresh work on this repo and needs the environment working.
---

# preview

Serves the docs with live reload at `http://127.0.0.1:8000`.

## Steps

1. **Submodules.** `requirements.txt` installs the plugins from their
   submodule paths, so check them out first:

   ```bash
   git submodule update --init
   ```

2. **System tools.** Math rendering needs `latex` and `dvisvgm` on `PATH`:

   ```bash
   command -v latex && command -v dvisvgm
   ```

   If either is missing, tell the user what to install; do not install
   system packages yourself.

3. **Python.** Always a virtualenv, never the system Python. On Windows the
   activate script is `.venv/Scripts/activate`:

   ```bash
   [ -d .venv ] || python3 -m venv .venv
   source .venv/bin/activate 2>/dev/null || source .venv/Scripts/activate
   command -v zensical || pip install -r requirements.txt
   ```

   Only when the user also edits a plugin: `pip install -e <plugin path>`.

4. **Serve.**

   ```bash
   zensical serve
   ```

   It never exits. Run it in the background, or ask the user to run it in a
   separate terminal; never wait on it in the foreground.

5. Give the user the URL. Do not screenshot or fetch the page unless asked.

To confirm that the site builds or is correct, use the `check` skill instead.
