# ⌚ wristport

**Browse 700+ preserved Tizen watch apps and sideload them wirelessly to your Samsung Galaxy Watch—with zero external setup.**

[![Latest Release](https://img.shields.io/github/v/release/aidensjohn/-Wristport-?style=for-the-badge&color=4F6EF7&label=Download)](https://github.com/aidensjohn/-Wristport-/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-16191E?style=for-the-badge)](https://github.com/aidensjohn/-Wristport-/releases/latest)
[![Tizen](https://img.shields.io/badge/Watch%20OS-Tizen-00A9E0?style=for-the-badge)](#supported-watches)

> [!NOTE]
> **Everything is built in:** **wristport** includes **SDB (Smart Development Bridge)** out of the box and launches in its own dedicated native desktop window on both **Windows** and **macOS**—no Tizen Studio installation, command-line setup, or browser tab required.

<!-- Replace the URL below with your own screenshot uploaded to your repo or GitHub issues -->
<!-- ![wristport UI Preview](assets/screenshot.png) -->

---

## ✨ Key Features

- **Native Desktop Window (Windows & macOS):** Runs in a clean, standalone application window rather than a browser tab.
- **Built-In Wireless SDB Manager:** Automatically scans your local network (port `26101`) or connects directly by IP to install `.tpk` and `.wgt` packages over Wi-Fi—no separate `sdb` download needed.
- **700+ Tizen Archive Integration:** Browse, search (`Ctrl+K`), and install preserved Tizen apps and watch faces directly from the app.
- **Customizable Hero Watch & Themes:** Personalize your home screen with **Galaxy Watch 1**, **Galaxy Watch 3**, **Gear S3 Classic**, **Gear S3 Frontier**, or **Minimal Glass** hardware and interchangeable straps across multiple themes, including **Amoled Glass [BETA]**, **Material 3**, **Catppuccin**, and **Zorin**.
- **Distraction-Free Timepiece & Persistent Watch Faces:** Displays live PC time on a pure `#05070C` AMOLED dial with persistent **Classic Analog** and **Tizen AMOLED Digital** watch faces—plus a hidden gesture built into the watch dial for curious users to discover.

---

## 💻 Downloads & Platforms

| Platform | Window Mode | Release Asset | SDB Setup |
| :--- | :--- | :--- | :--- |
| **Windows 10 / 11 (64-bit)** | Native Desktop Window | `wristport.exe` | **Built-in** (Ready out of the box) |
| **macOS** | Native Desktop Window | `.pkg` Installer | **Built-in** (Ready out of the box) |

👉 **[Download the latest release here](https://github.com/aidensjohn/-Wristport-/releases/latest)**

---

## ⌚ Supported Watches

Works with Tizen-powered Samsung Galaxy smartwatches, even after the official Tizen Galaxy Store shutdown:

- **Samsung Galaxy Watch 3**
- **Samsung Galaxy Watch** (42mm / 46mm)
- **Samsung Galaxy Watch Active 2**
- **Samsung Galaxy Watch Active**
- **Samsung Gear S3** (Classic & Frontier)
- **Samsung Gear Sport** & other Tizen-based Galaxy Watches

---

## 🚀 Getting Started

1. **Download wristport:** Grab **`wristport.exe`** (Windows) or the **`.pkg`** installer (macOS) from the [Releases](https://github.com/aidensjohn/-Wristport-/releases/latest) page.
2. **Enable Debugging on your Watch:**
   - Open **Settings → About watch → Debugging** on your Galaxy Watch and turn it **On**.
   - Connect your watch and computer to the **same Wi-Fi network** (turning off Bluetooth on the watch helps keep Wi-Fi active).
3. **Connect & Sideload:**
   - Launch **wristport**, click **Scan / Connect** (or enter your watch's local IP address), and accept the RSA debugging prompt on your watch screen.
   - Browse the **Tizen Archive** or pick a local `.tpk` / `.wgt` file to install wirelessly.

> [!WARNING]
> **First-Launch Security Prompts (Unsigned Open-Source Build)**
> - **Windows SmartScreen:** If Windows shows *"Windows protected your PC"*, click **More info** → **Run anyway**.
> - **macOS Gatekeeper:** If macOS blocks the `.pkg` installer or app on first open, go to **System Settings → Privacy & Security** and click **Open Anyway** (or right-click the `.pkg` → **Open**).

---

## 🙏 Credits & Acknowledgments

- App and watch face preservation powered by [Tizen Archive](https://tizen-archive.com/).
