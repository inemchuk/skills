---
name: tx-doctor
description: Diagnose Solana transaction failures and make transactions land. Decode error codes (System, SPL Token, Token-2022, Associated Token, Anchor), size compute units, price priority fees, route delivery with Jito bundles/tips, handle blockhash expiry, retries and durable nonces, and build versioned transactions with Address Lookup Tables. Works with @solana/kit and gill. Symptom-first.
---

# Tx Doctor

The transaction-lifecycle skill for Solana. It takes a builder from a symptom —
an error code, a log dump, a stuck transaction, a signature — to a diagnosis and
a concrete fix. It covers the part most skills skip: simulation, compute units,
priority fees, Jito delivery, confirmation/retries, and error decoding.

## Overview

Every Solana builder loses time to the transaction lifecycle: cryptic failures
like `custom program error: 0x1771`, transactions that silently don't land in
congestion, and the churn of the 2026 stack (`@solana/web3.js` → `@solana/kit`,
Jito tips vs priority fees, versioned tx + lookup tables, durable nonces).

These are knowable problems — error codes map to meanings, compute-unit and fee
math is deterministic. Tx Doctor encodes that knowledge as focused docs plus a
small, tested CLI, so the agent answers from facts instead of guessing.

## Instructions

When a user reports a transaction problem:

1. **Classify the symptom**, then read only the matching doc (don't load them
   all):

   | Symptom | Read |
   |---|---|
   | `custom program error: 0x…`, AnchorError, unknown code | `docs/decoding-errors.md` |
   | `Blockhash not found`, "block height exceeded", dropped tx | `docs/landing-retries.md` |
   | `AccountNotFound`, `insufficient lamports`, rent, stale ALT | `docs/decoding-errors.md` |
   | `Transaction too large` / too many accounts | `docs/versioned-tx-alt.md` |
   | "exceeded CUs", too slow, fees too high | `docs/compute-units.md` |
   | "won't land in congestion" / how much to pay | `docs/priority-fees.md` → `docs/delivery-routing.md` |
   | Jito bundles / tips / atomic multi-tx | `docs/delivery-routing.md` |
   | confirm / retry safely, offline signing | `docs/landing-retries.md` |
   | verify before sending | `docs/simulation-preflight.md` |
   | migrate from web3.js v1 | `docs/sdk-migration.md` |

2. **Gather evidence with the CLI** instead of guessing. Build once
   (`cd scripts && npm install`), then:

   - `node scripts/dist/tx-doctor.js decode <code | --logs | --idl>` — decode an error (offline; reads stdin)
   - `node scripts/dist/tx-doctor.js inspect <signature> --cluster mainnet` — decode a confirmed/failed tx
   - `node scripts/dist/tx-doctor.js simulate --tx <base64>` — CU used + recommended limit + decoded error
   - `node scripts/dist/tx-doctor.js fee --accounts <writable>` — priority-fee estimate

3. **Diagnose precisely** — name the failing program, the error, and the root
   cause.

4. **Deliver the fix** as the exact instruction/code change (a diff when editing
   code), grounded in the relevant doc. For a custom (6000+) Anchor code, resolve
   it from the program's IDL (`--idl <file|url>` or `--fetch <programId>`) — never
   guess.

## Examples

### "What does `custom program error: 0x1771` mean?"

`0x1771` = `6001`, which is in Anchor's user-defined range (6000+). It's
program-specific, so resolve it from the IDL:

```
node scripts/dist/tx-doctor.js decode 6001 --idl ./target/idl/my_program.json
```

### "My SPL token transfer fails with 0x1"

```
$ node scripts/dist/tx-doctor.js decode 1 --program spl-token
  Error:   InsufficientFunds
  Fixes:   - Check the token balance and amount (base units, not UI units)
```

### "My transaction won't land during a launch"

Read `docs/priority-fees.md` and `docs/delivery-routing.md`. Estimate the fee,
set the CU limit from a simulation, and — in real congestion — add a Jito tip
(separate from the priority fee) and fan out the send. See `examples/usage.md`.

## Guidelines

- **DO** simulate before sending and set the CU limit from the estimate plus a
  ~10% buffer (never the 1.4M max — you pay the priority fee on the requested
  limit).
- **DO** put both compute-budget instructions (limit + price) first.
- **DO** treat a Jito tip and a priority fee as different levers; in congestion
  you often need both.
- **DON'T** guess a custom (6000+) error — resolve it from the IDL.
- **DON'T** reuse an expired blockhash; rebuild on expiry, or use a durable nonce
  for offline/long-lived signing.
- **DON'T** default to `web3.js` v1 for new code — prefer `@solana/kit`.

## Common Errors

### Error: `Blockhash not found` / "block height exceeded"

**Cause:** the blockhash expired before the tx landed, or it was fetched at the
wrong commitment. **Solution:** fetch at `confirmed`+ and track
`lastValidBlockHeight`; rebuild and resend on expiry. See `docs/landing-retries.md`.

### Error: `Transaction too large`

**Cause:** serialized tx exceeds 1232 bytes (too many account keys).
**Solution:** use a v0 transaction with Address Lookup Tables. See
`docs/versioned-tx-alt.md`.

### Error: `exceeded CUs meter`

**Cause:** the compute budget was too low. **Solution:** estimate real usage via
simulation and set the limit from it. See `docs/compute-units.md`.

## References

- Source repo (tests, CI, installer): https://github.com/inemchuk/tx-doctor-skill
- Solana docs — fees: https://solana.com/docs/core/fees
- Solana docs — confirmation & expiration: https://solana.com/developers/guides/advanced/confirmation
- @solana/kit: https://github.com/anza-xyz/kit
- Jito low-latency send & bundles: https://docs.jito.wtf/lowlatencytxnsend/
- Full link list: `resources/resources.md`

## Notes

- The CLI's decode core (error maps, log parser, CU/fee math) is covered by a
  vitest suite; custom codes are resolved from IDLs, not invented.
- `agents/`, `commands/` and `rules/` provide a Claude Code triage agent, the
  `/diagnose-tx` `/decode-error` `/optimize-fees` `/preflight` commands, and
  auto-applied transaction-safety rules.
- Network commands accept `--cluster mainnet|devnet|testnet|localnet` or `--rpc <url>`.
- Leans on `solana-dev` for general program/frontend work; references Helius/Jito
  for provider specifics rather than duplicating them.
