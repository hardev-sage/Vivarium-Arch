# 🌿 Vivarium

<p align="center">
  <strong>Efficiency Out of the Box • Zero Bloat • Privacy-First • Minimal • Arch-Powered • Potato & User Friendly</strong>
</p>

<p align="center">
  <em>An ultra-lightweight, privacy-hardened Linux distribution built on Arch Linux and the CachyOS kernel—pairing a curated Hyprland Wayland desktop, custom Rust system daemons, and native Rust + TypeScript applications to achieve 100% deterministic hardware utilization on low-end ("potato") laptops and up.</em>
</p>

<p align="center">
  <img src="https://shields.io" alt="Arch Linux" />
  <img src="https://shields.io" alt="CachyOS Kernel" />
  <img src="https://shields.io" alt="Hyprland" />
  <img src="https://shields.io" alt="Rust + TypeScript" />
  <img src="https://shields.io" alt="MIT License" />
</p>

---

## 📖 Table of Contents

1. [Core Philosophy & Six Pillars](#-core-philosophy--six-pillars)
2. [Target Hardware & Performance Goals](#-target-hardware--performance-goals)
3. [System Architecture](#-system-architecture)
4. [Deep-Dive: Core Subsystems](#-deep-dive-core-subsystems)
5. [Privacy & Security Hardening](#-privacy--security-hardening)
6. [Planned Repository Structure](#-planned-repository-structure)
7. [Development Roadmap](#-development-roadmap)
8. [Contributing Workflow](#-contributing-workflow)
9. [Core Team & Credits](#-core-team--credits)
10. [License](#-license)

---

## 🌟 Core Philosophy & Six Pillars

Modern desktop operating systems waste gigabytes of RAM on idle background services, telemetry, and heavy web wrappers—leaving older dual/quad-core laptops sluggish and unresponsive. **Vivarium** is engineered from the ground up around six non-negotiable pillars:

| # | Pillar | What It Means in Practice |
| :-: | :--- | :--- |
| **1** | **⚡ Efficiency Out of the Box** | Pre-tuned CachyOS `BORE` scheduler, adaptive `zram` swap compression, dynamic CPU governor/EPP scaling, and hardware-aware compositing—peak speed from first boot with zero manual tuning. |
| **2** | **🧹 Zero Bloat** | Zero background telemetry, zero redundant services, and zero Electron apps. Every core app and daemon is built in **Rust** and **TypeScript** with a sub-40 MB memory footprint. |
| **3** | **🔒 Privacy First** | Hardened kernel `sysctl` parameters, pre-enabled `nftables`/`ufw` stateful firewall, encrypted DNS-over-TLS (`systemd-resolved` / `dnscrypt`), MAC address randomization, and strictly local-first defaults. |
| **4** | **🎯 Minimalism** | Clean typography, uncluttered Waybar modules, distraction-free workspace rules, and crisp keyboard-driven navigation without visual noise. |
| **5** | **🛠️ Total Customisability** | Pure rolling-release **Arch Linux** foundation with full access to `pacman`, the AUR, and modular dotfiles—power users retain 100% control over every component. |
| **6** | **🥔 Potato & User Friendly** | Engineered to run silky-smooth on constrained hardware (`4 GB–8 GB RAM`, integrated GPUs) while providing intuitive native GUI tools so newcomers never have to edit raw config files unless they want to. |

---

## 🎯 Target Hardware & Performance Benchmarks

Vivarium is specifically tested and tuned on real-world budget/older laptops ("potato" hardware) first, ensuring effortless speed on higher-end machines:

* **Minimum Target:** 64-bit Dual-Core CPU (Intel Core i3 / Celeron / AMD Ryzen 3 or older), **4 GB RAM**, Integrated Graphics (Intel HD/UHD / AMD Vega), SATA SSD or HDD.
* **Recommended Target:** Quad-Core CPU, **8 GB+ RAM**, NVMe/SATA SSD.
* **Design Targets:**
  * **Idle RAM Footprint:** `< 320 MB` at cold desktop boot (Hyprland + Waybar + core daemons).
  * **Cold App Launch:** `< 150 ms` for native Rust + TypeScript utilities (`vivarium-files`, `vivarium-control`).
  * **Zero Swap Thrashing:** Deterministic responsiveness under 95%+ RAM load via PSI-guided `zram` compression.

---

## 🏗️ System Architecture

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    USER SPACE — RUST + TYPESCRIPT APPS                  │
│  Vivarium Files (~50% Done) • Control Center • System & Power Monitor   │
│                  (Tauri v2 / Slint — Sub-40 MB Footprint)               │
├─────────────────────────────────────────────────────────────────────────┤
│                    DESKTOP ENVIRONMENT — WAYLAND                        │
│     Curated Hyprland WM • Waybar • Wofi/Rofi • Kitty • fcitx5 Input     │
│        (Adaptive Effects Engine: Auto-Disables Blur on Weak iGPUs)      │
├─────────────────────────────────────────────────────────────────────────┤
│              VIVARIUM CORE DAEMONS (CUSTOM RUST SYSTEM LAYER)           │
│  ┌───────────────────────────────┐ ┌─────────────────────────────────┐  │
│  │     vivarium-memd (Rust)      │ │      vivarium-pwrd (Rust)       │  │
│  │ • Dynamic zram (zstd) sizing  │ │ • AC / Battery profile daemon   │  │
│  │ • PSI (Pressure Stall Info)   │ │ • Intel/AMD P-State & EPP tuning│  │
│  │   real-time RAM & swap guard  │ │ • Thermal & DPST display control│  │
│  │ • Foreground process priority │ │ • Per-app performance profiles  │  │
│  └───────────────────────────────┘ └─────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────────────────┤
│                     KERNEL & BASE OPERATING SYSTEM                      │
│     Arch Linux Rolling Base + CachyOS Kernel (BORE Scheduler + LTO)     │
│        IRQ Threading • Low-Latency I/O (BFQ / Kyber / None NVMe)        │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## ⚙️ Deep-Dive: Core Subsystems

### 1. Curated Desktop Environment & Native App Ecosystem (Rust + TypeScript)
* **Tuned Hyprland + Waybar:** Lightweight Wayland compositor setup with an **Adaptive Effects Engine** that detects integrated GPUs and automatically scales blur/shadows to guarantee locked frame pacing.
* **Zero-Electron App Suite:** Core utilities built with **Tauri v2** (system `webkit2gtk` + Rust backend) and **Slint** (native hardware/software-rendered Rust UI):
  * **`vivarium-files` *(🚧 ~50% Complete)*:** Ultra-fast native file manager featuring async directory indexing, instant fuzzy filtering, archive previews, and Vim-style keyboard navigation.
  * **`vivarium-control`:** Unified settings hub for power profiles, display brightness/DPST toggles, Wi-Fi (`NetworkManager`), Bluetooth (`BlueZ`), audio (`PipeWire`), and theme switching.
  * **`vivarium-mon`:** Real-time hardware telemetry monitor displaying per-core CPU load, PSI memory pressure, `zram` compression ratios, thermals, and battery discharge wattage.

### 2. `vivarium-memd` — Custom Memory & Swap Management Daemon (Rust)
Directly reads Linux **PSI (Pressure Stall Information — `/proc/pressure/memory`)** to extract 100% safe memory utilization without disk swap thrashing:
* **Dynamic `zram` Compression (`zstd` / `lz4`):** Allocates adaptive compressed in-memory swap (100%–150% of physical RAM), effectively doubling usable memory on 4 GB / 8 GB laptops.
* **Proactive PSI Reclaim & VM Tuning:** Dynamically adjusts `vm.swappiness`, `vm.watermark_scale_factor`, and page-cache reclaim *before* OOM stalls occur.
* **Foreground Priority Guard:** Uses `cgroups v2` slices so the active focused workspace never lags during heavy compilation or multi-tab browsing.

### 3. `vivarium-pwrd` — Custom Power, CPU & Thermal Daemon (Rust)
Extracts peak burst performance on AC power and maximum endurance on battery:
* **Hardware-Aware CPU Scaling (`intel_pstate` / `amd-pstate-epp`):** Tunes Energy Performance Preference (`performance`, `balance_performance`, `power`), turbo boost states, and frequency governors in real time.
* **Thermal & Display Efficiency:** Polls `hwmon` sensors to prevent sudden thermal throttling cliffs while automating Intel DPST (`i915`), PCIe ASPM, USB autosuspend, and adaptive refresh rates.

---

## 🔒 Privacy & Security Hardening

* **Stateful Firewall Enabled by Default:** Pre-configured `ufw` / `nftables` blocking all unsolicited inbound connections.
* **Encrypted DNS:** System-wide DNS-over-TLS (`Cloudflare` / `Quad9`) with DNSSEC validation enabled out of the box.
* **Kernel & Network Hardening:** Safe `sysctl` defaults (`kernel.kptr_restrict=2`, `kernel.dmesg_restrict=1`, SYN flood protection, disabled core dumps, and Wi-Fi MAC randomization).
* **Zero Telemetry:** Zero analytics, zero crash-reporting daemons, and zero background pings.

---

## 📂 Planned Repository Structure

```text
Vivarium-Arch/
├── apps/
│   ├── vivarium-files/      # Native Rust + TS file manager (~50% complete)
│   ├── vivarium-control/    # Rust + TypeScript (Tauri v2) system settings UI
│   └── vivarium-mon/        # Real-time CPU, PSI memory & power monitor
├── configs/
│   ├── hypr/                # Potato-optimized Hyprland configs & keybinds
│   ├── waybar/              # Minimal status bar modules & CSS
│   ├── kitty/               # GPU-accelerated terminal config
│   └── sysctl.d/            # Kernel memory, network & privacy tuning
├── core/
│   ├── vivarium-memd/       # Rust memory, zram & PSI management daemon
│   └── vivarium-pwrd/       # Rust CPU governor, EPP & power profile daemon
├── iso/
│   └── archiso-profile/     # Reproducible Vivarium live ISO build profile
└── docs/
    ├── ARCHITECTURE.md      # Technical specs for apps, memd, pwrd & cgroups
    └── BENCHMARKS.md        # RAM, boot time & battery tests on target hardware
```

---

## 🗺️ Development Roadmap

- [x] **Phase 0 — Ideation, Architecture & Team Setup:** Concept origination, core system architecture, licensing, and repository initialization.
- [ ] **Phase 1 — Desktop Environment & Native Apps (Rust + TypeScript):** Curated potato-ready Hyprland + Waybar environment, completing **`vivarium-files` (50% done)**, and building `vivarium-control` & `vivarium-mon`.
- [ ] **Phase 2 — `vivarium-memd` & `vivarium-pwrd` (Rust Daemons):** Custom PSI-driven memory/swap (`zram`) manager and hardware-aware AC/battery CPU, EPP, and thermal daemon.
- [ ] **Phase 3 — Kernel & Privacy Hardening:** Automated CachyOS `BORE` kernel integration, `sysctl` tuning, firewall, and encrypted DNS defaults.
- [ ] **Phase 4 — Reproducible ISO (`archiso`):** Package the full environment, daemons, and apps into a single bootable Vivarium installer ISO.

---

## 🤝 Contributing Workflow

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Vivarium-Arch
   ```
2. **Create a feature branch** (`git checkout -b feat/vivarium-files-search`).
3. **Commit clean, atomic changes** and open a **Pull Request** targeting `main` for review and hardware testing.

---

## 👥 Core Team & Credits

| Team Member | GitHub | Role & Responsibilities |
| :--- | :--- | :--- |
| **Saarth (Hardev Sage)** | [@hardev-sage](https://github.com) | **Creator & Project Originator** — System Architecture, Core Design & Development |
| **Ashutosh Sharma** | [@Zcode-ing](https://github.com) | **Core Developer** — Rust / TypeScript Application & System Engineering |
| **Jasroop Kalsi (Jassi)** | [@Jasroop-Kalsi](https://github.com) | **Core Developer & QA Lead** — Hardware/Potato Testing, Benchmarking & Development |

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

