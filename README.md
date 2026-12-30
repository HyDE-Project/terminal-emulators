# terminal-emulators

Wallbash templates for terminal emulators that works on HyDE.

- [Alacritty](https://github.com/HyDE-Project/terminal-emulators/tree/main/alacritty)
- [Foot](https://github.com/HyDE-Project/terminal-emulators/tree/main/foot)
- [Kitty](https://github.com/HyDE-Project/terminal-emulators/tree/main/kitty)
- [Warp](https://github.com/HyDE-Project/terminal-emulators/tree/main/warp)
- [Wezterm](https://github.com/HyDE-Project/terminal-emulators/tree/main/wezterm)
- [Witty](https://github.com/HyDE-Project/terminal-emulators/tree/main/witty)

## Usage

Check each directory for instructions.

### Difference Between always and theme

- **always**: This directory is always used regardless of the theme mode or wallbash mode.
- **theme**: This directory attempts to find the theme template (if changing themes,in theme mode and reload_flag is on) and falls back to using the dominant color of the wallpapers if no template is available or in wallbash mode.

## TODO

- Dedicated installation
- Dynamically change terminal colors through escape sequence.

## Contributions

- Create a directory for a terminal emulator, inside that folder will be the dcol file and a README on how to use it. If external script is needed include it and be sure to explain how it works and how to use it.
- Enhance the template by adding more contrast to some elements.
- Avoid making breaking changes.
- Make readme comprehensive
- Put better screenshots for the READEME
- Feel free to open a PR for color corrections!

