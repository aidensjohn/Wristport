<div align="center">
<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/157ab2a4-5a3e-490c-89a6-bafd42deaa6a" />


# wristport

**Wireless Tizen Watch App Sideloader & Archive Browser**  
Browse 700+ preserved watch apps — with SDB built right in.

[![Release](https://img.shields.io/github/v/release/aidensjohn/-Wristport-?label=Release&color=4F6EF7&labelColor=2B303A)](https://github.com/aidensjohn/-Wristport-/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%C2%B7%2011%20%C2%B7%20x64-00A4EF?labelColor=2B303A)](#download)
[![macOS](https://img.shields.io/badge/macOS-.pkg%20Installer-8A5CF6?labelColor=2B303A)](#download)
[![Tizen](https://img.shields.io/badge/Tizen-SDB%20Built--In-00A9E0?labelColor=2B303A)](#supported-watches)

</div>

**wristport** brings a modern, native desktop companion to Tizen-powered Samsung Galaxy Watches on both Windows and macOS. With the official Tizen Galaxy Store shut down, it eliminates manual terminal commands and external SDK setups by bundling **SDB (Smart Development Bridge)** directly inside a clean, standalone desktop window.

After launch, connect over Wi-Fi with one click to browse, search, and sideload over 700 preserved `.tpk` and `.wgt` apps and watch faces directly onto your watch. It also features a live AMOLED timepiece dial with persistent watch faces, customizable hardware previews, and multiple desktop themes.

> **Zero external setup:** SDB is bundled out of the box—no Tizen Studio installation, command-line configuration, or browser tabs required.

[Download](#download) · [Getting started](#getting-started) · [Features](#features) · [Supported watches](#supported-watches) · [How it works](#how-it-works) · [FAQ](#faq)

---

## Download

| Platform | Window Mode | Release Asset | SDB Setup |
| :--- | :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | Native Desktop Window | `wristport.exe` | **Built-in** (Ready out of the box) |
| **macOS** | Native Desktop Window | `.pkg` Installer | **Built-in** (Ready out of the box) |

👉 **[Download the latest release on GitHub](https://github.com/aidensjohn/-Wristport-/releases/latest)**

---

## Getting started

1. **Download wristport:** Grab **`wristport.exe`** (Windows) or the **`.pkg`** installer (macOS) from the [Releases](https://github.com/aidensjohn/-Wristport-/releases/latest) page.
2. **Enable Debugging on your watch:**
   - Open **Settings → About watch → Debugging** on your Galaxy Watch and turn it **On** (reboot if prompted).
   - Connect your watch and computer to the **same Wi-Fi network** (turning off Bluetooth on the watch helps keep Wi-Fi active).
3. **Connect & sideload:**
   - Launch **wristport**, click **Scan / Connect** (or enter your watch's local IP address), and accept the RSA debugging prompt on your watch screen.
   - Search the **Tizen Archive** (`Ctrl+K`) or pick a local `.tpk` / `.wgt` package to install wirelessly.

---

## Features

- **Native Desktop Window (Windows & macOS):** Launches in its own dedicated application window rather than a browser tab.
- **Built-In Wireless SDB Manager:** Automatically scans your local network (port `26101`) or connects directly via IP—no separate `sdb` download needed.
- **700+ Tizen Archive Integration:** Browse, search, and install preserved Tizen apps and watch faces directly inside the app.
- **Customizable Hero Watch & Themes:** Preview **Galaxy Watch 1**, **Galaxy Watch 3**, **Gear S3 Classic**, **Gear S3 Frontier**, or **Minimal Glass** with interchangeable straps across **Amoled Glass [BETA]**, **Material 3**, **Catppuccin**, and **Zorin** themes.
- **Live Timepiece Dial & Persistent Watch Faces:** Displays live system time on a pure `#05070C` AMOLED dial with persistent **Classic Analog** and **Tizen AMOLED Digital** watch faces—plus a hidden gesture built into the dial for curious users to discover.

---

## Supported watches

- **Samsung Galaxy Watch 3**
- **Samsung Galaxy Watch** (42mm / 46mm)
- **Samsung Galaxy Watch Active 2**
- **Samsung Galaxy Watch Active**
- **Samsung Gear S3** (Classic & Frontier)
- **Samsung Gear Sport** & other Tizen-based Galaxy Watches

---

## How it works

**wristport** wraps an embedded **Smart Development Bridge (`sdb`)** engine inside a native cross-platform desktop shell. When you trigger a scan or connect by IP, it establishes an encrypted wireless ADB/SDB session over TCP port `26101` and pushes `.tpk` or `.wgt` packages straight to your watch's package manager (`pkgcmd`), while fetching catalog metadata and preserved packages from [Tizen Archive](https://tizen-archive.com/).

---

## FAQ

- **Why does Windows SmartScreen or macOS Gatekeeper show a warning on first launch?**  
  Because **wristport** is a free, unsigned open-source release. On Windows, click **More info → Run anyway**. On macOS, open **System Settings → Privacy & Security → Open Anyway** (or right-click the `.pkg` → **Open**).
- **My watch isn't showing up during a Wi-Fi scan—what should I check?**  
  Make sure **Debugging** is turned on in **Settings → About watch**, temporarily turn **Bluetooth Off** on your watch so it stays connected to Wi-Fi, and verify both devices are on the same router subnet.
- **Do I need to install Tizen Studio?**  
  No—`sdb` is already bundled inside both the Windows `.exe` and macOS `.pkg` builds.
# wristport

**Wireless Tizen Watch App Sideloader & Archive Browser**  
Browse 700+ preserved watch apps — with SDB built right in.

[![Release](https://img.shields.io/github/v/release/aidensjohn/-Wristport-?label=Release&color=4F6EF7&labelColor=2B303A)](https://github.com/aidensjohn/-Wristport-/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%C2%B7%2011%20%C2%B7%20x64-00A4EF?labelColor=2B303A)](#download)
[![macOS](https://img.shields.io/badge/macOS-.pkg%20Installer-8A5CF6?labelColor=2B303A)](#download)
[![Tizen](https://img.shields.io/badge/Tizen-SDB%20Built--In-00A9E0?labelColor=2B303A)](#supported-watches)

</div>

**wristport** brings a modern, native desktop companion to Tizen-powered Samsung Galaxy Watches on both Windows and macOS. With the official Tizen Galaxy Store shut down, it eliminates manual terminal commands and external SDK setups by bundling **SDB (Smart Development Bridge)** directly inside a clean, standalone desktop window.

After launch, connect over Wi-Fi with one click to browse, search, and sideload over 700 preserved `.tpk` and `.wgt` apps and watch faces directly onto your watch. It also features a live AMOLED timepiece dial with persistent watch faces, customizable hardware previews, and multiple desktop themes.

> **Zero external setup:** SDB is bundled out of the box—no Tizen Studio installation, command-line configuration, or browser tabs required.

[Download](#download) · [Getting started](#getting-started) · [Features](#features) · [Supported watches](#supported-watches) · [How it works](#how-it-works) · [FAQ](#faq)

---

## Download

| Platform | Window Mode | Release Asset | SDB Setup |
| :--- | :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | Native Desktop Window | `wristport.exe` | **Built-in** (Ready out of the box) |
| **macOS** | Native Desktop Window | `.pkg` Installer | **Built-in** (Ready out of the box) |

👉 **[Download the latest release on GitHub](https://github.com/aidensjohn/-Wristport-/releases/latest)**

---

## Getting started

1. **Download wristport:** Grab **`wristport.exe`** (Windows) or the **`.pkg`** installer (macOS) from the [Releases](https://github.com/aidensjohn/-Wristport-/releases/latest) page.
2. **Enable Debugging on your watch:**
   - Open **Settings → About watch → Debugging** on your Galaxy Watch and turn it **On** (reboot if prompted).
   - Connect your watch and computer to the **same Wi-Fi network** (turning off Bluetooth on the watch helps keep Wi-Fi active).
3. **Connect & sideload:**
   - Launch **wristport**, click **Scan / Connect** (or enter your watch's local IP address), and accept the RSA debugging prompt on your watch screen.
   - Search the **Tizen Archive** (`Ctrl+K`) or pick a local `.tpk` / `.wgt` package to install wirelessly.

---

## Features

- **Native Desktop Window (Windows & macOS):** Launches in its own dedicated application window rather than a browser tab.
- **Built-In Wireless SDB Manager:** Automatically scans your local network (port `26101`) or connects directly via IP—no separate `sdb` download needed.
- **700+ Tizen Archive Integration:** Browse, search, and install preserved Tizen apps and watch faces directly inside the app.
- **Customizable Hero Watch & Themes:** Preview **Galaxy Watch 1**, **Galaxy Watch 3**, **Gear S3 Classic**, **Gear S3 Frontier**, or **Minimal Glass** with interchangeable straps across **Amoled Glass [BETA]**, **Material 3**, **Catppuccin**, and **Zorin** themes.
- **Live Timepiece Dial & Persistent Watch Faces:** Displays live system time on a pure `#05070C` AMOLED dial with persistent **Classic Analog** and **Tizen AMOLED Digital** watch faces—plus a hidden gesture built into the dial for curious users to discover.

---

## Supported watches

- **Samsung Galaxy Watch 3**
- **Samsung Galaxy Watch** (42mm / 46mm)
- **Samsung Galaxy Watch Active 2**
- **Samsung Galaxy Watch Active**
- **Samsung Gear S3** (Classic & Frontier)
- **Samsung Gear Sport** & other Tizen-based Galaxy Watches

---

## How it works

**wristport** wraps an embedded **Smart Development Bridge (`sdb`)** engine inside a native cross-platform desktop shell. When you trigger a scan or connect by IP, it establishes an encrypted wireless ADB/SDB session over TCP port `26101` and pushes `.tpk` or `.wgt` packages straight to your watch's package manager (`pkgcmd`), while fetching catalog metadata and preserved packages from [Tizen Archive](https://tizen-archive.com/).

---

## FAQ

- **Why does Windows SmartScreen or macOS Gatekeeper show a warning on first launch?**  
  Because **wristport** is a free, unsigned open-source release. On Windows, click **More info → Run anyway**. On macOS, open **System Settings → Privacy & Security → Open Anyway** (or right-click the `.pkg` → **Open**).
- **My watch isn't showing up during a Wi-Fi scan—what should I check?**  
  Make sure **Debugging** is turned on in **Settings → About watch**, temporarily turn **Bluetooth Off** on your watch so it stays connected to Wi-Fi, and verify both devices are on the same router subnet.
- **Do I need to install Tizen Studio?**  
  No—`sdb` is already bundled inside both the Windows `.exe` and macOS `.pkg` builds.
