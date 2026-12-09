# TODO

Roadmap for the shielded-only privacy coin. Phases are ordered by
dependency. Within a phase, items are ordered by what unblocks the most.
Tick an item only when it has tests and passes clippy.

## Phase 0: Repository and tooling

- [x] Cargo workspace with one crate per layer
- [x] Workspace-level lints (`unsafe_code = forbid`, clippy pedantic, `missing_docs`)
- [x] `CLAUDE.md` with engineering rules
- [x] `rustfmt.toml`, `.gitignore`
- [x] CI workflow: fmt, clippy `-D warnings`, test, doc
- [x] `docs/decisions.md` with the initial design decisions
- [x] `docs/protocol.md` protocol specification, written from the code and to be kept ahead of it from here on

## Phase 1: Cryptographic foundations (`crates/crypto`)

- [x] Domain-separated BLAKE2b helpers (`prf_expand`, `hash_to_base`, `hash_to_scalar`)
- [x] Canonical encoding helpers for Pallas base, scalar and points
- [x] Key hierarchy: spending key -> spend authorizing key, nullifier key,
      commitment randomness key -> full viewing key -> incoming viewing key
- [x] Diversifiers and diversified base / transmission key derivation
- [x] Pedersen value commitments with homomorphism tests
- [x] Note commitment over Poseidon with a base-field trapdoor
- [x] Zeroize and constant-time equality on all secret types
- [x] Outgoing viewing key derivation
- [x] Diversifier index encryption (FF1-AES as in ZIP 32) so wallets can enumerate addresses
- [x] Hierarchical key derivation from a seed (ZIP 32 style), hardened only, `m/32'/1'/account'`
- [x] RedPallas spend authorization signatures with batch verification (via `reddsa`)
- [x] Binding signature over the value commitment sum
- [x] Note encryption: ephemeral key agreement, KDF, AEAD (ChaCha20-Poly1305)
- [x] Outgoing ciphertext so the sender can recover its own outputs
- [x] Poseidon hash for note commitments, Merkle tree, nullifier PRF and ivk commitment (`halo2_poseidon`, distinct input lengths)
- [x] Merkle path, empty roots and a naive full tree in `crypto::merkle`
- [ ] Benchmarks with `criterion` for every primitive

## Phase 2: Protocol types (`crates/protocol`)

- [x] `Amount` with `MAX_MONEY`, checked arithmetic, signed `ValueSum`
- [x] `Address` (diversifier + transmission key), raw and bech32m encoding
- [x] `Note` with `rho`, random seed, commitment and nullifier derivation
- [x] `Nullifier` newtype and encoding
- [x] `Reader`/`Writer` byte cursor helpers for canonical layouts
- [x] Note plaintext layout, `EncryptedNote`, trial decryption with `ivk` and `ovk`
- [x] `Action` (one spend + one output): nullifier, rk, cmx, ephemeral key, ciphertexts, cv_net
- [x] Fixed action-count classes (2, 4, 8, 16), dummy action padding and shuffling in `builder`
- [x] `FEE_PER_ACTION` consensus constant; fee derived from action count, no fee field
- [x] Transaction format: single version byte, anchor, actions, proof, binding signature, no locktime/expiry
- [x] Canonical transaction serialization, `txid` and `sighash` over effecting data only
- [x] Stateless validation rules (version, action class, duplicate nullifiers, batch signature check with computed fee)
- [x] Consensus constants: block interval (120 s), subsidy schedule (10 coins halving every 1,050,000 blocks), max transactions per block. All provisional.
- [x] Coinbase: shielded only, built by `Builder::build_coinbase`, negative value balance = subsidy + fees
- [x] `protocol::transaction` carries the real `Proof`; exact length per action class is a consensus rule, no length prefix
- [x] Builder takes a `MerklePath` per spend, builds circuit witnesses and proves every action in one proof
- [x] Stateless validation verifies the proof (single or batched) after structure and signatures
- [ ] Builder takes `ask` + `fvk` instead of the raw spending key, for hardware wallets
- [x] Memo field: fixed 512 bytes, encrypted, always present

## Phase 3: Circuit (`crates/circuit`)

- [x] Write `docs/circuit.md` first: statement, public inputs, witnesses
- [x] Layer 1 (`gadgets::note`, `gadgets::merkle`): note commitment integrity, membership-or-dummy, nullifier, rho chaining
- [x] Layer 2 (`gadgets::ecc`, `action`): spend authority `pk_d = [ivk] g_d`, `rk = ak + [alpha] G`, `cv_net` balance, non-identity checks, variable-base multiplication with constant bases
- [x] Fixed-base window tables for `G_spend`, `V`, `R` (`circuit::constants`, generated, checked against the generators); frees about 3 000 ECC rows, `K` stays 11 because Poseidon dominates
- [x] Layer 3 (`gadgets::range`): 64-bit range checks on both values via the 10-bit lookup
- [x] `ActionCircuit` with the seven-row public input layout, K = 12 (K = 11 until the depth-48 change of 2026-09-13)
- [x] Poseidon chip configuration (reuse `halo2_gadgets`)
- [x] Merkle tree depth decision (32, raised to 48 on 2026-09-13)
- [x] Merkle path gadget over the Poseidon chip
- [x] `MockProver` tests for every layer 1 and 2 constraint (positive and negative)
- [x] `MockProver` tests for layer 3
- [x] Proving and verifying keys generated deterministically at startup; verifying key hash pinned by test
- [x] One proof per bundle over N actions (`proof::Proof`)
- [x] Batch verifier across transactions (`proof::ProofBatch`)
- [x] Proof size and timing per action class in `docs/perf.md`
- [ ] Membership proof behind a trait so an alternative backend can be added later

## Phase 4: Chain and storage (`crates/chain`, `crates/storage`)

- [x] Block header (`protocol::block`): version, prev hash, height, timestamp, commitment root, tx root, target, nonce, fixed-size PoW solution
- [x] `EquihashPow` in `chain::pow`: header check (solution, padding, target) and mining loop
- [x] Own Equihash verifier and pure Rust Wagner solver with chain personalization, cross-checked against the `equihash` crate
- [x] Benchmark candidate `(n, k)` sets; mainnet is `(144, 5)`, see `docs/perf.md` and `docs/decisions.md`
- [x] Equihash solver in pure Rust (Wagner's algorithm, sort and pair), CPU
- [x] Solver with flat tables, counting sort and parent references (2.1 GB, 15 s single-thread at mainnet parameters)
- [x] Solver tables repacked: 144,5 peaks at 1.80 GB, near the 1.5 GB floor of known solvers for collision width 24
- [x] Solver and verifier cross-tests against the `equihash` crate under Zcash personalization for `(96, 5)`
- [x] Difficulty adjustment (LWMA), compact-normalized, clamped solve times; overflow-free for any history on both networks, property-tested (2026-09-28)
- [x] Storage backend on `redb`: blocks, height index, nullifier set, per-height frontier, tip; atomic apply and revert
- [x] Nullifier set as a `redb` B-tree table (point lookups)
- [x] Nullifier lookups measured at 0.66 us each at one million entries; no bloom filter needed
- [x] Incremental commitment tree (frontier only) using `incrementalmerkletree`, root checked against the naive tree
- [x] Stateful block validation: version, prev/height, median-time and future timestamp, target, PoW, tx root, structure, recent anchors, nullifier freshness, batched signatures and proofs, commitment root
- [x] Coinbase: first transaction, no spends, outputs equal subsidy plus fees, negative public balance
- [x] Coinbase maturity by delayed tree insertion: rewards enter the tree at `h + M - 1`, spendable at `h + M` (M = 100 main, 10 test), genesis exempt; one ordering function for validator, miner, wallets, compact blocks (2026-09-29)
- [x] Proofs and signatures are verified in one batch each per block; Halo2's batch verifier is multi-threaded through its `multicore` feature
- [x] Reorg handling and chain selection by cumulative work, with rollback on an invalid branch
- [x] Checkpoints per network (list empty until launch), reorganizations refused below a checkpoint or deeper than `max_reorg_depth`, frontiers pruned beyond that depth
- [x] Mempool: arrival-order queue, refuses when full, nullifier conflicts against chain and pool, stale-anchor pruning on selection, eviction on applied blocks, readmission after reverts

## Phase 5: Networking (`crates/p2p`)

- [x] Wire protocol: fixed message set with bounded lists, length-prefixed framing, version handshake, Noise NN encrypted transport chunked for large messages
- [x] Address book: bounded, timestamp-sanitized gossip, bans, failure-aware candidates
- [x] Peer state: handshake, keepalive, misbehavior score to ban
- [x] Seed list per network, `--seed`, hostnames resolved at dial time; main network seeds `seed1`–`seed5.nullnet.sh:19000` (2026-09-28)
- [x] Rules digest covers every consensus parameter and `CONSENSUS_REVISION`; a mismatching chain is refused naming its directory (2026-09-29)
- [x] Bans per IP (loopback and proxied peers exempt), bounded ban list; peer-closed connections logged with duration (2026-09-29)
- [x] Never redial ourselves: skip seed names resolving to our listen address; per-connection version nonces identify other routes back to us (2026-09-28)
- [x] Peer discovery bootstraps: dialed peers enter the address book and are gossiped, so a node reaches peers it was never configured with
- [x] Listening nodes advertise through existing `Addr` messages; direct public interfaces are automatic, `--advertise` / desktop `advertise` overrides forwarded ports; endpoints are handshaken before relay, full nodes use one bounded probe, and established peers refresh every ten minutes; private transports suppress announcements (2026-10-20)
- [x] Discovery hardening: verified addresses pulled, never pushed, with hour-rounded timestamps; only outbound peers asked for lists, per-peer gossip allowance, gossip cannot renew entries; IPv4 announced from `[::]` only when the socket is dual-stack; longer I2P dial deadline; failures recorded against the dialed endpoint; desktop validates `advertise`; release 0.1.6 (2026-10-22)
- [x] Persistent address book: `peers.dat` in the data directory (canonical `Snapshot` encoding, garbage rejected, entries re-checked against gossip rules and the network policy on load, verification times kept, never trusted from the future), saved every ten minutes and on shutdown, atomically and owner-only; not kept behind a proxy or I2P (2026-10-22)
- [x] Automatic port mapping (`--port-mapping`, desktop default): PCP, then NAT-PMP, then UPnP IGD; renewed at half the lease, removed on shutdown, bounded per step; a public mapped endpoint is announced like `advertise`, at once to ready peers; a non-public router address (carrier-grade NAT) is reported and not announced; IPv4 only (2026-11-08)
- [x] Reachability evidence: the time of the last inbound handshake from a public address, plus listener, announced endpoint and port mapping state, in `getnetworkinfo` (2026-11-08)
- [x] Deep reorganizations: frontiers kept for `max_reorg_depth + anchor_max_age` blocks, and a failed reorganization restores the old chain from saved trees instead of validating it again (2026-11-15; release 0.1.13)
- [x] Compact block format 2: the spends of a block's own coinbase at its own height (`format` on `getcompactblock(s)`, control `compact2`); format 1 stays the default for older clients (2026-11-15; release 0.1.13)
- [ ] Port mapping for IPv6 (PCP firewall pinholes) if IPv6-only home connections turn out to need it
- [ ] Persist bans and failure back-off with the address book if restarts turn out to forgive misbehaving peers too quickly
- [ ] Cache `GetAddr` replies per period (as Bitcoin does) so reconnecting peers cannot diff samples to infer current outbound peers
- [x] Headers-first sync state machine: locator, chained header acceptance, bounded in-flight block requests with timeouts
- [x] Dandelion++ routing state: epochs, stem map, fluff probability, embargo timers
- [x] `--proxy` routes every outbound connection through SOCKS5, which reaches `.onion` peers via Tor; no feature flag needed
- [x] Onion seed: the main network also dials `MAIN_ONION_SEEDS` (seed6, a project node reachable only over Tor) when a proxy is set, in `nulld` and the desktop wallet (2026-11-07)
- [x] I2P via the SAM v3 bridge: `--i2p <sam addr>` opens one transient session and streams to `.i2p` peers, as `--proxy` reaches `.onion` peers (`node::i2p`)
- [x] Compact block relay: header, coinbase and txids, missing transactions fetched with `GetBlockTxn`
- [x] Property tests over the decoder and framer in `crates/p2p/tests`; `cargo-fuzz` target in `fuzz/`

## Phase 6: Wallet (`crates/wallet`)

- [x] Seed phrase (BIP 39, 24 English words, empty passphrase, account `m/32'/1'/n'`) on top of the existing ZIP 32 derivation; `nulld create` prints or restores it (`wallet::seed`)
- [x] Trial decryption scanner producing owned notes with tree witnesses (`wallet::scan`)
- [x] Scanner does the success path's work on a stand-in note for every action that is not ours, so per-action cost does not reveal ownership (work-equalized, not branch-free)
- [x] Persistent wallet on `redb`: witness tree, owned notes with spent status, scanned heights, reorg rollback, witnesses (`wallet::wallet`)
- [x] Sharded witness tree (`shardtree` over redb, depth 48, shard height 16, one checkpoint per block, 256 retained) instead of storing every leaf (`wallet::tree`)
- [x] Payment builder: largest-first note selection, change, computed fee (`wallet::spend`)
- [x] Light client: node serves compact blocks (`compact <height>`), wallet detects notes from the ciphertext lead and maintains the same witness tree (`wallet::scan_compact`); `nulld balance`/`send --light`. Fuzzy message detection is future work
- [x] Encrypted spending key at rest: Argon2id passphrase derivation, ChaCha20-Poly1305, `nulld create`
- [x] Note records encrypted under the file key; the witness tree and heights stay in the clear as public chain data
- [x] CLI: `nulld keygen`, `address`, `balance`, `send` over the control socket
- [x] Main-address consolidation: `quoteconsolidation`/`consolidate` RPC, `nulld consolidate` with a dry-run preview, and Send-page review/confirmation; disjoint batches of up to sixteen notes, exact input reservations, total fee cap, and persisted self-payments; release 0.1.8 (2026-10-24)

## Phase 7: Node (`crates/node`)

- [x] Node event loop wiring transport, peers, sync, Dandelion, Chain and Mempool together
- [x] Configuration: network, data directory, listen, connect, mine, rpc
- [x] Line-oriented control socket on localhost: status, block, submit, spent
- [x] Control socket authenticated by a per-node token (`auth <token>` first line, constant-time compare, three refusals close the session; token generated into `rpc.token` or given with `--rpc-token`)
- [x] Metrics endpoint: `--metrics <addr>` serves Prometheus text at `/metrics`; status line and metrics count blocks mined against blocks in the main chain
- [x] Miner task: templates from the loop, coinbase proving and Equihash off the runtime
- [x] Ctrl-C shutdown
- [x] `--log-file <path>` for `nulld run` and `null-wallet-rpc`: lines also appended to a file, dated (UTC) and uncolored, owner-only on Unix (2026-10-22)
- [x] Crash recovery tests: a failed store apply leaves no partial state; a node resumes its chain after a restart
- [x] Public light-wallet listener for mobile and web wallets: `--light-listen <addr>`, off by default, no token; allowlist `getlightinfo`, `getblockhash(es)`, `getcompactblock(s)`, `sendrawtransaction`, `gettransactionstatus`; body, batch, range, byte, deadline and connection caps; CORS (`docs/rpc.md` Phase 5) (2026-11-14; release 0.1.12)
- [x] The wallet crates build for `wasm32-unknown-unknown` (Halo2 `multicore` off on wasm32 only; consumers enable `getrandom/js`) for the web wallet (2026-11-15; release 0.1.12)
- [x] Wallets in a byte image instead of a file (`wallet::Buffer`, `Wallet::create_from_phrase_in`, `Wallet::open_in`), for the browser wallet's IndexedDB (2026-11-15; release 0.1.12)
- [ ] CI: a wasm32 check of `null-wallet`, so the web build cannot silently break
- [x] Light listener: a range of compact blocks or hashes is one request through the node's event loop, not one per block (100 blocks on a syncing node: 23.5 s before, 0.8 s after) (2026-11-15; release 0.1.12)
- [ ] Light listener: a small compact-block cache if public load ever shows up on the seeds' event loop

## Phase 8: Hardening and launch

- [x] Threat model document (`docs/threat-model.md`), with three hardening fixes from the review: side-chain blocks checked for proof of work and shape before storage, inbound cap, pending compact block cap
- [x] Internal security review (`docs/audit.md`, 2026-09-12): seven findings, six fixed the same day
  - [x] RC-01: side-chain blocks pass the stateless checks (structure, balances, signatures, proofs) before storage, so a corrupted body cannot be stored under a valid header hash
  - [x] RC-02: Merkle depth 48 at `K = 12` (measured: depth 40 and 48 cost the same, about 1.55× the proving time of depth 32); positions are 64-bit; verifying key and genesis re-pinned
  - [x] RC-03: wallet records sealed under a fresh random nonce with version, tag and position as associated data
  - [x] RC-04: 32 pending-inbound slots held through the handshake and a ten-second handshake deadline
  - [x] RC-05: header requests paced one at a time below a low-water mark, queue capped at 6,000 headers
  - [x] RC-06: `coin` and `tcoin` address prefixes, chosen by chain parameter; wallet commands infer the network from the node's genesis
  - [x] Signature domain bound to the network: each network has its own genesis branch id in every sighash (done by the upgrade mechanism)
- [x] Network upgrade mechanism (`docs/upgrades.md`): per-network upgrade schedule in `ChainParams`, `branch_at(height)` gates rules, branch id bound into the sighash, mempool empties at activation, tests in `crates/chain/tests`
- [x] Second re-review of 2026-09-14 (`docs/audit.md` RC-13, RC-08 remainder): one shared header lookback (`validate::header_lookback`) for validation and templates, fixing the mainnet off-by-one that made validators always expect the easiest target; a store with history but no rules digest is refused
- [x] Re-review of 2026-09-14 (`docs/audit.md` RC-08 to RC-12), all fixed the same day: store refuses a database built under other rules or circuit; mempool tracks the branch it was verified for and empties on any change of the next block's branch; side-chain blocks pass header context (height, timestamp, expected target, proof of work) and block-wide nullifier checks before storage; compact blocks use the pool only on the pool's branch; stale depth and `K` mentions corrected
  - [x] RC-07: `consensus::next_height` refuses height `u32::MAX` instead of saturating
- [ ] External audit of `crates/circuit` and `crates/crypto`
- [x] Premine as a development fund: 5% of `MAX_MONEY` paid by a coinbase embedded in genesis, subsidy lowered to 9.5 so the cap holds; `nulld genesis-coinbase` regenerates it (2026-09-18)
- [x] Premine reduced to 3% (630,000 coins), subsidy raised to 9.7 so the cap holds; both genesis coinbases regenerated and the mainnet genesis hash re-pinned (2026-10-15)
- [x] Regenerate the mainnet genesis coinbase with the real development fund address and re-pin the genesis hash (2026-10-15)
- [ ] Exchange and mining pool integration (`docs/rpc.md` is the plan)
  - [x] Phase 0: JSON-RPC 2.0 over HTTP on `--rpc-http`, bearer token, same dispatcher as the line protocol; txid to (height, index) table in the store with a layout version; HTTP integration test harness (`crates/node/tests/rpc.rs`)
  - [x] Phase 1: node methods (chain info, blocks at three verbosities, transactions by id and status, submission, mempool, nullifier status, compact blocks, peers, network, uptime, stop, help)
  - [x] Phase 2: `getblocktemplate` with node-built and proved coinbase per payout address (cached 5 s, valid 10 min), `submitblock` by template id or full block, long poll on `longpollid`, `--blocknotify`, `getmininginfo` with a work-per-second estimate; `pow_input` layout documented (`crates/node/tests/mining.rs`)
  - [x] Phase 3: `null-wallet-rpc` daemon (`crates/node/src/walletd.rs`): diversified deposit addresses with labels, watch-only wallets from an exported viewing key (`nulld export-viewing-key`, `nulld create --viewing-key`), `listreceived`/`gettransaction` with per-note txids, asynchronous `sendmany` with persisted operations that lock notes and rebuild on anchor expiry (`crates/node/tests/walletd.rs`)
  - [x] Payment recovery: resume interrupted builds; save transactions and reservations before broadcast; retain pending state on uncertain submission; atomically reopen reorged confirmations; reconcile all retained attempts, including compact scans; serialize rescans and prevent cancellation races (2026-09-22)
  - [x] Integration guides: `docs/guide-exchange.md`, `docs/guide-pool.md`
  - [x] Phase 4: payment disclosure (`getpaymentdisclosure` in the daemon, `verifypaymentdisclosure` in the node) and address ownership by challenge (`createchallenge` in the node, `answerchallenge` in the daemon), `crates/protocol/src/disclosure.rs`
- [x] Local testnet (see README)
- [x] Faucet command, Dockerfile, systemd unit and Tor configuration in `deploy/`
- [ ] Run nulld on the five seed hosts and publish DNS for `seed1`–`seed5.nullnet.sh`
- [ ] Public testnet: run seed nodes and the faucet on public hosts and fill the test seed list
- [x] Reproducible build recipe: pinned toolchain image, `--locked`, fixed `SOURCE_DATE_EPOCH`; compare digests across builders before release
- [x] Supply integrity: exact coinbase credit and single value-creating transaction per block are tested at block level; emission sum tested under the cap;
      document that a fully shielded pool cannot be externally audited

## Desktop wallet (`crates/desktop`)

- [x] Native egui/eframe scaffold embedding node, wallet service, and local authenticated RPC in one process
- [x] Socket-free embedded wallet/node connection alongside the existing remote daemon transport
- [x] Create/restore/unlock/lock, balance, receiving addresses, confirmed send form, activity, node status
- [x] Shared GUI/RPC wallet ownership; drain wallet work before lock/shutdown; own node listener tasks
- [x] Automatic OS-standard data directories and `null.conf`; first-run create/import onboarding and automatic existing-wallet detection (2026-09-23)
- [x] Design system: theme tokens with contrast tests, shared widgets, one module per screen returning effects (2026-09-24)
- [x] Receive QR codes, exact fee quote (`quotepayment`) before confirming, idle auto-lock (`lock_after_minutes`), three-word recovery phrase check, cancel queued payments, received memos (2026-09-25)
- [x] NULL brand: website palette (black and terminal green), vector logo and nav icons, window icon, Linux desktop entry (2026-09-28)
- [x] Desktop mining: switch and thread slider on the Node page, main (index 0) address payout, needs an unlocked wallet, stops on lock, saved in `null.conf`; runtime start/stop in `null_node::miner` (2026-09-28)
- [x] Mining stops within one solve and never blocks the GUI; Linux app installs its own desktop entry so Wayland taskbars show the brand icon (2026-09-28)
- [x] Desktop pinned to the dark theme (a light-mode OS swapped in egui's light text), recovery phrase import as 24 numbered word inputs with paste spreading, icon embedded in the Windows executable; release 0.1.1 (2026-10-17)
- [x] Recovery word grid rebuilt as equal-width cells at exact positions with the number inside each box, shared by import and backup; release 0.1.2 (2026-10-17)
- [x] Mainnet is the default network for every binary and a new desktop configuration; test is opt-in with `--network test`; release 0.1.3 (2026-10-17)
- [x] Mainnet PoW limit eased to `0x200fffff` from height 11 (about 16 solutions per block instead of 8,192), so the seeds reach the block interval; stores from 0.1.3 and earlier resync; release 0.1.4 (2026-10-17)
- [x] Miners drop a template once the best tip moves (node tip watch); a mining wallet is exempt from idle auto-lock (2026-09-28)
- [x] Release archives: `make dist` (Linux glibc 2.28 and Windows via Zig) and a tag-triggered release workflow for Linux, Windows, and macOS (arm64 and x86_64) (2026-09-28)
- [x] Mining waits until the node is caught up: no work for the built-in miner or `getblocktemplate` while syncing, while a peer reports a longer chain, or on mainnet without a peer; a sync that makes no progress for 120 s drops its peer; the desktop Mining card shows "Waiting for sync" with the reason, and `/metrics` has `null_mining_ready` (2026-10-24)
- [x] Release version (`vX.Y.Z`) always visible at the bottom of the desktop sidebar; the release workflow fails on a tag that does not match the workspace version; release 0.1.7 (2026-10-24)
- [x] Debug page: in-memory RPC console for node and wallet methods with method suggestions, command history, JSON or plain arguments, `node.` prefix, truncated large results, cleared on Clear or lock; `stop` from the console shuts down the backend; release 0.1.9 (2026-10-26)
- [x] Log file switch on the Node page (`log_file` in `null.conf`, off by default for privacy), `<network>/debug.log` rotated to `debug.log.1` above 10 MiB at start (2026-10-22)
- [x] Recovery phrase kept sealed in the wallet file (`seed_phrase`, tag 5) and shown again after the passphrase: desktop Backup page, `getseedphrase`, `nulld show-seed`; older files attach theirs once, checked against the spending key (`setseedphrase`, `nulld attach-seed`, Backup page); the debug console refuses both methods (2026-11-05)
- [x] Desktop snapshots built on their own task and calls run concurrently (at most 16), so unlock, lock and console commands no longer queue behind a snapshot stuck on a syncing node; lock cancels the snapshot and drains calls first (2026-11-05)
- [x] Unlocking shows the wallet at once while syncing (its own fields are published before the unlock answers); Enter submits the passphrase on the unlock, create and Backup pages; release 0.1.10 (2026-11-07)
- [x] Incoming connections on by default: the desktop listens on `0.0.0.0:19000` (another port if taken) and maps it on the router; Node page switches for both (`incoming`, `port_mapping` in `null.conf`, applied at restart), reachability status from `getnetworkinfo`, manual forwarding instructions when the router refuses; off behind a proxy; `--no-incoming` for one launch; release 0.1.11 (2026-11-08)
- [ ] Node answers read-only requests (status, block, hash) without waiting behind block imports in its event loop; wallet scanning off the async worker threads
- [ ] Measure commit cost on Windows (redb fsync per block for chain and wallet) and consider batching wallet commits during catch-up
- [ ] Installers and signing: macOS .app bundle and notarization, Windows installer with the exe icon and Authenticode signing, Linux AppImage
- [x] Activity as one list with local dates and times, All/Sent/Received/Mined filters, change hidden by default, search, and pages of 20; mined rewards dated by their paying block; release 0.1.5 (2026-10-19)
- [ ] Transaction detail view (`gettransaction`), file pickers, viewing-key export and rescan from the GUI
- [ ] Push-driven UI updates, accessibility, native platform tests and signed packages
- [ ] Desktop security review, including toolkit copies of secrets and shared node/wallet process

## Atomic swaps

Decision of 2026-11-04: follow the Monero-style scriptless approach. Every
NULL movement, including swap funding, settlement and recovery, must stay
fully shielded. No transparent addresses, unshielded outputs, public swap
amounts or exits from the shielded pool for DEX compatibility. This
supersedes the fixed-HTLC plan of 2026-10-30; see `docs/decisions.md` and
`docs/future.md`.

- [x] Choose shielded-only, Monero-style swaps; reject the public HTLC / ZHTLC hop (2026-11-04)
- [x] Document the reference protocol, recovery limits and proposed NULL adaptation with primary sources in [docs/atomic-swaps.md](docs/atomic-swaps.md) (2026-11-04)
- [ ] Specify a NULL–BTC or NULL–LTC protocol with joint control of a shielded note, adaptor signatures, and timelocks on the counterparty chain
- [ ] Validate whether the complete protocol can use existing consensus and ordinary transaction shapes; do not assume that a consensus change is unnecessary
- [ ] Builder takes `ask` + `fvk` (also listed in Phase 2)
- [ ] Select audited primitives for joint spend authority and secp256k1–Pallas discrete-log equality proofs; validate RedPallas compatibility
- [ ] Define swap-specific viewing-key disclosure and payment verification without sharing the user's wallet viewing key
- [ ] Specify and test success, refund, cancellation, peer dropout, restart, reorg and anchor-expiry handling; every NULL path stays shielded
- [ ] Review privacy against public observers, counterparties and network observers, including order metadata and timing correlation
- [ ] Prototype on testnet and obtain independent cryptographic and protocol review before mainnet use
- [ ] Evaluate a BasicSwap-style integration and liquidity-provider interest; support a DEX only if it can preserve NULL's shielded-only policy

## Post-quantum

Research notes of 2026-12-09, not yet a decision: see
[docs/post-quantum.md](docs/post-quantum.md). The main risks today are
"harvest now, decrypt later" on published addresses and on P2P traffic;
proof forgery and inflation need a quantum computer that does not exist yet.

- [ ] Read ZIP 2005 (Orchard Quantum Recoverability) and ZIP 326 (Ironwood) in full; check their mainnet status and whether NULL's Poseidon note commitment changes the derivation
- [ ] Step 1, no consensus change: hybrid X25519 + ML-KEM-768 Noise handshake for P2P, negotiated in the version handshake (check `snow` `hfs` mode, which may be pre-standard Kyber)
- [ ] Step 1: confirm Caddy in front of `light.nullnet.sh` negotiates `X25519MLKEM768`
- [ ] Step 2, hard fork: quantum-recoverable note randomness following ZIP 2005, for new notes; ship early while most supply is new
- [ ] Step 2: per-pool value accounting (like ZIP 209) so a later migration has a checkable supply total
- [ ] Step 2: wallets keep the seed / `sk` needed for recovery; document recovery for watch-only daemons and the offline dev-fund key
- [ ] Step 3: explicit pool / note-type field so a post-quantum pool can sit beside the current one
- [ ] Step 4: research a hash-based proof system (STARK/FRI), in-proof value balance and spend authority, hybrid ML-KEM note encryption; measure transaction size and light-wallet cost
- [ ] Wallet guidance: a fresh diversified address per payer, because known addresses are readable after a quantum attack
- [ ] Add the quantum findings to `docs/threat-model.md` once the plan is decided, and record the decision in `docs/decisions.md`

## Cross-platform

- [x] Shared per-user data directory for `nulld`, `null-wallet-rpc`, and desktop on Linux, macOS, and Windows; `nulld run --in-memory` (2026-09-24)
- [x] Graceful stop on SIGTERM and Windows console events; `--blocknotify` through the platform shell; CI on all three OSes (2026-09-24)
- [ ] Explicit owner-only ACLs for token, config, and wallet files on Windows (currently inherited from the profile directory)
- [ ] Default `--wallet` and node token for the remaining `nulld` wallet subcommands (`create`, `balance`, `send`, `faucet`, ...)
- [ ] Windows service and macOS launchd examples alongside the systemd unit in `deploy/`

## Open questions

- Equihash `(n, k)` parameters: to be chosen by benchmark, see Phase 4. `POW_SOLUTION_LEN` is provisionally sized for `(192, 7)`.
