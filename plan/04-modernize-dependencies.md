# Modernize the dependency stack

`requirements.txt` pins a 2015-era stack. Several of these are dead
ends that cannot be installed on any currently-supported Python:

| Package | Pinned version | Status |
|---|---|---|
| Theano | unpinned | Project archived in 2017; no maintained build for modern Python/numpy |
| Keras | 1.1.2 | Pre-Keras-2 API (`Merge`, `TimeDistributedDense`, functional `merge()`) — incompatible with any TensorFlow/Keras 2+/3 install |
| numpy | 1.11 | 2016-era; incompatible with modern Python (3.10+) wheels |
| Pillow | 2.9.0 | 2015-era, multiple known CVEs since |
| Django | 1.8.2 | EOL, multiple CVEs — and appears **unused**: the only web app in this repo (`lib/avians/web/main.py`) is Flask, not Django |
| python-magic | 0.4.6 | Old, but likely fine to bump |
| psycopg2 | 2.6.0 | Old, but no Postgres usage found in `lib/avians/` — check if actually needed |

## Suggested approach

This is the largest, riskiest item in this plan because the neural
network models are load-bearing: **retrained models trained under
Keras 1.x/Theano cannot simply be loaded into Keras 2+/TensorFlow** —
the model file format and layer APIs changed. Any modernization has to
choose one of:

1. **Retrain from scratch** on a modern stack (TensorFlow/Keras 3 or
   PyTorch), using the existing synthetic-data generation pipeline
   (`doc/arabic/` + `util/word_image_dataset_generator.py`) as the
   starting point. This is the cleanest long-term path but means no
   existing trained `.h5` model is reusable, and the model architectures
   in `nn/models/*.py` (written against the Keras 1.x functional API)
   need to be rewritten, not just re-run.
2. **Freeze a legacy environment** (e.g. a pinned Docker image with
   Python 3.5/3.6 + the exact old package versions, if buildable at all)
   purely to keep any already-trained models runnable for inference,
   while doing new development against a modern stack separately. Useful
   only if there are trained models worth preserving that aren't
   reproducible from the synthetic-data pipeline.
3. **Confirm no trained models are actually at stake** (i.e., this was
   always meant to be retrained, and no `.h5` files worth keeping exist
   outside `$HOME/Annex/Arabic/...` on the original author's machine) —
   in which case, skip straight to option 1 without the legacy-freeze
   detour.

**Decide which of these applies before writing any migration code** —
it changes the entire scope of the work. If unsure, ask the repository
owner whether any currently-trained models need to remain loadable.

## Smaller, independent cleanups

- Remove `Django` and its transitive packages (`django-appconf`,
  `django-compressor`, `django-markup`, `django-mininews`,
  `django-model-utils`, `django-photologue`, `django-sortedm2m`,
  `django-storages`) from `requirements.txt` unless a Django app exists
  somewhere not yet found in this repo — confirm with the owner first,
  since it's possible Django-based code was meant to be added later or
  lives in a sibling project.
- Separate **application dependencies** from **personal dev-environment
  tooling** currently mixed into the same `requirements.txt`: `elpy`,
  `jedi`, `rope_py3k`, `importmagic`, `autopep8`, `bpython` are
  Emacs/interactive-development tools, not runtime dependencies of the
  `avians` package itself. Move these to a `requirements-dev.txt` (or
  drop them) so the runtime dependency surface is honest.
- Once packaging exists (see `03-repo-hygiene.md`), express dependencies
  with realistic version *ranges* rather than exact pins where the exact
  pin isn't load-bearing (e.g. `python-magic`, `docutils`, `Pygments`
  don't need to be frozen to specific 2015 patch versions).
