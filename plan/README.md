# Improvement plans

This directory lists concrete, verified issues in the Avians codebase and
suggested next steps, ordered roughly by priority. Each file is
self-contained; tackle them independently.

1. [`00-security.md`](00-security.md) — hardcoded credential, unsafe Flask config
2. [`01-fix-broken-and-missing-code.md`](01-fix-broken-and-missing-code.md) — files that don't parse/import, undefined names, missing external packages
3. [`02-consolidate-versions.md`](02-consolidate-versions.md) — duplicated detector/model implementations with no canonical version
4. [`03-repo-hygiene.md`](03-repo-hygiene.md) — LICENSE, CI, packaging, accidental commits, `.gitignore`
5. [`04-modernize-dependencies.md`](04-modernize-dependencies.md) — EOL library stack (Theano, Keras 1.x, Django, Pillow) and what replacing it would take
6. [`05-configuration-and-portability.md`](05-configuration-and-portability.md) — hardcoded `$HOME` paths, the broken `lib/Arabic` symlink, personal-machine assumptions

None of this is urgent in the sense of "production is broken" — there is
no deployment. It matters because, as-is, a newcomer (human or AI agent)
cannot get the pipeline running or even get most modules to `import`
cleanly, and the security items (item 1) are real regardless of the
project's maintenance status.
