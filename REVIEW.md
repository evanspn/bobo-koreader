# Review guidelines

`/code-review` reads this file from the default branch. Important means: lost
library, progress or downloads, a crash or a stuck screen in KOReader, a
migration that can't run on an existing database, or a leaked credential.
Everything else is a nit.

## Do not report

- Names and style inherited from upstream.
- Lock files, beyond checking that a bump matches its manifest.

## Always check

- An applied migration in `backend/shared/migrations/` is never edited. Schema
  changes add a new file.
- A Lua fix or feature has a `*_spec.lua` test beside it.
- Views survive rotation and sleep: they rebuild with `_recreate_func`, and
  nothing trusts a stale `is_showing` flag. Both have broken more than once.
- IDs are URL-encoded before they go into a route.
- Preloaded files may be gone by the time they are used.
- A slow or dead backend shows an error instead of freezing the UI.
- The commit prefix is right: `feat:` and `fix:` publish a release on merge.
