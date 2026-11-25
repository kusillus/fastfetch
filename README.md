# fastfetch-dotfiles

![Fastfetch Custom Setup](screenshot.png)

Personal fastfetch configuration featuring minimalist system info modules, colored Nerdfonts icons, and custom kitty-direct image logos.

## Quick path

To set up this configuration on your machine:

1. Clone the repository and symlink it into your fastfetch configuration directory (edits in the repo apply immediately):
   ```bash
   git clone git@github.com:kusillus/fastfetch-dotfiles.git ~/Code/fastfetch-dotfiles
   mkdir -p ~/.config/fastfetch
   ln -sfn ~/Code/fastfetch-dotfiles/config.jsonc ~/.config/fastfetch/config.jsonc
   ln -sfn ~/Code/fastfetch-dotfiles/logo ~/.config/fastfetch/logo
   ```
2. Verify you have a terminal that supports kitty-direct graphics (e.g., Kitty, WezTerm) and has Nerdfonts installed.
3. Run fastfetch to see the customized layout:
   ```bash
   fastfetch
   ```
4. Optional: show it on every new Kitty window by adding this to `~/.zshrc`:
   ```bash
   if [[ $TERM == xterm-kitty ]] && (( $+commands[fastfetch] )); then
     fastfetch
   fi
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
