# Suite v5 fixed Release checkout

This testnet page uses the CypherOS WINJ pool on Injective EVM testnet. The browser derives a checkout key from the local reading key and creates the deposit and transfer proofs. Keep the reading key to recover an order and its funds.

The proof files are from the CypherOS testnet distribution at https://testnet.cypheros.injective.tech/artifacts/. The corresponding Zeto circuit sources are at https://github.com/LFDT-Paladin/zeto/tree/v0.5.1/zkp/circuits. The browser and build script check the byte lengths and SHA-256 digests.

To rebuild from the repository root, install the locked dependencies with `npm ci --prefix release/source`, then run `node release/source/experiments/suite-v5/build-release-site.mjs release release/proof`. The unbundled checkout code, third-party dependency versions, and license texts are in `source/`. The bundle links to its third-party notices.
