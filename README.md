# The Coin Studio (`the-coin-wallet`)

Dedicated personal non-custodial Desktop Wallet & Multi-Threaded Mainnet CPU Miner for **The Coin (`COIN`)**.

- **Community Discord:** https://discord.gg/3jSa6EQeUm

## Security Guarantees
- Strictly bound to `127.0.0.1` (never reachable from your LAN or the internet).
- Every API request requires a fresh random 256-bit per-session `Authorization: Bearer` token (blocking CSRF / cross-site scripts).
- Built-in **ChaCha20-Poly1305 + PBKDF2** wallet encryption (`Encrypt Vault` / `Unlock Vault`).
- Private keys never leave your computer.

## Run

```powershell
cargo build --release
.\target\release\the-coin-wallet.exe --network mainnet
```

Open the tokenized `http://127.0.0.1:9090/?token=...` URL printed in your terminal to create wallets, import offline browser-generated keys, mine live Mainnet blocks (automatically broadcast to `iriguchi.proxy.rlwy.net:57364`), and send `COIN`.
