<div align="center">
    <h1>klpod221-ui: Shared GPUI Design System & Component Kit</h1>
    <p>A reusable, Pure Rust GPUI component library and dynamic theme system built to keep all of klpod221's desktop apps consistent in color, typography, sizing, and interaction.</p>
    <img src="https://img.shields.io/github/last-commit/klpod221/klpod221-ui?style=for-the-badge&color=74c7ec&labelColor=111827" alt="Last Commit">
    <img src="https://img.shields.io/github/stars/klpod221/klpod221-ui?style=for-the-badge&color=facc15&labelColor=111827" alt="GitHub Stars">
    <img src="https://img.shields.io/github/repo-size/klpod221/klpod221-ui?style=for-the-badge&color=a78bfa&labelColor=111827" alt="Repo Size">
    <img src="https://img.shields.io/badge/License-MIT-34d399?style=for-the-badge&labelColor=111827" alt="License">
    <img src="https://img.shields.io/badge/GPUI-0.3-38bdf8?style=for-the-badge&labelColor=111827" alt="GPUI 0.3">
    <br/>
    <a href="https://github.com/sponsors/klpod221">
        <img src="https://img.shields.io/badge/Sponsor-GitHub-ea4aaa?style=for-the-badge&logo=github&labelColor=111827" alt="GitHub Sponsors">
    </a>
    <a href="https://www.buymeacoffee.com/klpod221">
        <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black&labelColor=111827" alt="Buy Me a Coffee">
    </a>
</div>

## 📝 Description

**klpod221-ui** is the personal, shared UI kit created to power all of my **Pure Rust + GPUI** desktop applications. Born out of [Kerminal](https://github.com/klpod221/kerminal), it extracts the core design tokens, dynamic theming engine, and battle-tested controls into a standalone crate so every project in my ecosystem shares the same calm dark/light aesthetic, compact sizing scale, and native typography.

It is open-sourced under the **MIT** license — feel free to use it, adapt it, or learn from it in your own GPUI projects.

## 🚀 Table Of Content

- [📝 Description](#-description)
- [🚀 Table Of Content](#-table-of-content)
- [✨ Features](#-features)
  - [🎨 Dynamic Theme \& Native Typography](#-dynamic-theme--native-typography)
  - [📐 Unified ControlSize Scale](#-unified-controlsize-scale)
  - [🧩 Core Components](#-core-components)
  - [🔌 Modular Cargo Features](#-modular-cargo-features)
- [📦 Usage](#-usage)
- [🎭 Interactive Showcase](#-interactive-showcase)
- [🚀 Development](#-development)
- [📝 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgments](#-acknowledgments)
- [📮 Support](#-support)

## ✨ Features

### 🎨 Dynamic Theme & Native Typography
- Runtime **`Theme` (`gpui::Global`)** supporting Dark / Light modes and system appearance resolution
- Harmonious **`with_accent(hex)`** color derivation for tinted primary buttons, focus rings, borders, and badges
- **Automatic OS UI font detection** (`Theme::resolve_system_ui_font`):
  - macOS: `.SystemUIFont`
  - Windows: `Segoe UI`
  - Linux: reads KDE (`kdeglobals`), GTK 3/4 (`settings.ini`), GNOME (`gsettings`), `fc-match sans-serif`, and matches against installed fonts so GPUI emits zero missing-font warnings
- Calm native dark palette: tinted accent primary, dark elevated secondary, and tinted destructive danger buttons

### 📐 Unified ControlSize Scale

Every interactive control (`Button`, `TextInput`, `Select`, `Badge`) shares the same Ant Design-inspired compact height scale so adjacent inputs and buttons always align cleanly:

| Size | Height | Typical Use |
| --- | --- | --- |
| `ControlSize::Xs` | `22px` | Dense toolbars, table actions, badges |
| `ControlSize::Sm` | `26px` | Compact sidebars, inline filters |
| `ControlSize::Md` | `30px` | Default controls across forms & headers |
| `ControlSize::Lg` | `36px` | Prominent dialogs, onboarding forms |
| `ControlSize::Xl` | `42px` | Hero actions |

### 🧩 Core Components
- **Actions & Inputs**: `Button` (Primary, Secondary, Active, Danger, Ghost), `TextInput`, `select_field` / `select_field_sized`, `checkbox`, `toggle_switch`, `confirm_delete_button`
- **Feedback & Display**: `Badge`, `chip`, `alert_box`, `empty_state`, `render_toast_stack`
- **Overlays & Layout**: `Modal`, `Drawer`, `ContextMenu` (`context_menu_store`, `render_context_menu_overlay`), `form_field`, `field_label`
- **Icons**: bundled Lucide SVG icon helper (`icon(...)`)

### 🔌 Modular Cargo Features

Keep lightweight desktop apps minimal, or opt into `full`:

| Feature | Description |
| --- | --- |
| `default` | Core UI controls, icons, layout helpers, `Theme`, `ControlSize` |
| `code-editor` | Monospace `CodeEditor` control with syntax highlighting & undo/redo |
| `markdown` | Lightweight inline markdown parser & renderer |
| `color-picker` | Hex/RGB `ColorPicker` control |
| `env-var-editor` | Key/value `EnvVarEditor` control |
| `terminal-themes` | 28 built-in terminal palettes & iTerm2 `.itermcolors` import |
| `full` | Enables all optional features above |

## 📦 Usage

Add `klpod221-ui` from Git in your `Cargo.toml`:

```toml
[dependencies]
klpod221-ui = { git = "https://github.com/klpod221/klpod221-ui", tag = "v0.1.0" }

# Or enable all optional components:
# klpod221-ui = { git = "https://github.com/klpod221/klpod221-ui", tag = "v0.1.0", features = ["full"] }
```

Register the global `Theme` at app startup (and update it dynamically whenever the user toggles mode or accent):

```rust
use klpod221_ui::theme::Theme;
use klpod221_ui::ui::{Button, ControlSize};

cx.set_global(
    Theme::dark()
        .with_accent(0x0ea5e9)
        .with_resolved_ui_font(cx),
);

let save_btn = Button::primary("save", "Save Changes")
    .size(ControlSize::Md);
```

> **Tip for local co-development**: When tweaking `klpod221-ui` alongside an app, add a local override in `.cargo/config.toml` (gitignored):
>
> ```toml
> [patch."https://github.com/klpod221/klpod221-ui"]
> klpod221-ui = { path = "../klpod221-ui" }
> ```

## 🎭 Interactive Showcase

Preview themes, accent switchers, `ControlSize` scale, aligned `TextInput + Button` rows, badges, and form controls in the standalone showcase app:

```bash
cargo run --example showcase
```

## 🚀 Development

### Prerequisites
- **Rust** (latest stable, with `cargo`)
- **System libraries** (Linux): Wayland/X11, `fontconfig`, `libxkbcommon`, and `libasound2` development headers

### Common Commands

```bash
# Check core crate (no optional features)
cargo check --no-default-features

# Check and test all features
cargo check --all-features
cargo test --all-features

# Run interactive showcase
cargo run --example showcase
```

## 📝 License

- Library source code: **MIT** — see [LICENSE](LICENSE).
- Bundled Lucide / Feather icon paths: **ISC / MIT** — see [LICENSE-LUCIDE](LICENSE-LUCIDE).

## 👤 Author

**Bùi Thanh Xuân (klpod221)**

- Website: [klpod221.com](https://klpod221.com)
- GitHub: [@klpod221](https://github.com/klpod221)
- Email: [klpod221@gmail.com](mailto:klpod221@gmail.com)

## 🙏 Acknowledgments

- **GPUI** — For the GPU-accelerated Rust UI framework
- **Lucide** — For the crisp icon set
- **Kerminal** — Where these components were originally forged

## 📮 Support

If you encounter any issues or have ideas:

1. Check existing [Issues](https://github.com/klpod221/klpod221-ui/issues)
2. Open a new issue with details or a minimal reproduction
3. Contact via email: klpod221@gmail.com

---

<div align="center">
    <p>Made with ❤️ by klpod221</p>
    <p>⭐ Star this repository if you find it helpful!</p>
</div>
