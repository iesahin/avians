# Security

## Hardcoded Slack API token

`lib/avians/nn/common.py:31` and `lib/avians/detect/train_rnn.py:377`
both hardcode the same legacy Slack token:

```python
@static_vars(slack=Slacker("xoxp-..."))
```

- This token has been publicly visible since the repository's initial
  commit (`57290b6`, 2017-08-08).
- **Action**: rotate/revoke the token in Slack (assume it's compromised
  regardless of whether it still works). Replace both call sites with a
  token read from an environment variable (e.g. `os.environ["SLACK_TOKEN"]`)
  or a config file that's excluded via `.gitignore`, with the `Slacker`
  call skipped entirely if the variable is unset.
- **Action**: removing it from the working tree does not remove it from
  git history. If this repository's history is rewritten for other
  reasons, scrub this token at the same time (`git filter-repo` or
  BFG Repo-Cleaner). Rewriting history on a repo others may have cloned
  is a coordination decision — confirm with the repo owner before
  rewriting, since it invalidates existing clones/forks.
- **Action**: grep for other potential secrets before assuming this is
  the only one — this review checked for obvious patterns (`token`,
  `key`, `secret`, `password`, `xoxp`, AWS-style keys) but was not
  exhaustive. `nn/common.py::save_to_s3` uploads to a hardcoded bucket
  (`dervaze-models`) using ambient AWS credentials — verify no AWS keys
  are committed anywhere either.

## Flask debug server

`lib/avians/web/main.py` ends with:

```python
app.run(port=9999, host='0.0.0.0', debug=True)
```

`debug=True` enables the Werkzeug interactive debugger, which allows
arbitrary code execution from any client that can reach the port.
Combined with `host='0.0.0.0'` (bind all interfaces, not just
localhost), this is a remote-code-execution risk on any network where
the port is reachable.

- **Action**: if this app is ever run outside a fully trusted local
  machine, set `debug=False` and bind to `127.0.0.1` unless the tool is
  deliberately meant to be reachable from other hosts (in which case it
  needs authentication, which it currently has none of).
