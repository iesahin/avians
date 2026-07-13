# CLAUDE.md

Guidance for Claude Code (or any AI agent) working in this repository.

## What this is

Avians is a 2015–2017 research prototype for Ottoman/Arabic-script
document OCR and word-spotting. It's an unmaintained single-author
snapshot (one git commit, no LICENSE, no CI). Read `README.md` first for
the pipeline overview, then `plan/` for known issues — do not assume the
code runs or imports cleanly; large parts of it don't (see below).

## Before touching code

- **Do not assume any module imports successfully.** At minimum,
  `lib/avians/video_ocr.py` and `lib/avians/text/generation_v2.py` have
  syntax errors (verified with `python3 -c "import ast; ast.parse(...)"`)
  and will fail on `import`. Verify with `ast.parse` (or an actual
  import) before building on top of a file you haven't opened yet.
- **External dependencies are missing from this repo.**
  `lib/avians/line/segmentation.py` and `lib/avians/text/generation_v2.py`
  import `harfbin.*` modules (`harfbin.util.image_utils`,
  `harfbin.util.arabic_defs`, `harfbin.util.converter`,
  `harfbin.similarity.comparator`) that are not vendored here and belong
  to a sibling project. Anything depending on those modules cannot run
  standalone.
- **`lib/Arabic` is a broken symlink** pointing to
  `/home/iesahin/Annex/Arabic` (the original author's machine). The web
  app and most `search`/`ocr` entry points expect a real
  `Arabic/<library_dir>/<image_key>/...` directory tree there — it does
  not exist in this checkout.
- **Dependencies are EOL.** `requirements.txt` pins Theano, Keras 1.1.2,
  numpy 1.11, Pillow 2.9.0 — none of which install on a modern Python.
  Don't try to `pip install -r requirements.txt` and expect it to work;
  see `plan/04-modernize-dependencies.md` before attempting to run
  anything.
- **There's no single canonical pipeline version.** Text detection has
  at least five parallel implementations
  (`detect/text_detection.py`, `_v2.py`, `_v3.py`, `_v4.py`,
  `detect/nm_detect.py`, plus a C++ port in `cpp/td/`), and the model zoo
  under `nn/models/` has multiple CNN/LSTM/CTC versions. `search.py`
  uses `text_detection_v4` + `nm_detect`; `video_ocr.py`/`video_search.py`
  use CTC `v5`/`v6`. Don't assume "the latest numbered version" is
  automatically the one in use elsewhere — check actual call sites via
  grep before editing or deleting a version.
- **Hardcoded `$HOME`-relative paths are pervasive** (~90 occurrences
  across ~39 files, e.g. `"$HOME/Annex/Arabic/..."` as function default
  arguments). These are personal-machine artifacts, not configuration —
  don't treat them as examples of a working convention to copy into new
  code.

## Known-bad code (verified, not just suspected)

- `cpp/td/text_detection.hpp:23` — literal pasted compiler-error text
  inside the source (`...error: ambiguous overload for 'operator<<'...`).
  The C++ target does not compile as committed; `text_detection.cpp` also
  references member names (`er_filter1`/`er_filter2`) that don't match
  what the header declares (`filter1`/`filter2`).
- `lib/avians/video_ocr.py:42,63` — syntax errors (missing `=`, a space
  inside a function name). File cannot be parsed.
- `lib/avians/text/generation_v2.py:144` — `max_y = ` with no
  right-hand side. File cannot be parsed.
- `lib/avians/search.py` — `search_word_in_library` references
  `largest_word_component_indices`, which is never defined (the actual
  variable is `largest_component_indices`); `main_dispatch` passes
  `nb_epoch=` to a function whose signature doesn't accept it.
- `lib/avians/ocr.py::ocr_func` — references an undefined `dataset`
  variable and calls undefined `label_components`/`produce_text`;
  `single_model_ocr` is a `pass`-only stub.
- `lib/avians/video_search.py::main_dispatch` is `assert False`
  (unimplemented CLI entry point).
- `lib/avians/nn/models/test_component_ctc_v5.py` imports
  `avians.nn.models.component_ctc_v4`, which does not exist in this repo.

Treat anything not in this list as "unverified" rather than "known
good" — this list reflects spot checks, not an exhaustive audit.

## Security

`lib/avians/nn/common.py:31` and `lib/avians/detect/train_rnn.py:377`
hardcode a Slack API token (`Slacker("xoxp-...")`). It has been public
since the repo's initial commit. Do not copy it into new files, do not
assume it's safe to use, and flag it if the user wants it removed —
removing it from the working tree does not remove it from git history,
which needs a separate rewrite/rotation step.

## Conventions actually used in the code

- Python 3 throughout (not Python 2, despite the era of the pinned
  dependencies) — `print()` calls, `super().__init__()`,
  `metaclass=ABCMeta`, explicit `bytes`/`str` handling.
- Module-name abbreviations as import aliases are the house style, e.g.
  `import avians.util.image as aui`, `import avians.nn.common as anc`,
  `import avians.util.arabic_defs as auad`. Follow this pattern if adding
  imports to existing files, for consistency with surrounding code.
- Tests are `nose`-style (`def test_*` functions, not classes), configured
  via `setup.cfg`'s `[nosetests]` section — not `pytest`, though `pytest`
  can usually still discover and run simple `test_*` functions.
- `lib/avians/nn/models/component_model.py` defines an abstract base
  class (`AviansModel`, ABCMeta) that later model files were presumably
  meant to converge on — most `nn/models/*.py` files predate or ignore it
  and use bare module-level functions instead. Don't assume all models
  implement that interface.

## Working in this repo

- Prefer fixing/documenting one module at a time over broad rewrites —
  the codebase is too broken and too interdependent on missing external
  packages (`harfbin`, `dervaze`) to make an end-to-end "just fix
  everything" pass tractable in one sitting.
- If asked to "make X work," first check whether X's actual dependency
  chain includes a `harfbin.*`/`dervaze.*` import, a `text_detection_v4`
  vs. `v2`/`v3` ambiguity, or a hardcoded `$HOME` path — surface that to
  the user before assuming it's a quick fix.
- See `plan/` for a prioritized list of larger issues and suggested next
  steps; update the relevant plan file if you complete an item rather
  than deleting the note, so the plan stays an accurate record.
