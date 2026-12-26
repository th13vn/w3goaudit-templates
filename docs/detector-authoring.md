## Canonical Authoring Model

A template contains `meta` plus one `query`. A query uses
`select`/`from`/`where`, or a query-level `and:`/`or:` composition. Inheritance,
C3 linearization, virtual dispatch, and `super` dispatch are automatic engine
behavior. Templates never select a runtime mode.

Authorization is one direct parameterized preset:

```yaml
- not:
    preset:
      authorization:
        type: protected
        principal: [owner, pair, pool]
```

`authorization.type` is `protected` or `self_sender`. `protected` may omit the
principal, name one principal, list OR alternatives, or use the explicit
`principal: {regex: "..."}` option. Literal principals are trimmed,
deduplicated, sorted, and matched as complete values. `self_sender` means a
caller is restricted to its own resource and does not accept `principal`.

Initializer takeover is one narrow preset, normally combined with a function
name regex:

```yaml
- func_name: '^(?:(?i:initialize|initialise|init|__init)|setup)$'
- preset:
    initializer:
      takeover: possible
```

Exact storage-struct library edges are static dispatch evidence only; templates must not treat them as proof of arbitrary storage alias equivalence or exploitability.

Constructor disabling, mutex state, proxy linkage, deployment authority, and
atomicity remain internal lifecycle evidence. They are not public template
options. Missing, unresolved, ambiguous, or incomplete positive evidence fails
closed.

Use nested matchers and presence syntax instead of Boolean flags:

```yaml
- receiver:
    tainted: user_controlled
- unchecked_var:
```

Do not author `runtime:`, raw authorization or lifecycle attributes, candidate
templates, `unknown` values, Boolean marker values such as
`unchecked_var: true`, or compatibility aliases. Use semantic attributes plus
ordinary regex or structured options when a detector needs refinement.

## Distribution and verification

Only `official/` is a distribution input. Verify its contents against the core
embedded copy. Use synthetic sources for tests. The engine version and template
release are independent. See [compatibility and installation](../README.md#install-and-update).

## Official Detector Inventory

| Severity | ID | File |
|---|---|---|
| CRITICAL | `CRITICAL-DELEGATECALL-USER-INPUT` | `official/critical/delegatecall-user-input.yaml` |
| CRITICAL | `CRITICAL-SELFDESTRUCT-UNPROTECTED` | `official/critical/selfdestruct-unprotected.yaml` |
| HIGH | `HIGH-ARBITRARY-LOW-LEVEL-CALL` | `official/high/arbitrary-low-level-call.yaml` |
| HIGH | `HIGH-ENCODE-PACKED-COLLISION` | `official/high/encode-packed-collision.yaml` |
| HIGH | `HIGH-INCORRECT-EXP` | `official/high/incorrect-exp.yaml` |
| HIGH | `HIGH-MSG-VALUE-IN-LOOP` | `official/high/msg-value-in-loop.yaml` |
| HIGH | `HIGH-NO-SLIPPAGE-CHECK` | `official/high/no-slippage-check.yaml` |
| HIGH | `HIGH-REENTRANCY-PATTERN` | `official/high/reentrancy-pattern.yaml` |
| HIGH | `HIGH-UNCHECKED-ERC20-TRANSFER` | `official/high/unchecked-erc20-transfer.yaml` |
| HIGH | `HIGH-UNPROTECTED-INITIALIZER` | `official/high/unprotected-initializer.yaml` |
| HIGH | `HIGH-UNRESTRICTED-TRANSFEROWNERSHIP` | `official/high/unrestricted-transferownership.yaml` |
| HIGH | `HIGH-WEAK-PRNG` | `official/high/weak-prng.yaml` |
| MEDIUM | `MEDIUM-BIDI-CHARACTERS` | `official/medium/bidi-characters.yaml` |
| MEDIUM | `MEDIUM-DANGEROUS-STRICT-EQUALITY` | `official/medium/dangerous-strict-equality.yaml` |
| MEDIUM | `MEDIUM-DIVIDE-BEFORE-MULTIPLY` | `official/medium/divide-before-multiply.yaml` |
| MEDIUM | `MEDIUM-TX-ORIGIN-AUTH` | `official/medium/tx-origin-auth.yaml` |
| MEDIUM | `MEDIUM-UNCHECKED-ARITHMETIC` | `official/medium/unchecked-arithmetic.yaml` |
| MEDIUM | `MEDIUM-UNCHECKED-LOWLEVEL-CALL` | `official/medium/unchecked-lowlevel-call.yaml` |
| MEDIUM | `MEDIUM-UNCHECKED-SEND` | `official/medium/unchecked-send.yaml` |
| MEDIUM | `MEDIUM-VIEW-PURE-MODIFIES-STATE` | `official/medium/view-pure-modifies-state.yaml` |

## Evidence-Sensitive Detectors

- `HIGH-UNCHECKED-ERC20-TRANSFER`, `MEDIUM-UNCHECKED-LOWLEVEL-CALL`, and
  `MEDIUM-UNCHECKED-SEND` use external-boundary result disposition and direct
  check evidence. Discarded and captured-but-unchecked results report; checked,
  returned, consumed, unavailable, or ambiguous results do not.
- `HIGH-MSG-VALUE-IN-LOOP` uses transaction-context facts. A loop must repeat a
  proven `msg.value` state write, ETH call value, or exact stateful helper. A
  textual read alone is not enough.
- Protected-entry detectors use `preset.authorization`; initializer takeover
  uses `preset.initializer`. Generic `require(ok)` checks are not authorization.

