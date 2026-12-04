# tabnas/status

Public health & compliance dashboard for the
[tabnas](https://github.com/tabnas) organization, published via GitHub Pages.

## How it works

Everything is generated: nothing here is hand-edited.

1. **[`collector/collect.mjs`](collector/collect.mjs)** (Node, zero deps)
   sweeps every public org repo via the GitHub API and writes
   `data/report.json`: per-repo results against the org
   ["Definition of Done"](https://github.com/tabnas/.github/blob/main/GOVERNANCE.md):
   CI status, shared-CI adoption, Renovate, npm↔Go release
   drift, SHA-pinned actions, branch protection and docs, plus the
   agent-experience checks below. It also records the version each repo
   last released: on npm, as a `go/vX.Y.Z` tag, and on crates.io, for
   the crate the repo's `rs/Cargo.toml` names.
2. **[`site/render.mjs`](site/render.mjs)** renders `data/report.json` into a
   static dashboard under `_site/`, plus the [badges](#badges) as SVG
   files, and a
   [shields.io endpoint badge](https://shields.io/badges/endpoint-badge)
   per repo at `_site/badges/<repo>.json`.
3. A workflow runs both every hour, on each push to `main`, on demand,
   and when a repo reports activity, and deploys `_site/` to GitHub
   Pages.

## Agent-experience checks

From the org's agent-experience programme (admin ADR-10/11). They answer one
question per repo: **can an agent that lands here work effectively?**

| Check | What it means | Scored |
|---|---|---|
| `agents_md` | Has an agent guide at `AGENTS.md` | package repos only |
| `plugin_descriptor` | Grammar plugins carry the generated `tabnas.plugin.json`. `–` for the engine, the tools, and anything that is not a plugin, since derivability is not eligibility | package repos only |
| `error_codes` | Every error code the descriptor declares is also documented in `AGENTS.md`. The descriptor is generated and the guide is written, so this is where they can silently disagree | no |
| `skills_linked` | `AGENTS.md` or `README.md` points an agent at `@tabnas/skills` or `@tabnas/mcp`, so the fleet's agent tooling is discoverable from the repo | no |

**Not every check is scored, on purpose.** A check that a repo was never
expected to pass is a to-do list, not a regression, and scoring one would move
every repo's number without anything having got worse. The unscored columns
are marked † in the dashboard. A check reports `–` (null) where it does not
apply, and null never counts for or against a score.

`protected` is unscored **temporarily**, for the same reason. Branch
protection is not configured on any repo yet: the policy exists but is still
staged in [`admin/allstar/`](https://github.com/tabnas/admin) awaiting a
one-time deploy. Scored, it held every repo at "not compliant" and masked the
checks that had actually moved. Restore it to the collector's `scored` lists
once Allstar is live.

## Run locally

```bash
GITHUB_TOKEN=<any read token> node collector/collect.mjs
node site/render.mjs
open _site/index.html
```

## Badges

The renderer writes one SVG file per badge to `_site/badges/`:

| Badge | File | Written when |
|---|---|---|
| `npm` | `<repo>-npm.svg` | every repo but `admin`, as `unpublished` until npm has `@tabnas/<repo>` |
| `ci` | `<repo>-ci.svg` | always |
| `go` | `<repo>-go.svg` | the repo has a `go/vX.Y.Z` tag |
| `crates.io` | `<repo>-crate.svg` | crates.io has the crate the repo's `rs/Cargo.toml` names |
| `tabnas standard` | `<repo>-standard.svg` | the repo has a scored check |

A package repo shows its badges at the top of its README, between two
markers, each badge linking to its registry. CI is GitHub's own badge
for the repo's `ci.yml`. A repo with no Go module or no crate leaves
that badge out. This is the block in
[`tabnas/parser`](https://github.com/tabnas/parser):

```markdown
<!-- tabnas-badges -->
[![npm](https://tabnas.github.io/status/badges/parser-npm.svg)](https://www.npmjs.com/package/@tabnas/parser)
[![CI](https://github.com/tabnas/parser/actions/workflows/ci.yml/badge.svg)](https://github.com/tabnas/parser/actions/workflows/ci.yml)
[![go](https://tabnas.github.io/status/badges/parser-go.svg)](https://pkg.go.dev/github.com/tabnas/parser/go)
[![crates.io](https://tabnas.github.io/status/badges/parser-crate.svg)](https://crates.io/crates/tabnas-parser)
[![tabnas standard](https://tabnas.github.io/status/badges/parser-standard.svg)](https://tabnas.github.io/status/)
<!-- /tabnas-badges -->
```

The compliance score is also served as a shields.io endpoint badge:

```markdown
![tabnas standard](https://img.shields.io/endpoint?url=https://tabnas.github.io/status/badges/<repo>.json)
```

## Setup notes (one-time)

- **Pages:** repo *Settings → Pages → Source: GitHub Actions*.
- The default `GITHUB_TOKEN` covers all public data. Branch-protection
  reads show as *unknown* until an org fine-grained read token is added as
  the `STATUS_READ_TOKEN` secret (optional).

## Checks

| Column | Meaning |
| --- | --- |
| CI | Latest completed workflow run on the default branch succeeded |
| Shared CI | Repo calls the reusable `tabnas/.github` polyglot-ci workflow |
| Renovate | `renovate.json` present (extends the org preset) |
| Version sync | npm `@tabnas/<repo>` latest == latest `go/vX.Y.Z` tag |
| Pinned actions | All third-party action refs pinned to commit SHAs |
| Protection | Default branch has branch protection (needs org token to read) |
