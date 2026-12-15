# Build the BSC contracts

The Solidity sources are deployed on BNB Smart Chain testnet. Addresses, and what each contract does, are in [README.md](README.md) and [deployments/bsc-testnet.json](deployments/bsc-testnet.json). A local Anvil run is a different set of addresses. Do not paste Anvil addresses into `backend/src/programs.js` or `backend/ca.txt`.

`program/` stays the Rust reference for the rotation gates and for registers above 8 qubits.

## What each contract is

| Contract | Source | Replaces |
| --- | --- | --- |
| `NexqAccount` | `src/account/NexqAccount.sol` | The ERC-4337 account. ML-DSA-44 (`0x71`) or SLH-DSA-SHA2-128s (`0x72`). Stores `keccak256` of the public key. No ECDSA owner. |
| `NexqAccountFactory` | `src/account/NexqAccountFactory.sol` | CREATE2 factory. Only the EntryPoint sender creator can deploy. |
| `QProof` | `src/qproof/QProof.sol` | Solana `qproof`. Job id, source, backend, circuit hash, result hash, shots. |
| `QEntropy` | `src/qentropy/QEntropy.sol` | Solana `qentropy`. Commit-reveal mixed with the commit-block hash and a QPU receipt. |
| `QSim` | `src/qsim/QSim.sol` | Solana `qsim` for H, X, Y, Z, S, Sdg, T, Tdg, Sx, CX, CZ, SWAP, CCX, up to 8 qubits. |
| `NexqToken` | `src/token/NexqToken.sol` | BEP-20, 6 decimals, 1,000,000,000 tokens, minted once. |

Signature bytes match the [BNB Chain wallet demo](https://github.com/bnb-chain/erc4337-pqc-wallet-demo): `publicKey || signature`, and the precompile is called with `publicKey || userOpHash || signature`. ML-DSA-44 is 1,312 + 2,420 bytes. SLH-DSA-SHA2-128s is 32 + 7,856 bytes.

A user operation's `callData` is `execute(address,uint256,bytes)` or `executeBatch(address[],uint256[],bytes[])`.

## Step 1. Toolchain

Foundry 1.10.1, Solidity 0.8.28 (Foundry downloads that compiler).

```bash
curl -L https://foundry.paradigm.xyz | bash
export PATH="$PATH:$HOME/.foundry/bin"
foundryup
forge --version
```

## Step 2. Test library

This workspace is not a git repo, so `forge install` cannot add a submodule. Clone forge-std instead.

```bash
cd contracts
mkdir -p lib
git clone --depth 1 https://github.com/foundry-rs/forge-std lib/forge-std
```

## Step 3. Compile

```bash
cd contracts
forge build
```

`via_ir` is on. The first compile downloads solc 0.8.28.

## Step 4. Test

```bash
cd contracts
forge test
```

The tests etch a stand-in at `0x71` and `0x72` that returns 1 or 0. That is not ML-DSA. It only checks that the account packs the call the way the precompile expects, and that a return word other than 1 is rejected.

`QSim` hashes are checked against SHA-256 of the same byte layout as `solana-qsim`. Hadamard and the Bell state use the same Q1.30 constants as the Rust crate (`FRAC_1_SQRT_2 = 759250125`).

Rotation opcodes (`0x10`–`0x14` and `0x23`) hash, and `probabilities` reverts with `RotationNotPorted`. Those gates still need the Rust cosine series.

## Step 5. Local deploy

Anvil chain id is 31337. The script deploys a `LocalEntryPoint` that only exposes `senderCreator`. It is not ERC-4337. Use it to prove the bytecode deploys. Do not point a wallet at it.

```bash
anvil
# second shell
cd contracts
export PRIVATE_KEY=0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
forge script script/Deploy.s.sol --tc Deploy --rpc-url http://127.0.0.1:8545 --broadcast
```

The Anvil key above is the public default account. It is not a BSC key.

## Step 6. BSC testnet

The current addresses are already in `deployments/bsc-testnet.json`. The steps below are how that broadcast was made, and how to deploy again. A new broadcast produces new addresses.

Public testnet support for precompiles `0x71` and `0x72` is aimed at about January 2027. No mainnet date is set. Until a BSC testnet node actually runs those precompiles, a deployed account cannot validate a real ML-DSA signature there. The rest of the set does not call them.

1. Get testnet BNB from the [faucet](https://www.bnbchain.org/en/testnet-faucet).
2. The script uses the canonical EntryPoint v0.7 (`0x0000000071727De22E5E9d8BAf0edAc6f37da032`) and its sender creator unless `ENTRY_POINT` and `SENDER_CREATOR` are set. It does not deploy an EntryPoint on chain id 97.
3. Broadcast:

```bash
export PRIVATE_KEY=0x...          # a funded testnet key, never commit it
export ENTRY_POINT=0x...          # optional; defaults to EntryPoint v0.7
export AUTHORITY=0x...            # may be omitted; defaults to the deployer
export RELAYER=0x...
export MIN_STAKE=1000000          # 1 NEXQ, 6 decimals
forge script script/Deploy.s.sol --tc Deploy \
  --rpc-url https://bsc-testnet.publicnode.com \
  --broadcast \
  --verify
```

4. Read the printed addresses on testnet.bscscan.com. Only then put the token address in `backend/ca.txt` and the contract addresses in `backend/src/programs.js`. Leave them null until that check.

## Still not this build

- Rotation gates and 9–11 qubit simulation. `program/solana-qsim` remains the reference.
- A bundler whose user-operation size limit fits a 2.4 KB ML-DSA signature, or 7.9 KB for SLH-DSA.
- The browser signer and the relayer that submits QPU jobs.
- The ID site, which is still the Solana bundle.
- Putting any address from Anvil into the live site.
