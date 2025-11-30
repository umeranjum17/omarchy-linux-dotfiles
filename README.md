# Dotfiles

My personal configuration files for Hyprland and Waybar.

## Contents

- **waybar/**: Waybar configuration
  - `config.jsonc`: Main waybar configuration
  - `style.css`: Waybar styling
  - `scripts/`: Custom scripts for waybar modules

- **hypr/**: Hyprland configuration
  - `bindings.conf`: Keybindings and shortcuts

## Installation

### Prerequisites

- Hyprland
- Waybar

### Setup

1. Clone this repository:
   ```bash
   git clone <your-repo-url> ~/dotfiles
   ```

2. Copy waybar config:
   ```bash
   cp -r ~/dotfiles/waybar/* ~/.config/waybar/
   ```

3. Copy Hyprland bindings:
   ```bash
   cp ~/dotfiles/hypr/bindings.conf ~/.config/hypr/
   ```

4. Reload Hyprland and waybar to apply changes:
   ```bash
   killall waybar
   waybar &
   ```

## Notes

- Make sure to backup your existing configs before copying
- You may need to adjust paths in the configs for your system
- Don't forget to make scripts executable if needed: `chmod +x ~/.config/waybar/scripts/*`
