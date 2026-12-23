![NewYorkCoin wallet download](assets/newyorkcoin-wallet-download-profile-banner.png)

# NewYorkCoin

Official NewYorkCoin (NYC) project account: the desktop wallet, node notes, Ledger app and in-depth guides.

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


## What the NewYorkCoin account publishes

NewYorkCoin is a peer-to-peer digital currency that launched in March 2014. The chain uses scrypt proof of work with 30-second blocks, Kimoto Gravity Well retargeting and AuxPoW merged mining with chain ID 1985. This account is the official project presence on GitHub.

The account publishes NewYorkCoin Core Wallet, the desktop full-node wallet for Windows, macOS and Linux, together with the node tools `nycd`, `nyc-cli`, `nyc-tx` and `nyc-wallet`. It also holds the node notes repository, the Ledger hardware wallet app repository and three guide hubs. The wallet guides cover setup, sync, backup and sending. The safety guides cover official sources, SHA-256 checks, the 2018 history, fees, supply and buying venues. The mining guides cover scrypt hardware, pools, AuxPoW merged mining, the block explorer and full-node setup.

Every release file is published with a SHA-256 value, and every guide points back to the release page for downloads. That way a reader can check the software and the instructions from the same official source.

NewYorkCoin Core Wallet v2.1.2 is forked from Litecoin Core v0.21.4 and ships desktop builds for Windows 10 (1909) or later 64-bit, macOS 12 or later, and Linux x64 with Ubuntu 20.04 or an equivalent distribution. The wallet is a full node: it stores the whole chain, listens on peer-to-peer port 17020, speaks protocol version 70012 and exposes the `getauxblock` RPC with chain ID 1985 for AuxPoW merged mining. The README of the main repository documents the chain parameters, including the soft-fork activation heights and the peer list dated April 2026.

## How to verify a release from this account

Open the Releases page of `newyorkcoin-wallet` and pick the file for your system. Download it, then compare its SHA-256 value with the value printed next to the file name on the same page. On Windows, run `Get-FileHash` in PowerShell; on macOS, run `shasum -a 256`; on Linux, run `sha256sum`. Every character must match before you run the installer.

A matching hash proves that your file is the published file. Keep real-time antivirus on during the check and install, and ignore wallet files sent by chat, posted in forums or offered by any other site that uses the NewYorkCoin name. No one from this account will ask for a recovery phrase, a private key, your wallet password or your `wallet.dat` file.

## Guides by need

| Need | Repository | Start with |
| --- | --- | --- |
| Install, back up and fix the wallet | newyorkcoin-wallet-guide | [Set up the NewYorkCoin core wallet](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-setup.md) |
| Verify a download and judge safety | newyorkcoin-safety-guide | [Verify a NewYorkCoin download](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-verify-download.md) |
| Start mining and run a node | newyorkcoin-mining-guide | [NewYorkCoin mining guide](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md) |
| Download the desktop wallet | newyorkcoin-wallet | [NewYorkCoin Core Wallet releases](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest) |
| Read node connection notes | node-newyorkcoin | [node-newyorkcoin repository](https://github.com/nyc-coin/node-newyorkcoin) |
| Store keys on a Ledger device | ledger-app-nyc | [ledger-app-nyc repository](https://github.com/nyc-coin/ledger-app-nyc) |
| Follow the account profile | nyc-coin | [This profile repository](https://github.com/nyc-coin/nyc-coin) |

## Popular questions

### Which wallet should I install?

Install NewYorkCoin Core Wallet v2.1.2 for Windows, macOS or Linux from the release page of the main repository. The <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-download.md">NewYorkCoin wallet download guide</a> matches each file to the right system.

### How do I check that a download is genuine?

Compare the SHA-256 value of the file with the value on the release page before you run it. The <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-verify-download.md">download verification guide</a> gives the command for Windows, macOS and Linux.

### Why does the wallet show 0 connections?

Usually the peer list, the firewall or an old client version. The <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md">sync troubleshooting guide</a> walks through the checks in order, starting with the current release.

### Is NewYorkCoin still active?

Yes. The project published v2.1.2 on 20 December 2026, the repository holds the MIT-licensed source code, and the chain produces blocks about every 30 seconds. The <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-still-active.md">activity checks guide</a> lists the sources to confirm each point.

### Where can I find fees, supply and buying information?

The <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-fee.md">fee explainer</a> covers the zero-fee claim and a fee test, and the <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-where-to-buy.md">where to buy guide</a> lists venue checks with a risk notice.

### What can I do with the wallet?

Hold, send and receive NYC on your own computer, request payments with a fresh address per sale, back up and restore `wallet.dat`, and run node tools such as `nycd` and `nyc-cli`. The <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-accept-payments.md">merchant checklist</a> covers payment requests and confirmation policy.

### Where do I start with mining?

The <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md">mining guide</a> starts with scrypt hardware and the choice between solo and pool mining. The <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-auxpow.md">merged mining explainer</a> covers AuxPoW and the `getauxblock` RPC.

## Repositories

- [newyorkcoin-wallet](https://github.com/nyc-coin/newyorkcoin-wallet) is the main repository: the official NewYorkCoin Core Wallet source, release files and SHA-256 checksums for Windows, macOS and Linux.
- [nyc-coin](https://github.com/nyc-coin/nyc-coin) is this profile repository, which introduces the account and routes readers to the right guide for each task.
- [node-newyorkcoin](https://github.com/nyc-coin/node-newyorkcoin) holds the full-node connection notes, peer configuration and network details for the NewYorkCoin chain.
- [ledger-app-nyc](https://github.com/nyc-coin/ledger-app-nyc) is the official Ledger hardware wallet app repository, with install notes, supported devices and safety checks.
- [newyorkcoin-wallet-guide](https://github.com/nyc-coin/newyorkcoin-wallet-guide) publishes sixteen wallet guides on setup, sync, peers, freezes, backups, restore, migration, sending and payments.
- [newyorkcoin-safety-guide](https://github.com/nyc-coin/newyorkcoin-safety-guide) publishes nineteen guides on official sources, download checks, antivirus flags, 2018 history, fees, supply and buying risks.
- [newyorkcoin-mining-guide](https://github.com/nyc-coin/newyorkcoin-mining-guide) publishes eight guides on scrypt mining, pools, AuxPoW merged mining, hardware, the block explorer and full-node setup.

All repositories use the website `https://github.com/nyc-coin/newyorkcoin-wallet`, and the wallet, node app and guide content are published under the MIT License unless a repository states otherwise.
