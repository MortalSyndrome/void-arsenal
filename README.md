# وارد پوشه مخزن void-arsenal شو (اگر کلون نکردی اول کلون کن)
cd ~/void-arsenal

# ۱. ساخت فایل logo.svg کاملاً سالم
cat << 'EOF' > logo.svg
<svg xmlns="http://w3.org" viewBox="0 0 256 256" width="256" height="256">
  <defs>
    <linearGradient id="yellowTop" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#FFE066"/>
      <stop offset="100%" stop-color="#F59F00"/>
    </linearGradient>
    <linearGradient id="yellowBottom" x1="100%" y1="100%" x2="0%" y2="0%">
      <stop offset="0%" stop-color="#D97706"/>
      <stop offset="100%" stop-color="#FBBF24"/>
    </linearGradient>
  </defs>
  <circle cx="128" cy="128" r="120" fill="#18181B"/>
  <path d="M 128 36 A 92 92 0 0 1 207.6 174 L 183.4 160 A 64 64 0 0 0 128 64 Z" fill="url(#yellowTop)"/>
  <path d="M 128 220 A 92 92 0 0 1 48.4 82 L 72.6 96 A 64 64 0 0 0 128 192 Z" fill="url(#yellowBottom)"/>
  <circle cx="128" cy="128" r="36" fill="#27272A" stroke="#FBBF24" stroke-width="6"/>
  <circle cx="128" cy="128" r="14" fill="#FFE066"/>
</svg>
EOF

# ۲. تشخیص خودکار نام کاربری گیت‌هاب از تنظیمات git
GH_USER=$(git remote get-url origin | sed -E 's#.*github\.com[:/]([^/]+)/.*#\1#')
[ -z "$GH_USER" ] && GH_USER="YOUR_USERNAME"

# ۳. ساخت فایل README.md با آدرس‌های کامل و سالم
cat << EOF > README.md
<div align="center">

  <img src="./logo.svg" alt="void-arsenal logo" width="160" height="160" />

  <h1>⚡ VOID ARSENAL ⚡</h1>

  <p>
    <strong>Personal XBPS Package Armory & Unofficial Repository for Void Linux</strong><br/>
    <em>Custom templates and pre-built packages excluded from upstream <code>void-packages</code></em>
  </p>

  <p>
    <a href="https://voidlinux.org">
      <img src="https://shields.io" alt="Void Linux" />
    </a>
    <a href="https://github.com{GH_USER}/void-arsenal">
      <img src="https://shields.io" alt="XBPS Format" />
    </a>
    <a href="https://github.com{GH_USER}/void-arsenal/releases">
      <img src="https://shields.io" alt="x86_64" />
    </a>
    <a href="https://github.com{GH_USER}/void-arsenal">
      <img src="https://shields.io" alt="Status" />
    </a>
  </p>

</div>

---

## 🎯 Mission Briefing

**\`void-arsenal\`** is a personal, unofficial package repository for **Void Linux**. It houses custom build templates (\`srcpkgs\`) and compiled \`.xbps\` binaries for software that cannot be merged into the official \`void-packages\` tree due to upstream packaging policies (such as pre-compiled binaries, \`.NET\` self-contained builds, or missing build SDKs).

* ⚡ **Native XBPS Integration:** Installs, upgrades, and removes cleanly via \`xbps-install\` and \`xbps-remove\`.
* 🛡️ **Zero System Pollution:** Strictly isolated paths with clean uninstalls.
* 📦 **Ready to Deploy:** Install directly from the remote release repository or build locally from source templates.

---

## 🚀 Quick Deployment (Add Repository)

Equip your Void Linux system with this repository to install and update packages directly via \`xbps\`:

\`\`\`bash
# 1. Register the void-arsenal repository
echo "repository=https://github.com{GH_USER}/void-arsenal/releases/latest/download" | sudo tee /etc/xbps.d/99-void-arsenal.conf

# 2. Synchronize repository index
sudo xbps-install -S
\`\`\`

> **💡 Fingerprint Verification:** On first sync, \`xbps\` will prompt you to accept the repository's RSA signing key fingerprint. Press \`y\` to trust and proceed.

---

## 🗄️ The Armory (Available Packages)

| Package (\`pkgname\`) | Version | Arch | Description | Status |
| :--- | :---: | :---: | :--- | :---: |
| **\`v2rayN\`** | \`7.25.6\` | \`x86_64\` | GUI client for Xray-core and sing-box | ![Ready](https://shields.io) |
| *More payloads incoming...* | \`-\` | \`x86_64\` | Currently forging in the workshop | ![WIP](https://shields.io) |

### Example Deployment:
\`\`\`bash
sudo xbps-install -S v2rayN
\`\`\`

---

## 🛠️ Local Forging (Build from Templates)

Prefer to inspect and compile the packages yourself using \`xbps-src\`? Follow the manual build protocol:

\`\`\`bash
# 1. Clone official void-packages and this arsenal
git clone --depth=1 https://github.com ~/void-packages
git clone https://github.com{GH_USER}/void-arsenal ~/void-arsenal

# 2. Bootstrap the build environment (first time only)
cd ~/void-packages
./xbps-src binary-bootstrap

# 3. Copy the desired template and build the package
cp -r ~/void-arsenal/srcpkgs/v2rayN ~/void-packages/srcpkgs/
./xbps-src pkg v2rayN

# 4. Install the locally forged package
sudo xbps-install --repository=hostdir/binpkgs v2rayN
\`\`\`

---

## ⚠️ Disclaimer

* This repository is independently maintained and is **not** affiliated with or endorsed by the official **Void Linux** team.
* All packages are tested on \`x86_64\` (\`glibc\`), though you assume full responsibility when installing third-party packages.

---

<div align="center">
  <p>
    <img src="https://shields.io" alt="Forged for Void Linux" />
  </p>
</div>
EOF

# ۴. پوش کردن تغییرات به گیت‌هاب
git add logo.svg README.md
git commit -m "Add void-arsenal logo and tactical README"
git push
