<div align="center">

# ⚡ Arch + Hyprland Dotfiles

**A lightweight, keyboard-driven Wayland setup on Arch Linux — powered by Hyprland's native Lua configuration.**

[![OS](https://img.shields.io/badge/OS-Arch_Linux-1793D1?style=for-the-badge&logo=arch-linux&logoColor=white&labelColor=131517)](https://archlinux.org/)
[![WM](https://img.shields.io/badge/WM-Hyprland_0.55%2B_(Lua)-58E1FF?style=for-the-badge&logo=wayland&logoColor=white&labelColor=131517)](https://hypr.land/)
[![Bar](https://img.shields.io/badge/Bar-Waybar-83B2FF?style=for-the-badge&labelColor=131517)](https://github.com/Alexays/Waybar)
[![Terminal](https://img.shields.io/badge/Terminal-Kitty-A946F8?style=for-the-badge&labelColor=131517)](https://sw.kovidgoyal.net/kitty/)
[![Shell](https://img.shields.io/badge/Shell-Zsh_%2B_P10k-52DE33?style=for-the-badge&logo=gnu-bash&logoColor=white&labelColor=131517)](https://github.com/romkatv/powerlevel10k)

[Showcase](#-showcase) • [Wallpapers](#️-wallpapers) • [Performance](#-performance--highlights) • [Tools](#️-tools--dependencies) • [Installation](#-installation) • [Keybindings](#️-keybindings)

</div>

---

## 🎨 Showcase

<div align="center">
  <img src="screenshots/image_1.png" width="100%" alt="Desktop overview with Waybar, Fastfetch, Cava, and clock-rs">
  <p><sub><b>Desktop Overview</b> — Floating <code>kitty</code> windows with <code>fastfetch</code>, <code>cava</code>, and <code>clock-rs</code> under a minimal <code>waybar</code></sub></p>
</div>

| <img src="screenshots/image_2.png" width="100%" alt="SwayNC control center, Unimatrix, and clock-rs"> | <img src="screenshots/image_3.png" width="100%" alt="Yazi TUI file manager"> |
| :---: | :---: |
| **Control Center** — `swaync` quick toggles, MPRIS card, `unimatrix` & `clock-rs` | **File Manager** — `yazi` TUI file browser |
| <img src="screenshots/image_4.png" width="100%" alt="LunarVim, Rofi app launcher, Unimatrix, and star chart"> | <img src="screenshots/image_5.png" width="100%" alt="Hyprlock lock screen"> |
| **Launcher & Workflow** — `rofi` app launcher over LunarVim, `unimatrix` & star chart | **Lock Screen** — `hyprlock` with blurred backdrop, staggered clock & uptime |

### 🖼️ Wallpapers

Switch wallpapers on the fly via Rofi (<kbd>Super</kbd> + <kbd>W</kbd> — automatically syncs the `hyprlock` lock screen backdrop) or shuffle randomly by clicking the wallpaper icon on Waybar.

<details open>
<summary><b>Included Wallpapers (4)</b></summary>

| <img src="wallpapers/Arizona.webp" width="100%" alt="Arizona wallpaper"> | <img src="wallpapers/Sunset.webp" width="100%" alt="Sunset wallpaper"> |
| :---: | :---: |
| **Arizona** (`Arizona.webp`) | **Sunset** (`Sunset.webp`) |
| <img src="wallpapers/Julianne%20Stingray.jpg" width="100%" alt="Julianne Stingray wallpaper"> | <img src="wallpapers/Forest.webp" width="100%" alt="Forest wallpaper"> |
| **Julianne Stingray** (`Julianne Stingray.jpg`) | **Forest** (`Forest.webp`) |

</details>

---

## 🚀 Performance & Highlights

Built to run smoothly even on laptops and desktops **without a dedicated GPU**.

| Metric | Idle Footprint | Notes |
| :--- | :--- | :--- |
| **CPU Usage** | `2–4%` | Tested on integrated Intel graphics |
| **RAM Usage** | `300–400 MB` | `Hyprland` + `Waybar` + `SwayNC` combined |
| **Config Format** | `Lua` (`hyprland.lua`) | Native Hyprland **v0.55+** Lua API |

- **Modular Rofi Suite** — Dedicated themes for App Launcher, Clipboard History (with image preview support), Emoji Picker, and Wallpaper Switcher.
- **Top Pill Waybar** — Live weather (`wttr.in`), Pacman update counter, CPU/battery telemetry, MPRIS media status, SwayNC indicator, and one-click `wlogout`.
- **Smooth Eye Candy, Low Overhead** — Tuned blur, rounded corners, custom cubic-bezier animations, `awww` animated wallpaper transitions, and `hyprsunset` night light (`4800K`).

---

## 📁 Repository Layout

```text
dotfiles/
├── .config/
│   ├── cava/          # Audio visualizer config & color themes
│   ├── clock-rs/      # Terminal digital clock configuration
│   ├── fastfetch/     # System fetch layout & icons
│   ├── hypr/          # Hyprland Lua config, colors, hyprlock & weather script
│   ├── kitty/         # GPU terminal styling, keymaps & cursor trail
│   ├── rofi/          # App launcher, cliphist, emoji & wallpaper menus
│   ├── swaync/        # Notification daemon & control center CSS
│   ├── waybar/        # Top status bar config, styles & helper scripts
│   ├── wlogout/       # Power/session menu layout & icons
│   └── yazi/          # TUI file manager config, keymaps & slate flavor
├── screenshots/       # Desktop & lock screen previews
├── wallpapers/        # Curated wallpaper collection
└── .p10k.zsh          # Powerlevel10k Zsh prompt theme
```

---

## 🛠️ Tools & Dependencies

> Every component can be swapped out for your preferred alternative in `.config/hypr/hyprland.lua`.

| Component | Role | Key Dependencies / Extras |
| :--- | :--- | :--- |
| **Hyprland** (`hypr*`) | Wayland compositor & ecosystem | `hyprlock`, `hyprshot`, `hyprsunset`, `wl-clipboard`, `cliphist` |
| **Waybar** | Top status bar | `playerctl`, `pacman-contrib`, `networkmanager`, `brightnessctl`, `pavucontrol`, `python`, `python-requests` |
| **SwayNC** | Notification & control center | `blueman`, `network-manager-applet`, `pavucontrol`, `playerctl` |
| **Rofi** | App, clipboard, emoji & wallpaper menus | `cliphist`, `rofi-emoji`, `noto-fonts-emoji` |
| **awww** | Animated Wayland wallpaper daemon | Used by Rofi & Waybar wallpaper switchers |
| **wlogout** | Session & power menu | Triggered via Waybar or <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>E</kbd> |
| **Kitty** | GPU-accelerated terminal | `ttf-firacode-nerd` |
| **Yazi** | TUI file manager | `mupdf`, `glow`, `swayimg` *(optional previews)* |
| **Thunar** | GUI file manager | Default `$fileManager` (<kbd>Super</kbd> + <kbd>E</kbd>) |
| **Fastfetch** | System information tool | `ttf-firacode-nerd`, `ttf-jetbrains-mono-nerd` |
| **Cava** / **clock-rs** | Audio visualizer & CLI clock | `pipewire` |

### Install Packages (Arch Linux)

**Core packages (`pacman`):**

```bash
sudo pacman -S hyprland hyprlock hyprshot hyprsunset waybar swaync rofi rofi-emoji \
     kitty yazi cava fastfetch cliphist wl-clipboard pipewire playerctl \
     pacman-contrib networkmanager brightnessctl pavucontrol python python-requests \
     ttf-jetbrains-mono-nerd ttf-firacode-nerd noto-fonts-cjk noto-fonts-emoji
```

**Optional integrations & AUR utilities:**

```bash
# Optional GUI & Yazi preview helpers
sudo pacman -S blueman thunar network-manager-applet mupdf glow swayimg

# AUR packages (via paru or yay)
paru -S awww wlogout clock-rs-git
```

---

## 📦 Installation

> [!IMPORTANT]
> Back up your existing `~/.config` directory before installing.  
> **Hyprland v0.55+** is required for native `hyprland.lua` configuration support.

```bash
# 1. Clone the repository
git clone --depth=1 https://github.com/a1zt/dotfiles.git
cd dotfiles

# 2. Copy configurations
mkdir -p ~/.config ~/Pictures/wallpapers
cp -r .config/* ~/.config/

# 3. Install wallpapers & ensure helper scripts are executable
cp -r wallpapers/* ~/Pictures/wallpapers/
chmod +x ~/.config/rofi/*/launcher.sh \
         ~/.config/rofi/cliphist/cliphist-img.sh \
         ~/.config/waybar/scripts/*.sh \
         ~/.config/waybar/scripts/*.py \
         ~/.config/hypr/scripts/*.py
```

> [!TIP]
> **Zsh & Powerlevel10k Prompt:** Install [`zsh`](https://github.com/zsh-users/zsh) and [`powerlevel10k`](https://github.com/romkatv/powerlevel10k), then copy the prompt config to your home directory:
> ```bash
> cp .p10k.zsh ~/.p10k.zsh
> ```

---

## ⌨️ Keybindings

### 🚀 Applications & System
| Action | Keybinding |
| :--- | :--- |
| Open Terminal (`kitty`) | <kbd>Super</kbd> + <kbd>Q</kbd> |
| Open File Manager (`thunar`) | <kbd>Super</kbd> + <kbd>E</kbd> |
| Toggle Notification Panel (`swaync`) | <kbd>Super</kbd> + <kbd>N</kbd> |
| Power / Logout Menu (`wlogout`) | <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>E</kbd> |
| Exit Hyprland | <kbd>Super</kbd> + <kbd>M</kbd> |

### 🔍 Rofi Menus
| Action | Keybinding |
| :--- | :--- |
| App Launcher | <kbd>Super</kbd> + <kbd>D</kbd> |
| Clipboard History (`cliphist`) | <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>V</kbd> |
| Emoji Picker | <kbd>Super</kbd> + <kbd>G</kbd> |
| Wallpaper Switcher | <kbd>Super</kbd> + <kbd>W</kbd> |

### 🖼️ Screenshots (`hyprshot`)
| Action | Keybinding |
| :--- | :--- |
| Capture Full Output | <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd> |
| Capture Active Window | <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>W</kbd> |
| Capture Region (to Clipboard) | <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> |

### 🪟 Window Management
| Action | Keybinding |
| :--- | :--- |
| Close / Kill Active Window | <kbd>Super</kbd> + <kbd>C</kbd> |
| Toggle Floating | <kbd>Super</kbd> + <kbd>V</kbd> |
| Toggle Pseudotile (Dwindle) | <kbd>Super</kbd> + <kbd>P</kbd> |
| Toggle Split (Dwindle) | <kbd>Super</kbd> + <kbd>J</kbd> |
| Drag to Move / Resize Window | <kbd>Super</kbd> + <kbd>LMB</kbd> / <kbd>RMB</kbd> |

### 🎯 Focus, Resize & Swap
| Action | Keybinding |
| :--- | :--- |
| Focus Left / Right / Up / Down | <kbd>Super</kbd> + <kbd>←</kbd> / <kbd>→</kbd> / <kbd>↑</kbd> / <kbd>↓</kbd> |
| Resize Window | <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>←</kbd> / <kbd>→</kbd> / <kbd>↑</kbd> / <kbd>↓</kbd> |
| Swap Window Left / Right / Up / Down | <kbd>Super</kbd> + <kbd>H</kbd> / <kbd>J</kbd> / <kbd>K</kbd> / <kbd>L</kbd> |

### 🗂️ Workspaces & Zoom
| Action | Keybinding |
| :--- | :--- |
| Switch to Workspace 1–10 | <kbd>Super</kbd> + <kbd>1</kbd>–<kbd>0</kbd> |
| Move Window to Workspace 1–10 | <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>1</kbd>–<kbd>0</kbd> |
| Toggle Scratchpad (`magic`) | <kbd>Super</kbd> + <kbd>S</kbd> |
| Move Window to Scratchpad | <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> |
| Cycle Workspaces | <kbd>Super</kbd> + <kbd>Scroll Up/Down</kbd> *(or 3-finger swipe)* |
| Toggle Magnifier (`1.5×` / `1.0×`) | <kbd>Super</kbd> + <kbd>Z</kbd> |
| Zoom In / Out | <kbd>Super</kbd> + <kbd>Numpad +</kbd> / <kbd>-</kbd> |

### 🗃️ Terminal & Yazi Shortcuts
| Action | Keybinding |
| :--- | :--- |
| Kitty: New Tab (in CWD) / Close Tab | <kbd>F1</kbd> / <kbd>F2</kbd> |
| Yazi: Copy Path / Directory / Filename | <kbd>y</kbd> → <kbd>p</kbd> / <kbd>d</kbd> / <kbd>f</kbd> |
| Yazi: Jump to Downloads / Documents / Pictures | <kbd>1</kbd> / <kbd>2</kbd> / <kbd>3</kbd> |
| Yazi: Calculate Size | <kbd>`</kbd> |

---

> [!NOTE]
> Hardware setups vary (monitor scaling, backlight devices, interface names). If something doesn't behave as expected on your machine, feel free to [open an issue](https://github.com/a1zt/dotfiles/issues).

<div align="center">
  <sub>Maintained by <a href="https://github.com/a1zt"><b>a1zt</b></a> • <a href="https://github.com/a1zt/dotfiles">github.com/a1zt/dotfiles</a></sub>
</div>
