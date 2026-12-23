![iXcoin Wallet desktop self-custody IXC wallet](assets/ixcoin-wallet-desktop-self-custody-app-banner.png)

# iXcoin Wallet: Official Desktop Wallet for Ixcoin (IXC)

Self-custody desktop wallet for Ixcoin (IXC) on Windows, macOS and Linux.

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |

## SHA-256 checksums
<!-- SHA256-BEGIN -->
| File | SHA-256 |
| --- | --- |
| [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) | `23ad0d87c4ffe57e59171f19f7636efc3a14e25baab5d8b508d4983391324487` |
| [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) | `1fb294ba96df76e4b517a008b3d9cd075c593505561f9a26aefcc14d15c84887` |
| [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) | `0b9cc80afa3fa48833004617fc867cd2c9ce8d835f5b462b87243a0138e92231` |
<!-- SHA256-END -->


> Keep your keys on your own computer. Check the file before you install, back up wallet.dat and send IXC with a fee you can see.

## What iXcoin Wallet solves

iXcoin Wallet is the official desktop client for the Ixcoin (IXC) network. It keeps your private keys on your own computer in the wallet.dat file. No account and no server hold your coins. You open the app, sync to the Ixcoin chain and send or receive IXC from addresses you control.

The wallet shows the network fee before you send and adds no fee of its own to a standard on-chain send. You can encrypt the wallet with a passphrase, keep a copy of the wallet file and test a restore on a second computer. Built-in node presets and the addnode setting connect the wallet when the default seed servers do not answer.

Beyond holding IXC, the wallet swaps IXC with BTC and USDT through a partner inside the same app and shows USDT on TRC20. A mobile companion app pairs with the desktop wallet in watch-only mode. Import Private Key, the fee estimator and CSV export cover migration and bookkeeping. The explorer shortcut, status panel, About screen and Repair Database put chain checks in one window.

## Main tasks and guides.

Every task below has a full guide with clear steps. Each guide explains one job from start to finish.

Download and install: start with the [iXcoin Wallet download guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-download-guide.md), then install on [Windows](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-install-windows.md), [macOS](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-install-macos.md) or [Linux](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-install-linux.md). The [download verification guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-verify-download.md) shows how to match the SHA-256 value before you open the file.

Back up and restore: the [wallet backup guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md) covers the copy and the restore test. The [wallet.dat file guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-dat-file.md) explains what the file holds, the [passphrase guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-passphrase.md) covers encryption, and the [restore guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-restore-guide.md) moves your wallet to a new computer.

Send, receive and swap: the [ixcoin wallet guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md) walks through addresses, the transaction history and the tools in the app. The [fees guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-fees.md) separates the network fee from any partner fee. For a trade, open the [ixcoin swap guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md), the [IXC to BTC steps](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-to-btc.md) or the [IXC to USDT steps](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-to-usdt.md). The [fees and slippage guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-fees.md) explains the quote before you confirm.

Fix a problem: if the wallet stalls, the [sync fix](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-not-syncing.md) covers peers and the first sync, and the [node setup guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-node-setup-guide.md) adds a peer by hand. To move coins from older software, follow the [upgrade steps](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-old-version-migrate.md).

Stay safe: read the [wallet safety guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-safe.md) and the [scam warning guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-scam.md) before you download anything. The [non-custodial guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-non-custodial.md) explains why nobody from the project asks for your wallet file or passphrase.

## Common problems and quick fixes

The wallet shows zero peers or the block height does not move. Download the current release from the release page, then add a peer from the node presets. The sync fix lists the addnode step and the Repair Database action.

You are not sure the download is genuine. Download only from the release page, compare the file name and run the SHA-256 check for your operating system. The verification guide shows the command for Windows, macOS and Linux.

You want to move coins from another app. Export the private key from the old wallet, then use Import Private Key in iXcoin Wallet. The import sweeps the coins to a fresh address in your new wallet.

The app asks for an update. Install the current release over the old version. The wallet file stays in place and keeps your keys.

## Questions people ask

### Is iXcoin Wallet free?

Yes. The wallet is open source under the MIT license. An on-chain send costs only the Ixcoin network fee that you see before you confirm.

### Where do my keys live?

Keys live in the wallet.dat file on your computer. Back up that file, encrypt it with a passphrase and keep copies offline.

### Can I swap IXC inside the wallet?

Yes. The wallet swaps IXC with BTC and USDT through a partner and shows the quote before you confirm. The swap guide covers the flow and the country check.

### Does the wallet need an account?

No. The desktop wallet has no account login. It reads the chain from peers and signs transactions on your computer.

### What is the mobile companion app?

The companion app pairs with your desktop wallet in watch-only mode. It shows balances and activity and holds no keys that can spend.

## How to install iXcoin Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe">ixcoin-core-wallet-v0.14.2-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `23ad0d87c4ffe57e59171f19f7636efc3a14e25baab5d8b508d4983391324487`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg">ixcoin-core-wallet-v0.14.2-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `1fb294ba96df76e4b517a008b3d9cd075c593505561f9a26aefcc14d15c84887`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.tar.gz https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz && tar -xf app.tar.gz && chmod +x ixcoin-qt && ./ixcoin-qt
```

Manual install:
1. Download <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz">ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz</a>.
2. Extract the archive.
3. Run `ixcoin-qt`.

Check the download: run the command below and compare the result with `0b9cc80afa3fa48833004617fc867cd2c9ce8d835f5b462b87243a0138e92231`.

```bash
sha256sum app.tar.gz
```


## About and license

iXcoin Wallet is the official desktop wallet for Ixcoin (IXC), maintained by the [iXcoin-core account](https://github.com/iXcoin-core). The source code is released under the [MIT license](https://github.com/iXcoin-core/ixcoin-core-wallet/blob/HEAD/LICENSE). Check the [release page](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest) for the current version and every file hash, and read the [network status guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md) for the state of the chain.
