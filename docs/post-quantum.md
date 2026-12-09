# Post-quantum readiness for NULL

Date: 2026-12-09. Status: research notes and a proposed plan for review;
nothing here is decided or implemented. [TODO.md](../TODO.md#post-quantum)
tracks the work items. Primary sources still need to be read before any
item below is specified; secondary coverage disagrees on several dates
and statuses, and those points are marked.

## 1. Where things stand (December 2026)

- No real-world elliptic-curve key has been broken by a quantum computer.
  The largest public demonstration broke a 15-bit curve key (Project
  Eleven Q-Day Prize, April 2026).
- Resource estimates fell sharply in 2026. Google Quantum AI estimated
  that 256-bit ECDLP needs under ~500,000 physical superconducting qubits,
  about 20x fewer than earlier estimates (arXiv 2603.28846, March 2026).
  A Caltech/Oratomic paper suggests neutral-atom designs could need even
  fewer. Current machines have on the order of 100–150 physical qubits.
- On 2026-11-30 Anthropic published four papers giving a quantum
  algorithm against Module-LWE, the assumption behind ML-KEM and (with
  Module-SIS) ML-DSA. Reviewers call it "galactic": it does not apply at
  the standardised parameters, whose ring degree is fixed at 256, and the
  consensus is that ML-KEM and ML-DSA remain safe to deploy. The lesson
  for NULL: deploy lattice schemes only in hybrid with a classical scheme,
  and prefer hash-based constructions for anything consensus-critical.

### What other chains are doing

| Chain | Approach | Status | Useful to NULL? |
|---|---|---|---|
| Zcash | ZIP 2005 "Orchard Quantum Recoverability": notes built so a later hash-based proof can recover them; Ironwood pool (ZIP 326) uses it; full PQ target ~12–18 months from May 2026 | Ironwood reported live 2026-07-28 by some sources, ZIP 2005 still "Proposed" by others: **verify** | **Yes, directly.** NULL's stack is Orchard-like |
| Bitcoin | BIP-360 (P2MR) hides public keys behind hashes; BIP-361 companion | Drafts merged Feb 2026, no activation | No: NULL has no transparent outputs |
| Ethereum | Hash-based validator signatures, account abstraction for swappable signatures, PQ data availability | Target around 2029 | The idea of agility only |
| Monero | tevador's three-stage roadmap (FCMP++ and Carrot, then Jamtis, then full PQ) | Research issue of 2026-12-05, no dates | Background; Carrot's "no address, no link" property NULL already has |

## 2. What a quantum attacker breaks in NULL

Primitives from [protocol.md](protocol.md). "CRQC" = a cryptographically
relevant quantum computer.

| Component | Assumption | Effect of a CRQC | Severity |
|---|---|---|---|
| Halo2 proofs (IPA over Pallas/Vesta) | Discrete log | Forged proofs: spend any note, create value | Fatal once a CRQC exists |
| Value commitments + binding signature (Pedersen, RedPallas) | Discrete log (binding) | Balance check can be faked: inflation | Fatal once a CRQC exists |
| Spend authorization (RedPallas under `rk`) | Discrete log | Moot once proofs are forgeable | — |
| Address `pk_d = [ivk] g_d` | Discrete log | Recover `ivk` from any known address, then decrypt every past and future note to it (amount, memo, sender data) | **Harvest now, decrypt later** |
| Note encryption to an unknown address (`epk`) | `g_d` is a hash of a secret diversifier | Outputs cannot be linked without the address | Acceptable |
| Amounts inside `cv` | Pedersen is perfectly hiding | Stay hidden | Fine |
| Nullifiers, `ovk`, KDFs, txid, PoW (Poseidon, BLAKE2b) | Hash | Grover halves security: still ~128-bit | Fine |
| P2P transport (Noise `NN_25519_ChaChaPoly_BLAKE2b`) | X25519 | Recorded traffic decrypted: reveals which peer first relayed a transaction, undoing Dandelion++ | Harvest now, decrypt later |
| Light wallet endpoint (`light.nullnet.sh`, TLS via Caddy) | TLS key exchange | Same as above if not hybrid | Check |

Two points specific to NULL:

- **Shielded-only means invisible inflation.** Zcash can compare pool
  balances against its transparent pool, which acts as a turnstile. NULL
  has no transparent pool, so after a CRQC forged value would be
  undetectable unless pool value is accounted for explicitly (step 2
  below).
- **Published addresses are the present-day risk.** Exchange deposit
  addresses, the dev-fund address, donation and merchant addresses: every
  note ever sent to them is readable by whoever stores the chain today
  and owns a CRQC later. Wallets should keep using a fresh diversified
  address per payer.

## 3. Proposed plan

### Step 1 — now, no consensus change: hybrid transport

- P2P: a hybrid X25519 + ML-KEM-768 handshake, with X25519 kept so a
  lattice break leaves us no worse off. `snow` 0.10 (workspace
  `Cargo.toml`) has a hybrid-forward-secrecy (`hfs`) mode but, at least
  in older versions, built on pre-standard Kyber1024 rather than ML-KEM:
  check before choosing, or add the KEM step around `snow`.
- Negotiate it through the version handshake so old and new peers still
  connect during the roll-out; seeds roll one at a time as usual.
- Check that Caddy in front of `light.nullnet.sh` negotiates
  `X25519MLKEM768` (recent Go versions do by default).
- Cost: low. Benefit: closes the harvest-now-decrypt-later hole on the
  network layer.

### Step 2 — next hard fork, soon: quantum recoverability

- Copy ZIP 2005: change how new notes derive their randomness from
  `rseed` so that the note is bound to it, and a future hash-based proof
  (a STARK) can show knowledge of the spending key `sk` behind a note
  without trusting Pallas. The old spend path can then be switched off
  after a CRQC without stranding funds. Reportedly no circuit change is
  needed for Orchard; confirm for NULL's circuit.
- **Do it early.** Mainnet started 2026-10-15, so almost all supply
  would soon sit in recoverable notes. Zcash must migrate years of old
  notes.
- Add per-pool value accounting (like Zcash's ZIP 209), so a later move
  to a post-quantum pool has a checkable supply total. This is NULL's
  substitute for a turnstile.
- Wallets (desktop, light wallet, `null-wallet-rpc`, the deposit and
  dev-fund watch-only daemons) must keep the seed phrase / `sk`, not only
  derived keys: recovery needs `sk`. Watch-only wallets cannot recover by
  themselves; the holder of the offline key must.
- Before writing code: read the current ZIP 2005 and ZIP 326 in full,
  including the derivation rules and the recovery statement.

### Step 3 — ongoing: crypto agility

- NULL already has a transaction version byte and a branch id in the
  sighash. Add an explicit pool / note-type field, so a post-quantum pool
  can sit beside the current one rather than replace it, with value
  moving between them under the step-2 accounting.

### Step 4 — long term (a year or more): a fully post-quantum pool

- Proofs: a hash-based system (STARK with FRI, e.g. Plonky3) instead of
  Halo2. Expect larger proofs (tens to hundreds of KB) unless aggregated
  or recursed per block; measure against [perf.md](perf.md).
- Value: hash commitments, with balance proven inside the proof instead
  of Pedersen plus a binding signature.
- Spend authority: proven in the proof from `sk` through a hash PRF, so
  no separate signature scheme is needed.
- Note encryption: hybrid ML-KEM + ECDH per output. About 1 KB extra per
  output, which matters for compact blocks and light wallets.
- Migration window; then, once a CRQC looks credible, freeze old-pool
  spends except through the step-2 recovery proof.

### What not to copy

- BIP-360 / P2MR: protects transparent public keys; NULL has none.
- ML-DSA or Falcon signatures in consensus: unnecessary, since spend
  authority can be hash-based inside the proof, and they add lattice
  exposure (see the November 2026 papers).

## 4. Open questions

- Exact ZIP 2005 derivation and whether NULL's Poseidon-based note
  commitment (Orchard uses Sinsemilla) changes anything in it.
- Mainnet status of Ironwood and ZIP 2005 (sources conflict).
- Choice of hash-based proof system and whether recursion keeps
  transaction size acceptable.
- How the offline dev-fund key and exchange wallets perform recovery in
  practice.

## Sources

- Google Quantum AI resource estimate, arXiv 2603.28846: <https://arxiv.org/pdf/2603.28846>
- Forbes, 2026-03-31: <https://www.forbes.com/sites/digital-assets/2026/03/31/google-finds-quantum-computers-could-break-bitcoin-sooner-than-expected/>
- postquantum.com on the ECDLP estimate: <https://postquantum.com/security-pqc/google-quantum-bitcoin-ecdlp/>
- CoinDesk, Q-Day Prize: <https://www.coindesk.com/tech/2026/04/24/researcher-wins-1-bitcoin-bounty-for-largest-quantum-attack-on-underlying-tech>
- CSA, structured-lattice monoculture: <https://labs.cloudsecurityalliance.org/research/csa-research-note-structured-lattice-monoculture-pqc-2026120/>
- CSA, case for crypto-agility: <https://labs.cloudsecurityalliance.org/research/csa-research-note-lattice-confidence-crypto-agility-20261202/>
- ZIP 2005: <https://github.com/zcash/zips/blob/main/zips/zip-2005.md>
- zips PR #1184 (quantum recoverability fixes): <https://github.com/zcash/zips/pull/1184>
- CoinDesk, Tachyon and quantum readiness: <https://www.coindesk.com/research/building-the-zcash-machine-tachyon-and-quantum-readiness>
- ZecHub, Is Zcash post-quantum?: <https://zechub.wiki/zcash-tech/is-zcash-post-quantum>
- Monero roadmap coverage: <https://blockchainreporter.net/monero-post-quantum-roadmap-three-stages/>
- DefiLlama quantum readiness: <https://defillama.com/quantum-readiness>
