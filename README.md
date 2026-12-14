# Bingkui design system

Design tokens and base CSS for the Bingkui tea website, direction A "glacier" (adopted 2026-12-12): white pages, deep blue-grey text, one teal primary colour, sans-serif headings and three corner sizes.

## Contents

| Path | What it is |
| --- | --- |
| `tokens/tokens.css` | CSS custom properties and `@font-face` rules |
| `tokens/tokens.json` | The same values in JSON, for tools and other platforms |
| `css/base.css` | Type, layout, section, button, card, notice and tag styles, scoped under `[data-bk]` |
| `fonts/` | Outfit 400 / 500 / 600 (Latin subset) and its SIL Open Font License |
| `examples/index.html` | A specimen page that shows every token and component |

## Use

```html
<link rel="stylesheet" href="tokens/tokens.css">
<link rel="stylesheet" href="css/base.css">
<body data-bk> ... </body>
```

Open `examples/index.html` in a browser to see the specimen. No build step.

## Colour

| Token | Value | Use |
| --- | --- | --- |
| `--paper` | `#ffffff` | Page |
| `--cream` / `--sage` | `#f4f7f9` / `#eef3f6` | Pale blocks, outline-button hover |
| `--notice` | `#d9edf1` | Notice blocks |
| `--forest` | `#0f2a3d` | Dark band and footer |
| `--ink` / `--text` | `#0f2a3d` | Headings and body text |
| `--muted` | `#51606e` | Secondary text |
| `--line` / `--line-strong` / `--field-line` | `#dde3e8` / `#b8c2cc` / `#8794a1` | Hairlines, control borders, form fields |
| `--primary` / `--primary-hover` | `#0b7285` / `#095a69` | Primary button, section rule, focus |
| `--accent` | `#0b6e80` | Eyebrows and small labels |
| `--danger` | `#a3261b` | Errors |
| `--on-dark` / `--on-dark-soft` / `--on-dark-muted` | `#ffffff` / `#d5dee5` / `#b4c0cb` | Headings, running text and notes on the dark band |

Contrast (WCAG 2.x): body text on white 14.8:1, muted text on white 6.47:1, white on primary 5.59:1, white on primary-hover 7.84:1, accent on white 5.91:1, soft text on the dark band 10.86:1, muted text on the dark band 7.99:1. All pass AA for normal text.

## Type, space and motion

- Body: Outfit 400, 16px / 1.6, measure 66ch.
- Headings: Outfit 600 drawn at 90% under the family name `Bingkui Heading`, with Arial Bold and Roboto Bold stand-ins sized to match, so lines do not jump when the font arrives. H1 `clamp(40px, 4.6vw, 66px)`, H2 `clamp(32px, 3.6vw, 52px)`, H3 24px, line height 1.1.
- Eyebrow: 13px, weight 500, letter-spacing 0.32em, uppercase, accent colour, short rules on both sides.
- Corners: 20px for cards and large pictures, 12px for small blocks and fields, pill for buttons and tags.
- Layout: max width 1440px, gutter `clamp(20px, 4.45vw, 64px)`, section padding `clamp(56px, 7vw, 96px)`.
- Focus: 2px solid ring, 3px offset; white on the dark band.
- Motion: one 160ms ease on hover. All animation and transition stop under `prefers-reduced-motion: reduce`.

## Not included

The Bingkui name, wordmark, logo, product photography and site copy are not part of this repository.

## License

MIT, see `LICENSE`. The Outfit font files in `fonts/` are under the SIL Open Font License 1.1 (`fonts/Outfit-OFL.txt`), not MIT.

---

## 中文说明

冰魁网站当前视觉（方向 A「冰川」，2026-12-12 定稿）的设计规范：颜色、字体、圆角、间距、动效和几个基础组件。直接引入 `tokens/tokens.css` 和 `css/base.css`，在外层元素加 `data-bk` 即可使用；打开 `examples/index.html` 查看样张。品牌名称、标志、产品图片和网站文案不在本仓库内。代码和规范采用 MIT 许可证，Outfit 字体沿用 SIL OFL 1.1。
