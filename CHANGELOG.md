# Changelog

All notable changes to the official w3goaudit template pack are documented here.
This project adheres to [Semantic Versioning](https://semver.org/).

## Unreleased

Updated explanatory comments in two rules. Their metadata, queries, IDs and
engine requirements are unchanged, so v3.0.1 remains the current release.

## [v3.0.1] - 2026-10-13

Precision patch paired with W3GoAudit v0.7.0. The pack keeps the same 20
detector IDs, but raises the engine floor to v0.7.0 for the new
intentional_divide_rounding matcher. An older engine cannot load the whole pack.
The official files match the embedded fallback in the paired core.

### Changed

- Narrowed incorrect exponentiation, initializer, strict equality, reentrancy,
  delegatecall, arbitrary-call, arithmetic, divide-before-multiply, tx.origin,
  encode-packed, ERC20 arity, and unchecked low-level-call rules using semantic
  controls and synthetic regressions.
- Excluded exact-output Uniswap V2 pair swaps from the router slippage check.
- Lowered confidence where the measured remaining matches are still
  context-dependent. Severity and detector IDs are unchanged.

### Companion engine upgrade

`w3goaudit --update-templates` installs these YAML changes only. Upgrade the
binary to v0.7.0 for library-aware call-result checks, helper taint and
authorization evidence, caller locations, legacy Solidity parser repairs, and
Foundry/Certora source-discovery controls. More recent compatible binaries can also load this pack.

## [v3.0.0] - 2026-09-07

Evidence-first major release paired with W3GoAudit `v0.6.0`. This release
resets the trusted official inventory from 39 templates to 20: 2 critical, 10
high, and 8 medium. The downloadable `official/` tree and W3GoAudit's embedded
fallback are byte-identical.

> **Requires W3GoAudit `v0.6.0` or newer.** The pack consumes direct semantic
> authorization and initializer presets, external-boundary result evidence, and
> transaction-context facts unavailable in older engines.

### Breaking: trusted inventory reset

- Removed 19 unsupported protocol-specific or weakly evidenced detectors from
  the official pack. The removed IDs covered broad callback, read-only
  reentrancy, oracle, proxy-storage, signature, burn, delegatecall-loop,
  arbitrary-transfer, Boolean-style, and protocol-specific authorization
  patterns.
- Removed detectors are deferred, not declared impossible. They may return in a
  later release after generic semantic evidence and vulnerable/safe fixtures
  prove their mechanisms without detector-specific engine shortcuts.
- Existing users who include or suppress a removed ID must update those lists.
  Removed IDs are not reused for different mechanisms.

### Changed: one direct authoring model

- Canonical WQL remains the only syntax: `select`/`from`/`where`, or query-level
  `and:`/`or:` composition.
- Authorization now uses `preset.authorization` with `type: protected` or
  `type: self_sender`. `protected` may name one principal, list OR alternatives
  such as `[owner, pair, pool]`, or use an explicit regex option. Principal
  literals are trimmed, deduplicated, sorted, and matched as complete values.
- Initializer takeover uses only
  `preset.initializer: {takeover: possible}`, normally after narrowing entry
  names with `func_name`. Constructor disabling, mutex state, proxy linkage,
  deployment authority, and atomicity remain internal evidence.
- Inheritance, C3 linearization, virtual dispatch, and `super` dispatch are
  automatic engine behavior. Runtime syntax is removed completely.
- Candidate templates, authored `unknown` values, raw authorization or lifecycle
  attributes, compatibility mappings, and beginner/expert dialects are not pack
  surfaces.
- Presence-only predicates use marker or nested-option syntax. The official pack
  does not write Boolean forms such as `receiver: true` or
  `unchecked_var: true`.

### Changed: semantic detector evidence

Checks for external transfers, unchecked calls, arithmetic and initialization
now depend on typed semantic evidence. An unresolved call or authorization
path is not proof of a safe or unsafe result.

## [v2.1.1] - 2026-07-31

Distinguished delegated execution from external callbacks in reentrancy rules.
The companion initialization fix required a separate engine update.

## [v2.1.0] - 2026-07-29

Expanded the detector inventory and tightened semantic conditions. This is a
historical inventory, not the current list of supported rule IDs.

## [v2.0.0] - 2026-07-20

Migrated to canonical WQL. Author templates as metadata plus a query. See
[Template format](docs/template-format.md) for the supported grammar.

## [v1.0.1] - 2026-06-22

Organized official files by severity and adopted stable filename-based IDs.

## [v1.0.0] - 2026-06-18

First published detector pack.
