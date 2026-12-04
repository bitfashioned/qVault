# qVault

Post quantum fallback vault architecture for EVM wallets, built by [BitFashioned](https://bitfashioned.com).

qVault pairs standard ECDSA wallets with hash based Winternitz One Time Signatures (W-OTS+) derived from our Sleeve research. Everyday transactions under a configured rate limit keep normal EVM UX, while high value withdrawals and owner recovery require a quantum safe W-OTS+ signature.

> **Repository status:** This repository documents the architecture and engineering work behind qVault. The web demo is currently offline and the implementation repositories (`sleeve-evm` and `qvault-network`) are private. If you are evaluating quantum fallback custody or EVM precompile designs, [book a technical walkthrough](https://bitfashioned.com/pqc-readiness).

## How it works

Standard EVM wallets rely entirely on secp256k1 ECDSA keys. Once a wallet signs a transaction, its public key is visible onchain. qVault adds a hash based fallback layer without forcing users off existing EVM tooling:

```text
Normal spend (<= period limit)
  ECDSA owner ──> SleeveVault.withdraw() ──> Transfer

Over limit spend or ECDSA key compromise
  W-OTS+ signature + next pubkey/seed
        │
        ▼
  Registry / SleeveVault
        │
        ├──> OptimizedWOTSVerifier.sol (standard EVM)
        │        or
        └──> Native Go W-OTS+ Precompile (Subnet-EVM)
        │
        ▼
  Verify W-OTS+ sig, increment nonce, rotate to next W-OTS+ key,
  execute WithdrawOverLimit or UpdateOwner
```

## Components built

### 1. Vault and registry contracts (`sleeve-evm`)
- **`SleeveVault.sol`**: Holds vault funds with a configurable withdrawal cap (`limit`) and rolling reset window (`limitPeriod`). Withdrawals within the limit use the standard EVM `owner` address. Anything above the cap (`WithdrawOverLimit`) or any ownership change (`UpdateOwner`) requires a valid W-OTS+ signature plus rotation to the next W-OTS+ public key and seed (`nextPubKey`, `nextPubSeed`, `nonce`).
- **`Registry.sol`**: Deploys vaults and indexes each vault by both its active EVM owner and its static initial W-OTS+ public key (`nonce 0`). Even if the classical ECDSA owner key is compromised, `updateVaultOwner` allows recovery to a new EVM owner using a verified W-OTS+ signature.
- **`OptimizedWOTSVerifier.sol`**: Pure Solidity W-OTS+ verifier for standard EVM networks, validated against Go and TypeScript reference baselines (`go-baseline`, `ts-baseline`) and Hardhat gas benchmarks (`test/benchmarks/WOTSVerifier.ts`).

### 2. Native EVM precompile (`qvault-network`)
- **Custom Subnet-EVM Go precompile (`wots.go`, `IWOTSVerifier.sol`)**: Moves W-OTS+ verification out of EVM bytecode into a native Go precompile for Avalanche Subnet-EVM networks, keeping verification fast and predictable at the VM layer while preserving the same Solidity vault and registry interface.
- **Testnet tooling (`qvault-faucet`)**: Go faucet and deployment scripts built for end to end testing of the vault and precompile flow.

## Research foundation

qVault implements the wallet fallback constructions published by our team on IACR ePrint:

- [W-OTS(+) up my Sleeve! Secure Fallback for Wallets](https://eprint.iacr.org/2021/872) (IACR ePrint 2021/872)
- [Tweakable Sleeve: A Novel Sleeve Construction](https://eprint.iacr.org/2022/888) (IACR ePrint 2022/888)

## Walkthrough and PQC consulting

Looking to evaluate post quantum wallet fallback architectures, custody key exposure, or 2027 PQC readiness across your protocol or organization?

- Service overview: [bitfashioned.com/pqc-readiness](https://bitfashioned.com/pqc-readiness)
- Email: [info@bitfashioned.com](mailto:info@bitfashioned.com)
