# Installation Guide

## Quick Install (Arch Linux)

```bash
# Core packages
sudo pacman -S hyprland sddm xdg-desktop-portal-hyprland kitty wofi waybar dunst \
  hyprpaper pipewire pipewire-pulse wireplumber pulseaudio-utils pavucontrol \
  playerctl brightnessctl wl-clipboard grim slurp thunar polkit-kde-agent python \
  ttf-font-awesome noto-fonts noto-fonts-emoji zsh

# AUR packages (needs yay)
yay -S eww-wayland cliphist swappy swaync wlogout rofi-wayland \
  ttf-jetbrains-mono-nerd ttf-nerd-fonts-symbols bibata-cursor-theme
```

## Copy Configs

```bash
# Create directories
mkdir -p ~/.config/{hypr,kitty,wofi,waybar,dunst,rofi,swaync,wlogout,fastfetch}

# Copy configs
cp -r my-rice/hypr/* ~/.config/hypr/
cp -r my-rice/kitty/* ~/.config/kitty/
cp -r my-rice/wofi/* ~/.config/wofi/
cp -r my-rice/waybar/* ~/.config/waybar/
cp -r my-rice/rofi/* ~/.config/rofi/
cp -r my-rice/swaync/* ~/.config/swaync/
cp -r my-rice/wlogout/* ~/.config/wlogout/
cp -r my-rice/fastfetch/* ~/.config/fastfetch/
cp -r my-rice/eww ~/.config/

# Shell config (optional)
cp my-rice/shell/.zshrc ~/.zshrc

# Scripts
cp -r my-rice/scripts-enhanced/* ~/.config/hypr/scripts/
chmod +x ~/.config/hypr/scripts/*.sh
```

## Enable Services

```bash
sudo systemctl enable sddm
systemctl --user enable pipewire wireplumber
```

## First Boot Checklist

- [ ] SDDM login → select Hyprland
- [ ] `Super+Enter` → terminal
- [ ] `Super+Space` → rofi launcher
- [ ] `Super+X` → power menu
- [ ] `Super+F5` → toggle dark/light
