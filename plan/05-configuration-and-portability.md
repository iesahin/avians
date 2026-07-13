# Configuration and portability

## Hardcoded `$HOME`-relative paths

Roughly 90 occurrences across ~39 files hardcode paths under
`$HOME/Annex/Arabic/...` or `$HOME/Repository/harfbin/...` as *default
function arguments*, e.g.:

```python
# lib/avians/search.py:18
DEFAULT_TEXT_DETECTION_MODEL = os.path.expandvars(
    "$HOME/Annex/Arabic/text-detection-model-accuracy-0.99/"
    "text-detection-model-2016-06-15-11:52:27.h5")

# lib/avians/video_ocr.py:133
def ... (model_file="$HOME/Repository/harfbin/current-model.h5", ...):
```

These are artifacts of the original author's personal machine layout,
not a configuration convention — they will not resolve on any other
machine, and mean every function signature silently depends on
`$HOME/Annex/...`/`$HOME/Repository/...` existing.

**Action**: introduce a small config module (e.g.
`lib/avians/config.py`) that reads a handful of environment variables —
`AVIANS_DATA_ROOT`, `AVIANS_MODEL_ROOT` — with sensible fallback
behavior (raise a clear error if unset and no default applies, rather
than silently pointing at a nonexistent path), and update the ~39 call
sites to use it instead of ad hoc `$HOME/...` string literals. Grep for
`os.path.expandvars\|\$HOME` to enumerate every call site before
starting, since several files (`test_video_search.py`,
`util/test_image.py`) have multiple occurrences each.

## `lib/Arabic` broken symlink

Covered in `03-repo-hygiene.md` — same root cause as the above (personal
machine layout baked into the repo), but specifically a committed
symlink rather than a code default.

## Data-directory contract is undocumented outside a docstring

The expected on-disk layout for document libraries is currently
documented only as a comment inside `lib/avians/web/main.py` (lines
44–53):

```
ROOT/library_dir/image_key/original.(png|jpg)
ROOT/library_dir/image_key/thumbnail.png
ROOT/library_dir/image_key/labelmap.lm2
ROOT/library_dir/image_key/labelmap-backup-<timestamp>.lm2
ROOT/library_dir/image_key/region-[0-9]+.png
```

**Action**: once the config module above exists, move this contract into
`README.md` (or a `doc/data-layout.md`) as the canonical description,
and reference it from the docstring instead of duplicating it — anyone
trying to point the tools at their own scanned documents needs this
without having to read `web/main.py` source first.

## `lib/test_runner.sh` is a personal script, not a test runner

It activates a virtualenv at a hardcoded path
(`~/Environments/avians`), pulls from a git remote named `office`, moves
failing test logs into `~/org/INBOX/` (an Emacs Org-mode capture
convention), and sends `ntfy` push notifications — all specific to the
original author's workflow.

**Action**: once packaging + CI exist (see `03-repo-hygiene.md`),
replace this with a plain `tox.ini` or a documented `pytest`/`nosetests`
invocation in `README.md` that works for anyone, and either delete
`lib/test_runner.sh` or clearly mark it (e.g. rename to
`lib/dev-scripts/iesahin-test-watch.sh`) as a personal convenience
script rather than something contributors are expected to use.
