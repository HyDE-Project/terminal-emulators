# Witty Terminal

## With HyDE

Select the `witty` dot during install, or deploy it directly using `dots.toml` in the repository root.

| File | Deployed to | Managed |
| --- | --- | --- |
| `hyde` | `$XDG_CONFIG_HOME/witty/hyde` | replaced on update |
| `config.witty` | `$XDG_CONFIG_HOME/witty/config.witty` | yours, never overwritten |
| `witty.dcol` | `$XDG_DATA_HOME/wallbash/theme/witty.dcol` | replaced on update |

## Manual setup

1. Copy `witty.dcol` into `~/.local/share/wallbash/theme/` (or `~/.config/hyde/wallbash/theme/` / `~/.config/hyde/wallbash/always/`).
2. Copy `hyde` and `config.witty` into `~/.config/witty/`.
3. Ensure `~/.config/witty/` exists before running Wallbash, then run `hyde-shell reload`.

If you already have a `~/.config/witty/config.witty`, add this line instead of replacing it:

```ini
config-file = hyde
```

## How theme reloads work

`witty.dcol` renders to `$XDG_CONFIG_HOME/witty/theme` and signals running `witty` processes with `SIGUSR2`, which Witty handles for live config reload. `hyde` includes `theme` with the optional `?` prefix so a fresh install starts cleanly before the first Wallbash render.

## References

- [Witty Terminal](https://witty-terminal.github.io/)
- [Witty Terminal repository](https://github.com/witty-terminal/witty)
