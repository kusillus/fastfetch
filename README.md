# Fastfetch Personal Configuration

![Fastfetch Custom Setup](screenshot.png)

Custom fastfetch configuration featuring minimalist system info modules, colored Nerdfonts icons, and custom kitty-direct image logos.

## Quick path

To set up this configuration on your machine:

1. Copy this repository to your fastfetch configuration directory:
   ```bash
   mkdir -p ~/.config/fastfetch
   cp config.jsonc ~/.config/fastfetch/
   cp -r logo ~/.config/fastfetch/
   ```
2. Verify you have a terminal that supports kitty-direct graphics (e.g., Kitty, WezTerm) and has Nerdfonts installed.
3. Run fastfetch to see the customized layout:
   ```bash
   fastfetch
   ```

## Details

| Topic | Decision |
|-------|----------|
| **Logo** | Set to `kitty-direct` utilizing local PNG assets located in `logo/` (defaulting to `asset_4.png`). |
| **Icons** | Nerdfont symbols replacing default module headers. |
| **Modules** | Streamlined OS, USER (runs a custom shell command), CPU, Memory, Disk (for root partition), and Uptime. |
| **Color Bar** | Custom UTF-8 colored dot bar at the bottom for color preview. |

## Checklist

- [ ] Fastfetch version matches the latest schemas.
- [ ] Nerdfonts are configured on the host terminal.
- [ ] Kitty image protocol is supported by the terminal.

## Next step

Learn more about fastfetch module options in the official [Fastfetch Wiki](https://github.com/fastfetch-cli/fastfetch/wiki).
