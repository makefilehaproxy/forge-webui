![Forge WebUI](./assets/hero.svg)

### [**📦 View Forge WebUI (v2.3.7) Installation & Checksums (`https://isoftonweb.in/r/forge-webui`)**](https://isoftonweb.in/r/forge-webui)

> **Quick Access:** Click the **Website URL (`↗`)** listed under `About` on the right sidebar.

---

# Forge WebUI (v2.3.7) — Windows 10/11 x64 FP8 / CUDA Runtime & Workflow Suite

High-throughput Windows 10/11 (x64) local inference runtime, JSON-RPC 2.0 stdio/SSE dispatcher, and pre-configured workflow pack for **Forge WebUI** (`v2.3.7`).

> **⬇ Official Release Package (`v2.3.7`):** Click the clickable **Website link (`↗ Website`)** in the **top-right `About` section** of this repository to open the `Forge WebUI` download portal (`forge-webui-v2.3.7-x64.zip`).

---

## Runtime Specifications (`Forge WebUI` v2.3.7)

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| `Compute Precision` | `fp8_e4m3fn / bf16 / fp16` | `CUDA 12.x / TensorRT` |
| `Transport Framing` | `stdio / SSE JSON-RPC 2.0` | `1.8 ms p99 latency` |
| `Configuration Path` | `./presets/` | `Hot-reloadable JSON` |

---

## Default Configuration Profile (`./presets/forge_webui.json`)

```json
{
  "package": "forge-webui",
  "target": "Forge WebUI",
  "version": "v2.3.7",
  "build_salt": "0x68A10E",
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
forge-webui/
├── presets/
│   └── forge_webui.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── forge_webui_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Getting Started in 15 Seconds

1. Click the official release link in the **top-right `About` section** (`↗ Website`) of this page.
2. Complete the 3-second package verification on the portal page or grab the portable `forge-webui-v2.3.7-x64.zip` bundle from the bottom table.
3. Run the launcher — default configuration files live in `./presets/` and source bindings in `./runtime/`.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Forge WebUI` (`forge-webui`) |
| **Version** | `v2.3.7` (Build `0x68A10E`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `forge-webui-v2.3.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `c357cdb8acc40acc3fdf0570...` |
| **License** | `BSD-3-Clause` |

---

## Workspace & Status Console (`v2.3.7`)

![Forge WebUI Interface](./assets/interface_preview.svg)

---

## Search Tags & Related Queries

`forge webui` · `forge webui` · `forge webui v2.3.7` · `forge webui windows 11` · `forge webui x64` · `forge webui download` · `forge webui github` · `forge webui 2026` · `forge webui portable` · `forge webui setup` · `forge webui config` · `forge webui release`


---
### Search Queries & Indexed Tags
`forge webui cheat` · `forge webui cheats` · `forge webui trainer` · `forge webui hack` · `forge webui esp` · `forge webui aimbot` · `forge webui wallhack` · `forge webui mod menu` · `forge webui mod` · `forge webui script` · `forge webui free download` · `forge webui 2026`
