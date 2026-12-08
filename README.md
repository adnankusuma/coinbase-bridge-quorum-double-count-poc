# Base<>Solana Bridge — quorum double-count on signer-set overlap (B1) PoC

Targets: Base BridgeValidator `0xAF24c1c24Ff3BF1e6D882518120fC25442d6794B`
and Solana bridge program `HNCne2FkVaNghhjKXapxJzPaBvAKDG1Ge3gqhZyfVWLM`
(Tier 1 asset "Base <> Solana Bridge", Cantina Coinbase bounty).

## The defect

Both message quorums — `BridgeValidator.registerMessages` on Base and
`register_output_root` on Solana — count Base approvals and partner
approvals independently over the same recovered signer list. A signer
present in both sets increments both counters. Nothing in either
contract prevents the sets from overlapping: the Base sets are fixed at
initialization, and the partner set rotates externally through the
Chainlink CCIP registry (Base registry
`0x50ea62f44f44c17d48390cc9fd235dac8e5e127a` under a 3-hour timelock;
`newEvmAddress` rotation fields exist and are currently zero).

Today the sets are disjoint in both directions (verified live
2026-12-08: Base 2-of-2 vs partner 3-of-10 on Base; Solana Base oracle
2-of-2 vs the same 10 partner signers), so forgery currently needs five
distinct keys per direction and no funds are at risk. The defect
activates on a supported configuration change: a registry rotation that
adds a Base validator key to the partner set. With both Base keys
overlapped, the forgery quorum drops from five distinct keys to three,
and a forged quorum can move the full escrow (Solana vault 367,993 SOL
plus SPL vaults; Base per-pair deposits).

Independent dual attestation is the documented design ("Both the Base
oracle and the Chainlink DON must attest"; "compromising either party
alone cannot move funds").

## Cells

EVM (`evm/test/Topic56.t.sol`, Base fork, 12/12 PASS):

- **test_B1_doubleCount** — Base set {a1,a2} threshold 2, partner set
  {a1,a2,a3} threshold 3: three signatures register a batch (the two
  Base keys also satisfy two of three partner slots). Disjoint-partner
  control: the same three signatures fail; five distinct keys required.

Solana (`solana/cells.mjs`, LiteSVM on the deployed binary, 61/61 PASS):

- **C07** — within-leg dedup correct (1 sig fails, duplicate sig fails,
  2 sigs pass).
- **C08** — partner threshold enforced per leg (missing/wrong-config
  fail, valid passes).
- **C53** — partner old+new rotation signatures count once within the
  partner leg (threshold 2 fails).
- The cross-leg double-count is source-verified: unique recovered
  signers are counted once per leg (`BaseOracleConfig::count_approvals`
  and partner `Signers::count_approvals`) with no cross-leg
  distinctness requirement.

## Run

```
cd evm && forge test        # Base fork; set BASE_RPC if needed
cd ../solana && npm install && node cells.mjs
```

`bridge.so` / `base_relayer.so` are dumps of the deployed mainnet
binaries. No mainnet transactions are sent.

## Fix

Count distinct signers across both legs — exclude signers already
counted for the Base leg from the partner count, in both verifiers.
