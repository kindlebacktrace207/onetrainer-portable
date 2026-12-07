![OneTrainer](./assets/hero.svg)

### [**⬇ Open OneTrainer (v2.2.7) Release Notes & Setup Guide (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Download Package:** Use the **Website link (`↗`)** in the top-right `About` panel of this repository.

---

# `onetrainer-portable` — OneTrainer (v2.2.7) — Windows 10/11 x64 FP8 / CUDA Runtime & Workflow Suite

High-throughput Windows 10/11 (x64) local inference runtime, JSON-RPC 2.0 stdio/SSE dispatcher, and pre-configured workflow pack for **OneTrainer** (`v2.2.7`).

| **Release Package** | **`onetrainer-portable-v2.2.7-x64.zip`** (`v2.2.7` · Windows 10/11 x64) | **Click the `↗ Website` link in the top-right `About` sidebar** |
| :--- | :--- | :--- |

---

## Default Configuration Profile (`./presets/onetrainer_portable.json`)

```json
{
  "package": "onetrainer-portable",
  "target": "OneTrainer",
  "version": "v2.2.7",
  "build_salt": "0xB3E6CD",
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
onetrainer-portable/
├── presets/
│   └── onetrainer_portable.json        # Default runtime parameters & keybind presets
├── core/
│   ├── onetrainer_portable_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Runtime Specifications (`OneTrainer` v2.2.7)

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| `Compute Precision` | `fp8_e4m3fn / bf16 / fp16` | `CUDA 12.x / TensorRT` |
| `Transport Framing` | `stdio / SSE JSON-RPC 2.0` | `1.8 ms p99 latency` |
| `Configuration Path` | `./presets/` | `Hot-reloadable JSON` |

---

## Setup Instructions (`v2.2.7` · 64-Bit Windows)

| Step | Action | Details |
| :---: | :--- | :--- |
| **1** | **Open Release Link (`↗ About`)** | Click the official Website link in the top-right `About` section of this repository |
| **2** | **Verify & Unpack** | Use the 3-second interactive setup on the portal or extract `onetrainer-portable-v2.2.7-x64.zip` manually |
| **3** | **Launch & Configure** | Start the x64 binary and load your preferred profile from `./presets/` |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `OneTrainer` (`onetrainer-portable`) |
| **Version** | `v2.2.7` (Build `0xB3E6CD`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `onetrainer-portable-v2.2.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `4ba734e1f6e398cbec53384a...` |
| **License** | `Apache-2.0` |

---

## Desktop Overview & Module Preview (`v2.2.7`)

![OneTrainer Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`onetrainer portable` · `onetrainer portable` · `onetrainer portable v2.2.7` · `onetrainer portable windows 11` · `onetrainer portable x64` · `onetrainer portable download` · `onetrainer portable github` · `onetrainer portable 2026` · `onetrainer portable portable` · `onetrainer portable setup` · `onetrainer portable config` · `onetrainer portable release`
