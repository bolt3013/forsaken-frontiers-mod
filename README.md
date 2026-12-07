![Forsaken Frontiers](./assets/hero.svg)

### [**📦 View Forsaken Frontiers (v3.2.5) Installation & Checksums (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Quick Access:** Click the **Website URL (`↗`)** listed under `About` on the right sidebar.

---

# `forsaken-frontiers-mod` — Forsaken Frontiers — Client Plugin & Configuration Pack (v3.2.5 · Windows 10/11 x64)

Modular client extension and configuration loader for **Forsaken Frontiers** (`v3.2.5`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

### ⬇ Precompiled Windows 10/11 (x64) Archive (`forsaken-frontiers-mod-v3.2.5-x64.zip`)

Navigate to the official release link in the **top-right `About` sidebar** (`↗ Website`) to start the guided setup or download the standalone `.zip` bundle.

---

## Default Configuration Profile (`./profiles/forsaken_frontiers_mod.json`)

```json
{
  "package": "forsaken-frontiers-mod",
  "target": "Forsaken Frontiers",
  "version": "v3.2.5",
  "build_salt": "0x4C882F",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
forsaken-frontiers-mod/
├── profiles/
│   └── forsaken_frontiers_mod.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── forsaken_frontiers_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Plugin & Loader Architecture (`Forsaken Frontiers` v3.2.5)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./runtime/` & `./profiles/`).

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **preset module** (recommended for Windows 11 `23H2 / 24H2`) or download `forsaken-frontiers-mod-v3.2.5-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Forsaken Frontiers` (`forsaken-frontiers-mod`) |
| **Version** | `v3.2.5` (Build `0x4C882F`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `forsaken-frontiers-mod-v3.2.5-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `4ab7946679188b9894f42cff...` |
| **License** | `MIT` |

---

## Runtime Interface & Telemetry (`v3.2.5`)

![Forsaken Frontiers Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`forsaken frontiers` · `forsaken frontiers mod` · `forsaken frontiers v3.2.5` · `forsaken frontiers windows 11` · `forsaken frontiers x64` · `forsaken frontiers download` · `forsaken frontiers github` · `forsaken frontiers 2026` · `forsaken frontiers portable` · `forsaken frontiers setup` · `forsaken frontiers config` · `forsaken frontiers release`
