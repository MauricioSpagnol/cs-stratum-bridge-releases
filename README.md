# cs-stratum-bridge — releases

Public binary releases of `cs-stratum-bridge`, the bridge/adapter between
`cs-miner` (stratum-speaking clients) and the CS Coin `csd` daemon.

- Relays PoW `mining.*` traffic through, unchanged, to the real upstream
  pool.
- Owns the OPoI (AI-inference mining) protocol end to end — intercepts
  `opoi.*` traffic and drives the COMMIT → REVEAL → publish → payout
  lifecycle directly against `csd`'s JSON-RPC.

Source code is closed. This repository exists only to host downloadable
release tarballs — see the [Releases](../../releases) page.

## Quick start

1. Download and extract the latest release for your platform:
   ```bash
   tar xzf cs-stratum-bridge-vX.Y.Z-linux-x86_64.tar.gz
   cd cs-stratum-bridge-vX.Y.Z
   ```
2. Run the binary directly — no need to hand-create `.env`:
   ```bash
   ./cs-stratum-bridge
   ```
   On first run, an interactive wizard detects what's missing and offers a
   **Manual** (copies `.env.example`, exits so you edit it) or **Automatic**
   (prompts for each value, tests the `csd` RPC connection, lists wallet
   UTXOs to pick as OPoI stake collateral) setup path.
3. Requirement: a `csd` node already running and reachable via RPC
   (`server=1`, `rpcuser`/`rpcpassword` set in `cs.conf`), with the OPoI
   stake address's private key already in that node's own wallet — the
   bridge never holds or asks for key material itself, only talks to
   `csd`'s RPC to sign.

Full step-by-step guide (getting `csd` running, generating an OPoI address,
funding it, and connecting a miner): see the
[CS Coin docs](https://github.com/MauricioSpagnol/cs-docs).
