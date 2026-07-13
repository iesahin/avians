# Avians

Avians is a research prototype (2015–2017) for **Ottoman/Arabic-script
document OCR and word-spotting**. It combines classical computer vision
(OpenCV), synthetic training-data generation (Arabic word lists + fonts
rendered via Cairo), and Keras/Theano neural network classifiers to turn
scanned document images into searchable, correctable text.

> **Status: unmaintained research prototype.** This is a single-author,
> single-commit snapshot from 2017. It depends on long-EOL libraries
> (Theano, Keras 1.x, Python 2-era pins), references at least two sibling
> packages (`harfbin`, `dervaze`) that are not included in this
> repository, and contains modules with syntax errors and other bugs that
> prevent them from being imported as-is. It is **not runnable end-to-end
> out of the box**. See [`plan/`](plan/) for a breakdown of what's broken
> and what it would take to revive or clean up the project.

## What it does

The intended pipeline is:

```
scanned page image
      │
      ▼
1. Text detection            lib/avians/detect/, cpp/td/
   (find text regions on the page: Stroke-Width-Transform, OpenCV
   Newmann–Matas ER filters, or a sliding-window CNN — several
   parallel implementations exist, see plan/02-consolidate-versions.md)
      │
      ▼
2. Component segmentation    lib/avians/util/image.py
   (binarize the region and split it into connected-component glyph
   images with bounding-box stats)
      │
      ▼
3. Component classification  lib/avians/nn/, lib/avians/feature/
   (each glyph image is run through a Keras model — CNN, CTC-LSTM,
   GRU, or autoencoder — to predict a "visenc" letter label or an
   embedding vector)
      │
      ▼
4. Line/word reconstruction  lib/avians/video_ocr.py, lib/avians/text/
   (group components into lines, attach diacritics to stems, and pick
   the most likely reading using an Arabic dictionary + bigram model)
      │
      ▼
5a. OCR output                lib/avians/ocr.py           "image in, text out"
5b. Search / word-spotting    lib/avians/search.py,        "query word in,
                              lib/avians/video_search.py    matching regions out"
```

A Flask web app (`lib/avians/web/`) provides a human-in-the-loop
annotation/QA tool for browsing scanned documents and correcting the
auto-generated labels used to train the models.

"Visenc" is this project's custom visual encoding for Arabic/Ottoman
letterforms — an intermediate representation between raw glyph images and
final Arabic text (see `lib/avians/util/arabic.py` and
`lib/avians/util/arabic_defs.py`).

## Repository layout

| Path | Contents |
|---|---|
| `lib/avians/detect/` | Text-region detection (multiple approaches: SWT, OpenCV ER-filters, CNN sliding window) |
| `lib/avians/feature/` | Low-level shape features (chain code, projection profiles) |
| `lib/avians/line/` | Page → line segmentation |
| `lib/avians/nn/` | Keras/Theano models and training utilities (`nn/models/` holds the model zoo: CNN, LSTM, GRU, CTC, autoencoder variants) |
| `lib/avians/text/` | Dictionary/bigram-based text reconstruction from classified components |
| `lib/avians/util/` | Shared utilities: image processing, Arabic/visenc conversion, video, dataset generation |
| `lib/avians/web/` | Flask annotation UI |
| `lib/avians/ocr.py`, `video_ocr.py` | OCR entry points (image/video → text) |
| `lib/avians/search.py`, `video_search.py` | Word-spotting / search entry points (query word → matching regions) |
| `cpp/td/` | C++ port of the OpenCV ER-filter text detector (does not currently build — see plan) |
| `doc/arabic/` | Arabic word lists, font lists, and test corpora used for synthetic training-data generation |
| `plan/` | Improvement plans / known issues written up for maintainers |

## Requirements and setup

`requirements.txt` pins a 2015-era, largely EOL dependency stack:
Theano (archived since 2017), Keras 1.1.2 (pre-Keras-2 API), numpy 1.11,
Pillow 2.9.0, Django 1.8.2 (present but unused — the only web app in this
repo is Flask, not Django). None of this installs cleanly on a modern
Python. There is no `setup.py`/`pyproject.toml`, so the package is not
pip-installable; code is run with `lib/` on `PYTHONPATH`.

Before attempting to run anything, read
[`plan/01-fix-broken-and-missing-code.md`](plan/01-fix-broken-and-missing-code.md)
and
[`plan/04-modernize-dependencies.md`](plan/04-modernize-dependencies.md) —
several modules will not even import until those issues are addressed.

Tests use `nose` (`setup.cfg`'s `[nosetests]` section), not `pytest`.
`lib/test_runner.sh` is a personal dev-workflow script (hardcoded paths,
a `zsh`/`ntfy`/org-mode workflow specific to the original author's
machine) rather than a general-purpose test runner or CI script.

## Security note

`lib/avians/nn/common.py` and `lib/avians/detect/train_rnn.py` contain a
hardcoded Slack API token. Treat it as compromised, rotate/revoke it, and
replace the reference with an environment variable before any further
use of this code. See
[`plan/00-security.md`](plan/00-security.md) for details.

## Further reading

- [`CLAUDE.md`](CLAUDE.md) — orientation notes for AI coding agents working in this repository.
- [`plan/`](plan/) — prioritized list of known issues and suggested improvements.
