# w3goaudit-templates
The official WQL detector pack for [`w3goaudit`](https://github.com/th13vn/w3goaudit). This repository publishes the
downloadable pack; `../w3goaudit/templates/official/` is the byte-identical embedded fallback paired with the same release.
Each file under `official/` is one deterministic Solidity detector in canonical WQL.

A detector change is done when its file path, severity, and `<SEVERITY>-<FILENAME>` ID agree; the core repo has
vulnerable, safe, and structural-variant fixtures for it; malformed and ambiguous cases fail closed; repeated source
scans and a cached-database scan agree; both pack copies match; and this file, `README.md`, `CHANGELOG.md`,
`CONTRIBUTING.md`, and `docs/` reflect any inventory or authoring change.

## What the code will not tell you
| Path or thing | Why it matters |
|---|---|
| `../w3goaudit/templates/official/` | Embedded copy of `official/`. W3GoAudit uses it when the network is unavailable. |
| `../w3goaudit/test-data/` | Detector fixtures live in the core repo, not here. |
| No local test suite | The W3GoAudit engine is the validator. |
| `~/.w3goaudit/templates/.version` | Where W3GoAudit records the installed release tag. |

## Run and verify
- Run: `../w3goaudit/w3goaudit -l -t official` (loads this pack with the paired engine).
- Verify: `diff -rq official ../w3goaudit/templates/official`, then the engine gates: official-pack tests,
  source/cache parity, the competitive benchmark, and a scan of synthetic fixtures with this directory.

## Invariants
- Release tags use `vX.Y.Z`. Removing or renaming a detector ID requires a major release, because users who
  include or suppress that ID must update their lists.
- Pack `v3.0.1` requires W3GoAudit `v0.7.0` or newer and is published only after that engine release exists. It uses
  the `intentional_divide_rounding` matcher, which v0.6.0 lacks, and older engines reject the whole pack at load time.
  When a detector needs new semantics, release the engine first.
- Before release, `official/` here and `../w3goaudit/templates/official/` are byte-identical, and both distribution
  channels are published together, because W3GoAudit falls back to the embedded copy when offline.
- Core v0.9.0 embeds a copy of these rules. Push rule changes here first, then sync and push the core. The pack minimum and rule inventory are unchanged.
- A GitHub Release tag is the downloadable artifact. No separate binary or archive upload is needed.
- Detectors rest on semantic, type, taint, reachability, and ordering evidence before names. A weakly evidenced or
  protocol-specific detector is deferred rather than approximated with broad names or source regexes, until generic
  semantic evidence can prove its mechanism.
- The canonical authoring rules, full detector inventory, and evidence constraints in `docs/detector-authoring.md`
  are binding.

## Read when
Records outside the code. Search old ones with `rg -l <topic> <folder>`.
| When you need | Read |
|---|---|
| Authoring syntax, inventory, or evidence constraints | `docs/detector-authoring.md` |
| Required metadata and submission rules | `CONTRIBUTING.md` |
| WQL examples and severity guidance | `docs/template-format.md`; `docs/severity-taxonomy.md` |
| Install model, inventory, and versioning | `README.md`; `CHANGELOG.md` |
| Complete engine grammar | [w3goaudit/docs/wql-syntax.md](https://github.com/th13vn/w3goaudit/blob/main/docs/wql-syntax.md) |
