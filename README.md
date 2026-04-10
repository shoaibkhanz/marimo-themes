# Marimo Themes

Custom themes for [marimo](https://github.com/marimo-team/marimo) notebooks.

## Available Themes

### Yugen

A dark theme based on the [Yugen](https://github.com/bettervim/yugen.nvim) Neovim colorscheme. Minimalist, high-contrast, with warm amber accents.

| Token | Hex | Role |
|-------|-----|------|
| Background | `#000000` | Pure black |
| Foreground | `#D4D4D4` | Main text |
| Muted | `#A9A9A9` | Secondary text |
| Border | `#303030` | Cell borders, separators |
| Primary | `#FFBE89` | Accent — links, focus rings, active states |
| Success | `#7EAB8E` | Green |
| Warning | `#FFF2AF` | Yellow |
| Error | `#F57A7A` | Red |

## Installation

### Per-project (recommended)

Add to your `pyproject.toml`:

```toml
[tool.marimo.display]
custom_css = ["path/to/yugen.css"]
```

### Per-notebook

```python
app = marimo.App(css_file="path/to/yugen.css")
```

### Global

Copy the CSS file and add to `~/.config/marimo/marimo.toml`:

```toml
[display]
custom_css = ["/absolute/path/to/yugen.css"]
```

> **Note**: Global `custom_css` may not apply reliably in all marimo versions.
> Per-project `pyproject.toml` is the most reliable method.

## Creating a Theme

1. Copy `themes/yugen/yugen.css` as a starting point
2. Modify the color values in the `.dark, .dark-theme, :root` block
3. Key variables to override:

| Variable | Controls |
|----------|----------|
| `--background` | Page background |
| `--card` | Cell container background |
| `--border` | Cell borders, separators |
| `--primary` | Accent color (buttons, links, focus) |
| `--cm-background` | CodeMirror code editor background |
| `--cm-comment` | Code comment color |
| `--gray-1` to `--gray-12` | Radix gray scale (used everywhere) |
| `--slate-1` to `--slate-12` | Radix slate scale (editor areas) |

> **Important**: Use `!important` on all variable overrides.
> Marimo's built-in `csstools-light-dark-toggle` polyfill will override plain `:root` values.
> Target `.dark, .dark-theme, :root` to match marimo's specificity.

## Requirements

- Marimo >= 0.9.14
- Dark mode enabled in marimo settings (`theme = "dark"`)

## License

MIT
