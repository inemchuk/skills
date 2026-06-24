# Usage examples

Build the CLI once: `cd scripts && npm install` (it builds on install).

## Decode an error code

```
$ node scripts/dist/tx-doctor.js decode 1 --program spl-token
  Error:   InsufficientFunds
  Code:    1 (0x1)
  Program: spl-token
  Summary: Insufficient funds (spl-token error 1 / 0x1)
  Fixes:   - Check the token balance and amount (base units, not UI units)
```

## Pipe logs straight in

```
$ solana logs | node scripts/dist/tx-doctor.js decode
  Error:   AccountOwnedByWrongProgram
  ...
```

## Resolve a custom Anchor error from the IDL

```
$ node scripts/dist/tx-doctor.js decode 6001 --idl ./target/idl/my_program.json
  Error:   AmountTooLarge

# or fetch it on-chain (needs the anchor CLI):
$ node scripts/dist/tx-doctor.js decode 6001 --fetch <programId> --cluster mainnet
```

## Inspect a confirmed/failed transaction

```
$ node scripts/dist/tx-doctor.js inspect <signature> --cluster mainnet
  Status:  FAILED
  Fee:     5000 lamports
  Instructions:
    0: TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA (spl-token)
  Error:   InsufficientFunds — ...
```

## Size compute units and price a priority fee

```
$ node scripts/dist/tx-doctor.js simulate --tx <base64>
  Status:  OK
  CU used: 2340
  Set CU limit to: 2574 (estimate + 10% buffer)

$ node scripts/dist/tx-doctor.js fee --accounts <writable1,writable2> --cu 200000
  p50 / p75 / p90: ... micro-lamports/CU
  Recommended:     ... (p75)
  Priority fee:    ... lamports at CU limit 200000
```
