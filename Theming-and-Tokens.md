> **Türkçe:** [Tema-ve-Tokenlar](Tema-ve-Tokenlar)

# Deep Dive: Theming and Tokens

The theme uses Tailwind CSS 4's CSS-first configuration; there is no `tailwind.config.*` file. PostCSS runs only the `@tailwindcss/postcss` plugin (`postcss.config.mjs`).

```mermaid
flowchart LR
    G["app/globals.css: @import tailwindcss"] --> TH["@theme block"]
    TH --> C["--color-macchiato-* and --color-mocha-*"]
    TH --> AN["--animate-terminal-blink + @keyframes"]
    C --> U["bg-macchiato-base, text-macchiato-mauve, ..."]
    AN --> NB["Navbar cursor: animate-terminal-blink"]
    U --> L["layout.tsx body"]
```

## Colours
The `@theme` block in `app/globals.css` defines hand-picked colours from two Catppuccin flavours:
- `--color-macchiato-*`: `base`, `text`, `mantle`, `crust`, `surface0`, `surface1`, `green`, `blue`, `mauve`, `peach`, `red`. **This is the palette the site uses.**
- `--color-mocha-*`: same names; defined but not used by any component.

Tailwind 4 generates `bg-<name>`, `text-<name>`, `border-<name>` etc. utilities from every `--color-<name>` variable. The body gets `bg-macchiato-base text-macchiato-text` in `app/layout.tsx`.

## Colour roles (usage observed in code)
| Token | Typical use |
|---|---|
| `macchiato-base` | page background |
| `macchiato-surface0` / `surface1` | card background / borders and tag background |
| `macchiato-text` | body text |
| `macchiato-blue` | project card title, hover border |
| `macchiato-red` | breadcrumb, link hover, cursor |
| `macchiato-mauve` | heading icons, selected filter |
| `macchiato-peach`, `green` | secondary accents (skill categories, detail cards) |
| `macchiato-crust` | text on a dark-filled surface (selected button) |

## Caveats
- Only names defined in `@theme` generate classes. For example `text-macchiato-surface2` is used in the code but `surface2` is not defined, so no style is applied. A new shade must be added to `@theme` first.
- The `@catppuccin/tailwindcss` and `@catppuccin/palette` packages are dependencies but `globals.css` does not import them; colours are hard-coded hex values. `next-themes` is installed but unused — there is no light/dark toggle, the site is dark only.
- Font: `app/layout.tsx` loads JetBrains Mono via `next/font/google` in weights 300–800 and applies it as a class on `body`; it is part of the terminal look.
