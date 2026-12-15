# nexq contracts

Solidity for [nexq](https://nexq.pro) on BNB Smart Chain. Post-quantum ERC-4337 accounts, receipts for quantum-processor jobs, commit-reveal randomness bound to those receipts, a fixed-point scorer for Clifford+T circuits, the `$NEXQ` token, `.quantum` / `.pqc` names, and a testnet drip.

The account stores a hash of an ML-DSA-44 or SLH-DSA-SHA2-128s public key and asks the BEP-736 precompiles to check the signature. A bundler can submit the user operation. The precompile is what can move the account’s funds. Receipts store hashes, so the circuit and the shot record stay off chain. The scorer recomputes those hashes and, for the gates it can run, scores the counts.

Experimental. **BNB Smart Chain testnet only. Not audited.**

The Rust crate in [`program/`](../program) remains the reference for rotation gates and for registers above 8 qubits. It is the earlier Solana checker, not a BSC contract.

## Status

| | |
| --- | --- |
| Chain | BNB Smart Chain testnet, chain id 97 |
| RPC | `https://bsc-testnet.publicnode.com` |
| Explorer | [testnet.bscscan.com](https://testnet.bscscan.com) |
| This deploy | [deployments/bsc-testnet.json](deployments/bsc-testnet.json) |
| Compiler | Solidity 0.8.28, Cancun, optimizer 200 runs, `via_ir` |
| Precompiles `0x71` and `0x72` | Specified by BEP-736. No code on the public testnet RPC yet, so a deployed account cannot yet accept a real ML-DSA or SLH-DSA signature there |

An Anvil deploy (chain id 31337) is a different set of addresses. Leave it out of the backend and the docs.

## Addresses

Canonical ERC-4337 infrastructure, already on the testnet, plus the contracts from `script/Deploy.s.sol`.

| Contract | Address | Role |
| --- | --- | --- |
| EntryPoint v0.7 | [`0x0000000071727De22E5E9d8BAf0edAc6f37da032`](https://testnet.bscscan.com/address/0x0000000071727De22E5E9d8BAf0edAc6f37da032) | Canonical entry point. The account accepts calls only from this address |
| Sender creator | [`0xEFC2c1444eBCC4Db75e7613d20C6a62fF67A167C`](https://testnet.bscscan.com/address/0xEFC2c1444eBCC4Db75e7613d20C6a62fF67A167C) | The only caller allowed to deploy an account. v0.7 keeps `senderCreator()` internal, so the factory stores this address |
| `NexqAccountFactory` | [`0x44db53C69356201867B36DCF46d6C925AB012945`](https://testnet.bscscan.com/address/0x44db53C69356201867B36DCF46d6C925AB012945) | CREATE2 factory. The account address is fixed by the algorithm, the key hash, and a salt |
| `QProof` | [`0xa8Ce258FBf6B14115fAd9719A860868e207952d5`](https://testnet.bscscan.com/address/0xa8Ce258FBf6B14115fAd9719A860868e207952d5) | Job receipts |
| `QEntropy` | [`0xd9A45426266B91Aa23dD20e6c4B012c733e84AF1`](https://testnet.bscscan.com/address/0xd9A45426266B91Aa23dD20e6c4B012c733e84AF1) | Commit-reveal randomness |
| `QSim` | [`0x90946cd651F23638d2AE46C5FFBc195d31bec269`](https://testnet.bscscan.com/address/0x90946cd651F23638d2AE46C5FFBc195d31bec269) | Circuit hash, counts hash, and the Clifford+T score |
| `NexqToken` | [`0x4c3a82133BB587Ee179060eA9dc0b379639AAF1D`](https://testnet.bscscan.com/address/0x4c3a82133BB587Ee179060eA9dc0b379639AAF1D) | `$NEXQ`, BEP-20, 6 decimals, fixed supply |
| `QuantumNames` | [`0x72ea323E26269373aA1d751657429499F5A1d607`](https://testnet.bscscan.com/address/0x72ea323E26269373aA1d751657429499F5A1d607) | `.quantum` and `.pqc`, 1 NEXQ |
| `NexqDrip` | [`0xdb872F31454BD17B058272844743B3047EC53DEc`](https://testnet.bscscan.com/address/0xdb872F31454BD17B058272844743B3047EC53DEc) | One claim of 10 NEXQ per address |
| Deploy admin | [`0x984aE172B6761DD0e78B4B33D6704F99983B6e5e`](https://testnet.bscscan.com/address/0x984aE172B6761DD0e78B4B33D6704F99983B6e5e) | Admin and, on this broadcast, the token treasury and the receipt relayer |

Deploy parameters on this broadcast: name price `1_000_000` (1 NEXQ), entropy bond `1_000_000`, drip `10_000_000` (10 NEXQ), drip funding `10_000` NEXQ. The name price can be changed later. The bond and the drip amount are fixed in the bytecode.

| Precompile | Algorithm | Address | Gas |
| --- | --- | --- | --- |
| `MLDSA44VERIFY` | ML-DSA-44, FIPS 204 | `0x0000000000000000000000000000000000000071` | 10,000 |
| `SLHDSASHA2128SVERIFY` | SLH-DSA-SHA2-128s, FIPS 205 | `0x0000000000000000000000000000000000000072` | 60,000 |

Packing matches the [BNB Chain wallet demo](https://github.com/bnb-chain/erc4337-pqc-wallet-demo): the precompile input is `publicKey ‖ message ‖ signature`, and a returned word of `1` is the only accept. Public testnet availability of these precompiles is aimed at about January 2027. No mainnet date is set.

## How a call moves

```mermaid
flowchart LR
  key["ML-DSA-44 or SLH-DSA key"] --> op["User operation"]
  op --> bundler["Bundler"]
  bundler --> ep["EntryPoint v0.7"]
  ep --> factory["NexqAccountFactory"]
  ep --> account["NexqAccount"]
  account --> pc["Precompile 0x71 or 0x72"]
  relayer["Relayer"] --> proof["QProof"]
  proof --> entropy["QEntropy"]
  proof --> sim["QSim"]
  token["NEXQ"] --> entropy
  token --> names["QuantumNames"]
  token --> drip["NexqDrip"]
```

The factory runs only on the first user operation, through the EntryPoint’s sender creator. After that the EntryPoint calls `validateUserOp`, then `execute` or `executeBatch`.

`QProof` is the shared record. `QEntropy` will commit only against a receipt whose source is `Qpu`. `QSim` will score a job only when the circuit bytes and the counts hash to that receipt.

## Accounts

`NexqAccount` is an ERC-4337 account. The owner is a post-quantum key. There is no ECDSA owner.

The constructor freezes three values: the EntryPoint, the algorithm, and `keccak256` of the public key. The full key travels with the signature, so the account does not store 1,312 bytes of ML-DSA key material.

| Algorithm | `PQAlgorithm` | Public key | Signature | User-operation signature |
| --- | --- | --- | --- | --- |
| ML-DSA-44 | `0` | 1,312 bytes | 2,420 bytes | 3,732 bytes, `publicKey ‖ signature` |
| SLH-DSA-SHA2-128s | `1` | 32 bytes | 7,856 bytes | 7,888 bytes, `publicKey ‖ signature` |

`validateUserOp` is callable only by the EntryPoint. It returns `0` when the key hash matches and the precompile returns `1`. It returns `1` (`SIG_VALIDATION_FAILED`) when the blob has the wrong length, the key hash differs, or the precompile does not return a word of `1`. On success it also forwards `missingAccountFunds` to the EntryPoint.

A user operation’s `callData` is one of:

- `execute(address target, uint256 value, bytes data)` — empty `data` sends BNB
- `executeBatch(address[] targets, uint256[] values, bytes[] datas)`

Both are EntryPoint-only. A failed inner call is bubbled, so the account does not swallow a revert.

`NexqAccountFactory.createAccount` is callable only by `senderCreator`. The CREATE2 salt is the caller’s salt, so `getAddress(algorithm, ownerKeyHash, salt)` is the counterfactual address before the first operation. `initCode` returns the `initCode` blob for that first operation: `factory ‖ createAccount(...)`. A second call for an address that already has code returns the existing account.

Admin on the factory can recover BNB or tokens sent to the factory. It has no path into an account.

## Receipts

`QProof` stores one receipt per `jobId`. The circuit and the counts stay off chain. The same fields as the earlier Solana program are here, with `blockNumber` in place of a slot.

```solidity
struct Receipt {
    bytes32 jobId;
    JobSource source;   // LocalSimulator, CloudEmulator, Qpu
    string backend;     // 1 to 32 bytes
    bytes32 circuitHash;
    bytes32 resultHash;
    uint32 shots;       // must be non-zero
    address relayer;
    uint64 index;
    uint64 blockNumber;
    uint64 timestamp;
}
```

`recordJob` is the relayer’s function. A second write for the same `jobId` reverts. `setRelayer` is the admin’s. `script/Record.s.sol` submits one receipt from `contracts/.env` so the key does not have to sit on the command line.

The `source` field is whatever the relayer writes. A later contract can require `Qpu`, and `QEntropy` does, but the receipt itself is the relayer’s statement.

## Randomness

`QEntropy` is commit-reveal. The value mixes three things that the provider cannot choose together: a seed committed up front, the hash of the commit block, and the result hash of a QPU receipt named in that same commit.

1. A provider stakes `$NEXQ`. The stake has to reach `minStake` (1 NEXQ on this deploy) before `active` is set. Unstaking cannot touch the amount locked on an open commit.
2. A requester calls `request(shots)` and attaches a BNB fee. `shots` must be non-zero. `cancel` returns the fee while the request is still open.
3. `commit(id, commitment, jobId)` locks one `minStake` bond. The receipt must already exist, its source must be `Qpu`, and `receipt.shots` must equal the request. `commitment` is `keccak256(seed)` and must be non-zero. One bond cannot cover two open commits.
4. `reveal(id, seed)` is the provider, after the commit block and within 256 blocks. The seed must open the commitment. `blockhash(commitBlock)` must still be available. The receipt’s `blockNumber` must be at most the commit block, so a receipt published later cannot be swapped onto a commitment that already named its job. The value is `keccak256(seed ‖ blockhash(commitBlock) ‖ receipt.resultHash)`. The bond unlocks and the BNB fee is paid to the provider.
5. After the window, `slash` sends that request’s bond to the requester and returns the fee. Other requests from the same provider keep their own bonds.

A BNB payout is attempted with a 10,000 gas stipend. A receiver that reverts does not block slash or cancel: the amount becomes `claimable` and `withdraw` pulls it. `adminRedirect` can move a stuck claim to another address.

`adminRelease` returns an open or committed request to its requester and unlocks a committed bond. It does not slash. It is the path for a request whose users can no longer finish it.

Recovery cannot take reserved fees, claimable BNB, or staked `$NEXQ`. Those balances override `_reservedBnb` and `_reservedToken`.

## Scorer

`QSim` does two different jobs.

`checkReceipt` and the hash helpers recompute the circuit hash and the counts hash and compare them, plus the shot total, with the receipt. A different circuit reverts `CircuitMismatch`. Different counts or a different shot total revert `ResultMismatch`.

`simulate` and `probabilities` run the gates. `simulateReceipt` does both: the hashes have to match the receipt, then the score is stored in `Scored`.

The state is an array of Q1.30 complex amplitudes (`1 << 30` is 1), starting from `|0…0⟩`. A probability is the sum of squares, which lands in Q60 (`1 << 60` is probability 1). Hadamard uses the same constant as the Rust crate, `FRAC_1_SQRT_2 = 759250125`. Products round by adding `1 << 29` before the shift.

`ScoreLib` then reports Hellinger fidelity, total variation distance, and linear cross-entropy benchmarking, in parts per million. `1_000_000` ppm is a perfect match. Counts must be strictly increasing in `outcome`, inside the register, and must contain at least one shot. Fidelity and total variation use an integer square root with the same Newton start as `solana-qsim`.

A Bell pair (`H` on qubit 0, `CX` from 0 to 1, bytes `0000200001`) puts equal Q60 mass on `00` and `11`. Ideal counts on those two outcomes score fidelity `1_000_000`, total variation `0`, linear XEB `1_000_000`.

Simulation accepts 1 to 8 qubits, which is 256 amplitudes. The hash function accepts 1 to 11, so a larger Clifford circuit can still be pinned to a receipt. Above 8 qubits, `probabilities` reverts `TooManyQubits`.

This is a classical simulator. It checks that these counts belong to this circuit and this receipt, and it reports how close they are to the ideal distribution. A laptop can recompute anything it can score.

## Token, names, and the drip

`NexqToken` is a BEP-20. Name `nexq`, symbol `NEXQ`, 6 decimals. The constructor mints `1_000_000_000 * 10^6` once, to `treasury`, and that is the whole supply. There is no second mint. Holders can `burn` their own balance. `transferFrom` treats `type(uint256).max` as an unlimited allowance and leaves it in place. Admin can recover tokens or BNB that were sent to the token contract. Holder balances are ordinary storage, and recovery only moves the contract’s own token balance.

`QuantumNames` sells two labels: `quantum` and `pqc`. A label is 1 to 32 characters, lowercase `a-z`, digits, and `-`, and it cannot start or end with `-`. The registrant (`msg.sender`) becomes `ownerOf`. A non-zero price is pulled in `$NEXQ` and forwarded to `admin` in the same call. A price of `0` is a free registration. The owner can `transfer` the id. On this deploy the price is 1 NEXQ. Registering a name records the name. Spending from the post-quantum account still goes through the EntryPoint and the precompile.

`NexqDrip` pays `amount` of `$NEXQ` once per address, from its own balance. The deploy script funds it. The drip is not a mint, and it is not a sale. When the balance drops below one claim, `claim` reverts `Empty`.

## Admin

`Admin` is the shared base. Transfer is two-step: `transferAdmin` names a `pendingAdmin`, and that address must call `acceptAdmin`. A typo in the new address does not drop the role.

`recoverBnb` and `recoverToken` move the contract’s own surplus. Children that hold user funds override the reserved amounts, and a recovery that would cross that line reverts `ReservedFunds`. Both recovery paths are non-reentrant.

| Contract | What admin can change | What stays put |
| --- | --- | --- |
| Factory | Stray BNB and tokens on the factory | Accounts, their keys, their balances |
| `QProof` | The relayer. Stray BNB and tokens | A receipt once it is written |
| `QEntropy` | `adminRelease`, `adminRedirect` of a failed payout, surplus above reserved fees and stake | Open bonds, reserved fees, staked `$NEXQ` |
| `QSim` | Stray BNB and tokens | The score is computed, not stored as a balance |
| `NexqToken` | Stray BNB and tokens sent to the contract | Holder balances. Supply only falls through `burn` |
| `QuantumNames` | The price. Stray BNB and tokens | A registered name, until its owner transfers it |
| `NexqDrip` | Stray BNB and tokens | Who has already claimed. The claim size |

## Circuit bytes

The byte layout is the `solana-qsim` layout: one opcode, then qubit indexes, then little-endian `u32` turns where the gate has an angle. `2^32` turns is one full turn, `2π`.

The circuit hash starts at 32 zero bytes. Each gate updates it as `sha256(previous ‖ gate bytes)`. `circuitHash` walks every gate, including rotations, and reverts on a truncated gate, an unknown opcode, a qubit past the register, or a repeated qubit.

The counts hash is `sha256` of the canonical text: one line per outcome, `bits:count`, most-significant qubit first (qubit 0 is the rightmost bit, Qiskit order), lines joined by `\n`. Outcomes are the caller’s order. `ScoreLib` requires that order to be strictly increasing.

| Opcode | Gate | Layout | `probabilities` |
| --- | --- | --- | --- |
| `0x00` | H | opcode, qubit | runs |
| `0x01` | X | opcode, qubit | runs |
| `0x02` | Y | opcode, qubit | runs |
| `0x03` | Z | opcode, qubit | runs |
| `0x04` | S | opcode, qubit | runs |
| `0x05` | S† | opcode, qubit | runs |
| `0x06` | T | opcode, qubit | runs |
| `0x07` | T† | opcode, qubit | runs |
| `0x08` | √X | opcode, qubit | runs |
| `0x10` | RX | opcode, qubit, `u32` turns | hashes, then `RotationNotPorted` |
| `0x11` | RY | opcode, qubit, `u32` turns | hashes, then `RotationNotPorted` |
| `0x12` | RZ | opcode, qubit, `u32` turns | hashes, then `RotationNotPorted` |
| `0x13` | P | opcode, qubit, `u32` turns | hashes, then `RotationNotPorted` |
| `0x14` | U | opcode, qubit, three `u32` turns | hashes, then `RotationNotPorted` |
| `0x20` | CX | opcode, control, target | runs |
| `0x21` | CZ | opcode, qubit, qubit | runs |
| `0x22` | SWAP | opcode, qubit, qubit | runs |
| `0x23` | CP | opcode, qubit, qubit, `u32` turns | hashes, then `RotationNotPorted` |
| `0x30` | CCX | opcode, control, control, target | runs |

Rotation opcodes are refused because the fixed-point cosine series is still in the Rust crate. Their bytes remain part of the hash, so a receipt can pin a circuit that this contract cannot yet score.

## Build and test

Foundry. The first build downloads solc 0.8.28. This tree does not vendor `forge-std`; clone it once.

```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup

cd contracts
mkdir -p lib
git clone --depth 1 https://github.com/foundry-rs/forge-std lib/forge-std

forge build
forge test
```

`lib/`, `out/`, `cache/`, `broadcast/`, and `.env` are gitignored.

The account tests etch a stand-in at `0x71` and `0x72` that returns a word of `1` or `0`. That stand-in is a length and packing check. It is not ML-DSA. The suite covers:

- the key hash, a short signature, a foreign key, a precompile that returns `0`, EntryPoint-only validation and execution, the prefund, CREATE2 prediction, and the SLH-DSA account calling `0x72`
- relayer-only receipts, duplicate `jobId`s, empty backends, zero shots, two-step admin transfer, and surplus recovery
- fixed supply, burn, allowances, and recovery that leaves holder balances in place
- commit, reveal, the block-and-receipt mix, a receipt that arrives too late, an emulator receipt, slash of one bond, a stake that cannot cover two commits, cancel, `adminRelease`, and a rejected BNB payout
- SHA-256 of the Bell circuit and of the counts text, the X gate, Hadamard, a perfect Bell score, a rotation that hashes and then reverts, and `simulateReceipt` rejecting a different circuit
- a paid name registration, a second registration, a bad label, and a drip that pays once

`forge test -vv` prints the traces. The longer deploy notes, including the public Anvil account and a fresh testnet broadcast, are in [BUILD.md](BUILD.md).

## Deploy

`script/Deploy.s.sol` deploys the factory, `QProof`, `NexqToken`, `QEntropy`, `QSim`, `QuantumNames`, and `NexqDrip`, funds the drip, and prints the addresses. It does not write them into the backend.

On chain id 97 the script uses the canonical EntryPoint and sender creator above unless `ENTRY_POINT` and `SENDER_CREATOR` are set. On chain id 31337 it deploys `LocalEntryPoint`, which only exposes `senderCreator`. That stand-in is there so the bytecode can be broadcast locally. It is not ERC-4337, and a wallet should not point at it.

```bash
# chain id 97. The key stays in contracts/.env. See BUILD.md for the full environment.
forge script script/Deploy.s.sol --tc Deploy \
  --rpc-url https://bsc-testnet.publicnode.com \
  --broadcast
```

Environment the script reads: `PRIVATE_KEY` or `DEPLOYER_PRIVATE_KEY`, and optionally `AUTHORITY` (token treasury), `RELAYER`, `MIN_STAKE`, `NAME_PRICE`, `DRIP_AMOUNT`, `DRIP_FUND`, `ENTRY_POINT`, `SENDER_CREATOR`. A new broadcast produces new addresses. The ones in `deployments/bsc-testnet.json` are the broadcast already confirmed by code size and by `totalSupply`.

`script/Record.s.sol` reads `QPROOF`, `JOB_ID`, `JOB_SOURCE`, `JOB_BACKEND`, `CIRCUIT_HASH`, `RESULT_HASH`, and `JOB_SHOTS` from the same `.env`.

## Limits

- The public testnet RPC does not yet serve precompiles `0x71` and `0x72`. Account deployment and the other contracts do not need them. Signature validation does.
- A bundler has to accept a user operation whose signature is 3.7 KB for ML-DSA-44 or 7.9 KB for SLH-DSA-SHA2-128s. Fitting that into a bundler’s size limit is separate work.
- The relayer chooses `source`, `backend`, and both hashes. Contracts downstream of `QProof` see that record.
- Rotation gates and registers of 9 to 11 qubits are hashed here and simulated in [`program/solana-qsim`](../program).
- The browser signer, the relayer that talks to a QPU, and the ID site are outside this directory.
- No audit. No mainnet deploy.

## Layout

```
src/account/       NexqAccount, NexqAccountFactory
src/admin/         Admin
src/interfaces/    packed user operation and EntryPoint
src/names/         QuantumNames
src/pq/            Precompile addresses, lengths, and the staticcall
src/qentropy/      QEntropy
src/qproof/        QProof
src/qsim/          QSim, CircuitLib, ScoreLib
src/token/         NexqToken, NexqDrip
script/            Deploy.s.sol, Record.s.sol
test/              Foundry tests
deployments/       bsc-testnet.json
```

## License

MIT. Each source file carries `SPDX-License-Identifier: MIT`.
