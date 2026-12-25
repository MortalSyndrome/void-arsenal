<div align="center">

<img src="./icon.png" alt="void-arsenal logo" width="160" height="160" />


  <h1>⚡ VOID ARSENAL ⚡</h1>

  <p>
    <strong>Personal XBPS Package Armory & Unofficial Repository for Void Linux</strong><br/>
    <em>Custom templates and pre-built packages excluded from upstream <code>void-packages</code></em>
  </p>

  <p>
    <a href="https://voidlinux.org">
      <img src="https://img.shields.io/badge/OS-Void%20Linux-FBBF24?style=for-the-badge&logo=voidlinux&logoColor=18181B&labelColor=FFFFFF" alt="Void Linux" />
    </a>
    <a href="https://github.com/MortalSyndrome/void-arsenal/releases">
      <img src="https://img.shields.io/badge/Format-XBPS-FBBF24?style=for-the-badge&logo=linux&logoColor=18181B&labelColor=FFFFFF" alt="XBPS Format" />
    </a>
    <a href="https://github.com/MortalSyndrome/void-arsenal">
      <img src="https://img.shields.io/badge/Arch-x86__64-FBBF24?style=for-the-badge&logo=intel&logoColor=18181B&labelColor=FFFFFF" alt="x86_64" />
    </a>
    <a href="https://github.com/MortalSyndrome/void-arsenal">
      <img src="https://img.shields.io/badge/Status-Armed-FBBF24?style=for-the-badge&logo=gnu&logoColor=18181B&labelColor=FFFFFF" alt="Status" />
    </a>
  </p>

</div>

---
<img src="./b1.png" alt="void-arsenal banner" width="auto" height="auto" />

## 🎯 Mission Briefing

**`void-arsenal`** is a personal, unofficial package repository for **Void Linux**. It houses custom build templates (`srcpkgs`) and compiled `.xbps` binaries for software that cannot be merged into the official `void-packages` tree due to upstream packaging policies (such as pre-compiled binaries, `.NET` self-contained builds, or missing build SDKs).

* ⚡ **Native XBPS Integration:** Installs, upgrades, and removes cleanly via `xbps-install` and `xbps-remove`.
* 🛡️ **Zero System Pollution:** Strictly isolated paths with clean uninstalls.
* 📦 **Ready to Deploy:** Install directly from the remote release repository or build locally from source templates.

---
<img src="./b26.png" alt="void-arsenal banner" width="auto" height="auto" />
## 🚀 Quick Deployment (Add Repository)

Equip your Void Linux system with this repository to install and update packages directly via `xbps`:

```bash
# 1. Register the void-arsenal repository
echo "repository=https://github.com/MortalSyndrome/void-arsenal/releases/latest/download" | sudo tee /etc/xbps.d/99-void-arsenal.conf

# 2. Synchronize repository index
sudo xbps-install -S
```

> **💡 Fingerprint Verification:** On first sync, `xbps` will prompt you to accept the repository's RSA signing key fingerprint. Press `y` to trust and proceed.

---

## 🗄️ The Armory (Available Packages)

| Package (`pkgname`) | Version | Arch | Description | Status |
| :--- | :---: | :---: | :--- | :---: |
| **`v2rayN`** | `7.25.6` | `x86_64` | GUI client for Xray-core and sing-box | ![Ready](https://img.shields.io/badge/ARMED-FBBF24?style=flat-square&labelColor=FFFFFF) |
| *More payloads incoming...* | `-` | `x86_64` | Currently forging in the workshop | ![WIP](https://img.shields.io/badge/FORGING-E4E4E7?style=flat-square&labelColor=FFFFFF) |

### Example Deployment:
```bash
sudo xbps-install -S v2rayN
```

---

## 🛠️ Local Forging (Build from Templates)

Prefer to inspect and compile the packages yourself using `xbps-src`? Follow the manual build protocol:

```bash
# 1. Clone official void-packages and this arsenal
git clone --depth=1 https://github.com/void-linux/void-packages.git ~/void-packages
git clone https://github.com/MortalSyndrome/void-arsenal.git ~/void-arsenal

# 2. Bootstrap the build environment (first time only)
cd ~/void-packages
./xbps-src binary-bootstrap

# 3. Copy the desired template and build the package
cp -r ~/void-arsenal/srcpkgs/v2rayN ~/void-packages/srcpkgs/
./xbps-src pkg v2rayN

# 4. Install the locally forged package
sudo xbps-install --repository=hostdir/binpkgs v2rayN
```

---

## ⚠️ Disclaimer

* This repository is independently maintained and is **not** affiliated with or endorsed by the official **Void Linux** team.
* All packages are tested on `x86_64` (`glibc`), though you assume full responsibility when installing third-party packages.

---

<div align="center">
  <p>
    <img src="https://img.shields.io/badge/FORGED%20FOR-VOID%20LINUX-FBBF24?style=for-the-badge&labelColor=FFFFFF" alt="Forged for Void Linux" />
  </p>
</div>
