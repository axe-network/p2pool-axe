![p2pool-axe mining pool for AXE](assets/axe-wallet-desktop-download-app-banner.png)

# p2pool-axe: Decentralized AXE Mining Pool

A P2Pool implementation for AXE that runs a local pool against your own `axed` node. The downloads on this page are the companion Axe Wallet desktop app.

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


## What p2pool-axe does

p2pool-axe runs a decentralized mining pool for AXE using the P2Pool design. The pool node talks to a local `axed` daemon, builds share chains from the blocks it sees and lets miners connect to a local Stratum-style endpoint. Miners point their hardware at `127.0.0.1` on port `7923` with any username and password. The pool then submits work shares to the network and records the share chain in the local data directory.

The repository contains the Python pool code in `p2pool/`, the AXE hashing module in `axe_hash/`, configuration files in `conf/`, web static files in `web-static/` and supporting modules in `SOAPpy/`, `nattraverso/` and `wstools/`. `run_p2pool.py` starts the pool from the repository root, and `setup.py` and `Makefile` handle module setup on supported systems. The `dev/` folder holds development helper files.

## Who uses p2pool-axe

The pool fits an AXE miner who wants to keep block production local and avoid a central pool account. A solo miner can run `axed` and p2pool-axe on the same machine, point one or more miners at the local port and watch shares arrive from the pool node. A small farm can run a dedicated Linux host for the node and pool while miners connect over the local network.

It also fits an operator who already runs an AXE node and wants to test P2Pool share behavior before opening the pool to other miners. The pool does not replace the node, so the node must stay synced and the wallet must keep the coinbase keys safe. Use a separate wallet address for mining payouts and back up the wallet seed phrase before you start.

## Setup

p2pool-axe needs `axed` version 1.6.1 or newer, Python 2.7 or newer, Twisted 13.0.0 or newer and Zope.interface 3.8.0 or newer. On Linux, install the build packages with `sudo apt-get install python-zope.interface python-twisted python-twisted-web python-dev` and `sudo apt-get install gcc g++`.

Download the required submodules with `git submodule init` and `git submodule update`, then install the AXE hashing module with `cd axe_hash` and `python setup.py install --user`. Start the local `axed` node and wait for it to sync before you start the pool.

Run `python run_p2pool.py` from the repository root. Point the miner at `127.0.0.1` on port `7923` with any username and password. If the host is behind a NAT router, forward TCP port `9998` to the host running p2pool-axe. Use `python run_p2pool.py --help` for the additional command-line options.

Run `python run_p2pool.py --help` once before the first start and review the pool options for your network. Keep the terminal open while the pool runs; closing it stops the pool process while `axed` continues as a separate daemon. The pool prints share and block messages to the terminal, so a short test run shows whether the local node and the pool process are talking. If a miner cannot connect, confirm the miner points at port 7923 and that TCP port 9998 is forwarded when the host sits behind a NAT router. A local miner on the same machine needs no router rule and connects to 127.0.0.1 directly.

## Contents

- `run_p2pool.py` starts the pool node.
- `p2pool/` holds the Python pool, share chain and worker code.
- `axe_hash/` holds the AXE proof-of-work hashing module.
- `conf/` holds sample pool configuration files.
- `web-static/` holds the built-in status page files.
- `SOAPpy/`, `nattraverso/` and `wstools/` hold support libraries.
- `setup.py`, `Makefile` and `configure` handle installation.
- `COPYING` contains the GPL-3.0 licence text.

## Documentation and license

Read the [p2pool-axe repository](https://github.com/axe-network/p2pool-axe) for the source and commit history. The [Axe Wallet desktop app](https://github.com/axe-network/axe-core-wallet) provides the wallet, and the [Axe Wallet download guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md) and [Linux install guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-install-linux.md) cover the companion app. For node and wallet problems, read the [sync troubleshooting guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-sync-not-working.md) and the [Axe masternode hosting checklist](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-hosting.md).

p2pool-axe is released under the GNU General Public License v3.0. Read the full terms in [COPYING](https://github.com/axe-network/p2pool-axe/blob/development/COPYING). The companion Axe Wallet desktop app is open source under the MIT licence.

## How to install Axe Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe">axe-core-wallet-v1.7.0.1-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `f54c4d124c80f6998144c1d751d7baff97900a78972e4af050397919474efc28`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg">axe-core-wallet-v1.7.0.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `983079d63f51fd793bca01723e58a1b9ff30e64d7c945b910a8158ea582e9c7f`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip && unzip -o app.zip && chmod +x axe-qt && ./axe-qt
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip">axe-core-wallet-v1.7.0.1-linux.zip</a>.
2. Extract the archive.
3. Run `axe-qt`.

Check the download: run the command below and compare the result with `e87a1265b9360574890b5dc864301c6904af1dae1ba8bc3ea1f5e6ae7fce7172`.

```bash
sha256sum app.zip
```

