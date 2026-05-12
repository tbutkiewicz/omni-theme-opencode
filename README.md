# Omni Theme for OpenCode

Dark theme created by [Rocketseat](https://rocketseat.com.br) 🚀, ported to [OpenCode](https://opencode.ai).

## Color Palette

| Name         | Hex       |
|--------------|-----------|
| Background   | `#191622` |
| Current Line | `#44475A` |
| Selection    | `#41414D` |
| Foreground   | `#E1E1E6` |
| Comment      | `#483C67` |
| Cyan         | `#78D1E1` |
| Green        | `#67E480` |
| Orange       | `#E89E64` |
| Pink         | `#FF79C6` |
| Purple       | `#988BC7` |
| Red          | `#E96379` |
| Yellow       | `#E7DE79` |

## Installation

### User-wide

```bash
mkdir -p ~/.config/opencode/themes
cp omni.json ~/.config/opencode/themes/omni.json
```

### Project-specific

```bash
mkdir -p .opencode/themes
cp omni.json .opencode/themes/omni.json
```

Then set the theme in your `tui.json`:

```json
{
  "$schema": "https://opencode.ai/tui.json",
  "theme": "omni"
}
```

Or use the `/theme` command inside OpenCode and select **omni**.

## Credits

- Original Omni theme by [Rocketseat](https://github.com/getomni/omni)
- Inspired by [Dracula](https://github.com/dracula)

## License

[MIT License](LICENSE.md) © Omni Theme
