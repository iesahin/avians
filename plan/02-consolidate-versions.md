# Consolidate duplicated versions

The codebase has multiple parallel implementations of the same
functionality, accumulated over time, with no marker for which one is
"current" and no changelog explaining why later versions superseded
earlier ones.

## Text detection: five implementations

- `lib/avians/detect/text_detection.py` — Stroke-Width-Transform based.
- `lib/avians/detect/text_detection_v2.py` — autoencoder-dissimilarity based.
- `lib/avians/detect/text_detection_v3.py` — contour + CNN based.
- `lib/avians/detect/text_detection_v4.py` — sliding-window CNN based.
  Referenced as `DEFAULT_TEXT_DETECTION_MODEL`'s companion in
  `search.py`, suggesting it's the most recently adopted for that path.
- `lib/avians/detect/nm_detect.py` — OpenCV Newmann–Matas ER-filter
  based (a fifth, distinct approach), used by `video_search.py` and the
  Flask web app's `/text_detect/...` route.
- `cpp/td/` — a C++ port of the same ER-filter approach as `nm_detect.py`.
  Its build is currently broken (see
  `01-fix-broken-and-missing-code.md`); this file is about *which Python
  version to keep*, not the C++ build.

**Action**: audit actual call sites (`grep -rn "text_detection_v[234]\|nm_detect" lib/`)
to determine which version(s) are actually reachable from `search.py`,
`video_ocr.py`, `video_search.py`, and the web app, then:
- Mark the versions still in active use in a comment at the top of the
  file (e.g. "Used by: search.py, web/main.py").
- Move versions with no remaining callers to an `archive/` directory (or
  delete them, if git history is an acceptable record) rather than
  leaving them adjacent to live code with identical-looking names.

## Model zoo: multiple versions per architecture

`lib/avians/nn/models/` has `component_cnn_v1/v2/v3.py`,
`component_lstm_v1/v2/v3.py`, `component_ctc_v1.py` +
`component_ctc_v5.py`/`v6.py` (note the gap — `v2`–`v4` don't exist for
CTC), `component_autoencoder_v1/v2.py`, and `component_gru_v1.py`.

- `video_search.py` imports `component_ctc_v6`; `video_ocr.py` imports
  `component_ctc_v5` — i.e., two *different* "current" versions are used
  by two different entry points simultaneously. This needs a decision:
  is that intentional (different models for different tasks) or drift
  (one caller wasn't updated when a new version was adopted)?
- `lib/avians/nn/models/component_model.py` defines an abstract base
  class (`AviansModel`) that looks like it was meant to unify these, but
  most `nn/models/*.py` files use bare module-level functions instead
  and don't subclass it. Either migrate the model files onto the shared
  base class, or remove `component_model.py` if the abstraction was
  abandoned.

**Action**: for each architecture family, document (in a short comment
or a table in this file) which version each trained `.h5` model file on
disk actually corresponds to — this matters because loading a model
trained with, e.g., `component_cnn_v2`'s preprocessing into
`component_cnn_v3`'s inference code will silently produce wrong results
if the preprocessing changed between versions. Without knowing which
code produced which saved model, older versions can't be safely deleted.

## Dead/discarded code blocks

`lib/avians/video_search.py` and `lib/avians/text/generation_v2.py`
(`generation_v2.py:575`) contain sections explicitly marked
`##### DISCARDED CODE #########`, kept "in case we find value" — roughly
150 lines combined. Once the active implementation in each file is
confirmed working, either fold anything actually still useful back in
or delete the block; commented-out code with no test coverage bit-rots
silently and git history already preserves it if it's needed later.
