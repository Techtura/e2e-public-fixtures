# e2e-public-fixtures

Engineering standards for this repo come from the **techtura-standards** Claude Code plugin
(auto-updating from `Techtura/techtura-standards`). Standards are skills — they load on
demand and auto-activate by file type. **Do not paste standards text here.**

- Check this repo against the standards: `/techtura-standards:audit-conformance`.

<!-- Below: only repo-specific facts that are NOT derivable from the code — what this
service is, its one or two non-obvious constraints, who owns it. Keep this whole file
under ~30 lines; durable per-area facts belong in `.claude/rules/*.md` (path-scoped). -->

- **This repository is PUBLIC.** Commit only synthetic, public-by-construction fixture data:
  no account IDs, internal hostnames, customer or engagement names, credentials, or real
  standards/controls. Assume every byte is world-readable forever.
- Files are fetched by raw HTTPS URL from E2E suites; never move or delete one without
  checking its consumers (README table).
