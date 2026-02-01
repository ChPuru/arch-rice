# My Custom Arch Rice 🍚

A personalized Hyprland rice combining the best elements from three sources.

## Features

| Source | Components |
|--------|------------|
| **hyprland-winter** | EWW widgets, dunst, spotify/discord theming |
| **summer-day-and-night** | Waybar, day/night themes, hyprpaper |
| **my-hypr-rice** | Rofi menus, wlogout, swaync, fastfetch, zsh config, enhanced scripts |

## Structure

```
my-rice/
├── dots/              # App theming (dunst, spotify, discord)
├── eww/               # EWW widgets and bar
├── fastfetch/         # System info config
├── hypr/              # Hyprland configs + keybinds
├── kitty/             # Terminal (everforest + winter)
├── rofi/              # Launcher menus (wifi, emoji, wallpaper)
├── scripts/           # Original utility scripts
├── scripts-enhanced/  # Advanced scripts (DarkLight, volume, etc)
├── shell/             # Zsh config with zinit
├── swaync/            # Styled notifications
├── wallpapers/        # Combined wallpaper collection
├── waybar/            # Status bar with Everforest
├── wlogout/           # Power menu with icons
├── wofi/              # Launcher (summer + winter)
└── theme.conf         # Base theme configuration
```

## Key Scripts

| Script | Purpose | Keybind |
|--------|---------|---------|
| `DarkLight.sh` | Toggle dark/light mode | `Super + F5` |
| `ScreenShot.sh` | Advanced screenshots | `Print` |
| `Wlogout.sh` | Power menu | `Super + X` |
| `wifi-rofi.sh` | WiFi selector | via rofi |
| `GameMode.sh` | Gaming optimizations | `Super + Alt + G` |

## Installation

See [INSTALL.md](INSTALL.md) for full setup instructions.

## Credits

- [hyprland-winter](https://github.com/AmadeusWM/dotfiles-hyprland)
- [summer-day-and-night](https://github.com/)
- [my-hypr-rice](https://github.com/)
