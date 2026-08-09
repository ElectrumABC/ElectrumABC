<div align="center">

# Electrum ABC

**Fast, secure, non-custodial desktop wallet for eCash (XEC) — built on Electrum.**

[![Docs](https://img.shields.io/badge/docs-bitcoinabc.org-6f42c1?style=for-the-badge)](https://www.bitcoinabc.org/electrum/)
[![License: MIT](https://img.shields.io/badge/license-MIT-brightgreen?style=for-the-badge)](LICENSE)
[![Latest Release](https://img.shields.io/badge/release-v5.5.1-blue?style=for-the-badge)](https://github.com/ElectrumABC/ElectrumABC/releases/tag/v5.5.1)

</div>

---

## 📥 Downloads — v5.5.1

<div align="center">

[![Download for Windows](https://img.shields.io/badge/⬇_Download-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/ElectrumABC/ElectrumABC/releases/download/v5.5.1/electrum-abc-5.5.1.setup.exe)
[![Download for macOS](https://img.shields.io/badge/⬇_Download-macOS-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/ElectrumABC/ElectrumABC/releases/download/v5.5.1/electrum-abc-5.5.1.zip)
[![Download for Linux](https://img.shields.io/badge/⬇_Download-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://github.com/ElectrumABC/ElectrumABC/releases/download/v5.5.1/electrum-abc-5.5.1-x86_64-linux-gnu.tar.gz)

</div>

| Platform | Requirements | File |
|---|---|---|
| 🪟 Windows | Windows 10 or later (64-bit) | [`electrum-abc-5.5.1.setup.exe`](https://github.com/ElectrumABC/ElectrumABC/releases/download/v5.5.1/electrum-abc-5.5.1.setup.exe) |
| 🍎 macOS | macOS 11 Big Sur or later | [`electrum-abc-5.5.1.zip`](https://github.com/ElectrumABC/ElectrumABC/releases/download/v5.5.1/electrum-abc-5.5.1.zip) |
| 🐧 Linux | Most modern distributions (64-bit) | [`electrum-abc-5.5.1-x86_64-linux-gnu.tar.gz`](https://github.com/ElectrumABC/ElectrumABC/releases/download/v5.5.1/electrum-abc-5.5.1-x86_64-linux-gnu.tar.gz) |

Verify all files against the published `sha256_checksums-5.5.1.txt` and its GPG signature `sha256_checksums-5.5.1.txt.sig`, using the [public keys in `contrib/pubkeys`](https://www.bitcoinabc.org/electrum/contrib/pubkeys/README.html).

> **Only download from this GitHub release page or [bitcoinabc.org](https://www.bitcoinabc.org/electrum/).**

---

## 🚀 Install

<details open>
<summary><b>🪟 Windows</b></summary>

1. Download `electrum-abc-5.5.1.setup.exe`
2. Run the installer
3. Launch **Electrum ABC** from the Start Menu

No extra dependencies needed.
</details>

<details>
<summary><b>🍎 macOS</b></summary>

1. Download `electrum-abc-5.5.1.zip`
2. Unzip and drag **Electrum ABC** into `Applications`
3. Launch it from Launchpad

If macOS blocks it as unverified, run:
```bash
xattr -cr /Applications/Electrum\ ABC.app
```
</details>

<details>
<summary><b>🐧 Linux</b></summary>

1. Download `electrum-abc-5.5.1-x86_64-linux-gnu.tar.gz`
2. Extract and run:
```bash
tar -xzf electrum-abc-5.5.1-x86_64-linux-gnu.tar.gz
cd electrum-abc-5.5.1
./run_electrum_abc
```
</details>

---

## ✨ Features

- Non-custodial key management
- Built-in privacy network support
- Cross-platform (Windows / macOS / Linux)
- Automatic wallet backups
- Lightweight, no bundled bloat

---

## 🗂️ Where things live

| What | Location |
|---|---|
| Wallet data | `~/.electrum-abc/wallets/` |
| Config | `~/.electrum-abc/config` |
| Logs | `~/.electrum-abc/logs/` |

---

## ⚠️ Important

**Your seed phrase is the only way to recover your funds — write it down and store it offline.**
The Electrum ABC team cannot recover lost seed phrases or reverse transactions.

---

## 🛠️ Building & releasing (maintainers)

Full procedure: [release.html](https://www.bitcoinabc.org/electrum/contrib/release.html)

```bash
contrib/make_clean                        # clean the repo
# bump electrumabc/version.py + RELEASE-NOTES.md, land the diff

contrib/build-linux/srcdist_docker/build.sh   # source dist
contrib/build-linux/appimage/build.sh         # Linux AppImage
contrib/build-wine/build.sh                   # Windows .exe files
contrib/osx/make_osx                          # macOS build (on macOS)

contrib/sign_packages                      # checksums + GPG signature
```

Then push the release commit to `master` on the [ElectrumABC GitHub repo](https://github.com/ElectrumABC/ElectrumABC), draft a new release with an `X.Y.Z` tag, attach the files from `dist/`, and publish.

---

## 📚 Stack

- [Electrum](https://electrum.org/) (base wallet framework)
- Python
- [Bitcoin ABC / eCash](https://e.cash)

## 💬 Support

Docs: [bitcoinabc.org/electrum](https://www.bitcoinabc.org/electrum/) · Found a bug? See the [disclosure policy](https://www.bitcoinabc.org/DISCLOSURE_POLICY.html)

## 📄 License

[MIT](LICENSE)
