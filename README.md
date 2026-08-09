<div align="center">

# Electrum ABC

**Fast, secure, non-custodial desktop wallet for eCash (XEC) — built on Electrum.**

[![Docs](https://img.shields.io/badge/docs-bitcoinabc.org-6f42c1?style=for-the-badge)](https://www.bitcoinabc.org/electrum/)
[![License: MIT](https://img.shields.io/badge/license-MIT-brightgreen?style=for-the-badge)](LICENSE)
[![Latest Release](https://img.shields.io/badge/release-vX.Y.Z-blue?style=for-the-badge)](https://github.com/Bitcoin-ABC/ElectrumABC/releases/latest)

</div>

---

## 📥 Downloads

<div align="center">

[![Download for Windows](https://img.shields.io/badge/⬇_Download-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](PLACEHOLDER_WINDOWS_LINK)
[![Download for macOS](https://img.shields.io/badge/⬇_Download-macOS-000000?style=for-the-badge&logo=apple&logoColor=white)](PLACEHOLDER_MACOS_LINK)
[![Download for Linux](https://img.shields.io/badge/⬇_Download-Linux_AppImage-FCC624?style=for-the-badge&logo=linux&logoColor=black)](PLACEHOLDER_LINUX_LINK)

</div>

| Platform | File | Notes |
|---|---|---|
| 🪟 Windows | `ElectrumABC-X.Y.Z-setup.exe` | Installer, adds Start Menu shortcuts |
| 🍎 macOS | `ElectrumABC-X.Y.Z.dmg` | — |
| 🐧 Linux | `ElectrumABC-X.Y.Z-x86_64.AppImage` | Runs on most distros, no install needed |

Every release includes `sha256_checksums-X.Y.Z.txt` and its detached GPG signature `sha256_checksums-X.Y.Z.txt.sig`. Verify against the [public keys in `contrib/pubkeys`](https://www.bitcoinabc.org/electrum/contrib/pubkeys/README.html) before running any binary.

---

## 🚀 Install

<details open>
<summary><b>🪟 Windows</b></summary>

1. Download the `.exe` (installer or portable)
2. Run it
3. Launch **Electrum ABC** from the Start Menu (or directly, if portable)

No extra dependencies needed.
</details>

<details>
<summary><b>🍎 macOS</b></summary>

1. Download the `.dmg`
2. Drag **Electrum ABC** into `Applications`
3. Launch it from Launchpad

If macOS blocks it as unverified, run:
```bash
xattr -cr /Applications/Electrum\ ABC.app
```
</details>

<details>
<summary><b>🐧 Linux</b></summary>

1. Download the AppImage
2. Make it executable and run:
```bash
chmod +x ElectrumABC-X.Y.Z-x86_64.AppImage
./ElectrumABC-X.Y.Z-x86_64.AppImage
```
If it fails to launch due to sandbox restrictions, add `--no-sandbox`.
</details>

---

## 🛠️ Building & releasing (maintainers)

Full procedure: [release.html](https://www.bitcoinabc.org/electrum/contrib/release.html)

```bash
contrib/make_clean                        # clean the repo
# bump electrumabc/version.py + RELEASE-NOTES.md, land the diff

contrib/build-linux/srcdist_docker/build.sh   # source dist
contrib/build-linux/appimage/build.sh         # Linux AppImage
contrib/build-wine/build.sh                   # Windows .exe files
contrib/osx/make_osx                          # macOS .dmg (on macOS)

contrib/sign_packages                      # checksums + GPG signature
```

Then push the release commit to `master` on the [ElectrumABC GitHub repo](https://github.com/Bitcoin-ABC/ElectrumABC), draft a new release with an `X.Y.Z` tag, attach the files from `dist/`, and publish.

---

## 📚 Stack

- [Electrum](https://electrum.org/) (base wallet framework)
- Python
- [Bitcoin ABC / eCash](https://e.cash)

## 💬 Support

Docs: [bitcoinabc.org/electrum](https://www.bitcoinabc.org/electrum/) · Found a bug? See the [disclosure policy](https://www.bitcoinabc.org/DISCLOSURE_POLICY.html)

## 📄 License

[MIT](LICENSE)
