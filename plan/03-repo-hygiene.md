# Repository hygiene

## No LICENSE

There is no `LICENSE`/`COPYING` file anywhere in the repository. Until
one is added, the legal terms under which this code (and the bundled
Arabic corpora — some of which, like `doc/arabic/ara.cube.word-freq-65k`,
look like they may originate from Tesseract's Cube Arabic engine data and
could carry their own license) can be reused are unclear.

- **Action**: decide on a license with the repository owner and add a
  `LICENSE` file. If any bundled data (fonts, word lists, frequency
  tables) has separate licensing/attribution requirements, note that in
  `doc/arabic/README.md` (doesn't currently exist — worth adding one
  documenting each file's provenance).

## No CI

No `.github/workflows/`, `.travis.yml`, or `.gitlab-ci.yml` exists. There
is no automated check that the code even imports, let alone passes
tests.

- **Action**: once `01-fix-broken-and-missing-code.md`'s items are
  resolved enough that the test suite can run, add a minimal CI workflow
  that at least does `python -m py_compile` / `python -m compileall`
  across `lib/` to catch syntax errors like the ones already found, plus
  `nosetests` (or a `pytest` run, since `pytest` can usually discover
  `nose`-style `test_*` functions) for whichever modules are importable.
  Getting 100% of modules working before adding CI is not a prerequisite
  — even a CI job that only compiles the currently-broken files and is
  expected to fail today gives a concrete, trackable "is this fixed yet"
  signal.

## No packaging (`setup.py`/`pyproject.toml`)

`setup.cfg` only contains a `[nosetests]` section — it configures the
test runner, not packaging. There's no way to `pip install` this
repository; everything relies on `lib/` being manually placed on
`PYTHONPATH`.

- **Action**: add a minimal `pyproject.toml` (or `setup.py`) declaring
  the `avians` package under `lib/`, even before the dependency
  modernization in `04-modernize-dependencies.md` is tackled — it makes
  `pip install -e .` and reproducible environments possible immediately.

## Accidentally committed Jupyter scratch files

- `lib/Untitled.ipynb` (787 lines) and
  `lib/.ipynb_checkpoints/Untitled-checkpoint.ipynb` are committed. The
  `.gitignore` tries to exclude this pattern but targets the wrong path
  (`/doc/ipython_notebooks/Untitled.ipynb`, not `/lib/Untitled.ipynb`),
  so it doesn't actually match these files.
- **Action**: delete both files (`git rm`) and fix `.gitignore` to a
  path-independent pattern, e.g.:
  ```
  .ipynb_checkpoints/
  Untitled*.ipynb
  ```
  so this can't recur regardless of which directory a scratch notebook
  is created in.

## Broken symlink committed

`lib/Arabic` is a symlink to `/home/iesahin/Annex/Arabic`, the original
author's home directory — it does not resolve in any other checkout.

- **Action**: either remove the symlink from version control and
  document in `README.md` that `Arabic/` (or `$ARABIC_DATA_ROOT`, see
  `05-configuration-and-portability.md`) needs to be created/mounted
  locally, or replace it with a small sample dataset committed under
  e.g. `doc/sample-data/` so the web app and search/OCR entry points have
  something real to run against out of the box.

## `TODO`/`FIXME`/`XXX` markers

19 occurrences across `ocr.py`, `video_ocr.py`, `search.py`,
`video_search.py`, `nn/models/component_model.py`, and test files. Most
mark genuinely unfinished functionality (stub detectors, unwritten
generators) rather than style nits — worth triaging into GitHub issues
so they're tracked outside of grep-only visibility, especially since
several overlap directly with the broken-code items in
`01-fix-broken-and-missing-code.md`.

## Single-commit history

The entire repository is one commit (`57290b6`, "Commit for Github
Push", 2017-08-08) — a snapshot import with no prior history to explain
design decisions. Nothing to "fix" here, but worth knowing when
evaluating why comments/code don't match (there's no blame history to
consult).
