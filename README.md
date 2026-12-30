# 🌿 Vivarium

<p align="center">
  <strong>Efficiency Out of the Box • Zero Bloat • Privacy-First • Minimal • Arch-Powered • Potato & User Friendly</strong>
</p>

<p align="center">
  <em>An ultra-lightweight, privacy-hardened Arch Linux distribution powered by the CachyOS kernel, a curated Hyprland desktop, custom Rust system daemons, and native Rust + TypeScript applications—built by three student developers for 100% hardware utilization on low-end ("potato") laptops and up.</em>
</p>

---

## 🌟 Core Philosophy & Six Pillars

Modern desktop operating systems waste gigabytes of RAM on idle background services, telemetry, and bloated web wrappers—leaving older dual/quad-core laptops sluggish and unresponsive. **Vivarium** flips that model on its head:

1. **⚡ Efficiency Out of the Box:** Pre-tuned CachyOS `BORE` scheduler, adaptive `zram` swap compression, dynamic CPU governor/EPP scaling, and hardware-aware compositing—peak responsiveness from first boot with zero manual configuration.
2. **🧹 Zero Bloat:** Zero background telemetry, zero redundant daemons, and zero Electron apps. Every system utility is purpose-built in **Rust** and **TypeScript** with a minimal memory footprint.
3. **🔒 Privacy First:** Hardened kernel `sysctl` parameters, pre-configured `nftables`/`ufw` stateful firewall, encrypted DNS-over-TLS (`systemd-resolved` / `dnscrypt`), MAC address randomization, and strictly local-first defaults.
4. **🎯 Minimalism:** Clean typography, uncluttered Waybar modules, distraction-free workspace rules, and crisp keyboard-driven navigation.
5. **🛠️ Total Customisability (Arch Powered):** Pure rolling-release Arch Linux foundation with full access to `pacman`, the AUR, and modular dotfiles—power users keep 100% control over every component.
6. **🥔 Potato-Friendly & User-Friendly:** Engineered to run silky-smooth on constrained hardware (`4 GB–8 GB RAM`, integrated GPUs) while providing clean native GUI tools so everyday users never have to edit raw config files unless they choose to.

---

## 🏗️ System Architecture

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    USER SPACE — RUST + TYPESCRIPT APPS                  │
│  Vivarium Files (50% Done) • Control Center • System & Power Monitor    │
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
* **Tuned Hyprland + Waybar:** Sub-300 MB idle RAM usage with adaptive visual effects that automatically scale down blur and shadows on integrated GPUs for locked frame pacing.
* **Zero-Electron App Suite:** Core utilities built with **Tauri v2** (system `webkit2gtk` + Rust backend) and **Slint** (native Rust UI) for instant cold starts and minimal RAM usage:
  * **`vivarium-files` *(🚧 ~50% Complete)*:** Ultra-fast, lightweight native file manager engineered for instant directory traversal and keyboard-first workflows.
  * **`vivarium-control`:** Unified settings hub for power profiles, display/DPST toggles, Wi-Fi, Bluetooth, audio, and theme customization.
  * **`vivarium-mon`:** Real-time telemetry monitor displaying per-core CPU utilization, PSI memory pressure, `zram` compression ratios, and battery wattage.

### 2. `vivarium-memd` — Custom Memory & Swap Management Daemon (Rust)
Directly reads Linux **PSI (Pressure Stall Information — `/proc/pressure/memory`)** to extract 100% safe memory utilization without disk swap thrashing:
* **Dynamic `zram` Compression (`zstd` / `lz4`):** Allocates adaptive compressed in-memory swap (up to 100%–150% of physical RAM), effectively doubling usable memory on 4 GB / 8 GB laptops.
* **Proactive PSI Reclaim & Tuning:** Adjusts `vm.swappiness`, `vm.watermark_scale_factor`, and page-cache reclaim *before* OOM stalls occur.
* **Foreground Priority Guard:** Leverages `cgroups v2` slices so the focused workspace never stutters under heavy multitasking.

### 3. `vivarium-pwrd` — Custom Power, CPU & Thermal Daemon (Rust)
Extracts peak burst performance on AC power and maximum endurance on battery:
* **Hardware-Aware CPU Scaling (`intel_pstate` / `amd-pstate-epp`):** Dynamically tunes Energy Performance Preference (`performance`, `balance_performance`, `power`), turbo boost, and core states based on real-time workload and power source.
* **Thermal & Display Efficiency:** Monitors `hwmon` sensors to prevent sudden thermal throttling cliffs, while automating Intel DPST, PCIe ASPM, and adaptive refresh rates.

### 4. Privacy & Hardening Out of the Box
* **Stateful Firewall:** Pre-enabled `ufw` / `nftables` blocking unsolicited inbound connections.
* **Encrypted DNS:** System-wide DNS-over-TLS (`Cloudflare` / `Quad9`) with DNSSEC validation.
* **Kernel Hardening:** Safe `sysctl` defaults (`kptr_restrict`, `dmesg_restrict`, SYN flood protection, disabled core dumps) and **zero telemetry**.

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

- [x] **Phase 0 — Ideation, Architecture & Team Setup:** Concept origination, core system architecture, and repository initialization.
- [ ] **Phase 1 — Desktop Environment & Native Apps (Rust + TypeScript):** Curated potato-ready Hyprland + Waybar environment, completing **`vivarium-files` (50% done)**, and building `vivarium-control` & `vivarium-mon`.
- [ ] **Phase 2 — `vivarium-memd` & `vivarium-pwrd` (Rust Daemons):** Custom PSI-driven memory/swap (`zram`) manager and hardware-aware AC/battery CPU, EPP, and thermal daemon.
- [ ] **Phase 3 — Kernel & Privacy Hardening:** Automated CachyOS `BORE` kernel integration, `sysctl` tuning, firewall, and encrypted DNS defaults.
- [ ] **Phase 4 — Reproducible ISO (`archiso`):** Package the full environment, daemons, and apps into a single bootable Vivarium installer ISO.

---

## 🤝 Core Team & Contributors

| Team Member | GitHub | Role & Focus |
| :--- | :--- | :--- |
| **Saarth (Hardev Sage)** | [@hardev-sage](https://github.com) | **Creator & Project Originator** — Architecture, System Design & Core Development |
| **Ashutosh Sharma** | [@Zcode-ing](https://github.com) | **Core Developer** — Rust / TypeScript Application & System Engineering |
| **Jasroop Kalsi (Jassi)** | [@Jasroop-Kalsi](https://github.com) | **Core Developer & QA Lead** — Hardware/Potato Testing, Benchmarking & Development |

*Want to contribute? Check the **Issues** tab or open a **Pull Request** to claim a module!*

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.
# 🌿 Vivarium

<p align="center">
  <strong>Efficiency Out of the Box • Zero Bloat • Privacy-First • Minimal • Arch-Powered • Potato & User Friendly</strong>
</p>

<p align="center">
  <em>An ultra-lightweight, privacy-hardened Arch Linux distribution powered by the CachyOS kernel, a curated Hyprland desktop, custom Rust system daemons, and native Rust + TypeScript applications—engineered for 100% hardware utilization on low-end ("potato") laptops and up.</em>
</p>

---

## 🌟 Core Philosophy & Six Pillars

Modern desktop operating systems waste gigabytes of RAM on idle background services, telemetry, and bloated web wrappers—leaving older dual/quad-core laptops sluggish and unresponsive. **Vivarium** flips that model on its head:

1. **⚡ Efficiency Out of the Box:** Pre-tuned CachyOS `BORE` scheduler, adaptive `zram` swap compression, dynamic CPU governor/EPP scaling, and hardware-aware compositing—peak responsiveness from first boot with zero manual configuration.
2. **🧹 Zero Bloat:** Zero background telemetry, zero redundant daemons, and zero Electron apps. Every system utility is purpose-built in **Rust** and **TypeScript** with a minimal memory footprint.
3. **🔒 Privacy First:** Hardened kernel `sysctl` parameters, pre-configured `nftables`/`ufw` stateful firewall, encrypted DNS-over-TLS (`systemd-resolved` / `dnscrypt`), MAC address randomization, and strictly local-first defaults.
4. **🎯 Minimalism:** Clean typography, uncluttered Waybar modules, distraction-free workspace rules, and crisp keyboard-driven navigation.
5. **🛠️ Total Customisability (Arch Powered):** Pure rolling-release Arch Linux foundation with full access to `pacman`, the AUR, and modular dotfiles—power users keep 100% control over every component.
6. **🥔 Potato-Friendly & User-Friendly:** Engineered to run silky-smooth on constrained hardware (`4 GB–8 GB RAM`, integrated GPUs) while providing clean native GUI tools so everyday users never have to edit raw config files unless they choose to.

---

## 🏗️ System Architecture

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    USER SPACE — RUST + TYPESCRIPT APPS                  │
│   Vivarium Control Center • System Monitor • Power/Memory Dashboard     │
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
* **Tuned Hyprland + Waybar:** Sub-300 MB idle RAM usage with adaptive visual effects that automatically scale down blur and shadows on integrated GPUs for locked frame pacing.
* **Zero-Electron App Suite:** Core utilities built with **Tauri v2** (system `webkit2gtk` + Rust backend) and **Slint** (native Rust UI) for instant cold starts and minimal RAM usage:
  * **`vivarium-control`:** Unified settings hub for power profiles, display/DPST toggles, Wi-Fi, Bluetooth, audio, and theme customization.
  * **`vivarium-mon`:** Real-time telemetry monitor displaying per-core CPU utilization, PSI memory pressure, `zram` compression ratios, and battery wattage.

### 2. `vivarium-memd` — Custom Memory & Swap Management Daemon (Rust)
Directly reads Linux **PSI (Pressure Stall Information — `/proc/pressure/memory`)** to extract 100% safe memory utilization without disk swap thrashing:
* **Dynamic `zram` Compression (`zstd` / `lz4`):** Allocates adaptive compressed in-memory swap (up to 100%–150% of physical RAM), effectively doubling usable memory on 4 GB / 8 GB laptops.
* **Proactive PSI Reclaim & Tuning:** Adjusts `vm.swappiness`, `vm.watermark_scale_factor`, and page-cache reclaim *before* OOM stalls occur.
* **Foreground Priority Guard:** Leverages `cgroups v2` slices so the focused workspace never stutters under heavy multitasking.

### 3. `vivarium-pwrd` — Custom Power, CPU & Thermal Daemon (Rust)
Extracts peak burst performance on AC power and maximum endurance on battery:
* **Hardware-Aware CPU Scaling (`intel_pstate` / `amd-pstate-epp`):** Dynamically tunes Energy Performance Preference (`performance`, `balance_performance`, `power`), turbo boost, and core states based on real-time workload and power source.
* **Thermal & Display Efficiency:** Monitors `hwmon` sensors to prevent sudden thermal throttling cliffs, while automating Intel DPST, PCIe ASPM, and adaptive refresh rates.

### 4. Privacy & Hardening Out of the Box
* **Stateful Firewall:** Pre-enabled `ufw` / `nftables` blocking unsolicited inbound connections.
* **Encrypted DNS:** System-wide DNS-over-TLS (`Cloudflare` / `Quad9`) with DNSSEC validation.
* **Kernel Hardening:** Safe `sysctl` defaults (`kptr_restrict`, `dmesg_restrict`, SYN flood protection, disabled core dumps) and **zero telemetry**.

---

## 📂 Planned Repository Structure

```text
Vivarium-Arch/
├── apps/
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

- [x] **Phase 0 — Repository & Architecture:** Base Arch prototype, core design specs, and team onboarding.
- [ ] **Phase 1 — Desktop Environment & Native Apps (Rust + TypeScript):** Curated potato-ready Hyprland + Waybar environment and custom Rust + TS (`Tauri v2` / `Slint`) core system apps (`vivarium-control`, `vivarium-mon`).
- [ ] **Phase 2 — `vivarium-memd` & `vivarium-pwrd` (Rust Daemons):** Custom PSI-driven memory/swap (`zram`) manager and hardware-aware AC/battery CPU, EPP, and thermal daemon.
- [ ] **Phase 3 — Kernel & Privacy Hardening:** Automated CachyOS `BORE` kernel integration, `sysctl` tuning, firewall, and encrypted DNS defaults.
- [ ] **Phase 4 — Reproducible ISO (`archiso`):** Package the full environment, daemons, and apps into a single bootable Vivarium installer ISO.

---

## 🤝 Core Team & Contributors

| Contributor | GitHub | Role |
| :--- | :--- | :--- |
| **Saarth (Hardev Sage)** | [@hardev-sage](https://github.com) | Founder, Lead Architect & Core Maintainer |
| **Jasroop Kalsi** | [@Jasroop-Kalsi](https://github.com) | Core Collaborator & Developer |
| **Zcode-ing** | [@Zcode-ing](https://github.com) | Core Collaborator & Developer |

*Want to contribute? Check the **Issues** tab or open a **Pull Request** to claim a module!*

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.
