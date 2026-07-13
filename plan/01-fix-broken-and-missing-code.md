# Fix broken and missing code

These were verified directly (parsed with `python3 -c "import ast;
ast.parse(...)"`, or read line-by-line) — they are not guesses.

## Files that fail to parse (Python `SyntaxError`)

- **`lib/avians/video_ocr.py`**
  - Line 42: `neighbor_angle_range (5 * pi/6, 7 * pi/6)` — looks like a
    missing `=` (should likely be a keyword argument or assignment).
  - Line 63: `def _sort_from top_left_to_bottom_right(lines, lm):` — a
    stray space inside the function name; likely meant to be
    `_sort_from_top_left_to_bottom_right`.
  - The whole module fails to import until both are fixed. Nothing else
    in the repo can depend on this module in its current state.

- **`lib/avians/text/generation_v2.py`**
  - Line 144, inside `vertical_stem_histogram`: `max_y = ` with no
    right-hand side.
  - Also references `component_list` inside a function whose only
    parameter is `bounding_box_arr` — likely a leftover from a refactor;
    needs the real source of `component_list` restored or the reference
    removed.
  - This module also imports `harfbin.util.arabic_defs`,
    `harfbin.util.converter`, and `harfbin.similarity.comparator` — see
    "Missing external packages" below. Fixing the syntax error alone
    will not make this module importable.

## C++ text detector does not compile

- `cpp/td/text_detection.hpp:23` contains literal pasted compiler-error
  text inside the source: `Ptr<ERFilter> filter1, filter2;error:
  ambiguous overload for 'operator<<'error:`. This looks like an error
  message from a previous build was accidentally pasted into the header
  instead of into a terminal. Remove the pasted error text; the line
  should just be `Ptr<ERFilter> filter1, filter2;`.
- `cpp/td/text_detection.cpp`'s `find_text_regions` references members
  named `er_filter1`/`er_filter2`, but `text_detection.hpp` declares them
  as `filter1`/`filter2` — a naming mismatch that will fail to compile
  once the pasted-error-text issue above is fixed. Rename one side to
  match the other.
- `cpp/td/CMakeLists.txt` is 1,394 lines, of which roughly 1,350
  (lines ~45–1394) are commented-out build rules for a much larger,
  entirely absent sibling C++ project ("OTAP"). This is dead reference
  material — either restore the referenced project alongside it or
  delete the commented block so the actual build (`avians-td`,
  `test_text_detection`) isn't buried in nearly 1,400 lines of unrelated
  history.

## Files that parse but reference undefined names

- **`lib/avians/search.py`**
  - `search_word_in_library` uses `largest_word_component_indices`,
    which is never assigned — the actual variable in scope is
    `largest_component_indices` (assigned two lines above). This is a
    `NameError` at runtime, not caught by import-time checks.
  - `main_dispatch` calls `search_word_in_library(..., nb_epoch=...)`,
    but that function's signature has no `nb_epoch` parameter.
  - `find_seed_indices` returns `min_norms`, which isn't defined in that
    function.
  - Lines ~55–104 are large commented-out blocks left in place; either
    restore or delete them once the function is fixed, so the live code
    path is unambiguous.

- **`lib/avians/ocr.py`**
  - `ocr_func` references a bare `dataset` name (line 28) that was
    never assigned — likely meant to be one element of the `datasets`
    dict built two lines above.
  - Calls `label_components(...)` and `produce_text(...)`, neither of
    which is defined or imported anywhere in this file.
  - `single_model_ocr` is a `pass`-only stub with a `## TODO` comment —
    this is the documented single-image OCR entry point and it doesn't
    do anything yet.

- **`lib/avians/video_search.py::main_dispatch`** is `assert False` —
  an intentionally unimplemented CLI entry point.

- **`lib/avians/nn/models/test_component_ctc_v5.py`** imports
  `avians.nn.models.component_ctc_v4`, which does not exist in this
  repo (only `v1`, `v5`, `v6` are present). Either restore `v4` or
  update the test to compare against a version that exists.

## Missing external packages (`harfbin`, `dervaze`)

Several modules import packages that are not part of this repository:

- `lib/avians/line/segmentation.py` imports `harfbin.util.image_utils`.
- `lib/avians/text/generation_v2.py` imports `harfbin.util.arabic_defs`,
  `harfbin.util.converter`, `harfbin.similarity.comparator`.
- Docstrings/defaults elsewhere reference `dervaze` (e.g. an S3 bucket
  named `dervaze-models` in `nn/common.py`, a default model path under
  `$HOME/Repository/harfbin/...` in `video_ocr.py`).

These appear to be sibling packages from the same author's personal
project ecosystem, never published or vendored here.

- **Decide one of**: (a) obtain and vendor the needed `harfbin` modules
  (as a git submodule or a copied subset) if they're available and
  licensed for reuse, (b) reimplement the specific functions actually
  used (grep each import for which names are pulled in — the modules
  above only need a handful of functions from `harfbin`, not the whole
  package), or (c) explicitly mark `line/segmentation.py` and
  `text/generation_v2.py` as non-functional/archived until (a) or (b)
  happens, so nobody spends time debugging around a missing dependency
  they can't fix locally.

## Suggested approach

Fix one module at a time, adding or running its existing `test_*.py`
file (where one exists) as you go — most subpackages already have a
`test_<name>.py` sibling. Don't attempt a single sweeping fix; the
breakage is spread across independent files with no shared root cause.
