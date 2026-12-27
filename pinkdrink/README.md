# Pinkdrink

A styleguide for small web apps: a calm, plum-dark interface with a few loud stickers in it. The colors are Pinkdrink, my own spin on Catppuccin Mocha, and the shapes come from the glass: round things, outlined in ink, settled at the bottom.

- **See it:** open [`index.html`](index.html), in dark and light.
- **Use it:** tell an agent to follow this folder. The rules are in [`AGENTS.md`](AGENTS.md), which works for people too.

| File | What it is |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | Every rule: setup, color, type, layout, parts, words and a final checklist |
| [`tokens.css`](tokens.css) | Every color, font, radius, shadow and duration, as CSS variables |
| [`components.css`](components.css) | Buttons, cards, fields, badges and motifs in plain CSS |
| [`tailwind.css`](tailwind.css) | The tokens and components for Tailwind CSS v4 |
| [`art/`](art) | The mark, the drawings and the pearl strip |

## About the colors

Pinkdrink is a flavor I made. It keeps Mocha's accents and swaps its blue-gray neutrals for pink and plum ones. It isn't one of Catppuccin's official flavors.

Dark is the Pinkdrink palette, with mantle for the page and base for cards. One role departs from it: `--muted` is `#453748`, because surface0 looks brown next to base.

Pinkdrink has no light version, so the light theme was made for this guide and isn't part of the flavor. The pastels stay the same, the surfaces turn milky, and the main button turns berry.

| Pair | Lowest contrast |
| --- | --- |
| Ink on any accent used as a fill | 8.0:1 |
| Control borders on page or card, both themes | 3.2:1 |
| Dark: `--foreground` on page or card | 9.7:1 |
| Dark: `--muted-foreground` on page or card | 6.3:1 |
| Dark: text tones on page or card | 5.9:1 |
| Light: `--muted-foreground` on page or card | 5.8:1 |
| Light: text tones on page or card | 5.6:1 |

## Credits

Pinkdrink is by [b-ggs](https://github.com/b-ggs), and lives in my Catppuccin forks, such as [catppuccin-nvim](https://github.com/b-ggs/catppuccin-nvim). It's based on Mocha from [Catppuccin](https://github.com/catppuccin/catppuccin) (MIT).
