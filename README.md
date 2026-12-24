# zen-ink

Zen Ink, the theme ZenTerm ships with, for the tools you run inside it.

[Install](#install) · [Palette](#palette)

Blue-black ink with a mint accent. Every file here uses the same palette.

| Tool | Where |
| --- | --- |
| [ZenTerm](https://github.com/praxis-labs-io/zen-term) | `zenterm/zen-ink` |
| [Neovim](https://github.com/praxis-labs-io/zen-theme.nvim) | the `zen-ink` colorscheme in zen-theme.nvim |
| [zen-linear](https://github.com/praxis-labs-io/zen-linear) | built in as `zen_ink` |
| [zen-octo](https://github.com/praxis-labs-io/zen-octo) | `zen-octo/zen-ink.yml` |
| [zen-review](https://github.com/praxis-labs-io/zen-review) | `zen-review/zen-ink.json` |
| [lazygit](https://github.com/jesseduffield/lazygit) | `lazygit/zen-ink.yml` |
| [lazydocker](https://github.com/jesseduffield/lazydocker) | `lazydocker/zen-ink.yml` |
| [yazi](https://github.com/sxyazi/yazi) | `yazi/zen-ink.yazi` |
| [btop](https://github.com/aristocratos/btop) | `btop/zen-ink.theme` |
| [fzf](https://github.com/junegunn/fzf) | `fzf/zen-ink.sh` |
| [bat](https://github.com/sharkdp/bat) | `bat/zen-ink.tmTheme` |
| [Chroma](https://github.com/alecthomas/chroma) | `chroma/zen-ink.xml` |

Zen Paper is its light counterpart: warm paper, blue-black ink and a cobalt accent. It
covers ZenTerm and Neovim so far.

| Tool | Where |
| --- | --- |
| [ZenTerm](https://github.com/praxis-labs-io/zen-term) | `zenterm/zen-paper` |
| [Neovim](https://github.com/praxis-labs-io/zen-theme.nvim) | the `zen-paper` colorscheme in zen-theme.nvim |

## Palette

| Role | Color |
| --- | --- |
| Background | `#0a0d14` |
| Surface | `#161b26` |
| Selection | `#1c2536` |
| Foreground | `#dce3ee` |
| Subtle | `#c3ccda` |
| Muted | `#4a5468` |
| Accent (mint) | `#6ee6b8` |
| Cobalt | `#6e9bff` |
| Amber | `#ebc17a` |
| Coral | `#f2707a` |
| Violet | `#b58cff` |
| Cyan | `#5cc8e0` |

Muted is for borders and rules. Text that should step back takes subtle.

Zen Paper:

| Role | Color |
| --- | --- |
| Background | `#f6f5f1` |
| Surface | `#e7e6e2` |
| Selection | `#d6ddec` |
| Foreground | `#1f2738` |
| Subtle | `#565f73` |
| Muted | `#667083` |
| Accent (cobalt) | `#2f5dd3` |
| Jade | `#0a7355` |
| Amber | `#d99000` |
| Coral | `#b5344a` |
| Violet | `#7a48c6` |
| Cyan | `#087083` |

On Zen Paper both subtle and muted are text colors, and each holds 4.5:1 on the background.
So does every hue but amber, which stays bright enough to read as a warm yellow.

## Install

### ZenTerm

ZenTerm bundles Zen Ink, so `theme = zen-ink` in `~/.config/zen-term/config` works
without this file. Its chrome accent is cobalt by default. Add `accent-color = green`
to match the mint the other tools here use.

To edit the values, copy `zenterm/zen-ink` to `~/.config/zen-term/themes/zen-ink`. A
file there shadows the bundled theme of the same name.

Zen Paper works the same way: `theme = zen-paper`, with `zenterm/zen-paper` as the file to
copy. ZenTerm bundles it from the release after 2.1.0.

### Neovim

Install [zen-theme.nvim](https://github.com/praxis-labs-io/zen-theme.nvim). It ships the
`zen-ink` colorscheme and switches to it when ZenTerm runs Zen Ink. It ships `zen-paper`
for Zen Paper too.

### zen-linear

Set `"theme": "zen_ink"` in `~/.config/zen-linear/config.json`.

### zen-octo

Merge the `theme` block from `zen-octo/zen-ink.yml` into `~/.zen-octo/config.yml`.
zen-octo builds its colors from the terminal it runs in, so inside ZenTerm on Zen
Ink it is close already. The file pins Zen Ink in any terminal.

### zen-review

Copy `zen-review/zen-ink.json` to the path `zen-review config path` prints, or merge
its keys into the file there. zen-review bundles the `zen-ink` syntax style, so
`syntaxTheme` needs nothing else. The file pins Zen Ink in any terminal.

### lazygit

Paste the `gui` block from `lazygit/zen-ink.yml` into your lazygit `config.yml`, or
layer the file over yours, later files winning:

```sh
LG_CONFIG_FILE="$HOME/.config/lazygit/config.yml,/path/to/zen-ink/lazygit/zen-ink.yml" lazygit
```

### lazydocker

Paste the `gui` block from `lazydocker/zen-ink.yml` into lazydocker's `config.yml`.

### yazi

Link the flavor into yazi's flavors folder:

```sh
mkdir -p ~/.config/yazi/flavors
ln -s /path/to/zen-ink/yazi/zen-ink.yazi ~/.config/yazi/flavors/zen-ink.yazi
```

Then in `~/.config/yazi/theme.toml`:

```toml
[flavor]
dark = "zen-ink"
```

A key set in `theme.toml` itself beats the flavor, so remove any color you set there.

### btop

Copy the theme into btop's themes folder:

```sh
mkdir -p ~/.config/btop/themes
cp /path/to/zen-ink/btop/zen-ink.theme ~/.config/btop/themes/
```

Then set `color_theme = "zen-ink"` in `~/.config/btop/btop.conf`, or pick it under
Options.

### fzf

Source `fzf/zen-ink.sh` after you set your own `FZF_DEFAULT_OPTS`, or copy its
`--color` lines into them.

### bat

```sh
mkdir -p "$(bat --config-dir)/themes"
cp /path/to/zen-ink/bat/zen-ink.tmTheme "$(bat --config-dir)/themes/"
bat cache --build
```

Then add `--theme=zen-ink` to `$(bat --config-file)`. fzf previews that run through
bat pick it up too.

### Chroma

`chroma/zen-ink.xml` is a Chroma XML style, for any tool built on Chroma that loads
styles from a file. zen-review already bundles it.

## License

[MIT](LICENSE).

Part of the [Zen family](https://github.com/praxis-labs-io) from Praxis Labs.
