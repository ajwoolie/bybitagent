# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A **design-stage safety repo**, not an application. It specifies `bybit-sign` — a
confirmation-gated signing helper that sits between an AI agent and the Bybit V5
API — and the rewrite of the upstream `bybit-exchange/skills` SKILL.md (v1.5.5)
needed to adopt it.

**No implementation exists yet.** There is no build, test, or lint tooling, no
package manifest, and no source tree — only Markdown. Do not invent a toolchain;
if asked to add one, ask what it should be first.

## Repository layout — read this before editing

The tracked working tree is only two files:

| Path | Role |
|---|---|
| `SKILL-edits.md` | Proposed before/after edits to upstream SKILL.md v1.5.5 |
| `bybitagentsafety.zip` | **The canonical project tree, unextracted** |

The zip is where the real structure lives, and it is *not* checked out:

```
docs/signing-helper-spec.md              # authoritative technical spec v0.1
docs/skill-md-edits.md                   # byte-identical duplicate of root SKILL-edits.md
.claude/skills/bybit-trading/SKILL.md    # DRAFT skill scaffold
.claude/skills/bybit-trading/scripts/README.md  # bybit-sign CLI surface + build constraints
```

Two consequences that will bite you:

- **`SKILL-edits.md` and `docs/skill-md-edits.md` are duplicates.** Editing one
  silently desynchronizes them. Before changing either, decide with the user
  whether to extract the zip and keep a single copy, or update both.
- Documents inside the zip use relative links (`../../../docs/signing-helper-spec.md`)
  that only resolve once extracted at the repo root.

To inspect without polluting the tree, extract to a scratch directory:

```bash
unzip -l bybitagentsafety.zip           # list
unzip -q -o bybitagentsafety.zip -d /tmp/<scratch>/zip
```

**`DOCTRINE.md` is cited throughout (§1–§9) but does not exist in this repo.**
It is the governing document; treat its sections as external constraints and do
not fabricate its text.

## The architecture being specified

The whole design follows from one finding (spec §2): **today the model *is* the
signer.** SKILL.md v1.5.5 tells users to `export BYBIT_API_SECRET`, so an agent
with shell access can compute the HMAC itself and skip every prompt-level rule
(bypass B8). Every other control is decorative until that changes.

The fix moves safety from *"the model promised"* to *"the code enforced"*:

- **Key custody crosses an OS-user boundary.** `bybit-sign` runs as its own user;
  keystore and state are `0700/0600`. The agent's uid cannot read keys or write
  signer state. The signer self-checks this at startup and refuses mainnet if
  violated (testnet proceeds with a `DEGRADED` warning).
- **Confirmation is internal signer state, never a token in model context.** Any
  design where the model transports a confirmation token is forgeable by
  construction (A2/B1/B5). The signer reads `CONFIRM` from `/dev/tty` itself.
- **Confirmation binds to bytes, not to a description.** `op_hash = SHA256(env |
  method | path | canonical_body_bytes)`; the card is *rendered from* those bytes.
  This closes "confirmed 0.01, sent 0.1" and smuggled batch legs (A5/A4).
- **Every POST is a write.** No endpoint allowlist decides which writes are risky
  (B7). GETs are ungated. Withdraw paths are denylisted regardless of confirmation.
- **Testnet is the default; mainnet is explicit, logged, and expires in 24h.**
  This *contradicts* upstream v1.5.5, which defaults to mainnet — a deliberate,
  compliance-flagged conflict resolved by doctrine §3.
- **Fail closed everywhere** (spec §5.8) — distinct exit code per condition, no
  partial signing, no best-effort.

Trust model (spec §3): the human at the TTY and the signer process are trusted;
**the agent and its Bash subprocesses are untrusted for writes**; API responses
are untrusted display-only data.

## Conventions that carry meaning

The documents are cross-referenced as a system, and edits must preserve that:

- **Bypass IDs** — `A1`–`A10` (model-failure), `B1`–`B11` (injection/adversarial),
  `C1`–`C4` (human/platform limits). Every mitigation cites the bypass it closes;
  every bypass maps to a spec section or to Residual Risk.
- **Residual risks** `R1`–`R7` (spec §9) are what deliberately stays prompt-level.
  Moving something out of residual risk means claiming mechanical enforcement —
  a substantive claim, not a wording change.
- **`⚠️` marks compliance gates.** In `SKILL-edits.md` these are Edits **1, 3, 8**
  (real-funds default, key custody, user-facing safety framing). Ship order is
  fixed: those three clear compliance review *first*; Edits 2, 4, 5, 6, 7 ship
  together afterward as mechanical wiring.
- **Spec references are versioned against SKILL.md v1.5.5 as read 2026-07-25.**
  The upstream repo moves; when citing upstream, note which version you read.

## Writing constraints (doctrine — apply to any prose you add)

These are content rules, not style preferences, and they are enforced by review:

- No string may state or imply profitability (§2). Yields are "current stated
  rate, subject to change" — never projections.
- Nothing may select, size, time, or suggest a trade (§1). The agent executes
  human decisions only.
- Honesty over convenience (§9-R3): never claim mechanical enforcement on a
  platform that cannot provide it. The no-TTY case must be labeled as
  prompt-level, and the helper runs testnet-only there.
- Be explicit about what is *not* guaranteed. The spec models this — §7 ("Size
  honesty") pushes back on the brief's own 50–100 line target with a realistic
  140–180, and §9 enumerates what code cannot fix.

## If you implement `bybit-sign`

Build to `docs/signing-helper-spec.md` §5 (normative behavior); the spec is
authoritative over any summary, including the skill's `scripts/README.md`.

- Python, hard ceiling **200 lines**, no dependencies beyond `cryptography` and
  stdlib. Further growth is scope creep requiring review.
- CLI surface: `init`, `request GET|POST`, `intent POST`, `enable-mainnet`,
  `disable-mainnet`.
- Load-bearing pieces that must not be dropped to hit the line count: RSA support,
  the audit log, and the permission self-checks.
- **Dev seats hold testnet keys only** (doctrine §5). Never provision a live
  mainnet keystore here.
