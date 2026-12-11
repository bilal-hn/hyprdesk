# hyprdesk

A minimal, modular, and functionality-first Hyprland desktop environment built for **CachyOS** (Arch Linux). Designed to stay lightweight with zero unnecessary background bloat, single-folder configuration management, and custom shell/C tooling for window management, status bar morphing, and dynamic theming.

---

## Core Philosophy

- **Zero Unnecessary Bloat:** Avoids heavy background daemons, Electron/webview overlays, and high-RAM consumers.
- **Single-Folder Management:** All application configs, scripts, and themes live in one repository and are symlinked into `~/.config/`.
- **Modular & Scriptable:** Built component-by-component using clean Bash scripts, Waybar, Quickshell (QML), and a custom C layer-shell animation helper.

---

## Repository Structure

```text
hyprdesk/
├── config/
│   ├── hypr/         # Hyprland compositor, hypridle, hyprlock, and XDPH configs
│   ├── waybar/       # Dual-mode Waybar configs (compact island & expanded bar) + CSS
│   ├── quickshell/   # QML dashboard & wallpaper picker overlay (shell.qml, Theme.qml)
│   ├── kitty/        # Kitty terminal configuration
│   ├── rofi/         # Application launcher configuration
│   ├── hellpaper/    # Wallpaper tooling config
│   └── satty/        # Screenshot annotation tool config
├── scripts/
│   ├── link.sh               # Safe symlink installer with automatic timestamped backups
│   ├── waybar-controller.sh  # Dual-state bar mode & SIGUSR1 visibility controller
│   ├── bar-morph.c           # C/GTK3/Cairo layer-shell morphing animation binary
│   ├── toggle-dashboard.sh   # Quickshell dashboard launcher & tab IPC controller
│   ├── wallpaper-picker.sh   # Quickshell horizontal wallpaper picker launcher
│   └── apply-wallpaper.sh    # awww-daemon wallpaper transition & theme sync script
└── themes/                   # Curated color schemes and wallpapers
```

---

## Key Components & Tooling

### 1. Safe Symlink Deployment (`scripts/link.sh`)
Automatically links every folder inside `config/` to `${XDG_CONFIG_HOME:-$HOME/.config}`. If an existing non-symlink configuration directory is detected, it creates a timestamped backup (`*.bak.<epoch>`) before linking.

### 2. Dual-Mode Waybar & Morphing Controller (`scripts/waybar-controller.sh`, `scripts/bar-morph.c`)
- **Dual-State Toggling:** Switches Waybar between a **Compact Island** pill and an **Expanded Control Bar**, persisting state in `${XDG_CACHE_HOME:-$HOME/.cache}/hyprdesk/`.
- **Visibility Control:** Toggles bar visibility via `SIGUSR1` signals while dynamically adjusting Hyprland top gaps (`BAR_TOP_GAP=40`).
- **Custom C Animation (`bar-morph.c`):** Built with **GTK3**, **gtk-layer-shell**, and **Cairo** to render smooth 700ms geometry transitions between the compact pill and expanded 3-island layout.

### 3. Quickshell Dashboard & Wallpaper Pipeline (`config/quickshell/`, `scripts/`)
- **Dashboard (`toggle-dashboard.sh`):** Ensures `quickshell` is running and opens specific tabs (`home`, `network`, `bluetooth`, `audio`, `system`, `power`, `session`) over Quickshell IPC.
- **Wallpaper Picker & Sync (`wallpaper-picker.sh`, `apply-wallpaper.sh`):** Launches `awww-daemon` via `systemd-run --user` when needed, applies smooth fade transitions (`awww img`), and caches the active wallpaper for `hyprlock`.

---

## Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/bilal-hn/hyprdesk.git
   cd hyprdesk
   ```

2. **Symlink configurations to `~/.config/`:**
   ```bash
   ./scripts/link.sh
   ```

3. **(Optional) Compile `bar-morph.c`:**
   ```bash
   gcc scripts/bar-morph.c -o scripts/bar-morph $(pkg-config --cflags --libs gtk+-3.0 gtk-layer-shell-0 cairo) -lm
   ```

---

## Dependencies

- **Compositor & Session:** `hyprland`, `hyprlock`, `hypridle`, `xdg-desktop-portal-hyprland`
- **Bar, Launcher & Shell:** `waybar`, `quickshell`, `rofi`, `kitty`, `satty`
- **Wallpaper & Transitions:** `awww` (`awww-daemon`), `systemd` (user units)
- **Build Dependencies (for `bar-morph.c`):** `gcc`, `gtk3`, `gtk-layer-shell`, `cairo`
