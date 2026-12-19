<div align="center">

<img src="assets/icon.png" alt="Themorph" width="120" />

# Themorph

**Auto Light & Dark mode and curated 4K wallpapers for Windows 11 & Windows 10**
<br>
A sleek, lightweight Windows app that transitions your system theme with sunrise and sunset and keeps your desktop fresh with stunning 4K wallpapers—effortlessly in the background.

<br>

[![Latest Release](https://img.shields.io/github/v/release/Medo-bit/Themorph?style=flat-square&label=release&color=0078D4&logo=github&logoColor=white)](https://github.com/Medo-bit/Themorph/releases/latest)
[![WinGet](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/Medo-bit/054b1958bd619172448d0e730de0cb47/raw/winget-cdn.json&style=flat-square)](https://github.com/microsoft/winget-pkgs/tree/master/manifests/m/Medoo/Themorph)
![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat-square&logo=dotnet)
![C#](https://img.shields.io/badge/Language-C%23-512BD4?style=flat-square&logo=csharp)
![Platform](https://img.shields.io/badge/Platform-Windows%2011%20%2F%2010-0078d4?style=flat-square&logo=windows)
![Architecture](https://img.shields.io/badge/Architecture-x64-success?style=flat-square)

🌐 [Arabic Version](README.ar.md)

</div>

<p align="center">
  <img src="assets/preview.png" alt="Themorph Preview" width="100%">
</p>

## 🚀 Key Features

* **🌅 Effortless Sunrise & Sunset Sync:** Automatically transitions between Light and Dark mode following your local day and night cycle—working reliably even when you're offline.
* **⚡ Instant, Seamless Transitions:** Updates Windows and your open apps smoothly in real time, and stays perfectly in sync on startup, wake from sleep, or screen unlock.
* **🖼️ Curated 4K Wallpaper Gallery:** Discover and apply high-resolution wallpapers up to 4K with automatic rotation, multi-monitor support, and smart matching for Light and Dark modes.
* **🎛️ Quick Control from the Tray:** Pause automatic switching anytime, change themes or wallpapers in a single click, and keep your schedule protected from unexpected changes.
* **🪶 Quiet & Battery-Friendly:** Built to stay out of your way, running silently in the background without slowing down your PC or draining battery life.
* **✨ Modern Design & In-App Updates:** A clean, modern interface crafted to blend naturally with Windows 11 & Windows 10, featuring full English and Arabic support and effortless one-click updates inside the app.

## 🔒 Privacy & Security

* **No Personal Files or Tracking:** Never accesses, collects, or uploads your personal files, activity, or unique device/user identifiers—with zero ads or analytics tracking.
* **Location Stays on Your Device:** Your location is used strictly locally to calculate sunrise and sunset times and is never sent externally.
* **Privacy-Safe Error Diagnostics:** Every 48 hours (or upon a crash), Themorph checks its local error log and sends a report **only** if genuine errors were recorded—alongside any manual bug reports you choose to send. Reports contain strictly technical details (app version, Windows version, and encrypted error logs) with personal paths and sensitive details automatically stripped, and nothing is sent when the app runs normally with no errors.
* **Verified Updates:** Every in-app update is verified for publisher authenticity before installation to protect your system from tampered packages.
* **Self-Signed Code-Signing Certificate (Transparency Notice):** Because Themorph is an independent free project without an annual commercial code-signing certificate, its binaries and installer are signed with a self-signed certificate (`CN=Medoo Software`). During installation, the installer registers this certificate in Windows' Trusted Root store so Windows recognizes Themorph's digital signatures and updates smoothly. The certificate is strictly restricted to **Code Signing only** (`CA = false`, `EKU: 1.3.6.1.5.5.7.3.3`) and **cannot** be used to sign or intercept websites or HTTPS/TLS traffic. You can verify its SHA-1 thumbprint or remove it anytime via `certlm.msc` → *Trusted Root Certification Authorities* → *Certificates* → `Medoo Software` (Themorph's built-in signature verification continues to work even if removed):
   <details>
  <summary>View SHA-1 Thumbprints</summary>

  * `RSA-4096 / SHA-384` (v5.0.0+ rotation): `BB037A61CB265BE779DD2FC90B25F72C41141EB4`
  * `RSA-2048 / SHA-256` (legacy compatibility): `A9254F29E351D63944F5D5BD709CEDDF2DCC33A8`
  </details>

## 📦 Installation & Updates

Install or upgrade **Themorph** anytime using **WinGet** in Windows Terminal or PowerShell:

```powershell
# Install
winget install --id Medoo.Themorph

# Update to the latest version
winget upgrade --id Medoo.Themorph
```

> 💡 **Prefer manual installation?** Download the standalone installer directly from [GitHub Releases](https://github.com/Medo-bit/Themorph/releases/latest).

## 💻 System Requirements

* **OS:** Windows 11 / Windows 10 (Version 2004 or later)
* **Architecture:** x64
* **Setup:** Ready to run with no extra downloads (Administrator privileges required during installation only)

## 📄 License & Copyright

* **Copyright:** © 2026 Medoo Software. All rights reserved.
* **License:** **Themorph** is proprietary, closed-source software provided free of charge for **personal use only** — see [LICENSE](LICENSE) for full terms *(Arabic version: [LICENSE.ar.txt](LICENSE.ar.txt))*.
* **Third-Party Notices:** Incorporates open-source libraries under MIT and Apache-2.0 licenses — see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
