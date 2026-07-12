# Advercase custom fonts — The Ruddy Duck

Applies the **Advercase** typeface to the storefront's headers, subtitles, and
accent text on the **Horizon** theme, while keeping the paragraph/body font as
**system-ui**.

## Font-role mapping

| Requested use | Horizon role | Advercase style | Was |
| ------------- | ------------ | --------------- | --- |
| Headers       | `heading`    | **Bold** (700)  | Besley |
| Subtitles     | `subheading` | **Regular** (400) | Chivo |
| Accent        | `accent`     | **Italic** (400) | Bayon |
| Paragraph     | `body`       | *unchanged* (system-ui) | system-ui |

> In this store's current settings, `h1`, `h3`, `h4` use the **heading** role,
> `h5`/`h6` and eyebrow text use **subheading**, and `h2` + secondary buttons
> use **accent**. Changing which heading level uses which role is a separate
> setting in the theme editor (Typography), independent of this change.

## Why a code change is required

Advercase is **not** in Shopify's built-in font library, so it can't be selected
in the theme editor's font picker. Custom fonts must be loaded with `@font-face`
and wired into the theme's font-role CSS variables. That's what
[`theme/snippets/custom-fonts.liquid`](theme/snippets/custom-fonts.liquid) does —
it overrides `--font-heading--family`, `--font-subheading--family`, and
`--font-accent--family` (plus their weight/style), which Horizon defines in
`snippets/theme-styles-variables.liquid`.

## Installation

1. **Upload the font files** to the theme's **Assets** folder
   (Online Store → Themes → **⋯** → *Edit code* → *Assets* → *Add a new asset*).
   Rename them to match, or edit the `src` URLs in the snippet:
   - `Advercase-Bold.woff2`
   - `Advercase-Regular.woff2`
   - `Advercase-Italic.woff2`
   - (optional `.woff` versions of each for older-browser fallback)

2. **Add the snippet** `snippets/custom-fonts.liquid` (copy from
   `theme/snippets/custom-fonts.liquid` in this repo).

3. **Render it** in `layout/theme.liquid`, immediately **after**
   `{%- render 'theme-styles-variables' -%}`:

   ```liquid
   {%- render 'theme-styles-variables' -%}
   {%- render 'custom-fonts' -%}
   ```

## Notes

- **Italic availability** — the free Advercase ships Regular + Bold only. If you
  don't have a true italic file, remove the italic `@font-face` block and keep
  `--font-accent--style: italic;`; the browser will synthesize a slanted
  (faux-italic) version from the Regular weight.
- **Licensing** — make sure your Advercase license permits web/`@font-face`
  embedding before hosting the files on the storefront.
- **`.woff2`** is the recommended format (smallest, universally supported by
  modern browsers). `.ttf`/`.otf` also work but are larger.
