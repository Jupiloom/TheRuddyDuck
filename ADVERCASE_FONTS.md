# Advercase custom fonts — The Ruddy Duck

Applies the **Advercase** typeface to the storefront's headers, subtitles, and
accent text on the **Horizon** theme, while keeping the paragraph/body font as
**system-ui**.

## Status

Applied to the unpublished theme **"July Summer 26 - Advercase Fonts"** (a
duplicate of the live theme). The four woff2 files are uploaded to its Assets,
the snippet is installed, and `layout/theme.liquid` renders it. Remaining step:
preview and **publish** that theme.

## Font-role mapping

| Requested use | Horizon role | Advercase style | Was |
| ------------- | ------------ | --------------- | --- |
| Headers       | `heading`    | **Bold** (700)  | Besley |
| Subtitles     | `subheading` | **Regular** (400) | Chivo |
| Accent        | `accent`     | **Italic** (400) | Bayon |
| Paragraph     | `body`       | *unchanged* (system-ui) | system-ui |

A **Bold Italic** face (700/italic) is also loaded so emphasized headings render
with the real face rather than a synthesized slant.

### h1–h6 assignments (unchanged from theme defaults)

`h1`, `h3`, `h4` → heading (Bold) · `h2` → accent (Italic) · `h5`, `h6` →
subheading (Regular, uppercased).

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

## To replicate on another theme

1. **Upload the font files** to the theme's **Assets** folder
   (Online Store → Themes → **⋯** → *Edit code* → *Assets* → *Add a new asset*):
   - `advercase-regular.woff2`
   - `advercase-bold.woff2`
   - `advercase-italic.woff2`
   - `advercase-bold-italic.woff2`

2. **Add the snippet** `snippets/custom-fonts.liquid` (copy from
   `theme/snippets/custom-fonts.liquid` in this repo).

3. **Render it** in `layout/theme.liquid`, immediately **after**
   `{%- render 'theme-styles-variables' -%}`:

   ```liquid
   {%- render 'theme-styles-variables' -%}
   {%- render 'custom-fonts' -%}
   ```

## Notes

- **`.woff2` only** — universally supported by all modern browsers; the `.woff`
  fallback is only needed for long-dead browsers, so it's omitted.
- **Licensing** — the supplied Advercase Complete Family web-font license is
  assumed to permit `@font-face` embedding on the storefront.
