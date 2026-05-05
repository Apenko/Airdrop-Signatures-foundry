# Merkle Airdrop

A secure, gas-efficient token airdrop system built in Solidity using Merkle proofs and EIP-712 typed data signatures. Only whitelisted addresses can claim tokens, and every claim requires a valid cryptographic signature — meaning a third party can pay gas on behalf of the claimant without being able to steal funds.

---

## How It Works

1. A whitelist of eligible addresses and amounts is compiled off-chain
2. A Merkle tree is generated from the whitelist using the Murky library
3. The Merkle root is stored on-chain inside `MerkleAirdrop.sol`
4. To claim, a user signs an EIP-712 typed message off-chain
5. Anyone (a gas payer) can submit the claim on-chain with the user's proof and signature
6. The contract verifies the Merkle proof and ECDSA signature before transferring tokens

This design separates the **right to claim** (proven by Merkle proof) from the **act of claiming** (which anyone can execute), enabling gasless airdrops for whitelisted users.

---

## Contracts

### `MerkleAirdrop.sol`
The core airdrop contract. Inherits OpenZeppelin's `EIP712` for typed data hashing.

- Stores the Merkle root and airdrop token on deployment
- Tracks claimed addresses via a mapping to prevent double claims
- Verifies the caller's Merkle proof against the stored root
- Verifies the EIP-712 signature using `ECDSA.tryRecover`
- Transfers tokens using `SafeERC20` on successful verification

**Key errors:**
- `MerkleAirdrop__InvalidProof` — address not in whitelist or wrong amount
- `MerkleAirdrop__AlreadyClaimed` — address has already claimed
- `MerkleAirdrop__InvalidSignature` — signature doesn't match the claimant

### `BagelToken.sol`
A simple ERC-20 token (`BT`) used as the airdrop token. Owner-controlled minting via `onlyOwner`.

---

## Scripts

### `GenerateInput.s.sol`
Generates the Merkle tree input JSON file from a hardcoded whitelist of 4 addresses, each eligible to claim 25 BT tokens.

```bash
forge script script/GenerateInput.s.sol
```

Output: `/script/target/input.json`

### `MakeMerkle.s.sol`
Reads the input JSON, builds the Merkle tree using the Murky library, and outputs each leaf's proof, root, and inputs.

```bash
forge script script/MakeMerkle.s.sol
```

Output: `/script/target/output.json`

### `DeployMerkleAirdrop.s.sol`
Deploys `BagelToken` and `MerkleAirdrop`, mints the total airdrop supply, and transfers it to the airdrop contract.

```bash
forge script script/DeployMerkleAirdrop.s.sol --rpc-url <RPC_URL> --broadcast
```

### `ClaimAirdrop.s.sol`
Submits a claim on-chain using a pre-signed EIP-712 signature. Splits the raw signature into `v`, `r`, `s` components using inline assembly before calling `claim()`.

```bash
forge script script/ClaimAirdrop.s.sol --rpc-url <RPC_URL> --broadcast
```

---

## Tests

### `MerkleAirdropTest.t.sol`

- Uses `makeAddrAndKey` to generate a test user with a known private key
- Signs the EIP-712 digest using `vm.sign`
- Simulates a separate `gasPayer` address submitting the claim via `vm.prank`
- Asserts the user's token balance increases by exactly the claimed amount
- Supports both standard EVM chains and zkSync via `ZkSyncChainChecker`

```bash
forge test
```

```bash
forge test -vvv
```

---

## Key Concepts Demonstrated

- **Merkle proofs** — efficient whitelist verification without storing all addresses on-chain
- **EIP-712 typed data signing** — structured, human-readable off-chain signatures
- **ECDSA signature verification** — recovering the signer from `v`, `r`, `s` components
- **Signature splitting via assembly** — extracting `v`, `r`, `s` from raw bytes
- **Gasless claiming pattern** — separating signer from transaction sender
- **Double-claim prevention** — mapping-based claimed state tracking
- **SafeERC20** — safe token transfers handling non-standard ERC-20 behaviour

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Solidity `^0.8.24` | Smart contract language |
| Foundry | Build, test, deploy |
| OpenZeppelin | EIP712, ECDSA, MerkleProof, SafeERC20 |
| Murky | Off-chain Merkle tree generation |
| foundry-devops | Latest deployment lookup, zkSync checker |

---

## Project Structure

```
├── src/
│   ├── MerkleAirdrop.sol       # Core airdrop contract
│   └── BagelToken.sol          # ERC-20 airdrop token
├── script/
│   ├── GenerateInput.s.sol     # Whitelist → input JSON
│   ├── MakeMerkle.s.sol        # input JSON → Merkle tree output JSON
│   ├── DeployMerkleAirdrop.s.sol
│   ├── ClaimAirdrop.s.sol
│   └── target/
│       ├── input.json
│       └── output.json
└── test/
    └── MerkleAirdropTest.t.sol
```

---

## Author

**Ezenwanne Ikechukwu Solomon (Apenko)**
- GitHub: [github.com/Apenko](https://github.com/Apenko)
- X: [@Apenko2](https://x.com/Apenko2)
- LinkedIn: [linkedin.com/in/ikechukwu-ezenwanne-880a80345](https://linkedin.com/in/ikechukwu-ezenwanne-880a80345)

Built as part of the [Cyfrin Updraft](https://updraft.cyfrin.io) Advanced Foundry.